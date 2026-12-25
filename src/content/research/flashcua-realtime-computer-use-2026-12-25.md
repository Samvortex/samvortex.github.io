---
title: 'FlashCUA：被开源的不是 DeepSeek，是 CMU 的实时电脑操作栈'
slug: 'flashcua-realtime-computer-use-2026-12-25'
date: '2026-12-25'
category: 'research'
tags: ['FlashCUA', 'CUA', 'DeepSeek', 'Qwen4', '电脑操作', '实时', '开源', 'CMU']
summary: '云头条标题说「开源了！DeepSeek 也能实时操作电脑了」，实际开源的是 CMU 的 FlashCUA（Apache-2.0）：不额外训练现有视觉语言模型，把开源 VLM 压到约 100 ms 一轮的实时电脑操作。本文按仓库 README 和作者博客逐条核对，并标出报道里与一手来源不一致的数字。'
author: 'Sam Xu'
featured: false
draft: false
source: 'GitHub API + 仓库 README + 作者博客'
source_url: 'https://github.com/Pranjal2041/FlashCUA'
---

## 一句话

开源的是 **CMU 的 FlashCUA**（Pranjal Aggarwal、Sean Welleck），Apache-2.0。DeepSeek-V4.1-Flash-1214 是它能直接驱动、不需额外训练的模型之一。

## 仓库实证

数据于 2026-12-25 通过 GitHub API、仓库 README 与作者博客拉取。

| 项 | 值 |
|---|---|
| 仓库 | `Pranjal2041/FlashCUA` |
| 描述 | Real-time computer use with open-source VLMs |
| 作者 | Pranjal Aggarwal、Sean Welleck（Carnegie Mellon University） |
| 创建 | 2026-12-18（报道称 12-22 发布） |
| 最近推送 | 2026-12-24 |
| Star / Fork | 348 / 25 |
| 许可证 | Apache-2.0（第三方代码与模型权重各有许可） |
| 主语言 | Python，体积约 55 MB |

## 它到底快在哪

作者博客给的一轮端到端延迟约 100 ms（1080p 屏幕，Qwen4-35B-A3B 单张 B300）：

| 环节 | 耗时 |
|---|---|
| 截图 + 上传 | ~25 ms |
| 视觉编码（ViT） | 16 ms |
| 预填充 | 20 ms |
| 解码 | ~19 ms |
| 指令返回 + 执行 | ~20 ms |

支撑这个数字的几件事：

- **RIL 实时交互语言**：一次点击就是 `«click!511,413»`。常规 JSON / XML 工具调用格式下，一条点击指令要约 50 个 token，大部分是包装标签和字段名；RIL 压到 10 个以内，按 1,000 tok/s 算，解码从约 50 ms 降到 10 ms 以内。
- **传输**：QUIC 长连接；Linux 端只传发生变化的 tile，macOS 端可传 HEVC 视频。10 FPS 下相邻两帧超过 98% 的像素不变（点击网格页 0.49% 区域变化，Google Flights 页 1.83%）。
- **流水线重叠**：GPU 在为上一帧生成指令时，客户端已经在截取并上传下一帧。
- **提前压缩上下文**：10 FPS 下约 15 秒上下文就满。GPU 空闲时把旧截图降分辨率（省 10 倍以上 token）、过 ViT、预填充好前缀，下一轮直接切换。最慢一轮从 222 ms 降到 52 ms。
- **边生成边输入**：像 `«type!"Hello">key!return»` 这种指令，客户端在模型还没生成完时就开始打字。Google Docs 里 2000 词的故事用了 15.2 秒。
- **行为提示**：100 ms 一轮比操作系统还快（macOS 打开 Spotlight 约 1 秒，够模型跑 10 轮）。下一张截图没变化时，模型会以为上一条指令失败，反复开关窗口，或者在窗口出现前就开始打字。作者在每张截图里附带距上次操作过去的时间，并提示模型等画面更新。

## 成绩

### CUA-Speedrun（OSWorld-50）

同时评准确率和每任务墙钟时间。

| 方案 | 成功率 | 中位耗时 | 平均耗时 |
|---|---|---|---|
| Claude Opus 5.5 / GPT-6.1 Terra | 91–96% | — | 48–88 s |
| OpenAI Skydive 最快模式 | 88.3% | 7.98 s | 13.0 s |
| OpenAI Skydive 默认模式 | 87.6% | 13.4 s | 20.7 s |
| FlashCUA + DeepSeek-V4.1-Flash-1214（low 档） | 87.6% | 7.83 s | 18.2 s（平均 45.3 步） |
| FlashCUA + Qwen4-35B-A3B（单张 B300） | 75.8%（37/50） | 6.36 s | 16.1 s |
| FlashCUA + Muse-Glimmer-30B（low 档） | 71.6%（34/50） | 6.50 s | 14.3 s |

三个开源模型的中位耗时都低于 Skydive 最快模式的 7.98 秒，平均耗时都低于 Skydive 默认模式的 20.7 秒。

### Human Benchmark Aim Trainer（30 个目标）

下一个目标要在点中上一个之后才出现，所以这是干净的端到端延迟测试。

| 模型 | 每目标平均耗时（博客） | 相对 Skydive |
|---|---|---|
| Qwen4-35B-A3B | 219 ms | 2.3× |
| DeepSeek-V4.1-Flash-1214 | 225 ms | 2.2× |
| Inkling-Small-2-594B | 235 ms | 2.1× |
| Muse-Glimmer-30B | 383 ms | 1.3× |
| OpenAI Skydive | 504 ms | 1× |

