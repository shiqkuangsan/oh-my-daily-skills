# Mode A：单会话多 Agent 闭环（`solo-loop`）

本模式把逻辑角色隔离留在 **1 个主控会话** 内，用临时、上下文隔离的 **Fresh 子 Agent** 替代 5–6 个物理常驻窗口，彻底消除切窗口、人工传话与三件套维护摩擦。

**默认首选**：80%+ 的中大型功能、复杂重构、多文件 bug、跨模块改造，以及 Codex 或单人推进的项目，优先走本模式。

## 1. 四条铁律（防止退化成“单会话一锅粥”）

1. **极速小活不强派子 Agent**：满足四无且 `≤ 3` 文件的小改，主控直接自改、过 `deslop` 与机器门禁一步收口。
2. **保护主控上下文（`Guard the Context Window`）**：中大活中，主控只当指挥官（拆目标、定骨架、管 worktree 与合并、做决策、向用户请示高危操作），**不亲自通读几十个文件、不亲自写几百行实现、不把全量测试日志灌进主控对话**；只向子 Agent 收结构化短摘要、diff 指针与命令证据。
3. **开发与验收必须换全新 Fresh 子 Agent**：Verifier **绝不复用 Builder 的上下文或会话**，只接收“需求意图 + diff + 检查矩阵 + `verify-<app>`”，杜绝作者自审。
4. **高危闸门收归本会话当次停顿，权限绝不透传子 Agent**：
   - 子 Agent 只做本地只读或本地隔离线改动，**严禁执行 `git push`、MR/PR 合并、打标发版、部署、线上/测试库写操作、DNS/网关变更或凭据访问**；
   - 触发任何高危操作前，主控必须停下来列明影响范围与回滚点，拿到用户在本会话当次亲口确认后再亲自执行。

## 2. 五步闭环流水线

```text
用户 ──▶ 主控会话（Commander）
          ├─ 1. Explore  （按需，只读子 Agent：how + why → 20 行心智模型）
          ├─ 2. Architect（主控亲自把关：定类型契约、状态归属与不重叠切片边界）
          ├─ 3. Build    （1..3 个隔离 Builder：worktree 写码 + 遵循 tooyoung:ship-build）
          ├─ 4. Verify   （全新独立 Verifier：按车道遵循 tooyoung:ship-verify，回 SHA + 三态）
          └─ 5. Land     （主控串行合入、合并即收线；远端/发布停下请示用户当次确认）
```

1. **Explore（按需）**：熟模块跳过；陌生模块或上游代码派 1 个只读子 Agent 按 `tooyoung:ship-build` 跑 `how + why`，只回架构心智模型、关键路径与历史动机。
2. **Frame & Architect（主控）**：
   - 明确完成谓词、车道档位（标准快车道 vs 完整慢车道）与检查范围矩阵；
   - 多文件/跨边界/并行切片前，先按 `architect` 定死类型契约、状态单主归属与**各 Builder 互不重叠的文件边界**；有产品或架构分歧先在本步与用户拍板。
3. **Build（1..3 个隔离 Builder 子 Agent）**：
   - 并行上限建议 **1–3 条互不重叠切片**，每条配独立 worktree / 分支，共享写操作串行；
   - 返工/修复轮默认派**全新 Fresh Builder**（附原任务、上轮分支/报告与缺陷清单），仅保留未提交改动或在跑进程代价高时复用；
   - 同前提连续 2 轮过不了同一门禁触发 **`Attack the Premise`**，先停手直接验证前提本身。
4. **Verify（全新独立 Verifier 子 Agent）**：
   - **标准快车道**：1 个独立 Verifier 读 diff、核对检查输出并复用隔离服务或 `verify-<app>` 实测，**不私自加码**；基线旧问题 1 句报出不卡当前线；
   - **完整慢车道**：按需并行派多维度 Verifier（真实界面/接口/迁移副本试跑 + 5 级 `blast-radius` + 实跑 `interrogate` + `comment-sicko`/千行结构防腐）；
   - 强制回报契约：**`PASS` / `ISSUES` / `BLOCKED` + 精确验证的 commit SHA + 证据指针 + 未验证缺口（Gap）**；漏 SHA 或漏切片重派，gap 绝不算 pass；有 P0/P1 退回第 3 步派 Fresh Builder 修完再拉 Fresh Verifier 复验。
