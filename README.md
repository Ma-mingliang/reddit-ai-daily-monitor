# Reddit AI Daily Monitor

每日 AI Agent 生态情报监控系统 — 100% 基于 Reddit 数据源。

## 用途说明

本项目用于**学术研究和个人学习**，目的是：

- 监控 AI Agent 生态在 Reddit 社区的讨论动态
- 收集开发者对 AI 工具的真实使用反馈
- 了解 Claude Code、Codex、Cursor、OpenHands 等工具的用户体验
- 学习 MCP、Workflow、Skill 等技术的社区实践
- 追踪 AI IDE 和 Coding Agent 的发展趋势

## 使用声明

### 只读使用

- 本项目仅用于**只读**数据采集
- 不会对 Reddit 进行任何写入操作
- 不会发布帖子、评论或投票
- 不会对 Reddit 服务器造成负担
- 严格遵守 Reddit API 速率限制

### 非商业用途

- 本项目仅用于**非商业**学术研究和个人学习
- 不会用于任何商业活动或盈利目的
- 不会用于广告、营销或推广
- 不会用于任何形式的商业服务

### 不训练模型

- 采集的数据**不会用于训练 AI 模型**
- 不会用于机器学习或深度学习训练
- 不会用于生成式 AI 模型训练
- 不会用于模型微调或蒸馏
- 不会用于构建训练数据集

### 不出售数据

- 采集的数据**不会出售或分享给第三方**
- 不会用于数据交易
- 不会用于商业数据服务
- 不会用于任何数据变现活动

## 数据源：Reddit (100%)

本项目 **100% 基于 Reddit** 作为唯一数据源。

### 为什么选择 Reddit

Reddit 是全球最大的技术社区之一，拥有大量高质量的 AI 和编程讨论：

- **真实用户反馈**：Reddit 用户分享真实使用体验，而非官方营销材料
- **深度技术讨论**：社区成员经常进行深入的技术对比和分析
- **早期趋势发现**：新产品和新技术往往先在 Reddit 被讨论
- **多样化观点**：来自不同背景的开发者提供多元视角
- **问题发现**：用户会报告真实遇到的问题和 bug

### 采集的 Subreddit

| Subreddit | 说明 | 关注点 |
|-----------|------|--------|
| r/ClaudeAI | Claude 官方社区 | Claude Code、MCP、Tool Use |
| r/OpenAI | OpenAI 社区 | Codex、GPT、Agents SDK |
| r/LocalLLaMA | 本地大模型社区 | 本地部署、模型对比、成本优化 |
| r/ChatGPTCoding | AI 编程社区 | AI IDE、Coding Agent、工作流 |
| r/ArtificialInteligence | AI 综合讨论 | Agent 框架、行业趋势 |
| r/MachineLearning | 机器学习社区 | 论文、模型、技术方向 |
| r/selfhosted | 自托管社区 | 本地部署、Docker、API 网关 |
| r/programming | 编程社区 | 开发工具、自动化、效率提升 |

### 采集内容

每条采集的数据包含：

```json
{
  "source": "reddit",
  "subreddit": "r/ClaudeAI",
  "title": "帖子标题",
  "url": "帖子链接",
  "score": 150,
  "comments_count": 45,
  "created_at": "发布时间",
  "post_text": "帖子内容摘要",
  "top_comments": ["热门评论"]
}
```

### 关注话题

**AI 工具和 IDE**
- Claude Code 使用体验和技巧
- Codex 功能和限制
- Cursor 对比评测
- OpenHands 部署和使用
- Aider 配置和优化

**MCP 生态**
- MCP Server 配置经验
- MCP 安全问题讨论
- MCP 与各类工具集成
- MCP 性能和稳定性

**模型和 API**
- DeepSeek 成本和性能
- Kimi 长上下文使用
- GLM 代码能力评估
- API 价格变化讨论

**部署和运维**
- 本地模型部署经验
- API 网关配置
- Docker 容器化
- 成本优化策略

## 评分规则

每条 Reddit 帖子按以下维度评分（总分 0-100）：

| 维度 | 分值 | 说明 |
|------|------|------|
| 相关度 | 0-30 | 与 Agent/Coding Agent/MCP 的相关程度 |
| 热度 | 0-20 | 基于 score 和 comments_count |
| 新鲜度 | 0-15 | 发布时间的新鲜程度 |
| 增长 | 0-15 | 评论增长速度 |
| 实用性 | 0-20 | 对实际开发的参考价值 |

**重要性等级**：
- **S (85-100)**：必须关注，关键讨论
- **A (70-84)**：重点关注，高价值内容
- **B (55-69)**：普通收录，有参考价值
- **C (40-54)**：备选保存
- **D (0-39)**：忽略

## 输出格式

每日生成的报告包含以下板块：

1. **今日关键事件** - S/A 级别的高优先级内容
2. **Claude Code 讨论** - Claude Code 相关的 Reddit 讨论
3. **Coding Agent 动态** - Codex、Cursor、OpenHands 等讨论
4. **MCP 生态信号** - MCP 配置、问题、最佳实践
5. **模型 API 讨论** - DeepSeek、Kimi、GLM 等使用反馈
6. **部署经验分享** - 本地部署、成本优化、性能调优
7. **工具对比评测** - AI IDE 和 Agent 工具的对比
8. **问题和 Bug 报告** - 社区反馈的问题和解决方案
9. **今日洞察** - 趋势分析和总结
10. **建议关注** - 值得跟踪的讨论和话题

## 技术实现

### 数据采集

- 使用 Reddit 官方 API
- 遵守 API 速率限制
- 支持 OAuth2 认证
- 降级到公开 API（无 Token 时）

### 数据处理

- 标准化数据格式
- 去重和合并相似帖子
- 基于规则分类
- 多维度评分

### 状态管理

- 记录已采集的 URL
- 避免重复推送
- 保存每日运行状态

## 配置说明

### 环境变量

```bash
# Reddit API（可选，无 Token 时使用公开 API）
REDDIT_CLIENT_ID=your_client_id
REDDIT_CLIENT_SECRET=your_client_secret
```

### 配置文件

```yaml
reddit:
  subreddits:
    - ClaudeAI
    - OpenAI
    - LocalLLaMA
    - ChatGPTCoding
  keywords:
    - Claude Code
    - Codex
    - Cursor
    - MCP
    - agent
    - coding agent
  max_results: 120
```

## 使用方法

```bash
# 安装依赖
pip install -r requirements.txt

# 运行采集
python main.py
```

输出保存在 `data/reports/` 目录。

## 请求频率

严格遵守 Reddit API 限制：
- 每分钟最多 60 次请求
- 每次请求间隔至少 1 秒
- 批量请求之间间隔 2 秒

## 法律声明

### 免责声明

- 本项目不保证数据的准确性和完整性
- 本项目不承担任何法律责任
- 使用者需自行承担使用风险
- 请遵守当地法律法规和 Reddit 服务条款

### 数据来源

- 所有数据来自 Reddit 公开 API
- 不采集私有或受限数据
- 不绕过任何访问控制
- 不违反 Reddit robots.txt

### Reddit 服务条款

- 严格遵守 Reddit API 使用条款
- 不进行自动化投票或评论
- 不进行垃圾信息发送
- 不进行任何形式的滥用

## 许可证

MIT License

## 联系方式

如有问题或建议，请通过 GitHub Issues 联系。

---

**最后更新**: 2026-06-01
**版本**: 1.0.0
**数据源**: Reddit (100%)
