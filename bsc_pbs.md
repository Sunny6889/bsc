# BSC PBS实现逻辑

总结：
- 默认路径下，提议者会对构建者提交的区块进行完整执行与验证，而不是只做头部快速检查。
- 存在可选的“无状态见证”加速路径，可以在提供witness的情况下（witness为无状态执行复原最小可执行状态的所需内容（账户/存储节点、路径证明等），从而在本地构造只读内存状态库），用更少的磁盘读写进行快速交叉验证。但要真正把区块落盘并生效，仍需走完整执行的插入流程。
    - 无状态执行是用“见证（witness）”把执行所需的状态数据打包随区块一起传递，在本地构造一个只读的临时内存状态数据库，直接运行 EVM 计算出 stateRoot 和 receiptsRoot。
    - 它不写入本地磁盘、不更新链头，仅用于快速交叉验证构建者的区块是否一致，显著减少随机 IO。

## 验证路径

上层通过 NewPayload 请求把构建者的区块交给执行层。执行层会：
    - 反序列化为区块 
    - 执行并验证区块，然后写入数据库
具体执行过程：Process（完整 EVM 执行）+ ValidateState（校验 gasUsed、bloom、receiptsRoot、stateRoot 等）

## 执行加速手段

无状态执行（Stateless Witness）：
    - 上层可调用 ExecuteStatelessPayloadV3/V4，传入 witness，执行层用 witness 进行“无状态执行”，快速计算并返回 stateRoot 和 receiptsRoot 以供交叉验证，磁盘 IO 大幅减少。
    - 注意：该无状态接口只做校验计算并回传根值，不插入区块；真正落盘仍需走 NewPayload 完整执行路径。
    - 执行层也支持 NewPayloadWithWitness* 变体：在完整执行后按需生成 witness 返回给上层（供跨验证或后续用途），不是跳过执行。

执行加速（非跳过执行）：
    - 交易预取和 MPT/Trie 预取器：在执行前针对交易和账户路径进行预加载，降低执行时的随机 IO。
    - 快照/缓存协同：结合 snapshot/MPT 缓存减少状态访问成本（贯穿执行与验证统计与写入）。

已知块跳过：
    - 如果“块与状态都已知”（例如回滚后重导或快照层补齐），可以跳过重复执行直接写入，属于特殊情形的优化。[blockchain.go:skipBlock](bsc/core/blockchain.go#L3090-L3129)

## 目前BSC采用的验证路径
           
基于对 BSC 代码库的深入分析，特别是 `miner/bid_simulator.go` 和 `miner/worker.go` 的核心逻辑，结论如下：
**确认结论：采用默认路径（完整执行验证）**

目前 BSC 的 Proposer（验证者）在轮到自己出块时，对 Builder 提交的区块（Bid）采用的是**完整执行验证**，而非无状态快速验证。

**详细验证流程**
当 Proposer 接收到 Builder 的区块时，会通过内部的 `bidSimulator` 组件进行以下步骤的“模拟”与验证：

1.  **环境准备**：
    调用 `prepareWork` 基于父块状态创建执行环境（StateDB、Header、GasPool 等）。

2.  **完整重放交易**：
    遍历 Bid 中的每一笔交易，逐一调用 `core.ApplyTransaction` 在本地 EVM 中完整执行。这意味着每一笔交易都会消耗 CPU 和 IO 资源来计算状态变更。

3.  **多重约束检查**：
    *   **Gas 限制**：检查总 Gas 是否超标。
    *   **收益验证**：计算执行后的真实收益（`packedBlockReward`），确保不低于 Builder 宣称的收益，且优于本地自己打包的区块。
    *   **Gas Price**：确保交易 Gas Price 不低于配置的底限。

4.  **最终选择**：
    只有通过上述所有完整验证步骤的 Bid，才会与 Proposer 本地挖掘的区块进行 PK，收益高者胜出并被提交（`commit`）。

BSC 目前没有使用文档中提到的“无状态见证”加速路径来处理 Builder 区块。Proposer 为了确信区块的有效性和收益，选择了最安全的做法：**亲自把所有交易跑一遍**。


链上 PBS 情况说明：
• 目前 BSC 链上99% 以上的区块是通过 builder 构造的
• Builder 中48Club 和 BlockRazor 两家构造的区块占总区块数量的比例超过95%
• 目前链上数据看validator 并没有给 builder 分奖励，builder 没有收入。 

**目前BSC里面还有模拟Builder**
- 真正的 Builder
  - 独立运行的外部服务，负责选单、排序、构造区块交易集，追求最大化区块收益。
  - 通过 RPC 把包含明文交易的 Bid 提交给当班验证者，并附带签名、BuilderFee、PayBidTx 等参数。
  - 示例参与方：主网的 48Club、BlockRazor 等。
  - 代码参考：面向 Builder 的 RPC 客户端与接口 [ethclient.go:mev_sendBid]、Bid 数据结构 [bid.go:RawBid/Bid]。

- 模拟的 Builder（准确说是“Proposer 侧的 Bid 模拟器”）
  - 运行在验证者客户端内部的组件，用于对外部 Builder 提交的 Bid 进行本地完整执行验证与收益评估。
  - 职责是“验证与择优”，不是“构造与排序”。它会：
    - 全量执行 Bid 的交易，计算真实 packedBlockReward/packedValidatorReward，并与 Builder 声称的 expected 值比对。
    - 启动状态/Trie 预取，降低磁盘读取与缓存未命中带来的延迟。
    - 在开启 GreedyMergeTx 时，把本地 mempool 的交易“贪婪合并”进环境后再重新计算收益。
    - 在区块末尾执行 Bid 附带的 PayBidTx（给 Builder 的支付交易），然后由共识层追加系统交易。
  - 代码参考：Bid 模拟主逻辑 [bid_simulator.go:simBid]、收益校验 [newBidRuntime/validReward/packReward]、预取 [Prefetch]、贪婪合并 [GreedyMergeTx]、执行 PayBidTx [commit]。

**交互与选择**
- 验证者客户端同时构建“本地块”（从 txpool 自产）与“外部 Builder 块”（通过模拟器验证），比较两者的区块收益，择优提交。
- 代码参考：本地块与外部 Bid 的择优与提交 [worker.go:newPayloadResult/commit]。