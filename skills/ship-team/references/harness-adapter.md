# Harness Adapter & Multi-Carrier Concurrency

本文件把 `tooyoung:ship-team` 的组织原语映射到不同 Agent 载体与多机协作环境。同一专题支持多机、多载体同时并发或互相接手。

## 载体原语映射

| 概念                         | Antigravity                                                                                                                                                                          | Codex                                                                                                                  | Claude Code                                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **派发执行者 / 子 Agent**    | `invoke_subagent`（写码用 `TypeName: "self"`，只读查码用 `"research"`）                                                                                                              | `spawn_agent` 或独立 worktree 终端/worker                                                                              | `Agent`（`subagent_type: "general-purpose"` / 只读调研）                                                      |
| **隔离工作区**               | 优先显式 `git worktree`；或 `Workspace: "share"` / `"branch"`                                                                                                                        | 显式 `git worktree`（或 Orca 子 worktree）                                                                             | 显式 `git worktree` / `isolation: "worktree"`                                                                 |
| **同平台横向交接**           | `send_message`（凭 `ROADMAP.md` 会话 ID）                                                                                                                                            | 无原生跨会话唤醒时，通过 Git + 运行态三件套交接，由用户或编排器提醒目标会话                                            | 原生会话/子代理通信，或 Git + 运行态三件套                                                                    |
| **模型分层思路（A/B 通用）** | 主控（Mode A）/ 常驻（Mode B）用旗舰强推理档（如 Neon XHigh）；Explore・样板 Builder・快车道 Verifier・常规执行者先轻量高速档（如 Helium XHigh），复杂切片/慢车道验收/失败升级旗舰档 | 主控 / 常驻用高推理旗舰档；Explore・常规样板 Builder・快车道 Verifier 可用中低推理档；复杂状态机与慢车道验收用高推理档 | 主控 / 常驻用 Opus；Explore・常规样板 Builder・快车道 Verifier 可用 Sonnet；复杂切片、架构与慢车道验收用 Opus |
| **真实界面验收**             | 内置 `browser` 子代理、Playwright 或 CDP                                                                                                                                             | Playwright / agent-browser / CDP 脚本                                                                                  | Playwright / agent-browser / MCP 浏览器                                                                       |
| **定时巡检 / 守 PR**         | `schedule` 工具或 `/schedule`                                                                                                                                                        | Codex App automation / heartbeat                                                                                       | `/loop` 或后台调度                                                                                            |
| **跨模型异构第二意见**       | `invoke_subagent` 仅同厂商；真跨厂商对抗需经外部 CLI（如 `cc` / `cx`），报告中**必须如实注明是否真跨厂商**                                                                           | 可调外部 `cc`（Claude Code 只读）做异构对抗                                                                            | 可调外部 `cx`（Codex 只读）做异构对抗                                                                         |
| **显式防误触发**             | frontmatter `disable-model-invocation: true`                                                                                                                                         | `agents/openai.yaml` 中 `allow_implicit_invocation: false`                                                             | frontmatter `disable-model-invocation: true`                                                                  |

## 多载体 / 多机并发与互相接手

1. **按载体并列登记，绝不单方面覆盖**
   - 会话命名用 `<专题>〔<载体/机>〕<角色>`（例如 `App〔Studio〕开发 TL-1`、`App〔Codex〕验收 TL-1`）。
   - `ROADMAP.md` 在任会话表按载体并列登记；未经用户明确归档，新载体加入不得删除或宣告另一载体停用。
2. **跨机 / 跨工具唯一交接面**
   - 只认 **Git 分支/提交 + 运行态三件套（`ROADMAP.md` / `DECISIONS.md` / `ALLOCATIONS.md`）+ 可选交付账本**；不把关键状态只留在某个平台的私聊上下文里。
3. **轻量化防撞纪律**
   - 任何载体开线、占号、合并或推送前先 `git fetch origin` 对齐 `origin/main`（分叉先合并、保留双方改动、禁强推）。
   - 多机并发时，共享决策号、迁移号与发版入口须在 `ALLOCATIONS.md` 标明载体并推至 `origin/main` 才算全局占到。
   - 同机多 Agent 并发严格错开 worktree 目录、端口与临时库，主检出同一时间仅一个写者、一次只合一条线。

## 与 CatPaw 交付账本的可选联动

如果目标项目启用了 `.catpaw/`（交付账本），遵守**双账本减负**原则，不把两边做成重复流水：

- **运行态三件套 + Git 负责**：日常开发线状态、临时端口/库占用、在任会话 ID、普通细碎修复。
- **CatPaw 负责**：专项主 Work 的重大业务决定、高风险外部里程碑（发版 / 部署 / 切流 / 线上写）、慢车道 `--independent` 独立复核记录，以及所有未验证项（`Gap`，须逐条留痕，仅用户本人可 `accept`）。
- **未启用 CatPaw 的项目**：完全依赖 Git + 运行态三件套独立运行，无任何外部依赖。
