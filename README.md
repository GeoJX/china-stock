# China Stock Analysis Agent（ChatGPT 可复用版）

这个仓库提供了一个你可以在 ChatGPT 中反复使用的「中国股市分析 Agent 模板」。

## 文件说明

- `agents/china-stock-analysis-agent.md`：Agent 主提示词（可直接复制到 ChatGPT 的「自定义指令」或项目系统提示）。
- `prompts/session-kickoff.md`：每次开新会话时可直接发送的启动提示。
- `templates/report-template.md`：标准化输出模板（盘前/盘中/盘后都可用）。

## 使用方式（推荐）

### 方式 1：ChatGPT 自定义 GPT
1. 打开 ChatGPT -> `Explore GPTs` -> `Create`。
2. 把 `agents/china-stock-analysis-agent.md` 的内容粘贴到 Instructions。
3. 在 Conversation starters 中加入：
   - `请按A股日内框架给我今天的盘前计划`
   - `请复盘今天市场主线并给出明日观察清单`
4. 保存后，以后直接进入这个 GPT 使用。

### 方式 2：普通 ChatGPT 会话复用
1. 新开会话时先粘贴 `prompts/session-kickoff.md`。
2. 再补一句你的偏好（如：偏短线/偏中线、资金体量、风险承受）。
3. 每次让它按模板输出，便于长期追踪。

## 注意

- 该 Agent 输出仅供研究与学习，不构成投资建议。
- 涉及实时行情、公告、财报时，建议你在对话中提供来源链接让模型做二次整理。
