<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img alt="你好，我是 Yi。AI 工程师与独立开发者。" src="./assets/banner-light.svg" width="100%">
</picture>

[English](./README.md)

智能体说文件改好了，怎么验证？Mac 切换显示器后黑屏了，怎么恢复？我从这两个问题出发，做了 Yoke 和 OnlyExternal。

## 代表项目

### [Yoke](https://github.com/thomZ1/yoke) · AI 智能体运行框架

用 Python 跟踪智能体调用工具和检查权限的过程。把同一个文件修改任务运行两次，一次批准，一次拒绝，分别检查文件内容。无需 API 密钥。

[运行示例](https://github.com/thomZ1/yoke#快速使用) · [阅读架构](https://github.com/thomZ1/yoke/blob/main/docs/architecture.md) · [查看评测](https://github.com/thomZ1/yoke/blob/main/docs/history/28-bench.md)

### [OnlyExternal](https://github.com/thomZ1/OnlyExternal) · macOS 菜单栏应用

MacBook 不合盖也能只用外接显示器。逐台确认外屏后，就可以自动切换。第一次试关时，如果看不到确认窗口，独立守护进程会在 15 秒后请求恢复内屏。

[下载 Apple 芯片版](https://github.com/thomZ1/OnlyExternal/releases/latest) · [中文指南](https://github.com/thomZ1/OnlyExternal/blob/main/README.zh-CN.md) · [黑屏恢复](https://github.com/thomZ1/OnlyExternal/blob/main/docs/recovery.md)

## 开源贡献

### [SGLang](https://github.com/sgl-project/sglang) · EAGLE3 投机解码

排查 Kimi-K2.5 推理崩溃时，我发现目标模型读到了草稿模型的运行参数。我提交的补丁将两者的 `ServerArgs` 分开，在模型交替执行时恢复各自的配置。

该 PR 已关闭，未合并。另一位开发者将补丁适配到使用 8 张 H200 的 Kimi-K2.6 生产环境，反馈此前会触发崩溃的负载已能稳定运行。

[问题记录 #22780](https://github.com/sgl-project/sglang/issues/22780) · [原始补丁](https://github.com/sgl-project/sglang/commit/ea9f7e2d16dcddb5d6808ae34afd1bedd56c826b) · [生产环境反馈](https://github.com/sgl-project/sglang/issues/22682#issuecomment-4522574015) · [PR #22781](https://github.com/sgl-project/sglang/pull/22781)

### [verl](https://github.com/verl-project/verl) · 强化学习

发现 PPO 训练器中的拼写错误后，我引入了 `AdvantageEstimator` 枚举，替换了代码中反复手写的字符串，覆盖 GAE、GRPO 等五种优势估计方法。该改动于 2025 年 2 月合并。

[问题记录 #369](https://github.com/verl-project/verl/issues/369) · [已合并 PR #377](https://github.com/verl-project/verl/pull/377) · [代码变更](https://github.com/verl-project/verl/commit/3b1aef2f5ed7536fa6c6affdd1fca06e1968a189)
