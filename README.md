<!-- 本文件由 scripts/build_readme.py 生成，请勿直接修改。要改内容请编辑 data/items.yaml 后重新生成。 -->

# 本地 AI 写歌 · Awesome Local AI Music

[![Stars](https://img.shields.io/github/stars/DU8866-nice/awesome-local-ai-music?style=flat-square)](https://github.com/DU8866-nice/awesome-local-ai-music) [![Last commit](https://img.shields.io/github/last-commit/DU8866-nice/awesome-local-ai-music?style=flat-square)](https://github.com/DU8866-nice/awesome-local-ai-music/commits) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey?style=flat-square)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

**简体中文** | [English](README.en.md)

> 在自己电脑上用开源模型写歌：带人声的整首歌、纯音乐和配乐、装好就能用的应用、MIDI 和乐谱、分轨和母带。每条都写清楚要多少显存、模型权重能不能商用。每个仓库收录前都做过钓鱼检查，星标每周自动更新。

12 月 11 日，ACE Music 开源了 [ACE Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)，一周多涨到五千多星：在 8 GB 显存的笔记本上，就能从一段描述和歌词生成最长 10 分钟、30 种语言的整首歌，边生成边能听。开源模型已经能在自己电脑上做 Suno 做的事，不用订阅，也不用把歌词交给云端。

这份清单按“你要做什么”分类，并标出每个模型的权重许可证。写歌这件事，能不能商用往往比音质更要紧。

收录 27 个项目 · 星标数据更新于 2026-12-20

## 目录

- [先读这个](#safety)
- [按你的需要挑](#pick)
- [图例](#legend)
- [写整首歌（带人声和歌词）](#cat-songs)（7）
- [纯音乐、配乐和实时演奏](#cat-instrumental)（4）
- [装好就能用的应用和界面](#cat-apps)（6）
- [MIDI 和乐谱](#cat-midi)（4）
- [分轨、母带和歌声](#cat-post)（6）
- [相关合集](#related)
- [参与贡献](#contributing)

<a id="safety"></a>
## 先读这个

代码许可证和模型权重许可证是两回事。比如 audiocraft 的代码是 MIT，但 MusicGen 的权重是 CC-BY-NC 4.0，不能商用；YuE2 的权重非商业用途免费，公司商用要另谈授权；HeartMuLa 和谛韵（DiffRhythm）写明了权重也是 Apache 2.0。要把生成的歌发到平台上赚钱或用在商业项目里，先看清楚模型卡。

不要未经同意用别人的声音或作品去做翻唱、克隆或“仿某位歌手”。各个平台对 AI 生成的音乐也可能有标注要求，发布前看一下规则。

每个仓库都用 [lurescan](https://github.com/DU8866-nice/lurescan) 扫过（只读文件名、README 和提交记录，不运行任何代码），并确认里面有真实的源码。安装包请只从项目自己的 Releases 页面下载。

<a id="pick"></a>
## 按你的需要挑

| 你想 | 推荐 |
|---|---|
| 在自己电脑上写一首带人声的歌 | [ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)、[ace-step-ui](https://github.com/fspecii/ace-step-ui)、[Mirli](https://github.com/mirli-ai/soundbox) |
| 要商用：选权重明确是 Apache 2.0 的模型 | [HeartMuLa](https://github.com/HeartMuLa/heartlib)、[DiffRhythm](https://github.com/ASLP-lab/DiffRhythm) |
| 给视频配纯音乐或背景音乐 | [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools)、[magenta-realtime](https://github.com/magenta/magenta-realtime)、[MusicGPT](https://github.com/gabotechs/MusicGPT) |
| 写谱、出 MIDI，再自己编曲 | [Text2midi](https://github.com/AMAAI-Lab/Text2midi)、[NotaGen](https://github.com/ElectricAlexis/NotaGen)、[basic-pitch](https://github.com/spotify/basic-pitch) |
| 给生成的歌分轨、做母带 | [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui)、[matchering](https://github.com/sergree/matchering)、[openDAW](https://github.com/andremichelle/openDAW) |

<a id="legend"></a>
## 图例

⭐ 星标数 · 🆕 近 60 天新建 · ☁️ 要用云服务，需要账号或 API · 💤 超过一年没有更新 · 📦 仓库已归档。每个分类按星标从高到低排列，星标每周一自动刷新。

<a id="cat-songs"></a>
## 写整首歌（带人声和歌词）

给一段风格描述和歌词，生成有人声、有伴奏的完整歌曲，就是 Suno 做的事。

- **[ACE-Step-1.5](https://github.com/ACE-Music/ACE-Step-1.5)** — ACE-Step 1.5 音乐基础模型：在普通显卡上生成整首歌，歌词支持 50 多种语言，还能翻唱、局部重写、从人声生成伴奏；4 月发布了 40 亿参数的 XL 版。 <sub>⭐ 16.3k · 更新于 2026-12</sub>
- **[YuE](https://github.com/multimodal-art-projection/YuE)** — YuE2：先写出可以编辑的乐谱结构再生成音频，能做零样本翻唱；模型权重学术和非商业用途免费，公司商用要另外联系授权。原版 YuE 保留在 YuE-v1 分支。 <sub>⭐ 14.1k · 更新于 2026-11</sub>
- **[ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)** 🆕 — ACE Music v1 专为本地运行训练的版本：从一段描述和可选的歌词生成最长 10 分钟、48 kHz 立体声的整首歌，支持 30 种语言或纯音乐，边生成边能听；Apple 芯片、NVIDIA、AMD 都能跑，最低 8 GB 显存，有 macOS、Windows、Linux 安装包和中文文档。 <sub>⭐ 5.5k · 更新于 2026-12</sub>
- **[ACE-Step](https://github.com/ACE-Music/ACE-Step)** — ACE-Step 第一代，很多界面和插件最早就是围绕它做的。 <sub>⭐ 5.3k · 更新于 2026-12</sub>
- **[HeartMuLa](https://github.com/HeartMuLa/heartlib)** — HeartMuLa 音乐基础模型系列：按歌词和风格标签生成带人声的整首歌，几乎支持所有语言；代码和模型权重都是 Apache 2.0，可以商用。 <sub>⭐ 3.9k · 更新于 2026-12</sub>
- **[DiffRhythm](https://github.com/ASLP-lab/DiffRhythm)** 💤 — 西工大 ASLP 实验室的谛韵：第一个开源的扩散式整首歌生成模型，速度很快；代码和权重都是 Apache 2.0，最低 8 GB 显存（加 --chunked 参数）。 <sub>⭐ 2.4k · 更新于 2025-11</sub>
- **[diffrhythm2](https://github.com/xiaomi-research/diffrhythm2)** 💤 — 谛韵 2：ASLP 实验室和小米合作的下一代，歌词对得更准，歌曲结构更连贯。 <sub>⭐ 128 · 更新于 2025-11</sub>

<a id="cat-instrumental"></a>
## 纯音乐、配乐和实时演奏

没有人声的音乐、短视频配乐、音效，或者跟着你实时演奏。

- **[audiocraft](https://github.com/facebookresearch/audiocraft)** — Meta 的音频生成库，包含 MusicGen 和 AudioGen；注意模型权重是 CC-BY-NC 4.0，不能商用。 <sub>⭐ 24.1k · 更新于 2026-03</sub>
- **[stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools)** — Stability AI 的条件音频生成工具，用来跑和训练 Stable Audio 系列模型，适合音效和短配乐。 <sub>⭐ 3.9k · 更新于 2026-11</sub>
- **[magenta-realtime](https://github.com/magenta/magenta-realtime)** — 谷歌 Magenta 的开放权重实时音乐模型：MRT2 可以用文字、音频片段和 MIDI 实时引导生成，MRT3 给你输入的音轨生成伴奏。 <sub>⭐ 2.3k · 更新于 2026-12</sub>
- **[MusicGPT](https://github.com/gabotechs/MusicGPT)** 💤 — 在本机运行 MusicGen 的小应用，不用装 Python 或机器学习框架，各个平台都能用；目前只支持 MusicGen。 <sub>⭐ 1.5k · 更新于 2025-02</sub>

<a id="cat-apps"></a>
## 装好就能用的应用和界面

不想写代码，就从这里挑一个装上。

- **[ace-step-ui](https://github.com/fspecii/ace-step-ui)** — ACE-Step 1.5 的图形界面，像 Spotify 一样管理和播放生成的歌，全部在本地、免费。 <sub>⭐ 5.4k · 更新于 2026-06</sub>
- **[audio.cpp](https://github.com/0xShug0/audio.cpp)** — C++ 写的本地音频模型推理引擎（基于 ggml），一个运行时跑 100 多种音频模型，不用折腾 Python 环境；支持 Windows、Linux、macOS 以及 NVIDIA、AMD、Apple 芯片和纯 CPU，并列出每个模型能不能商用。 <sub>⭐ 4.9k · 更新于 2026-12</sub>
- **[SongGeneration-Studio](https://github.com/BazedFrog/SongGeneration-Studio)** — 腾讯 AI Lab LeVo（SongGeneration）模型的图形界面：写歌词、选风格就能出带人声的完整歌曲，可以用 Pinokio 一键安装；需要 10 GB 以上显存的 NVIDIA 显卡。 <sub>⭐ 617 · 更新于 2026-01</sub>
- **[Mirli](https://github.com/mirli-ai/soundbox)** — Mirli：本地的 ElevenLabs 加 Suno 替代品，音效、音乐和歌曲、语音合成都在一个应用里，有多轨时间线，Claude Code 等 MCP agent 也能驱动；每个模型都标出能不能商用，查不清的一律按非商用处理。 <sub>⭐ 376 · 更新于 2026-12</sub>
- **[ComfyUI-FL-AceStep-Training](https://github.com/filliptm/ComfyUI-FL-AceStep-Training)** — 在 ComfyUI 里给 ACE-Step 1.5 训练 LoRA 的节点，用你自己的音乐训练出专属风格。 <sub>⭐ 159 · 更新于 2026-04</sub>
- **[HeartMuse](https://github.com/strnad/HeartMuse)** — HeartMuLa 的网页界面，用本地大模型帮你写歌词，生成全部在本机完成。 <sub>⭐ 29 · 更新于 2026-11</sub>

<a id="cat-midi"></a>
## MIDI 和乐谱

生成的是音符而不是音频，可以导进编曲软件继续改。

- **[basic-pitch](https://github.com/spotify/basic-pitch)** 💤 — Spotify 的轻量音频转 MIDI 工具，能识别弯音；可以把生成的歌扒成 MIDI 再改编。 <sub>⭐ 6.3k · 更新于 2025-11</sub>
- **[NotaGen](https://github.com/ElectricAlexis/NotaGen)** 💤 — 用大模型训练方法生成符号音乐（乐谱），重点提升音乐性。 <sub>⭐ 1.3k · 更新于 2025-04</sub>
- **[midi-model](https://github.com/SkyTNT/midi-model)** 💤 — 基于 MIDI 事件的 Transformer 音乐生成模型。 <sub>⭐ 387 · 更新于 2024-12</sub>
- **[Text2midi](https://github.com/AMAAI-Lab/Text2midi)** 💤 — 第一个端到端从文字描述直接生成 MIDI 文件的模型。 <sub>⭐ 187 · 更新于 2025-02</sub>

<a id="cat-post"></a>
## 分轨、母带和歌声

把生成的歌拆开重新混、做响度和母带，或者用自己授权的声库唱歌。

- **[Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui)** — UVR：最常用的人声、伴奏分离图形界面，用神经网络把歌拆成多轨。 <sub>⭐ 28.2k · 更新于 2026-12</sub>
- **[Amphion](https://github.com/open-mmlab/Amphion)** — 音频、音乐和语音生成的研究工具箱，适合想自己训练或改模型的人。 <sub>⭐ 10.4k · 更新于 2026-03</sub>
- **[DiffSinger](https://github.com/MoonInTheRiver/DiffSinger)** — 浙大的 DiffSinger 歌声合成（浅扩散），给定乐谱和歌词合成歌声。 <sub>⭐ 4.9k · 更新于 2026-07</sub>
- **[matchering](https://github.com/sergree/matchering)** — 参考母带处理：给一首你喜欢的参考曲，把你的歌的响度、频响和立体声宽度对齐过去。 <sub>⭐ 2.8k · 更新于 2026-12</sub>
- **[openDAW](https://github.com/andremichelle/openDAW)** — 开源网页版数字音频工作站（DAW），在浏览器里编曲、混音，不用装软件。 <sub>⭐ 2.6k · 更新于 2026-12</sub>
- **[python-audio-separator](https://github.com/nomadkaraoke/python-audio-separator)** — 命令行和 Python 库形式的分轨工具（人声、伴奏等），适合批量处理或写进自己的流程。 <sub>⭐ 1.6k · 更新于 2026-12</sub>

<a id="related"></a>
## 相关合集

- [Curated-Awesome-Lists/awesome-ai-music-generation](https://github.com/Curated-Awesome-Lists/awesome-ai-music-generation) — AI 音乐生成的资源和项目合集。 <sub>⭐ 518</sub>
- [wildminder/awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) — 开源语音合成、声音克隆和音乐生成模型合集。 <sub>⭐ 589</sub>
- [BinWang28/audio-ai-hub](https://github.com/BinWang28/audio-ai-hub) — 音频 AI 研究的论文、开放模型、基准和数据集。 <sub>⭐ 968</sub>
- [yzfly/awesome-music-prompts](https://github.com/yzfly/awesome-music-prompts) — 音乐生成的提示词合集。 <sub>⭐ 54</sub>
- [DU8866-nice/lurescan](https://github.com/DU8866-nice/lurescan) — 下载前检查一个 GitHub 仓库是不是钓鱼诱饵，本清单收录前用它扫过每个仓库（本清单作者的项目）。 <sub>⭐ 1</sub>

<a id="contributing"></a>
## 参与贡献

欢迎推荐项目或纠错：[提交 Issue](https://github.com/DU8866-nice/awesome-local-ai-music/issues/new/choose)，或者修改 [`data/items.yaml`](data/items.yaml) 后提 PR，详见[贡献指南](CONTRIBUTING.md)。README 由脚本生成，请不要直接改它。

清单内容以 [CC0 1.0](LICENSE) 发布。

## Star 趋势

[![Star History Chart](https://api.star-history.com/svg?repos=DU8866-nice/awesome-local-ai-music&type=Date)](https://star-history.com/#DU8866-nice/awesome-local-ai-music&Date)
