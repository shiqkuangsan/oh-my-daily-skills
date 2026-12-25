---
name: tooyoung:ship-build
description: "Use ship-build for engineering implementation, tracing unfamiliar behavior, designing shared interfaces, reproducing bugs with TDD, cleaning a diff (deslop), or breaking repeated failed fixes. Works standalone or under a task lead. Does not launch a team."
metadata:
  version: "2.0.1"
  author: shiqkuangsan
  visibility: public
---

# Ship Build · 从业务目标到可验收的改动

独立使用时由当前会话跟进目标。在团队中由任务负责人（TL）保留业务上下文，开发者只修改分配范围。遵守用户要求、项目规则与现有授权。只问原理或方案时保持只读。

## 先确定边界

- 用一句话说明用户应该观察到的结果。确认不做的部分、基线、可写范围、已有改动和必跑检查。遇到冲突先保护现场，继续不受影响的工作。
- 局部改动沿用现有设计。陌生代码先追踪入口、状态变化与调用方，再从历史记录核实动机。区分事实和推测。
- 跨任务修改先约定接口示例、状态所有者、错误语义、兼容方式与合入顺序。共享文件由一人写。约定变化时先通知负责人和消费者，更新受影响的测试。
- 调研、设计取舍、原型或长期工作按需读 [理解与设计](references/understand-and-design.md)。仅在当前任务允许时创建额外文件或派发工作。

## 实现与自测

1. 修缺陷优先用低成本真实路径复现，保留失败证据，再修复并复跑。无法取得修前证据时说明原因和替代检查。
2. 实现最小完整行为。核对正常、失败和边界路径。连续两轮基于同一假设失败时，停下直接验证该假设，再决定下一步。
3. 交付前检查相对基线的所有相关改动，包括已提交、暂存、未暂存和新增文件。清掉本次引入的冗余，保留必要约束。最后一次修改后重跑受影响检查及项目必跑项。
4. 需要 TDD、类型边界、清理或失败排查时读 [实现与清理](references/build-and-clean.md)。不顺手改无关规则、安装 hook 或扩大重构。

## 交给验收者

- 给出目标、改动范围、检查命令与结果、修前修后证据、未测项、共享影响和运行环境。说明服务由哪个版本构建，不能确认时请验收者重建或重启专属实例。
- 干净的 Git 工作区交付完整提交 SHA（提交标识）。有未提交改动时提供基线、相关差异和新增文件清单，另附可复核的内容快照。可冻结写入，对双方约定的完整输入逐文件记录路径、类型、权限和内容摘要，含删除及重命名。仅记录必要信息，排除凭据。无 Git 时同样按内容交接。
- 验收前后保持输入稳定。不能复核版本时标明缺口，不用 HEAD 代替未提交内容。提交、推送、合入和部署各按实际授权执行。
- 开发者只报告自测结果。团队功能或高风险改动交由未参与实现的验收者复核，可用时调用 `tooyoung:ship-verify`。返工附原失败证据与新版本。
