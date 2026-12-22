<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img alt="Hi, I’m Yi. AI Engineer &amp; Independent Developer." src="./assets/banner-light.svg" width="100%">
</picture>

[简体中文](./README.zh-CN.md)

When an AI agent edits a file, how do you know it worked? If your Mac screen goes dark, how do you get it back? These questions led me to build Yoke and OnlyExternal.

## Selected projects

### [Yoke](https://github.com/thomZ1/yoke) · AI agent harness

Trace a Python agent’s tool calls and permission checks. Run the same edit twice, approve it once, then verify the file after each run. No API key needed.

[Try the demo](https://github.com/thomZ1/yoke#快速使用) · [Architecture](https://github.com/thomZ1/yoke/blob/main/docs/architecture.md) · [Evaluation](https://github.com/thomZ1/yoke/blob/main/docs/history/28-bench.md)

### [OnlyExternal](https://github.com/thomZ1/OnlyExternal) · macOS menu bar app

Use an external monitor with your MacBook open. Confirm each display once to enable automatic switching. If you can’t see the confirmation prompt, a separate helper requests recovery after 15 seconds.

[Download for Mac](https://github.com/thomZ1/OnlyExternal/releases/latest) · [Setup](https://github.com/thomZ1/OnlyExternal#install) · [Recovery](https://github.com/thomZ1/OnlyExternal/blob/main/docs/recovery.md)

## Open source contributions

### [SGLang](https://github.com/sgl-project/sglang) · EAGLE3 speculative decoding

I traced a Kimi-K2.5 inference crash to the target model reading the draft model’s runtime settings. My patch isolates their `ServerArgs` and restores the right settings when execution switches between models.

The PR was closed without merging. Another developer adapted the patch for Kimi-K2.6 on eight H200 GPUs and reported stable production runs under the same workload that had triggered the crash.

[Issue #22780](https://github.com/sgl-project/sglang/issues/22780) · [Original patch](https://github.com/sgl-project/sglang/commit/ea9f7e2d16dcddb5d6808ae34afd1bedd56c826b) · [Production report](https://github.com/sgl-project/sglang/issues/22682#issuecomment-4522574015) · [PR #22781](https://github.com/sgl-project/sglang/pull/22781)

### [verl](https://github.com/verl-project/verl) · Reinforcement learning

After spotting a typo in the PPO trainer, I introduced the `AdvantageEstimator` enum. It replaced repeated string comparisons for five methods, including GAE and GRPO. The team merged the change in February 2025.

[Issue #369](https://github.com/verl-project/verl/issues/369) · [Merged PR #377](https://github.com/verl-project/verl/pull/377) · [Code changes](https://github.com/verl-project/verl/commit/3b1aef2f5ed7536fa6c6affdd1fca06e1968a189)
