# My Skills

rapeter 的自定义 Hermes Agent 技能集合。

## 技能列表

### automated-task-execution
定期自动执行任务列表，编码任务委派给 Claude Code，完成后通过飞书报告进展。

**适用场景**：
- 定期处理编码任务
- 飞书通知任务完成状态
- 自动化开发工作流
- 后台持续处理任务队列

**核心功能**：
- 每天早上 9 点自动检查任务列表
- 识别编码任务并委派给 Claude Code
- 执行完成后发送飞书通知
- 支持多项目、任务优先级、成本控制

[查看完整文档](./automated-task-execution.md)

## 安装

将此仓库中的技能复制到 Hermes skills 目录：

```bash
# 克隆仓库
git clone git@github.com:497672776/my_skills.git

# 复制到 Hermes skills 目录
cp my_skills/*.md ~/.hermes/skills/

# 或创建符号链接
ln -s $(pwd)/my_skills/*.md ~/.hermes/skills/
```

## 使用

加载技能：
```bash
hermes skill view automated-task-execution
```

创建自动任务执行 cron job：
```bash
hermes cronjob create \
  --schedule "0 9 * * *" \
  --name "daily-task-executor" \
  --prompt "读取 ~/tasks.md 中的任务列表，依次执行未完成的任务。编码类任务委派给 Claude Code，其他任务自己处理。每个任务完成后发送飞书通知。" \
  --toolsets terminal,file,delegation \
  --deliver feishu
```

## 贡献

欢迎提交 Pull Request 或 Issue。

## 许可

MIT License
