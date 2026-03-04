# Epic User Story Template

<!--
  说明：
  - 本模板是“格式权威（source of truth）”，所有 user story 建议遵循此结构。
  - `TDD` 与 `风险` 为可选字段：
    - 未填写 `TDD` 视为 `auto`
    - 未填写 `风险` 视为 `medium`
-->

---

## Meta（可选）

- Owner：@<name>
- Stakeholders：@<name1> @<name2>
- 创建日期：YYYY-MM-DD
- 目标版本 / Milestone：vX.Y / M<n>
- 相关链接：
  - PRD：...
  - 设计文档：...
  - 讨论/会议纪要：...

---

## Epic A: Epic 标题

<!--
  编号规则（必须）：
  - 若是已有 sprint 的同一 initiative，必须复用原目录并延续 sprint 文件编号，禁止新开目录重置。
  - `US-XX` 中的 `XX` 不是每个 sprint 重置，而是同一 initiative 下全局连续编号。
  - 如果已有历史 stories，新的 `US-XX` 必须从历史最大值继续递增。
  - `TASK-XX.Y` 中的 `XX` 必须与所属 story 的 `US-XX` 保持一致。
  - 同一 story 内 `TASK-XX.Y` 的 `Y` 从 `1` 开始递增，禁止重复。
  - 因为 `TASK-XX` 前缀跟随 `US-XX`，只要 `US` 编号不重置，`TASK` 前缀就不会回退到 `TASK-01.*`。
-->

### [ ] US-XX 标题（简洁明确，面向价值）

- 角色：作为【<谁>】
- 叙述：我希望【<做什么>】，以便【<获得什么价值>】
- 优先级：P0 / P1 / P2
- 估算：<X> SP
- 依赖：
  - <依赖 US/TASK/组件/服务/外部系统>
  - 无（如无依赖）

- 背景/范围说明（可选）：
  - 背景：...
  - In Scope：...
  - Out of Scope：...

- 约束（可选）：
  - 性能：例如 P95 <xx ms>
  - 安全：例如 需要鉴权/审计/防重放/防注入
  - 兼容：例如 向后兼容旧接口
  - 可观测性：例如 metrics/log/tracing 必须补齐

<!-- 验收标准采用 BDD (Behavior-Driven Development) 模式编写，建议写 1~5 条验收标准，可根据实际情况调整数量。每条尽量“可验证、可测试”。 -->

- 验收标准（Given / When / Then）
  - Scenario: 验收标准说明一
    - Given: <前置条件/上下文>
    - And: <前置条件/上下文>
    - When: <触发动作/用户操作/系统事件>
    - Then: <可观察结果> ✅
    - And: <可观察结果> ✅

  - Scenario: 验收标准说明二
    - Given: <前置条件/上下文>
    - And: <前置条件/上下文>
    - When: <触发动作/用户操作/系统事件>
    - Then: <可观察结果> ✅
    - And: <可观察结果> ✅

  - Scenario: 验收标准说明三
    - Given: <前置条件/上下文>
    - And: <前置条件/上下文>
    - When: <触发动作/用户操作/系统事件>
    - Then: <可观察结果> ✅
    - And: <可观察结果> ✅

<!--
> 说明：
>
> - 每个 TASK 建议可独立交付并可测试。
> - 每个 TASK 必须有 DoD。
> - 新增字段（可选）：
>   - TDD: auto|yes|no
>     - yes：强制 TDD（每轮 GREEN 必须 commit）
>     - no：禁止 TDD（走常规任务流，但仍需适当测试）
>     - auto：由 TDD Gate 决策（默认）
>   - 风险: high|medium|low（默认 medium）
>     - high：偏向采用 TDD
>     - low：偏向常规任务流
-->

- [ ] TASK-XX.1 子任务描述（可交付、可验证）
  - 估算：<Xh>
  - TDD: auto
  - 风险: medium
  - DoD：
    - [ ] 功能实现：<明确输出/行为>
    - [ ] 测试：<至少单测/组件测；必要时集成/E2E>
    - [ ] 文档/注释（如需要）：<说明>
    - [ ] 质量门禁：lint/format/CI 通过
    - [ ] 验收点对应：覆盖哪些验收标准（写 AC 编号或简述）

  - 设计/备注（可选）：
    - 接口/函数签名：...
    - 数据结构/状态机：...
    - 边界条件：...

- [ ] TASK-XX.2 子任务描述（复杂逻辑/高风险示例）
  - 估算：<Xh>
  - TDD: yes
  - 风险: high
  - DoD：
    - [ ] 行为拆分完成（列出要覆盖的关键行为/边界）：
      - [ ] 行为 1：...
      - [ ] 行为 2：...
      - [ ] 边界 1：...
    - [ ] TDD 流程完成（必须）：
      - [ ] 至少 N 轮 Red→Green→(Refactor)
      - [ ] 每轮 GREEN 后都有 git commit（`TDD GREEN TASK-XX.2: ...`）
    - [ ] 覆盖关键不变量/幂等/时序（如适用）
    - [ ] 外围集成验证（如需要）：...
    - [ ] 质量门禁：lint/format/CI 通过
    - [ ] 验收点对应：覆盖哪些验收标准

  - 设计/备注（可选）：
    - 不变量（Invariants）：...
    - 并发/重试/幂等策略：...
    - 可测性 seam（mock/adapter/trait）：...

- [ ] TASK-XX.3 子任务描述（明确不需要 TDD 的示例）
  - 估算：<Xh>
  - TDD: no
  - 风险: low
  - DoD：
    - [ ] 完成胶水/配置/路由/依赖注入等改动
    - [ ] 补充必要的回归测试（不强制 TDD，但要能证明没破坏）
    - [ ] 质量门禁：lint/format/CI 通过
    - [ ] 验收点对应：...

---

<!-- story 完成时必须满足的统一标准（适合团队固化） -->

- Definition of Done（Story 级 DoD，可选但推荐）
  - [ ] 所有 TASK 标记为 [x]
  - [ ] 验收标准全部满足（给出证据：测试名/命令/日志）
  - [ ] 关键路径有测试覆盖（至少单测/组件测）
  - [ ] 无明显技术债（或已记录 tech-debt issue）
  - [ ] 文档/变更说明已更新（如需要）
  - [ ] CI 全绿，代码可合并

## Appendix: Acceptance Evidence（可选，推荐在完成时补齐）

<!-- 完成 US 时可在这里补充“验收标准 → 证据”的映射，便于评审。 -->

- AC1（Given/When/Then 简述）：
  - Evidence：<test name / command / output>
- AC2：
  - Evidence：...
