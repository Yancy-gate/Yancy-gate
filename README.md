<p align="center">
  <img src="./art/hello.svg" width="100%" alt="Hello, world! 我是 Yancy · Agent Infra / MCP / Local Inference">
</p>

<p align="center"><strong>我把读新闻、做笔记时的小麻烦写成工具，也用机械臂数据做实验。</strong></p>

<p align="center">
  <a href="https://github.com/Yancy-gate/horizon-interest-boost"><img src="./art/interest.svg" width="49%" alt="Interest Boost · 从文档中提取阅读兴趣"></a>
  <a href="https://github.com/Yancy-gate/obsidian-horizon-discuss"><img src="./art/discuss.svg" width="49%" alt="Horizon Discuss · 把简报讨论写进笔记"></a>
</p>
<p align="center">
  <a href="https://github.com/Yancy-gate/aloha_project"><img src="./art/aloha.svg" width="49%" alt="ALOHA · 机械臂动作预测"></a>
  <a href="https://github.com/Yancy-gate/workstation-checkpoint"><img src="./art/desktop.svg" width="49%" alt="Workstation Checkpoint · 一键恢复应用和窗口布局"></a>
</p>

<p align="center">
  <img src="./art/tools.svg" width="100%" alt="工具箱 · Python、C++、PyTorch、JavaScript、TypeScript、Git、Docker、Linux">
</p>

<p align="center">
  <a href="https://github.com/Hust-wahaha/headroom-zh/pull/3"><img src="./art/mcp.svg" width="49%" alt="headroom-zh #3 · MCP 独立打包与安装（上游提案）"></a>
  <a href="https://github.com/Yancy-gate/Horizon/pull/11"><img src="./art/score.svg" width="49%" alt="Horizon #11 · 评分失败时保留条目（个人分支）"></a>
</p>

<details>
<summary>🎲 <strong>彩蛋</strong>　4 分、评分超时、从未评分，哪条新闻能过 5 分的筛选线？</summary>

**只有超时的那条。** 在我的 Horizon 分支里，4 分确实低于门槛，没送去评分的条目也会被拦下。请求超时则会留下 `Unscored` 标记，先通过分数筛选，留给人来判断。

[看筛选代码](https://github.com/Yancy-gate/Horizon/blob/main/src/ai/scoring.py#L10-L27) · [对照三个测试](https://github.com/Yancy-gate/Horizon/blob/main/tests/test_analyzer.py#L141-L160)

</details>
