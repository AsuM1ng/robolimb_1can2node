# 项目通信能力分析（node0_main ↔ node4_man）

## 1) 代码当前实现了什么

- `node0_main` 侧：主循环中轮询按键，按键触发后通过 `sendSDO` 发送 8 字节控制帧（Ready/Halt/Zero/Drink/Stretching_exercise）。
- 控制帧内容采用 `0xFF 0xFF 0xFF + cmd` 的自定义协议头。
- `node4_man` 侧：在 `CAN2_RX0_IRQHandler` 中解析接收数据，检测前三字节 `0xFF` 后，根据第 4 字节命令位设置任务标志（`TC.ready/halt/zero/...`）。

## 2) 能否实现两板通信

结论：**可以实现“单向命令通信”**（发送板下发控制命令，接收板解析执行），但当前实现并不是完整的双向可靠通信。

### 证据（关键事实）

1. 发送端（node0）确实发送命令：
   - 按键触发 `sendSDO(&Master_Data, SDO_CLIENT, 0, Ready/Halt/...)`。
2. 命令内容与接收端协议匹配：
   - 命令数组是 `{0xFF,0xFF,0xFF,cmd,...}`。
   - 接收端正是按前三字节 `0xFF` + 第四字节命令做分发。
3. 两端都初始化了双 CAN，且绑定了 `Master_Data->CAN1`、`Master2_Data->CAN2`。

## 3) 当前限制与风险

- 接收端 `CAN2_RX0_IRQHandler` 不校验 `cob_id`，只看 payload 前三字节，误触发风险较高。
- 关键路径中 `canDispatch()` 被注释，CANopen 的标准 SDO 状态机未完整参与该通道；更像“借 SDO 发送壳子传自定义 8 字节命令”。
- 缺少应用层 ACK/重发/超时机制，通信抗干扰能力有限。
- 两端对象字典中的 SDO COB-ID 配置并不一致（如 node0 为 `0x666/0x566`，node4 的另一套字典里为 `0x614/0x594`），目前可工作更多依赖于“接收端按 payload 粗匹配”，而非严格 CANopen 互通。

## 4) 若要改成“可靠双向通信”，建议修改

1. **统一并显式约束 COB-ID**
   - 为板间通道固定 Tx/Rx COB-ID，并在接收 ISR 中先判 `rxm2.cob_id == EXPECTED_ID` 再解析 payload。

2. **恢复/启用标准 CANopen 路径（可选）**
   - 如果目标是标准 SDO/PDO 互操作，恢复 `canDispatch()` 并使用对象字典做读写，而不是纯 payload 魔数。

3. **增加 ACK + 超时重发**
   - 命令帧加入序号；接收端回 ACK；发送端定时器等待 ACK，超时重发 N 次后上报错误。

4. **将命令协议从 ISR 业务逻辑解耦**
   - ISR 只入队；命令解析与状态机在主循环/任务上下文执行，提升实时性与可维护性。

5. **加总线健康监控**
   - 记录 CAN 错误计数、bus-off 恢复、帧丢失统计，便于现场诊断。

