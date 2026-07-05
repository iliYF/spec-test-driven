# spec-test-driven Schema

规格驱动的原子化 TDD 工作流。核心思想来自[《OpenSpec + Superpowers：AI 规格驱动 TDD 开发全文解析》](https://cloud.tencent.com/developer/article/2665525)。

## 核心设计原则

**每个 task 只做一件事**：tasks.md 中每行只对应一个 TDD 阶段——RED（写失败测试）、GREEN（最小实现）或 REFACTOR（重构）。这是与 stdd 等其他 schema 的最根本区别。

## 工作流

```
proposal → specs → design → tasks → plan → apply → verify
```

| 制品 | 关键内容 |
|---|---|
| proposal | WHEN/THEN 行为列表（每行 = 一个可测试行为 = 至少一个 RED task）|
| specs | GIVEN/WHEN/THEN 场景（RED task 的断言来源）|
| design | 文件结构 + 测试策略（指导 RED task 的测试文件路径）|
| tasks | 原子化 RED/GREEN/REFACTOR，严格交替 |
| plan | 每步映射一个 task，RED step 必须展示失败输出，GREEN step 必须展示通过输出 |
| apply | 三重审查：implementer → spec-reviewer → code-reviewer |
| verify | 对照 proposal WHEN/THEN 列表逐项验收行为覆盖率 |

## apply 阶段三重审查链路

```
subagent-driven-development
  └─ 每个 task：
       implementer（子代理）→ spec-reviewer（子代理）→ code-reviewer（子代理）
```

- **RED task**：必须展示测试**失败**输出，否则禁止继续执行 GREEN task
- **GREEN task**：必须展示测试**通过**输出
- **禁止**并行派遣多个实现子代理

## tasks.md 格式

```markdown
### Feature: 任务优先级

- [ ] RED: 编写失败测试 —— 创建任务时指定优先级，任务应以该优先级保存
- [ ] GREEN: 最小实现 —— Task 模型增加 priority 字段，创建接口接收并保存
- [ ] REFACTOR: 重构清理 —— 提取优先级枚举类型
```

## 使用方式

```bash
/opsx:new <变更名称> --schema spec-test-driven
/opsx:continue   # → proposal（WHEN/THEN 行为列表）
/opsx:continue   # → specs
/opsx:continue   # → design（文件结构 + 测试策略）
/opsx:continue   # → tasks（原子化 RED/GREEN/REFACTOR）
/opsx:continue   # → plan
/opsx:apply      # 三重审查链路执行
/opsx:verify     # 对照行为列表验收
/opsx:archive    # 归档
```

## 已知问题（来自实测）

| 问题 | 应对方式 |
|---|---|
| 部分 task 被跳过审查 | apply 结束后对照 session 日志手动补审 |
| 测试覆盖率不足 | 对照 proposal.md 的 WHEN/THEN 列表逐项检查 |
| apply 阶段不产生 git 提交 | 手动 `git add -A && git commit` |
| 耗时与需求复杂度不成比例 | 简单需求修改 plan.md 末尾改用 inline 模式 |

## 适用场景

**适合**：纯函数库、REST API（CRUD）、CLI 工具、数据转换逻辑

**谨慎**：前端 UI 组件、依赖外部服务的功能、时间紧迫的原型开发
