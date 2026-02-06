# Sprint 01 - 结算通知基础能力

## Sprint Goal

建立“订单创建后触发通知”的基础设施，并提供用户通知偏好管理能力，为后续多渠道发送做准备。

## Sprint Window and Capacity Assumptions

- 时间窗口：2 周
- 团队容量：18 SP（后端 2 人、前端 1 人、QA 1 人）
- 预留风险缓冲：20%

## Committed User Stories

## Meta（可选）

- Owner：@backend-lead
- Stakeholders：@product @qa
- 创建日期：2026-02-06
- 目标版本 / Milestone：v1.0 / M1
- 相关链接：
  - PRD：checkout-notification-prd-v1
  - 设计文档：notification-architecture-v1

## Epic A: 订单通知基础设施

### [ ] US-01 订单创建后写入通知事件

- 角色：作为【通知服务】
- 叙述：我希望【订单创建成功后自动写入可消费的通知事件】，以便【后续发送流程可以可靠触发】
- 优先级：P0
- 估算：8 SP
- 依赖：
  - 无（如无依赖）

- 验收标准（Given / When / Then）
  - Scenario: 成功创建订单时产生通知事件
    - Given: 用户完成下单且订单状态为 CREATED
    - When: 订单服务提交事务成功
    - Then: 通知 Outbox 表新增一条事件记录 ✅
    - And: 事件包含 user_id、order_id、event_type、created_at ✅

  - Scenario: 下单事务失败时不产生事件
    - Given: 订单创建过程中事务回滚
    - When: 订单服务结束请求
    - Then: 不写入任何通知事件 ✅
    - And: 日志中记录失败原因与请求 ID ✅

- [ ] TASK-01.1 设计并创建通知 Outbox 表
  - 估算：3h
  - TDD: auto
  - 风险: medium
  - DoD：
    - [ ] 功能实现：创建 outbox_notification_events 表和必要索引
    - [ ] 测试：迁移测试通过，新增 schema 校验
    - [ ] 文档/注释（如需要）：补充字段说明
    - [ ] 质量门禁：lint/format/CI 通过
    - [ ] 验收点对应：覆盖“成功创建订单时产生通知事件”前置条件

- [ ] TASK-01.2 下单成功路径写入事件
  - 估算：4h
  - TDD: yes
  - 风险: high
  - DoD：
    - [ ] 行为拆分完成（列出要覆盖的关键行为/边界）：
      - [ ] 行为 1：事务成功时写入事件
      - [ ] 行为 2：事务失败时不写入事件
      - [ ] 边界 1：重复请求不会重复写入
    - [ ] TDD 流程完成（必须）：
      - [ ] 至少 2 轮 Red→Green→(Refactor)
      - [ ] 每轮 GREEN 后都有 git commit（`TDD GREEN TASK-01.2: ...`）
    - [ ] 覆盖关键不变量/幂等/时序（如适用）
    - [ ] 外围集成验证（如需要）：下单 API 集成测试
    - [ ] 质量门禁：lint/format/CI 通过
    - [ ] 验收点对应：覆盖两个 Scenario

### [ ] US-02 用户可配置接收通知偏好

- 角色：作为【终端用户】
- 叙述：我希望【配置是否接收订单通知及通知渠道】，以便【只接收我关心的通知】
- 优先级：P0
- 估算：5 SP
- 依赖：
  - US-01 订单创建后写入通知事件

- 验收标准（Given / When / Then）
  - Scenario: 用户首次访问时获得默认偏好
    - Given: 用户不存在通知偏好记录
    - When: 用户访问通知设置页
    - Then: 返回默认值（站内信开启，短信关闭） ✅
    - And: 接口响应时间 P95 < 200ms ✅

  - Scenario: 用户保存偏好后立即生效
    - Given: 用户修改通知开关并点击保存
    - When: 偏好保存请求成功
    - Then: 查询接口返回最新偏好 ✅
    - And: 写操作有审计日志 ✅

- [ ] TASK-02.1 提供偏好查询与保存 API
  - 估算：5h
  - TDD: auto
  - 风险: medium
  - DoD：
    - [ ] 功能实现：GET/PUT notification-preferences 完成
    - [ ] 测试：接口单测与鉴权测试通过
    - [ ] 文档/注释（如需要）：OpenAPI 更新
    - [ ] 质量门禁：lint/format/CI 通过
    - [ ] 验收点对应：覆盖两个 Scenario

## Story Dependency Notes

- US-01 是 Sprint 02 发送链路的前置。
- US-02 的偏好结果将被 Sprint 02 的发送任务消费。

## Test and Acceptance Plan

- 单元测试：Outbox 写入逻辑、偏好读写逻辑
- 集成测试：下单成功/失败与事件写入一致性
- API 合约测试：通知偏好接口返回结构与状态码

## Risks and Mitigations

- 风险：下单高峰期写事件导致事务耗时增加
- 缓解：Outbox 写入最小字段，异步扩展上下文

- 风险：偏好默认值误配影响用户触达
- 缓解：默认值放配置中心并加回归测试

## Sprint Exit Criteria

- US-01、US-02 所有 TASK 标记为 [x]
- 验收标准全部有测试证据
- CI 全绿并可演示“下单后事件生成 + 偏好查询保存”
