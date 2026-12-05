---
title: 'EwokOS 与 KUDA：被开源的不是 CUDA，是一套 CUDA 兼容层'
slug: 'ewokos-kuda-cuda-compat-2026-12-06'
date: '2026-12-06'
category: 'research'
tags: ['EwokOS', 'KUDA', 'CUDA', '微内核', '边缘AI', 'GPU驱动', '开源']
summary: '量子位标题说「英伟达 CUDA 在 GitHub 被开源了」，实际开源的是 Misa Zhu 的 EwokOS：一套从零手写的微内核 OS，带自研 CUDA Driver API 兼容层 KUDA 和博通/高通/英伟达三套 GPU 驱动，Apache-2.0。本文按仓库实证逐条核对。'
author: 'Sam Xu'
featured: false
draft: false
source: 'GitHub API + 仓库 README / docs/wiki'
source_url: 'https://github.com/MisaZhu/ewokos'
---

## 一句话

CUDA 仍是英伟达闭源产品。被开源的是 **Misa Zhu 的 EwokOS**——一套从零手写的微内核操作系统，附带自研的 **CUDA Driver API 兼容层 KUDA** 和三套自研 GPU 驱动（英伟达 GA10B、高通 Adreno 690、博通 VideoCore VI/VII），全部 Apache-2.0。

## 仓库实证

数据于 2026-12-06 07:4x 通过 GitHub API 与仓库 README 拉取。

| 项 | 值 |
|---|---|
| 仓库 | `MisaZhu/ewokos` |
| 描述 | A microkernel os for edge computing and AI, well ported on many platforms |
| 创建 | 2018-02-18（近 8 年） |
| 提交数 | 7,812 |
| Star / Fork | 3,133 / 1,870 |
| 许可证 | Apache-2.0 |
| 主语言 | C，体积约 287 MB |
| 最近推送 | 2026-12-05 |

报道说"前后提交代码近 8000 次""干了整整 8 年"，这两条与仓库一致。

## KUDA 是什么

README 的定位是 **CUDA-driver-API-compatible compute layer**。

- 函数名用 `ku*` 前缀、枚举 `KU_*`，但类型（`CUresult` / `CUcontext` / `CUmodule` / `CUstream`）、错误码、`_v2` 别名照搬英伟达 driver API，所以 CUDA driver API 源码只改 API 前缀就能编译。
- 已实现（M0）：init/device/context、cubin module loading、function attributes、device memory、kernel launch、streams/events、occupancy API。
- 明确不做：PTX JIT（需离线 `nvcc -cubin`）、arrays/textures、graphics interop、unified memory、IPC、graphs。

关键含义：在英伟达硬件上，KUDA 吃的是 **nvcc 产出的 sm_87 cubin**，`ga10b` 驱动通过 QMD 在 GR compute channel 上启动真实 nvcc cubin。它替换的是 driver/runtime 这一层，编译工具链仍依赖英伟达 nvcc。"绕开 CUDA"对运行时成立，对编译期不成立。

## GPU 后端

| 平台 | GPU | 编译路径 |
|---|---|---|
| Raspberry Pi 5 | VideoCore VII (V3D 7.1) | mesa GLSL → NIR → VIR → QPU |
| Raspberry Pi 4 / CM4 | VideoCore VI (V3D 4.2) | mesa GLSL → NIR → VIR → QPU |
| Radxa Dragon SC8280XP（高通 8gen3） | Adreno 690 | mesa freedreno / ir3 |
| Jetson Orin Nano (Tegra234) | GA10B（Ampere, 8 SM, sm_87） | 手写纯 C 的 NIR → sm_87 SASS 后端 `nvcompiler` |

`nvcompiler` 自带 SASS 编码器、寄存器分配器和结构化控制流，合成 cubin 后走 QMD 启动；README 称与 nvcc 13.5 sm_87 输出做了逐位比对，并用主机端 warp 模拟器做差分校验。

四个真实 GPU 后端共用一个 GLES2/EGL 前端，应用二进制不改源码即可在 CPU 或任一 GPU 上跑。

## 仓库里查得到的性能数字

`docs/wiki/28-kuda.md`，Adreno 690 板测：

- Llama-3.2-1B Q4_K_M decode：约 50.7 tok/s（16 token 与 96 token 轮次一致）
- Qwen3-4B Q4_K_M decode：约 15.6–15.9 tok/s
- chain / ring A/B：49.12 vs 48.45、49.60 vs 49.07 tok/s

## 报道里没能证实的部分

报道称在 Jetson Orin Nano Super（8GB）上，EwokOS+KUDA 解码速度是 llama.cpp（CUDA 后端）的 1.46–1.53 倍、TensorRT Edge-LLM 0.12.0 的 1.10–1.48 倍，且 EwokOS 常驻内存仅约 330MB（Gemma4-E4B 4.6GB 在 Linux+CUDA 下因内存不足跑不起来）。

我在仓库 README、`docs/wiki/27-gpu.md`、`docs/wiki/28-kuda.md` 里都没找到这张对照表，也没找到 330MB 这个数字；`hardwares/nvidia/orin.nano/` 在 API 上返回 Not Found（README 提到该路径，但默认分支取不到）。这组对比数据未经独立证实，引用时按"项目方自述"处理。报道里的"约 60 万行自研代码"同样未核。

## 为什么值得记

1. 它从运行时层面撬开了 CUDA 生态锁定：driver API 兼容 + 自研 GPU 驱动 + 自研着色器编译后端，让同一份代码跑在博通/高通/英伟达三种 GPU 上。ZLUDA 路线相近但只做英伟达 GPU 上的 CUDA 翻译，EwokOS 连 OS 一起重做。
2. 微内核 + 用户态驱动对 AI Agent 改代码友好：内核小到能整体读完，驱动崩了只死进程、可热替换，`make && make run` 在笔记本 QEMU 上跑完整闭环。README 的 "Why EwokOS Fits the AI Era" 五个论点（AI 能吃透整个系统、驱动热替换、系统积木化、应用热插拔、应用跨硬件复用）就是围绕这点写的。
3. 宣传口径要打折：把"自研兼容层"说成"CUDA 被开源"是标题党；fork/star 比约 0.6 偏高，值得后续观察。

## 相关链接

- 仓库：https://github.com/MisaZhu/ewokos
- 报道：https://c.m.163.com/news/a/LDCKALCC0511DSSR.html（量子位，2026-12-05 10:18）
