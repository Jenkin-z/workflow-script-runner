# Workflow Script Runner

按脚本契约检查输入、执行已有脚本，并汇报结果。

## 流程

```text
读取运行说明 → 检查输入与影响 → 安全执行 → 汇报结果
```

1. 根据路径、工作区索引或脚本 `--help` 定位脚本；没有唯一匹配时先询问。
2. 检查参数、输入、凭据、输出位置和外部服务；有 `--check` / `--preflight` 时先运行。
3. 使用参数数组或安全引用，只传入契约声明的参数。
4. 在指定目录执行一次。非零退出码按失败报告，不自动重试或修改脚本。
5. 返回脱敏命令、退出码、状态、产物/备份/日志路径及下一步建议。

## 风险处理

| 操作 | 处理 |
|---|---|
| 读取、计算、生成新文件 | 默认执行 |
| 修改普通文件 | 确认脚本会先备份 |
| 覆盖重要文件、删除、批量修改、外部写入 | 确认目标、范围与恢复方式 |
| 授权不明、行为与契约不符、备份失败 | 停止并询问 |

凭据不在聊天中收集、回显或写入日志。`confirm` 选择否时暂停，不执行后续写入；`--yes` 仅用于明确授权的无人值守运行。

## 安装

```bash
git clone https://github.com/Jenkin-z/workflow-script-runner.git ~/.config/opencode/skills/workflow-script-runner
```

## 配套构建器

[Workflow Script Builder](https://github.com/Jenkin-z/workflow-script-builder) 用于澄清需求并构建脚本；本仓库只负责运行已有脚本。

## License

MIT
