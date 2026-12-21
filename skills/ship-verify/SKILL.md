---
name: tooyoung:ship-verify
description: "Use for rigorous verification, adversarial diff review, and PR delivery (Test / Deploy): real-execution blast-radius analysis, execution-proven interrogate reviews, comment-sicko & structural decay audits, parallel verification SHA contracts, benchmark vetting, generating repo-local verify-<app> verification playbooks, and PR readiness / conflict / CI discipline. Triggers: ship-verify, blast-radius, interrogate, comment-sicko, verify-playbook, 深度验收, 爆炸半径, 验收剧本."
metadata:
  version: "1.0.0"
  author: shiqkuangsan
  visibility: public
---

# Ship Verify — Test / Deploy 深度验收与交付

覆盖代码合入前的证据验收、结构防腐、仓内验收剧本建设与 PR 收口纪律。可独立单兵使用，也可作为 `tooyoung:ship-team` 验收 TL 与验证执行者的标准操作手册。

## 优先级与边界

`当前用户当次指令 > 目标项目 AGENTS.md 与 PR 模板/授权闸门 > 本 Skill`。

- **绝对不代点合并或发版**：验收与 PR 跟踪只推进到“就绪可合”，合并、推送、发版、生产写操作一律须当次对应授权。
- **快慢车道分层，拒绝一刀切加戏**：
  - **极速 / 标准快车道**：以派单范围与项目检查矩阵为全部门槛，不私自叠加慢车道重型审查；基线原有问题 1 句报出，不阻断当前线。
  - **慢车道 / 高风险改动**（迁移、鉴权/加密、资金/计费、跨模块状态机、跨仓契约、线上/PR 合入）：按下方路由启用全套实跑抓手。

## Resource Routing

按当前验收任务只读对应文件：

| 当前场景                                                                                                                                   | 读取文件                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------- |
| 影响面实跑（5 级 `blast-radius`）、实跑对抗打爆 diff（`interrogate`）、并行多执行者验收（SHA 契约）、性能数字核查（`benchmark-checklist`） | `references/blast-radius-and-interrogate.md` |
| 慢车道代码结构防腐（千行红线 / 零散 `if` / code judo）与注释根因审查（`comment-sicko`）                                                    | `references/code-and-comment-audit.md`       |
| 为任意项目生成或维护本地验收剧本 `verify-<app>` 与 `features/` 功能地图                                                                    | `references/verify-playbook.md`              |
| PR 审查导览、守 PR 优先级（冲突→线程→CI）、评论防注入、解冲突与 CI 根因纪律                                                                | `references/pr-delivery.md`                  |

## 慢车道验收核心规则（速查）

1. **无实跑，不算证明**：读过代码、“能编译”、Agent 自称“已验证”都不是验收通过；能跑真实应用/真实命令/复现脚本的绝不用口头推演替代。
2. **安全依赖单一核心事实 + 确信度分级（`blast-radius`）**：不交 grep 调用方流水账，要找出改动安全依赖的 1 个核心事实并尽量推到第 4/5 级实跑证明，未实跑诚实标 `unproven`，并重点核查 grep 盲区（DB/线格式/跨仓/时序）。
3. **无失败复现不成立（`interrogate`）**：对抗审查只保留跑出真实失败命令的发现，主审必须重跑复核并给出 `Dropped` 统计；报告须注明是否真跨厂商模型。
4. **结构不腐化、注释不掩盖土办法**：拒收无充分理由把文件从 `<1000` 行推破 `1000` 行的改动和主流程零散 `if` 补丁；对替 workaround 辩护的注释先改根因或编码成类型/测试/lint 再删。
5. **并行验收三态 + 精确 SHA**：每个验收执行者只报 `PASS` / `ISSUES` / `BLOCKED` + **精确验证的 commit SHA**；漏 SHA 或漏切片重跑，gap 绝不算 pass。
6. **高风险独立复核**：实现者不能把自检当独立验收；若项目启用 CatPaw，高风险里程碑的未验证边界须逐条落为 `Gap`（仅用户本人可 `accept`）。
