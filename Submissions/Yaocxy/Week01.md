# Week01 | 智能合约调用与状态变化

提交者：陈逊尧

## 一、实验目的

在本地 EVM 测试链上分别验证以下三点：

- `eth_call` 只读模拟与真实上链交易对合约状态的不同影响；
- 直接调用合约与经由中间合约转发调用时，`msg.sender`的差异；
- 交易 revert 之后状态、事件日志与 gas 费用的实际表现。

## 二、实验环境与合约

- Foundry v1.10.1（anvil / forge / cast），本地节点 `http://127.0.0.1:8545`；
- 测试账户 A：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`（anvil 默认第一个账户，仅用于本地测试）；
- `StateBox`：`0x5FbDB2315678afecb367f032d93F642f64180aa3`。保存 `value` 与 `lastCaller`，`write(uint256 next)` 要求 `next != 13`，成功时更新状态并发出 `ValueChanged(caller, oldValue, newValue)` 事件；
- `Caller`：`0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512`。构造时传入 StateBox 地址，`forward(uint256 next)` 直接调用 `box.write(next)`。

## 三、实验过程与记录

部署 StateBox 与 Caller 后依次执行以下操作，所有状态读取均通过 `cast call` 完成。

| 操作 | value | lastCaller | 交易状态与日志 |
| :--- | :---: | :--- | :--- |
| 部署后读取 | 0 | 零地址 | 初始状态，区块高度 2 |
| 用 `eth_call` 模拟 `write(7)` 后回读 | 0 | 零地址 | 无入块交易，区块高度仍为 2 |
| A 发送 `StateBox.write(7)` | 7 | A | `status=1`；StateBox 发出 `ValueChanged(A, 0, 7)` |
| A 发送 `Caller.forward(9)` | 9 | Caller | `status=1`；StateBox 发出 `ValueChanged(Caller, 7, 9)` |
| A 强制发送 `StateBox.write(13)` | 9（未变） | Caller（未变） | `status=0`；`logs=[]` |

各笔交易凭据：

- 部署 StateBox：`0x8bedbcb7d2fb5f7ded5fb7f174fa339dbc4a0acc3024963ca63a7f6c2a5bb779`
- 部署 Caller：`0x94d61276e60cdc95d784f1e5c7531e3eb636f79a0602ba94ffa07906156290b4`
- `write(7)`：`0x35e61990fd795cd69f8dd7d078b0da3f0f944a9ca27bfbe4fc08afd07e76958c`，区块 3，gasUsed 67846，手续费 52158325272270 wei
- `forward(9)`：`0xbe1f68f647d7ead6c63f234a118b437efe014efddc51ad02a54454871357e893`，区块 4，gasUsed 37014，手续费 24914604322902 wei
- `write(13)`：`0xddd2e15b9ac349ed340dfa86314be85d737c3c027c109ab4ee29b6137cb18f7a`，区块 5，gasUsed 21910，手续费 12908966467810 wei

### 1. eth_call 模拟不改变链上状态

对 `write(7)` 用 `cast call` 从 A 的地址发起模拟调用，返回 `0x` 且未报错，说明在模拟环境中 `require` 校验通过、函数可正常执行。但随后回读 `value()` 仍为 0、`lastCaller()` 仍为零地址，区块高度停在 2。可见 `eth_call` 只在节点本地执行一遍并丢弃结果：不生成交易、不打包入块、不消耗 gas、不写状态、不留下日志。

### 2. 真实交易与 msg.sender 层级

A 直接发送 `StateBox.write(7)`：回执 `status=1`，`value` 由 0 变为 7，`lastCaller` 变为 A。日志中 topic0 为 `keccak("ValueChanged(address,uint256,uint256)")` = `0xe435...d261`，indexed 的 caller 为 A，data 记录旧值 0、新值 7。此时事件记录的调用者与交易发起者一致。

A 改为发送 `Caller.forward(9)`：外层交易的 `from` 仍然是 A，但 `lastCaller` 变成了 Caller 合约地址，事件中的 indexed caller 同样是 Caller，data 为旧值 7、新值 9。说明被调用合约看到的 `msg.sender` 是直接调用它的合约地址，而不是原始交易发起者；`Caller.forward` 中的调用把调用身份切换成了 Caller 自己，`tx.origin` 与 `msg.sender` 在此分离。

### 3. revert 交易的回滚与费用

第一次不带 `--gas-limit` 发送 `write(13)`，`cast` 在 gas 估算阶段即返回 `execution reverted: next cannot be 13`，交易被拒绝发送，未上链。加上 `--gas-limit 200000` 后交易被强制打包进区块 5：回执 `status=0`，`logs` 为空，`gasUsed=21910`，A 的余额从 `9999999515003918775471` wei 降为 `9999999502094952307661` wei，差额 `12908966467810` wei 正好等于 `gasUsed × effectiveGasPrice`。

随后回读 `value=9`、`lastCaller=Caller`，与失败交易前完全一致。尽管 `require` 位于函数入口、本次失败发生在写状态之前，但这笔失败交易仍被记入区块并扣除了全部 gas，而状态和事件均未留下任何痕迹，体现了 EVM 交易的原子性：执行失败只回滚状态与日志，不退还已消耗的计算资源。

## 四、实验结论

1. `eth_call` 是只读模拟：可以看到执行结果，但不产生交易、不耗 gas、不改变状态与日志；只有真实交易才会改变链上状态。
2. 真实交易按 `msg.sender` 记录调用者：直接调用时 `lastCaller` 为交易发起者 A；经 Caller 转发时变为 Caller 合约地址，`tx.origin` 不能替代 `msg.sender` 做权限判断依据。
3. 事件由实际执行写入的合约发出，indexed caller 与合约内 `msg.sender` 一致，可用于还原调用链。
4. revert 交易同样被区块记录并消耗 gas，但状态修改和事件日志全部不生效；读取状态免费，写入和失败尝试都要付费。
