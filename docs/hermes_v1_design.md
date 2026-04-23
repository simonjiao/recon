# 基于 Hermes Agent 的多角色协作系统（第一版设计文档）

## 1. 文档定位

本文档用于定义基于 Hermes Agent 的多角色协作系统第一版（V1）设计范围、架构边界、核心数据模型、状态机、权限模型、接口草案与部署形态。

第一版目标不是做满配平台，而是先建立一套**能跑、能控、能追溯、能接 Jira** 的最小闭环系统。

---

## 2. 第一版目标

第一版只证明以下四件事：

1. Jira 状态能够作为外部事实源
2. 不同角色能够看到不同的受控视图
3. 正式结论、签署与关键动作能够留痕追溯
4. 一张事项单能够从提报走到验收

---

## 3. 已确认前提

## 3.1 总体目标优先级

1. 协同效率
2. 审计可控
3. 流程治理

## 3.2 系统类型

运营型协作系统。

## 3.3 Hermes Agent 定位

Hermes Agent 作为 **Agent 运行底座** 使用，承担以下职责：

- 多 profile 隔离运行
- sessions / memory / skills
- gateway / cron / webhook
- tools / MCP / plugins
- logs / dashboard / insights

不由 Hermes 直接承担：

- 业务对象模型
- 角色权限治理
- 审批签署责任链
- 外部系统主从规则
- 业务审计账本

## 3.4 第一版技术与接入前提

- 外部系统：Jira
- 身份体系：本地账号
- 主入口：Web 工作台优先
- 消息入口：只做提醒和跳转，不做主流程承载
- 部署：容器化起步

---

## 4. 第一版范围

## 4.1 角色范围

第一版只启用 3 个生产角色：

1. 非 IT 专业人员
2. IT 架构师
3. 项目验收人员

## 4.2 事项范围

第一版只启用 3 类事项单：

1. 变更单（change）
2. 问题单（issue）
3. 验收单（acceptance）

## 4.3 Agent 范围

第一版只启用 4 个 Hermes profiles：

1. `coord-core`：协调 Agent
2. `arch-specialist`：架构 Agent
3. `accept-specialist`：验收 Agent
4. `observer`：影子监督 Agent

## 4.4 暂不纳入第一版

以下内容暂不进入第一版范围：

- QA 专长 Agent
- 测试专长 Agent
- 现场操作专长 Agent
- 复杂豁免流
- 紧急通道完整机制
- 多外部系统接入
- 探索沙箱
- 外部 memory provider 深度接入
- 大屏与复杂 BI 看板

---

## 5. 设计原则

1. **外部系统为准原则**  
   Jira 负责源状态，本系统负责协作状态。

2. **一对一映射原则**  
   第一版一个 Jira issue 对应一个事项单。

3. **正式结论不可静默覆盖**  
   正式结论只能新建版本，不能原地覆盖。

4. **Agent 不裸读业务数据库**  
   所有 Agent 上下文均通过上下文快照接口裁剪后提供。

5. **验收与关闭分离**  
   `pass` 进入关闭前检查；`conditional_pass` 不自动关闭。

6. **角色视图隔离，事实源统一**  
   不同角色看到的视图不同，但底层事实链只有一套。

---

## 6. 系统总体架构

```text
[Web 工作台]
    |
    v
[API Gateway / BFF]
    |
    +------------------------------+
    |                              |
    v                              v
[角色与权限服务]               [事项与状态服务]
    |                              |
    v                              v
[上下文防火墙]                 [审计与证据服务]
    |                              |
    v                              v
[协调 Agent 服务]              [外部系统同步服务]
    |
    +--> coord-core
    +--> arch-specialist
    +--> accept-specialist
    +--> observer
    |
    v
[工具 / MCP / 插件层]
```

---

## 7. 模块设计

## 7.1 Hermes Runtime 层

复用 Hermes 原生能力，不重写 Agent 内核。

职责：

- profile 管理
- gateway / cron
- skills / sessions / memory
- tools / MCP / plugins
- 运行日志与 dashboard

