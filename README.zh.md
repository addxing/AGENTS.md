# AGENTS.md 开发与验收规则

[English](README.md) | 简体中文

一份供 AI 编程工具使用的 `AGENTS.md` 模板，约定使用简体中文沟通，并提供可选的开发、独立审查和验收流程。

## 配置

将 [AGENTS.md](AGENTS.md) 放在项目根目录。如果项目已有同名文件，按需合并规则，保留原有约定。这是一份项目指令模板，无需当作 Skill 安装。

## 使用

修改 `AGENTS.md` 中的 `闭环模式` 值。保留字段名，方便已配置的 Hook 读取。

- `off`（默认）：关闭开发验收流程与 Hook，简体中文要求仍然生效。
- `ask`：初审发现问题时，先汇总并确认一次修复范围，之后自动推进。
- `auto`：自动核实问题、修复已确认的缺陷并复测，无需停下确认修复范围。

即使使用 `auto`，遇到需求或设计不明确的地方，代理也会列出疑点，未经确认不改动。

启用 `ask` 或 `auto` 后，说明任务和预期行为即可：

```text
修复网络超时后重复提交的问题，验证重试后只生成一笔订单。
```

## 执行流程

- 按需求修改代码，先跑通主流程的冒烟测试。
- 由独立的只读子代理审查改动。运行时疑点先复现再修复；初审后改了正式代码，验证通过后再做第二轮审查。
- 最终验收时，移动端使用真机或模拟器，其他项目使用已有测试、本地运行或端到端检查。交付时说明实测结果和未验证项。

流程引用 [conservative-code-edits](https://github.com/addxing/conservative-code-edits)、[review-code](https://github.com/addxing/review-code) 和 [device-verification](https://github.com/addxing/device-verification)，移植 Android 功能时还会用到 [replicate-android-feature](https://github.com/addxing/replicate-android-feature)。请按需另行安装这些技能。独立审查需要工具支持子代理，本仓库不包含 Hook 脚本。

## 文件说明

- [AGENTS.md](AGENTS.md)：通用约束、验收步骤和重试上限。
- `README.md`、`README.zh.md`：英文和中文使用说明。
