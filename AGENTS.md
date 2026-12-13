# Skills

这套 skill 分两个 bucket，都在 `skills/` 下：

- `engineering/`：日常代码工作
- `productivity/`：非代码的日常工作流

每个 skill 的 `SKILL.md` 是其行为的唯一事实来源。用它之前先读 `SKILL.md`，不要只依赖这里的描述或 `description` 字段。

## 调用方式

每个 skill 是以下两种之一：

- **用户调用**：只有人显式输入 `/<name>` 才触发，agent 不主动使用。
- **模型调用**：人可以输入 `/<name>`，agent 遇到合适的任务也会主动使用。

具体某个 skill 属于哪种，看它的 `SKILL.md` 与 `agents/openai.yaml`（`disable-model-invocation: true` 加 `policy.allow_implicit_invocation: false` 表示仅用户调用）。

## 路由

`ask-matt` 是整套 skill 的 router：不确定用哪个、或想知道几个 skill 怎么串成一条流程时，从它开始。新增、改名、删除 skill，或改变它在流程里的位置，都要同步更新 `ask-matt`。

## 子代理

每个派发子代理的 skill 都要让子代理在一个全新的上下文窗口里启动。有些 harness（例如 Codex）默认 fork 当前会话，这会继承父上下文，丢掉子代理本应隔离出来的干净上下文。
