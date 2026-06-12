---
name: automated-task-execution
description: "定期自动执行任务列表，编码任务委派给 Claude Code，完成后通过飞书报告进展"
version: 1.0.0
author: rapeter
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [Automation, Claude-Code, Feishu, Cron, Task-Management]
    related_skills: [claude-code, todo-tracker]
---

# 自动任务执行与飞书报告

定期检查任务列表，自动执行任务（编码任务委派给 Claude Code），并将结果报告到飞书。

## 适用场景

- 需要定期处理编码任务
- 希望在飞书上收到任务完成通知
- 想要自动化重复性开发工作
- 需要在后台持续处理任务队列

## 前置条件

- Hermes Agent 已配置并运行
- Claude Code CLI 已安装并认证（`claude auth status`）
- 飞书集成已配置（`hermes gateway status` 确认 feishu 连接）
- 任务列表文件存在（默认 `~/tasks.md`）

## 工作流程

1. **定期检查**：Cron job 在指定时间（如每天早上 9 点）检查任务列表
2. **任务分类**：
   - 编码任务（含关键词：fix, add, refactor, implement, debug 等）→ 委派给 Claude Code
   - 其他任务 → 使用 Hermes 其他工具处理
3. **执行报告**：每个任务完成后发送飞书通知，包含：
   - 任务描述
   - 执行状态（成功/失败）
   - 关键输出或错误信息
   - 耗时和成本（Claude Code 任务）

## 任务列表格式

在 `~/tasks.md` 或指定文件中使用 Markdown checklist：

```markdown
# 待办任务

## 编码任务
- [ ] 修复 src/auth.py 的登录超时 bug | /path/to/project
- [ ] 给 API 添加分页功能 | /home/user/api-project
- [ ] 重构数据库连接池逻辑 | ~/myapp

## 其他任务
- [ ] 更新项目文档
- [ ] 搜索最新的 AI 论文
```

**格式说明**：
- `- [ ]` 未完成任务
- `- [x]` 已完成任务
- 使用 `|` 分隔任务描述和项目路径（可选）
- 如果没有指定路径，使用当前工作目录

## 快速启动

### 1. 创建任务列表文件

```bash
cat > ~/tasks.md << 'EOF'
# 我的任务列表

## 今日任务
- [ ] 修复登录 bug | ~/project
- [ ] 添加单元测试 | ~/project
EOF
```

### 2. 创建 Cron Job（每天早上 9 点执行）

```bash
hermes cronjob create \
  --schedule "0 9 * * *" \
  --name "daily-task-executor" \
  --prompt "读取 ~/tasks.md 中的任务列表，依次执行未完成的任务。编码类任务委派给 Claude Code，其他任务自己处理。每个任务完成后发送飞书通知。" \
  --toolsets terminal,file,delegation \
  --deliver feishu
```

### 3. 手动触发测试

```bash
hermes cronjob run daily-task-executor
```

## 手动执行示例

如果不想用 cron，也可以手动执行：

```bash
# 读取任务列表
cat ~/tasks.md

# 对于编码任务，使用 Claude Code
cd /path/to/project
claude -p "修复 src/auth.py 的登录超时 bug" \
  --allowedTools "Read,Edit,Bash" \
  --max-turns 15 \
  --output-format json > /tmp/result.json

# 发送结果到飞书
hermes send feishu "任务完成：修复登录 bug
状态：$(cat /tmp/result.json | jq -r '.subtype')
耗时：$(cat /tmp/result.json | jq -r '.duration_ms')ms
成本：$$(cat /tmp/result.json | jq -r '.total_cost_usd')"
```

## 编码任务识别规则

以下关键词会触发 Claude Code 委派：

**动作关键词**：
- fix, debug, resolve（修复类）
- add, implement, create（新增类）
- refactor, optimize, improve（重构类）
- update, modify, change（修改类）
- test, write test（测试类）

**代码相关词**：
- 包含文件扩展名：`.py`, `.js`, `.ts`, `.java`, `.go` 等
- 包含代码路径：`src/`, `lib/`, `app/`
- 包含编程术语：function, class, API, endpoint, database, authentication 等

## Claude Code 执行参数

```bash
# 默认参数（可根据任务调整）
claude -p "任务描述" \
  --allowedTools "Read,Edit,Bash" \    # 允许读写文件和运行命令
  --max-turns 15 \                     # 最多 15 轮思考
  --max-budget-usd 1.0 \               # 最高花费 $1
  --output-format json \               # JSON 输出便于解析
  --model sonnet \                     # 使用 Claude Sonnet（平衡性能和成本）
  --effort medium                      # 中等推理强度
```

**根据任务复杂度调整**：
- 简单 bug 修复：`--max-turns 5 --effort low --model haiku`
- 中等功能开发：`--max-turns 15 --effort medium --model sonnet`
- 复杂重构：`--max-turns 30 --effort high --model opus`

## 飞书通知格式

### 成功通知
```
✅ 任务完成

【任务】修复 src/auth.py 的登录超时 bug
【项目】/home/user/project
【状态】success
【耗时】45.3 秒
【成本】$0.12
【轮次】8 turns

【主要改动】
- 修复了 JWT token 验证超时逻辑
- 添加了重试机制
- 更新了相关测试用例
```

### 失败通知
```
❌ 任务失败

【任务】添加分页功能到 API
【项目】/home/user/api-project
【状态】error_max_turns
【原因】超过最大轮次限制

【建议】增加 --max-turns 或简化任务描述
```

