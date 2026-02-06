# Sprint 02 - 通知发送与可观测性

## Sprint Goal

基于 Sprint 01 的事件与偏好能力，完成通知发送执行链路、失败重试与投递状态可观测能力。

## Sprint Window and Capacity Assumptions

- 时间窗口：2 周
- 团队容量：16 SP（后端 2 人、前端 1 人、QA 1 人）
- 预留风险缓冲：25%

## Committed User Stories

## Meta（可选）

- Owner：@backend-lead
- Stakeholders：@product @ops @qa
- 创建日期：2026-02-06
- 目标版本 / Milestone：v1.0 / M2
- 相关链接：
  - PRD：checkout-notification-prd-v1
  - 设计文档：notification-delivery-v1

## Epic B: 通知发送与追踪

### [ ] US-03 根据偏好发送站内信并记录结果

- 角色：作为【通知系统】
- 叙述：我希望【消费 Outbox 事件并根据用户偏好发送站内信】，以便【用户及时收到订单通知】
- 优先级：P0
- 估算：8 SP
- 依赖：
  - US-01 订单创建后写入通知事件
  - US-02 用户可配置接收通知偏好

- 验收标准（Given / When / Then）
  - Scenario: 偏好开启时发送成功
    - Given: 用户站内信通知偏好为开启
    - When: 消费到订单创建事件
    - Then: 生成一条站内信消息并投递成功 ✅
    - And: 投递结果状态记录为 SUCCESS ✅

  - Scenario: 偏好关闭时不发送
    - Given: 用户站内信通知偏好为关闭
    - When: 消费到订单创建事件
    - Then: 不触发投递动作 ✅
    - And: 记录 SKIPPED 状态及原因 `preference_disabled` ✅

- [ ] TASK-03.1 实现事件消费与发送编排器
  - 估算：6h
  - TDD: yes
  - 风险: high
  - DoD：
    - [ ] 行为拆分完成（列出要覆盖的关键行为/边界）：
      - [ ] 行为 1：偏好开启时发送
      - [ ] 行为 2：偏好关闭时跳过
      - [ ] 边界 1：重复消费幂等
    - [ ] TDD 流程完成（必须）：
      - [ ] 至少 3 轮 Red→Green→(Refactor)
      - [ ] 每轮 GREEN 后都有 git commit（`TDD GREEN TASK-03.1: ...`）
    - [ ] 覆盖关键不变量/幂等/时序（如适用）
    - [ ] 外围集成验证（如需要）：消费者到消息中心链路测试
    - [ ] 质量门禁：lint/format/CI 通过
    - [ ] 验收点对应：覆盖两个 Scenario

### [ ] US-04 投递失败可重试且可追踪

- 角色：作为【客服与运维】
- 叙述：我希望【通知失败后可重试并可查看失败原因】，以便【快速恢复通知成功率】
- 优先级：P1
- 估算：5 SP
- 依赖：
  - US-03 根据偏好发送站内信并记录结果

- 验收标准（Given / When / Then）
  - Scenario: 临时错误触发重试
    - Given: 投递因网络抖动失败
    - When: 重试调度器扫描失败记录
    - Then: 在 5 分钟内触发最多 3 次重试 ✅
    - And: 最终结果与重试次数可查询 ✅

  - Scenario: 永久错误不无限重试
    - Given: 投递因参数非法失败
    - When: 重试调度器处理该记录
    - Then: 不再重试并标记为 FAILED_PERMANENT ✅
    - And: 失败原因可用于运营看板聚合 ✅

- [ ] TASK-04.1 实现失败重试策略与状态机
  - 估算：4h
  - TDD: auto
  - 风险: medium
  - DoD：
    - [ ] 功能实现：区分临时错误与永久错误，完成状态流转
    - [ ] 测试：重试次数、间隔、终态断言覆盖
    - [ ] 文档/注释（如需要）：状态机图与错误码表
    - [ ] 质量门禁：lint/format/CI 通过
    - [ ] 验收点对应：覆盖两个 Scenario

- [ ] TASK-04.2 暴露投递状态查询接口
  - 估算：3h
  - TDD: no
  - 风险: low
  - DoD：
    - [ ] 完成查询 API 与权限校验
    - [ ] 补充必要的回归测试（不强制 TDD，但要能证明没破坏）
    - [ ] 质量门禁：lint/format/CI 通过
    - [ ] 验收点对应：支持客服按订单号查询状态

## Story Dependency Notes

- US-03 依赖 Sprint 01 的 US-01、US-02。
- US-04 依赖 US-03 的状态落库结果。

## Test and Acceptance Plan

- 单元测试：发送编排器、重试状态机、错误分类器
- 集成测试：Outbox 消费到投递结果落库的完整链路
- 端到端验证：创建订单后用户收到站内信，失败场景可重试与查询

## Risks and Mitigations

- 风险：重复消费导致重复通知
- 缓解：基于事件 ID + 用户 ID 做幂等键

- 风险：重试策略配置不当导致队列积压
- 缓解：提供限流阈值和告警，逐步放量

## Sprint Exit Criteria

- US-03、US-04 所有 TASK 标记为 [x]
- 验收标准全部有测试证据
- 可以演示“发送成功、发送跳过、失败重试、状态查询”四条路径
