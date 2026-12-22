# Yancy 的工程笔记

我喜欢把每天读资料、记笔记时遇到的小麻烦写成工具。最近在研究 **Agent Infra**，尤其关心模型出错时，工具还能替人保住哪些信息。

[简报与笔记](https://github.com/Yancy-gate/obsidian-horizon-discuss) · [MCP 打包实践](https://github.com/Hust-wahaha/headroom-zh/pull/3) · [机械臂实验](https://github.com/Yancy-gate/aloha_project)

## 一条没打出分的新闻，该不该留下？

假设简报只收录 5 分以上的文章。一篇拿了 4 分，另一篇因为模型超时没拿到分。原来的筛选逻辑会把两篇一起丢掉。

我在自己的 [Horizon 分支](https://github.com/Yancy-gate/Horizon/pull/11) 里把这几种情况拆开了。低分照常过滤，分析失败的条目标成 `Unscored`，先通过分数筛选。还有一种容易漏掉的情况：从没送去分析的条目也没有分数，它仍然要被拦住。

这样做的代价是，简报里可能多几条需要自己判断的内容。对我来说，能看见哪些条目没评成功，值得多花这点时间。

[看筛选函数](https://github.com/Yancy-gate/Horizon/blob/main/src/ai/scoring.py#L10-L27) · [看三个边界测试](https://github.com/Yancy-gate/Horizon/blob/main/tests/test_analyzer.py#L141-L160)

## 从读到一条消息，到留下一页笔记

**读之前**，我想让简报知道自己最近在看什么。[Interest Boost](https://github.com/Yancy-gate/horizon-interest-boost) 从文档里提取兴趣词，默认在本地做。启用大模型后，如果请求失败，就[回退到关键词提取](https://github.com/Yancy-gate/horizon-interest-boost/blob/master/tests/test_llm_extract.py#L60-L70)。

**读完以后**，我常想留下讨论中的几句话，又不想把整段聊天搬进笔记。[Horizon Discuss](https://github.com/Yancy-gate/obsidian-horizon-discuss) 让我在 Obsidian 里选出值得保留的消息，再写入晨间笔记、专题页和学习日志。[试用插件](https://github.com/Yancy-gate/obsidian-horizon-discuss/releases/latest) · [看写入逻辑](https://github.com/Yancy-gate/obsidian-horizon-discuss/blob/master/main.js#L2100-L2134)

## 另外两篇短记

- **只装 MCP，为什么命令行却启动不了？** 在 [headroom-zh 的打包提案](https://github.com/Hust-wahaha/headroom-zh/pull/3) 里，我补上启动时需要的 FastAPI 依赖，并在 Windows 上验证了 wheel 安装、命令行启动和 Codex 识别。
- **只取约 10% 的训练帧，机械臂动作预测会差多少？** 在 [ALOHA 离线实验](https://github.com/Yancy-gate/aloha_project) 里，我先按[完整轨迹划分数据](https://github.com/Yancy-gate/aloha_project/blob/main/scripts/02b_make_episode_splits.py#L25-L52)，再比较核心集和全量训练，避免同一段动作的相邻帧跨进训练集和测试集。
