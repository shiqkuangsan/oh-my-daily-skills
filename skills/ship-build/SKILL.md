---
name: tooyoung:ship-build
description: "Use for disciplined Plan / Design / Build engineering workflows in any project (standalone or inside a ship-team Dev TL lane): tracing unfamiliar code (how/why), sketching types and module boundaries before coding (architect/prototype), pragmatic TDD bug fixes, pre-commit AI slop cleanup (deslop), breaking failed-fix loops (Attack the Premise), or structuring long/unattended work (figure-it-out / decisions.tsv). Triggers: ship-build, how why, architect, deslop, tdd, 先定骨架, 去AI味."
metadata:
  version: "1.0.0"
  author: shiqkuangsan
  visibility: public
---

# Ship Build — Plan / Design / Build 工程微操

覆盖单个开发任务的“理解 → 定骨架 → 编码与提交前清洗”闭环。可独立单兵使用，也可由 `tooyoung:ship-team` 的开发 TL 与三级执行者直接调用。

## 优先级与边界

`当前用户当次指令 > 目标项目 AGENTS.md 与检查矩阵 > 本 Skill`。本 Skill 不自动授予 commit、push、分支改写或外部操作权限；涉及不可逆或高风险操作一律停下来请示。

## Resource Routing

按任务阶段只读需要的参考文件，不整套硬加载：

| 当前场景                                                                                                                                              | 读取文件                              |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| 陌生模块/上游代码调研（`how` / `why` / `teach`）、跨边界设计（`architect` / 原型 / `arena`）、超长或无人值守任务（`figure-it-out` / `decisions.tsv`） | `references/understand-and-design.md` |
| 修 bug（克制版 `tdd`）、提交前清洗（`deslop`）、类型与边界纪律、连败破局（`Attack the Premise`）、重复纠偏固化（`Encode Lessons in Structure`）       | `references/build-and-clean.md`       |
| 需要深度验收（`blast-radius` / `interrogate` / `comment-sicko` / 验收剧本 / PR 交付）                                                                 | 转调用 `tooyoung:ship-verify`         |

## 核心工作流（按改动复杂度裁剪，不给小活加戏）

1. **先理解再动刀（Plan）**
   - 熟模块跳过调研；接手无工程文档的老模块或上游 fork 代码前，先做 **`how`**（只读查码建心智模型）+ **`why`**（只读 Git/PR/DEC 记录厘清动机，显式区分作者原话、推断与记录缺失）。
   - 仅超长迁移、多阶段重构或无人值守大活才启 **`figure-it-out` + `decisions.tsv`**（先定可证伪完成谓词、先建带基线的验证脚手架，结论只认 `VERIFIED / NOT VERIFIED / INCONCLUSIVE`）。
2. **先定骨架再写逻辑（Design）**
   - 改动跨函数/模块边界、改多文件，或准备把实现派给轻量执行者前，先做轻量 **`architect`**：画出两套骨架（类型、接口签名、模块边界），选“每块状态单一所有者、每件事只有一种做法、调用方知道最少”的那套。
   - 遇到能跑实验决定的分歧（布局、算法、耗时），直接在临时目录跑轻量**原型**比截图或数据，不在对话里空辩。
   - **`arena`**（多候选并发隔离实现 + 打分选底座 + 手工嫁接 1–2 个亮点）仅限高代价单向门设计，常规任务不开。
3. **写对并清干净再交付（Build）**
   - **克制版 TDD**：bugfix 与核心规则改动有清晰低成本本地测试路径时，先写必现失败测试再修，回报附**修前失败 + 修后通过**真实输出；无低成本路径时不造假 mock 测试，改用最接近的可执行复现。
   - **全车道提交前 `deslop`**：交付或提交前必扫一遍 diff，清掉多余注释、信任路径上多余 `try/catch`、绕类型的 `as any`、深层嵌套与周边风格不符改动；保持行为不变。
   - **质疑前提（`Attack the Premise`）**：基于同一假设连续 2 轮过不了同一门禁时，立即停手把假设写出来直接验证前提本身，绝不堆第 3 个补丁。
   - **默认换新执行者**：子代理返工或下一轮修复默认派全新实例（附原任务、增量指令与上轮报告/分支），仅保留未提交改动或在跑进程代价高时复用旧实例。
   - **结构固化（`Encode Lessons in Structure`）**：同一条人工纠偏重复出现两次，优先改造成类型、lint、hook 或校验脚本，而不是继续堆长文档。

## 交付回报最小要素

完成一轮构建后，简明给出：

- 改动目的与落地骨架（涉及设计取舍时附一句理由）；
- 实际运行过的检查命令与真实结果（bugfix 附修前失败与修后通过证据，未测项如实标明）；
- `deslop` 清理了什么（若无冗余则一行说明）；
- 若为跨文件/高风险改动，附上给验收方的核心影响点或转交 `tooyoung:ship-verify`。
