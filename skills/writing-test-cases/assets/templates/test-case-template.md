---
test_id: TC-<DOMAIN>-<NNN>
title: <简要描述测试目的>
feature: <能力域名称，例如 authentication>
component: <子模块名称>
related_stories:
  - US-XXX
  - US-YYY
requirement_links:
  - REQ-001
test_level: unit | integration | e2e | manual
test_type: functional | regression | smoke | security | performance | usability
priority: high | medium | low
risk_level: high | medium | low
automation_status: automated | manual | planned
status: draft | active | deprecated | archived
change_type: added | modified | deprecated | archived
owner: <负责人>
created_date: YYYY-MM-DD
last_updated: YYYY-MM-DD
tags:
  - login
  - password
suite_membership:
  - smoke
  - regression
---

# TC-<DOMAIN>-<NNN> <测试标题>

---

## 1. Objective（测试目标）

清晰说明：

- 验证什么行为？
- 保护什么规则？
- 防止什么风险？

> 示例：  
> 验证用户注册时密码必须满足最小长度要求，以防止弱口令。

---

## 2. Business Context（业务背景，可选）

简要说明该测试存在的业务意义。

---

## 3. Preconditions（前置条件）

- 系统运行正常
- 数据库可连接
- 用户未登录
- Feature Flag 已开启（如适用）

---

## 4. Test Data（测试数据）

如适用，可列出核心测试数据。

| Case | Input | Description |
|------|-------|------------|
| 1 | 1234567 | 少于最小长度 |
| 2 | 12345678 | 满足最小长度 |

---

## 5. Test Steps（测试步骤）

1. 进入注册页面
2. 输入测试数据
3. 点击提交
4. 观察系统响应

---

## 6. Expected Result（预期结果）

- 小于最小长度时报错
- 满足长度要求时注册成功
- 错误提示文案正确

---

## 7. Edge Cases（边界情况）

- 空字符串
- 全空格
- 特殊字符
- Unicode 字符

---

## 8. Negative Scenarios（负向场景）

- SQL 注入输入
- 脚本注入
- 超长输入

---

## 9. Impact Scope（影响范围）

本测试影响：

- 注册流程
- 密码修改流程
- 密码找回流程

---

## 10. Regression Suite Inclusion（回归策略）

- 是否加入 Smoke: Yes / No
- 是否加入 Regression: Yes / No
- 是否加入 Critical Path: Yes / No

---

## 11. Automation Notes（自动化说明）

- 对应自动化脚本路径：
- CI 执行方式：
- 断言方式说明：

---

## 12. Change Log（变更记录）

| Date | Version | Change | Related Story |
|------|--------|--------|---------------|
| YYYY-MM-DD | v1 | 初始版本 | US-102 |
| YYYY-MM-DD | v2 | 密码规则改为 ≥12 位 | US-203 |

---

## 13. Postconditions / Cleanup（后置条件与清理）

- 测试后系统应恢复到：
- 必要清理动作：
- 是否影响后续测试执行顺序：Yes / No

---

## 14. Flaky Risk Notes（稳定性说明，可选）

- 是否存在不稳定依赖（网络/异步/第三方）：Yes / No
- 如存在，稳定化策略：
- 负责人：
- 目标修复日期：