## 高级配置

### 自定义任务列表路径

编辑 cron job prompt：
```bash
hermes cronjob update daily-task-executor \
  --prompt "读取 /path/to/custom/tasks.md 中的任务列表..."
```

### 多项目支持

在任务描述中使用 `|` 分隔路径：
```markdown
- [ ] 修复 auth bug | ~/project-a
- [ ] 添加测试 | ~/project-b
```

### 并行执行任务

使用 tmux 并行运行多个 Claude Code 实例：
```bash
# 任务 1
tmux new-session -d -s task1 "cd ~/project1 && claude -p 'task 1' --max-turns 10"

# 任务 2
tmux new-session -d -s task2 "cd ~/project2 && claude -p 'task 2' --max-turns 10"

# 监控所有任务
for s in task1 task2; do
  echo "=== $s ==="
  tmux capture-pane -t $s -p -S -10
done
```

### 设置通知过滤

只在任务失败时发送飞书通知：
```bash
# 在 cron prompt 中添加条件
"只在任务失败或遇到错误时发送飞书通知"
```

## 任务优先级

在任务列表中使用标记：
```markdown
- [ ] 🔴 紧急：修复生产环境崩溃 bug | ~/prod-app
- [ ] 🟡 重要：添加监控告警 | ~/ops
- [ ] 🟢 普通：更新文档
```

Cron job 会按顺序执行，紧急任务放在列表前面。

## 监控和日志

### 查看 Cron Job 状态
```bash
hermes cronjob list
```

### 查看执行日志
```bash
hermes session-search query="daily-task-executor"
```

### 检查 Claude Code 会话
```bash
# 查看最近的 Claude 会话
cd ~/project
claude -r  # 交互式选择会话恢复
```

## 故障排查

### Claude Code 认证失败
```bash
# 检查认证状态
claude auth status

# 重新登录
claude auth login
```

### 飞书通知未收到
```bash
# 检查飞书连接
hermes gateway status

# 测试发送消息
hermes send feishu "测试消息"
```

### 任务执行超时
增加 cron job 的隐式超时或调整 Claude 参数：
```bash
claude -p "任务" --max-turns 30  # 增加轮次限制
```

### Cron Job 未按时执行
```bash
# 检查 cron 配置
hermes cronjob list

# 手动触发验证
hermes cronjob run daily-task-executor
```

## 成本优化

1. **使用模型分级**：
   - 简单任务用 `haiku`（便宜快速）
   - 复杂任务用 `sonnet`（平衡）
   - 关键任务用 `opus`（最强推理）

2. **限制预算**：
   ```bash
   claude -p "任务" --max-budget-usd 0.50
   ```

3. **减少轮次**：
   ```bash
   claude -p "任务" --max-turns 5  # 简单任务
   ```

4. **使用 bare 模式**（跳过插件加载）：
   ```bash
   claude --bare -p "任务" --max-turns 10
   ```

## 安全注意事项

1. **权限控制**：
   - 代码审查任务只给 `Read` 权限
   - 编码任务给 `Read,Edit`
   - 需要测试的任务加 `Bash`

2. **敏感操作确认**：
   ```bash
   # 不要在自动化任务中使用 --dangerously-skip-permissions
   # 除非任务列表和项目路径都完全可信
   ```

3. **工作目录隔离**：
   - 每个任务明确指定 workdir
   - 避免在系统目录执行任务

4. **备份重要代码**：
   ```bash
   # 在执行前自动创建 git worktree
   claude -w task-backup -p "任务描述"
   ```

## 最佳实践

1. **任务描述清晰具体**：
   - ❌ "修复 bug"
   - ✅ "修复 src/auth.py 中 JWT token 验证超时的 bug"

2. **合理拆分任务**：
   - 一个任务专注一个目标
   - 复杂功能拆分成多个小任务

3. **指定项目路径**：
   - 始终在任务中包含项目路径
   - 使用绝对路径或 `~` 开头的路径

4. **定期清理任务列表**：
   - 完成的任务标记 `[x]`
   - 定期归档旧任务

5. **监控执行结果**：
   - 查看飞书通知
   - 定期检查项目 git log
   - 使用 `hermes session-search` 回溯执行历史

## 示例：完整工作流

```bash
# 1. 早上添加今日任务
echo "- [ ] 修复登录超时 | ~/myapp" >> ~/tasks.md
echo "- [ ] 添加用户头像上传功能 | ~/myapp" >> ~/tasks.md

# 2. Cron 在 9:00 自动执行（已配置）
# 或手动触发：
hermes cronjob run daily-task-executor

# 3. 飞书收到通知：
#   ✅ 任务 1 完成：修复登录超时
#   ✅ 任务 2 完成：添加用户头像上传功能

# 4. 检查代码变更
cd ~/myapp
git log --oneline -5
git diff HEAD~2

# 5. 运行测试验证
pytest tests/

# 6. 满意后提交
git add .
git commit -m "Auto: 完成今日任务 - 登录修复和头像上传"
git push
```

## 扩展阅读

- `claude-code` skill：Claude Code 完整使用指南
- `todo-tracker` skill：Hermes 任务管理系统
- Hermes cron job 文档：https://hermes-agent.nousresearch.com/docs
- Claude Code 官方文档：https://code.claude.com/docs

## 版本历史

- v1.0.0：初始版本，支持定期任务执行和飞书通知