## 7.2 角色与权限服务

职责：

- 用户与角色绑定
- 互斥角色校验
- 动作权限控制
- 字段权限控制
- profile 绑定
- 工具授权矩阵

输出：

- 给前端的 `allowed_actions`
- 给 Agent 的 `toolset` / `constraints`
- 给上下文防火墙的字段可见配置

## 7.3 事项与状态服务

职责：

- 事项单模型管理
- 协作状态机管理
- 当前责任角色维护
- 与 Jira 源状态映射
- 提交、退回、关闭前检查

## 7.4 审计与证据服务

职责：

- 关键动作日志
- 正式结论版本链
- 签署记录
- 证据包生成
- 审计模式只读投影

## 7.5 外部系统同步服务

职责：

- Jira 连接器
- issue 快照拉取
- freshness 计算
- 源状态标准化
- 协作状态映射输入

## 7.6 Web 工作台

第一版只提供 3 个页面：

1. 提报/跟进页（非 IT）
2. 方案与处理页（架构）
3. 验收与证据页（验收）

---

## 8. 状态设计

## 8.1 源状态

Jira 源状态标准化为：

- `JIRA_TODO`
- `JIRA_IN_PROGRESS`
- `JIRA_IN_REVIEW`
- `JIRA_BLOCKED`
- `JIRA_DONE`
- `JIRA_CANCELLED`

## 8.2 协作状态

第一版协作状态定义为：

- `CREATED`
- `WAITING_SOLUTION`
- `WAITING_CONFIRM`
- `WAITING_JIRA_SYNC`
- `WAITING_EVIDENCE`
- `WAITING_ACCEPTANCE`
- `SIGNED`
- `CLOSED`
- `RETURNED`
- `REJECTED`

## 8.3 主流程

```text
CREATED
  -> WAITING_SOLUTION
  -> WAITING_CONFIRM
  -> WAITING_JIRA_SYNC
  -> WAITING_EVIDENCE
  -> WAITING_ACCEPTANCE
  -> SIGNED
  -> CLOSED
```

退回支线：

```text
任意中间状态 -> RETURNED
RETURNED -> WAITING_SOLUTION / WAITING_CONFIRM / WAITING_EVIDENCE
```

终止支线：

```text
任意中间状态 -> REJECTED
```

## 8.4 Jira 到协作状态的默认映射

- `JIRA_TODO` -> `WAITING_SOLUTION`
- `JIRA_IN_PROGRESS` -> `WAITING_JIRA_SYNC`
- `JIRA_IN_REVIEW` -> `WAITING_EVIDENCE`
- `JIRA_BLOCKED` -> `RETURNED`
- `JIRA_DONE` -> `WAITING_ACCEPTANCE`
- `JIRA_CANCELLED` -> `REJECTED`

说明：Jira 状态只是输入条件，不直接决定是否关闭。

---

## 9. 权限模型

## 9.1 第一版动作集合

- `VIEW_SUMMARY`
- `VIEW_DETAIL`
- `CREATE_ITEM`
- `EDIT_DRAFT`
- `SUBMIT`
- `COMMENT`
- `RETURN_ITEM`
- `PROFESSIONAL_CONFIRM`
- `VIEW_EVIDENCE_BUNDLE`
- `SIGN_ACCEPTANCE`

## 9.2 角色动作矩阵

| 角色 | VIEW_SUMMARY | VIEW_DETAIL | CREATE_ITEM | EDIT_DRAFT | SUBMIT | COMMENT | RETURN_ITEM | PROFESSIONAL_CONFIRM | VIEW_EVIDENCE_BUNDLE | SIGN_ACCEPTANCE |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 非 IT 专业人员 | Y | C | Y | Y | Y | Y | C | N | C | N |
| IT 架构师 | Y | Y | C | Y | Y | Y | Y | Y | C | N |
| 项目验收人员 | Y | C | N | N | N | Y | Y | N | Y | Y |

说明：`C` 表示受状态或字段可见约束。

## 9.3 字段分类

第一版字段分为 5 类：

