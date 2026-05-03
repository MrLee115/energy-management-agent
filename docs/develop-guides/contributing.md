# 参与贡献

感谢你对能源管理Agent 的兴趣。我们欢迎 Issue、文档改进、Bug 修复、测试补充以及新功能贡献。

如果你只是想快速了解仓库入口信息，可以先看根目录的 [CONTRIBUTING.md](../../CONTRIBUTING.md)。

## 开始之前

- 新建 Issue 时，请检查是否已有相关的 Issue 或 Discussion，避免重复
- 搜索已有 [Issues] 和 Discussions
- 对于较大的功能改动，建议先开 Issue 讨论方案
- 保持改动聚焦，避免在一次 PR 中混入无关重构

## Issue 提交

建议包含以下内容：

- 清晰的标题
- 使用的版本
- 操作步骤 / 预期行为 / 实际行为
- 相关截图或日志

## 开发方式

本项目使用 Docker Compose 进行开发：

```bash
docker compose up -d
```

`api-dev` 和 `web-dev` 服务默认支持热重载，本地修改代码后通常无需重启容器。

## Pull Request

1. Fork 仓库并创建分支
2. 在对应目录完成开发与测试
3. 编写清晰的 Commit Message
4. 发起 Pull Request，并在描述中说明改动原因、实现方式和验证步骤

## 提交信息规范

推荐使用以下前缀：

- `feat` - 新功能
- `fix` - 修复
- `docs` - 文档
- `refactor` - 重构
- `test` - 测试
- `chore` - 构建/工具

## 问题反馈

- 功能讨论 / 问题反馈

感谢你的贡献 ❤️。