### 服务栈对比（博客 Figure 10）

| 模型 | 配置 | 解码 | 预填充 | 模型耗时 | 端到端 |
|---|---|---|---|---|---|
| Qwen4-35B-A3B | 35B MoE（3B 激活）· NVFP4 + MTP · 1× B300 | 1,019 tok/s | ~100K tok/s | 44.7 ms | ~100 ms |
| Muse-Glimmer-30B | 30B Dense · NVFP4 + DFlash2 · 1× B300 | 651 tok/s | ~47.4K tok/s | 94.8 ms | ~200 ms |
| Inkling-Small-2-594B | 594B MoE（17B 激活）· NVFP4 · 2× B300 | 450 tok/s | ~31.8K tok/s | 116.5 ms | 169.8 ms |
| DeepSeek-V4.1-Flash-1214 | 开放权重 MoE · NVFP4 + DSpark · 4× B300 | 1,340 tok/s | ~45K tok/s | 48.9 ms | 113.9 ms |

## 报道里与一手来源不一致、或没能证实的部分

1. **DeepSeek 吞吐**：报道写 4 张 B300、解码 550 tok/s、预填充约 4.04 万 tok/s、端到端 134.9 ms。博客 Figure 10 是 1,340 tok/s、约 45K tok/s、113.9 ms。报道这三个数在博客里找不到。
2. **DeepSeek 点击耗时**：报道写 352 ms、约为 Skydive 的 1.4 倍，这是 README 表格里的数字；博客写 225 ms（2.2 倍）。仓库两处自相矛盾。
3. **坐标偏差 40 px**：报道说 DeepSeek 和 Inkling 经常偏 40 像素，所以演示都用千问。博客说这是最初遇到的 bug，DeepSeek 已修复（OSWorld-50、机器人、《蒙娜丽莎》、DOOM 演示都用 DeepSeek），Inkling 还在修。README 里仍写着 Inkling 和 DeepSeek 在部分任务上偏差约 40 px。
4. **"OSWorld 295 项任务里选 50 项"**：博客没给总数。
5. 报道里的 41.6%、12.1%、0.15 秒、5.2 秒、0.67 个百分点，都能由博客数字推出（13.4→7.83、20.7→18.2、7.98→7.83、13.0→18.2、88.3→87.6）。

## 作者自己列的局限

- 模型和投机解码模块都没训练，效率提升远没吃满（低推理档位仍会生成大量思考）。
- Inkling 和 DeepSeek 还没用上定制 megakernel。
- Qwen4 在 OSWorld 上比 Skydive 默认模式低 12% 以上；DeepSeek 的 87.6% 说明更大的开源模型能补上这个差距。但作者只做了提示词，不建议未经进一步训练就上生产。
- 整套栈跑起来很贵；可以用多用户并发分摊，代价是略慢。
- 行为提示在个别边角情况仍可能出问题，而且需要更多推理、增加延迟。

## 怎么跑

- **无 GPU 冒烟测试**：Linux x86-64、Python 3.12、Rust、Xvfb。`git clone` → 建 venv → 装 CPU 版 torch 2.14.0 和 `tools/requirements-test.txt` → `live/net/build.sh` → `python tools/check_desktop.py --out .build/demo`。用的是真实客户端、传输和会话循环，模型回复是脚本写死的；四个 profile 都应点在 (511, 413)。
- **真机**：需要 Modal、B300 权限、Qwen4 NVFP4 权重（自备）。`N=1 HOURS=1 IDLE=20 GPU=B300 LIVE_ASR=0 LIVE_MODEL=qwen4 live/serve.sh` 会拉起付费 GPU；另开终端跑 `python live/cli.py run "Click the center of the screen, then finish." --xvfb 1280x736 --timeout 30`。结束要 `live/serve.sh stop`，服务是后台跑的，不停会继续计费。
- **隐私**：默认保存截图和提示词。作者建议用隔离桌面和可信网络。

## 为什么值得记

1. "实时操作电脑"的分水岭是延迟，不是准确率。前沿推理模型 91–96% 但每任务 48–88 秒；一个 35B MoE 在单张 B300 上能做到约 100 ms 一轮。
2. 工程手段可迁移。同一套配方（NVFP4 权重、定制解码 megakernel、投机解码、RIL、流水线、QUIC 增量传输）直接套到 Muse、Inkling、DeepSeek 上。
3. 和 DeepSeek 的关系要说清楚。DeepSeek 官方 12-14 的 V4.1-Flash-1214 更新日志写明强化了长程自主操作电脑；DeepSeek Harness 内置 Computer Use（0.3.0-rc.3 起默认开启），Codex 和 trycua 的 Cua Driver 配 `deepseek-flash` 即用。FlashCUA 是第三方把这套能力压到 100 ms 级的尝试，不是 DeepSeek 开源的东西。
4. 本机跑不动。Qwen4 那条要 1 张 B300 或 B200，DeepSeek 那条默认 4 张 B300。

## 相关链接

- 仓库：https://github.com/Pranjal2041/FlashCUA
- 作者博客：https://cmu-l3.github.io/blog/2026/flashcua/
- 报道：https://c.m.163.com/news/a/LEV179E80511D6RL.html（云头条，2026-12-25 00:06）
- DeepSeek Computer Use 文档：https://api-docs.deepseek.com/guides/computer_use/
- DeepSeek 更新日志（2026-12-14）：https://api-docs.deepseek.com/updates
