# 从提示词方法到中文改写

这几份资料用来设计改写规则。普通改写只需要用户原话及相关上下文，不必联网。

## 给足必要背景

[OpenAI Cookbook 的日常提示词指南](https://github.com/openai/openai-cookbook/blob/main/examples/chatgpt/chatgpt_prompt_guide/chatgpt_prompt_guide.md)讨论如何整理随手记下的想法，并明确什么结果才算完成。在本技能中，先问自己“如果把这句话交给没看过对话的人，他知道要处理哪个对象吗？”能确定的对象写明，缺失的对象按需追问或留出待填位置。

## 按复杂度决定结构

[GitHub 的提示词工程介绍](https://github.com/resources/articles/what-is-prompt-engineering)讨论任务、上下文与输出格式。[OpenAI 的技能提示词指南](https://github.com/openai/skills/blob/main/skills/.system/openai-docs/references/prompting-guide.md)提供复杂任务的组织方式。这里只区分会改变执行方式的内容。比如，导师和同学要看不同版本时，按受众分成两份。改一句文案时，一句话即可。

## 标明哪些是材料

[Microsoft 的提示词技巧](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/prompt-engineering)和 [Anthropic 的提示词实践](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)介绍了分隔输入、指令及示例的方法。工单里的退款指令可以是统计对象，样文可以只提供语气。必要时加标题、引用块或明确标签，让目标模型看懂每份材料的作用。

## 用相邻场景检查错误

[Anthropic 的提示词工程概览](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)强调先确定预期结果再做评估。这里采用只改变一处表达的对照检查，比如把“帮我提交”换成“给我提交命令”。如果两次改写都让模型提交代码，就说明责任边界丢失了。更多例子见[对照练习](checks.md)。
