# taste

我和编程 Agent 合作时的一些偏好。比如，修 bug 时优先消除根因，写文档时先让人跑起来，觉得我的方案有问题就直接说。

[AGENTS.md](AGENTS.md) 放每次都需要的沟通习惯、工作方式和权限边界。可选的 [taste skill](skills/taste/SKILL.md) 记录具体取舍，比如什么时候值得抽象、怎么写 C++、怎么审查驱动。

## 在 Codex 里用

先读一遍权限部分，按自己的习惯调整。将 `AGENTS.md` 放到 `~/.codex/`，设置了 `CODEX_HOME` 就放到该目录。已有同名文件时手动合并，留意同目录的 `AGENTS.override.md` 会优先加载。

需要 skill 时，将整个 `skills/taste` 目录复制到 `~/.agents/skills/taste`。已有同名 skill 时只保留一份。

开一个新会话，试试问“哪些操作需要我确认？”或“用 $taste 审查这段代码，哪些状态可以删？”