- `BASE_INFO`
- `BUSINESS_CONTEXT`
- `ARCH_SOLUTION`
- `EVIDENCE_META`
- `ACCEPTANCE_DECISION`

## 9.4 角色字段权限矩阵

| 角色 | BASE_INFO | BUSINESS_CONTEXT | ARCH_SOLUTION | EVIDENCE_META | ACCEPTANCE_DECISION |
|---|---|---|---|---|---|
| 非 IT 专业人员 | 读 | 读写本人部分 | 摘要只读 | 摘要只读 | 不可见 |
| IT 架构师 | 读写 | 只读 | 读写定版 | 摘要只读 | 不可见 |
| 项目验收人员 | 摘要只读 | 摘要只读 | 摘要只读 | 全量只读 | 读写 |

---

## 10. 数据模型

## 10.1 身份与角色

- `roles`
- `users`
- `user_role_binding`
- `role_conflict_rule`
- `hermes_profile_binding`

## 10.2 事项主域

- `work_items`
- `work_item_field_value`
- `work_item_status_history`

## 10.3 审计与证据

- `action_log`
- `signature_record`
- `evidence_bundle`
- `evidence_bundle_entry`

## 10.4 Jira 同步与监督

- `sync_snapshot`
- `jira_status_mapping`
- `policy_alert`

---

## 11. 核心接口

## 11.1 事项接口

- `POST /api/work-items`
- `GET /api/work-items/{item_id}`
- `POST /api/work-items/{item_id}/submit`
- `POST /api/work-items/{item_id}/comment`
- `POST /api/work-items/{item_id}/return`
- `POST /api/work-items/{item_id}/professional-confirm`

## 11.2 证据与签署接口

- `POST /api/work-items/{item_id}/evidence-bundle/generate`
- `GET /api/work-items/{item_id}/evidence-bundle`
- `POST /api/work-items/{item_id}/sign`

## 11.3 Agent 编排接口

- `POST /api/agent/route`
- `POST /api/agent/context-snapshot`

## 11.4 同步与监督接口

- `POST /api/sync/pull/jira`
- `GET /api/sync/status/jira/{jira_issue_key}`
- `POST /api/policy/check/{item_id}`
- `POST /api/policy/tick`

---

## 12. 验收规则

## 12.1 验收决策枚举

- `pass`
- `conditional_pass`
- `return_for_supplement`
- `reject`

## 12.2 验收后的行为

- `pass`  
  -> 进入关闭前检查，通过后 `CLOSED`

- `conditional_pass`  
  -> 状态停留在 `SIGNED`，不自动关闭，要求残留项挂接

- `return_for_supplement`  
  -> `RETURNED`

- `reject`  
  -> `REJECTED`

---

## 13. 容器化部署草案

第一版建议容器如下：

- `web-frontend`
- `api-gateway`
- `auth-service`
- `workitem-service`
- `audit-service`
- `sync-service`
- `hermes-runtime`
- `postgres`

说明：

- `sync-service` 建议独立
- Hermes 各 profile 的 volume 必须隔离
- 第一版可采用 `docker-compose`
- 后续再考虑升级到 Kubernetes

---

## 14. 第一版成功标准

第一版是否成功，不看 Agent 回答多聪明，只看：

1. 不同角色是否真的看到不同受控视图
2. Jira 是否真的成为源状态事实源
3. 正式结论与签署是否真的留痕可追溯
4. 一张事项单是否真的从提报走到验收

---

## 15. 明确不做的事

第一版不做：

- 六角色全量铺开
- 多外部系统并行接入
- 复杂豁免与紧急通道完整闭环
- QA / 测试 / 现场专长 Agent
- 探索沙箱
- 长期知识图谱化沉淀
- 复杂报表与大屏

---

## 16. 结论

第一版的目标是把 Hermes 从“能运行的 Agent 底座”，包成“能协作、能治理、能审计”的最小业务系统。

V1 不是终局，而是建立一条稳定主链：

**提报 -> 方案 -> Jira 同步 -> 证据包 -> 验收 -> 关闭/挂起**