5. **Land & Cleanup（主控收口）**：
   - 授权范围内的本地合入：一次只合一条隔离线，合完即回收 worktree、临时库与临时进程；
   - 远端推送、MR/PR 合并、打标发版与线上操作：停下汇报完整验证证据与未验证 Gap，等用户在本会话当次亲口确认后执行。

## 3. 模型分配（哑铃型配置 + 异构审查）

按“**机器反馈闭环紧密度 × 不可逆风险**”分档，采用**两头重（定骨架 & 独立验收）、中间轻（调研 & 常规写码）**策略，**宁可降 Builder 的档，也别降 Verifier 的档**（各载体具体档位见 `references/harness-adapter.md`）：

| 角色                                | 默认档位                              | 升级 / 兜底规则                                                                                               |
| ----------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **主控会话（Commander）**           | **旗舰顶配（强推理）**                | 固定顶配，不降级（兼任产品把关、`architect` 骨架切分、合入决策与高危闸门）                                    |
| **Explore（只读调研 `how + why`）** | **轻量 / 超轻高速档**                 | 吞吐和速度优先；跨多仓隐性耦合或复杂底层机制查不清时升旗舰档复查                                              |
| **Builder（常规有骨架切片）**       | **轻量高速档**                        | 配 `architect` 契约 + 机器门禁兜底；1 轮未过门禁或验收即换 Fresh **旗舰档**接手                               |
| **Builder（复杂 / 高风险切片）**    | **旗舰顶配**                          | 状态机、迁移、鉴权、资金/计费、并发或大重构直接上顶配，不让轻模型空转                                         |
| **Verifier（标准快车道）**          | **旗舰常规档（至少 High）**           | 验收无编译器兜底，用旗舰常规档防假 `PASS`；按检查矩阵直通，不私自加码                                         |
| **Verifier（完整慢车道）**          | **旗舰顶配（优先跨厂商异构）**        | 跑实跑 `blast-radius`、`interrogate` 与结构防腐；优先换另一厂商模型审查（如 `cc`/`cx`），同平台须注明非跨厂商 |
| **浏览器界面巡检（Browser）**       | **高速档执行操作 + 上层旗舰视觉终判** | 高频点击与抓图用默认高速档（如 `flash`）；关键 UI 验收截图交回主控或旗舰 Verifier 终判                        |

## 4. 派单 Brief 模板（直接复用）

### Builder 派单模板

```text
[Role] Builder (isolated worktree: <path>, branch: <branch>)
[Goal] <一句话目标 + 用户关键原话>
[Contract] <已定类型/接口契约与状态归属>
[Allowed Scope] 仅允许修改：<精确文件/目录列表>；禁碰：<主检出/共享文件/无关模块>
[Rules] 遵循 tooyoung:ship-build（bugfix 走克制版 tdd 附红绿输出；交前过 deslop；禁 AI 署名；严禁 git push/合并/发版/线上写）
[Checks] 必跑：<精确检查命令>
[Return] 仅返回：改动摘要、修改文件清单、当前 HEAD SHA、实跑检查命令与结果、未覆项或阻塞。
```

### Verifier 派单模板

```text
[Role] Independent Verifier (fresh context, read-only / isolated check)
[Intent] <需求目标与可观察验收标准>
[Target] branch: <branch>, exact commit SHA: <sha>, worktree/service: <path or url>
[Lane] 标准快车道（按矩阵直通，不私自加码） / 完整慢车道（启用 blast-radius + interrogate + 结构/注释审查）
[Rules] 遵循 tooyoung:ship-verify；只读复核，不改业务代码；基线原有问题 1 句报出不阻断当前线。
[Return] 严格输出：Verdict (PASS | ISSUES | BLOCKED)、Verified SHA、验证证据与命令输出、Confirmed P0/P1（如有）、未验证 Gap。
```

## 5. 免三件套与升档至 Mode B 的触发信号

- 单日或短周期需求**无需建 `ROADMAP` / `DECISIONS` / `ALLOCATIONS` 三件套**；跨多天续接时可按需落一份轻量交接记录（或同步到项目既有 CatPaw / 任务单）。
- 出现以下任一信号，建议向用户提议升档至 **Mode B（多会话常驻三级班子）**：
  1. 同时需要并行推进的独立模块线持续超过 **3 条**；
  2. 周期拉长至多周，产品/开发/验收/线上需要各自沉淀独立的长期领域上下文；
  3. 需要多机或多载体（如 Studio + MBP + Codex）长期并发协同。
