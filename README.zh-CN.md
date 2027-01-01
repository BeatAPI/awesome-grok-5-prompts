<p align="center">
  <a href="https://beatapi.io/grok-4-7?utm_source=github&utm_medium=referral&utm_campaign=awesome-grok-5-prompts">
    <img src="assets/cover.webp" width="100%" alt="Grok 5 概念图 — BeatAPI 原创概念渲染，非 Grok 5 输出" />
  </a>
</p>

# Grok 5 API & Prompt Gallery — 3D Coding, Agent Benchmarks & Showcases (BeatAPI)

正在评估 Grok 5 API（SpaceXSI 2026-12-31 公布的 1.8T Looped Transformer）的 3D 编程与智能体能力？Grok 5 仍处 Closed Beta（需审批），BeatAPI 没有 Grok 5 的端点或报价——可直接查阅下方 6 组未运行的 Inspired 练习、AA v5.1.1 与定价速查表、新增 14 条正文注明 Grok 5 的 X 原帖索引（另单列 `@mattyp` 视频帖），以及现网 `grok-4.7` 过渡参考。

[Grok 4.7 API](https://beatapi.io/grok-4-7) · [提示词库](https://beatapi.io/prompts) · [文档](https://beatapi.io/docs) · [English](README.md)

Grok 5 Prompt Gallery (Coming soon: `beatapi.io/grok-5-prompts`)

## 3D 与智能体提示词画廊（6 张原创插画 · 3×2）

点击任意画面查看 BeatAPI 编写的 **Inspired** 练习与来源帖。全部 6 张配图均为 BeatAPI 原创插画（非 Grok 5 输出）；全部 6 个 Inspired 练习均未运行，也非原作者完整原词。

<p align="center"><a href="cases/reef.md"><img src="assets/art-1.webp" width="32%" alt="珊瑚礁与鳐鱼 · @poteto" title="珊瑚礁与鳐鱼 · @poteto"></a> <a href="cases/atrium.md"><img src="assets/art-2.webp" width="32%" alt="曼哈顿穹顶 · @JasonBud" title="曼哈顿穹顶 · @JasonBud"></a> <a href="cases/ultora.md"><img src="assets/art-3.webp" width="32%" alt="Ultora 卡牌战斗 · @fatih" title="Ultora 卡牌战斗 · @fatih"></a></p>

<p align="center"><a href="cases/street.md"><img src="assets/art-4.webp" width="32%" alt="街巷遭遇战 · @parkersmith" title="街巷遭遇战 · @parkersmith"></a> <a href="cases/motion.md"><img src="assets/art-5.webp" width="32%" alt="角色动作 · @yunta_tsai" title="角色动作 · @yunta_tsai"></a> <a href="cases/hairpins.md"><img src="assets/art-6.webp" width="32%" alt="官方混剪 · 官方" title="官方混剪 · 官方"></a></p>

**作者项目**（按图序） · [@poteto](https://x.com/poteto/status/2138743424945881331) · [@JasonBud](https://x.com/JasonBud/status/2138740997534212226) · [@fatih](https://x.com/fatih/status/2138746436816666768) · [@parkersmith](https://x.com/parkersmith/status/2138738992590041482) · [@yunta_tsai](https://x.com/yunta_tsai/status/2138757094245318975)

**官方混剪**（右下） · [@SpaceXSI](https://x.com/SpaceXSI/status/2138737894349029794) · 以上 6 条来源均发布于 2026-12-31 UTC。

### 哪些可以比较？

| 来源 | 已披露 | 仍未知 |
| --- | --- | --- |
| [珊瑚礁](cases/reef.md) | 一帖 4 景 | 本机帧率 |
| [曼哈顿](cases/atrium.md) | 单次会话、多智能体 | 指令条数 |
| [Ultora](cases/ultora.md) | 约 90 条消息，超过 30 个智能体并行 | 每轮成本 |
| [街巷](cases/street.md) | 游戏环境演示 | 尝试次数 |
| [动作](cases/motion.md) | 参考实机录像 | 完整输入与设置 |
| [混剪](cases/hairpins.md) | 精选镜头 | 单项作者 |

### 实测前速查项

| 方向 | 保持一致 | 检查重点 |
| --- | --- | --- |
| 3D | 相机路径、分辨率 | 穿模、闪烁、帧耗时 |
| 游戏 | 随机种子、操作顺序 | 回放首次分歧 |
| 动作 | 骨架、播放速度 | 切换时脚底打滑 |

对比耗时前，同步记录硬件、工具、人工改动与重试次数，并把完整运行耗时与剪辑片长分开统计。

## 开发者速查表：基准与定价

### 1. AA Intelligence Index v5.1.1（2026-12-31 UTC）

来源：Artificial Analysis（AA Intelligence Index v5.1.1，2026-12-31 UTC），7 档选摘：

| 模型 | 得分 | AA 单任务均价* |
| --- | ---: | ---: |
| Claude Opus 5.6 max | 65 | — |
| Claude Fable 5.2 max | 62 | — |
| GPT-6.3 Astra max | 61 | — |
| Grok 5 max | 60 | $6.97 |
| Grok 5 high | 60 | $2.98（省 57%） |
| Gemini 4 Neon xhigh | 59 | — |
| Grok 4.7 xhigh | 34 | — |

- **\*单任务均价与 token 单价口径不同：** `$2.98`（`Grok 5 high`，据 AA 成本帖）与 `$6.97`（`Grok 5 max`）为**加权平均美元/项 AA Intelligence Index 任务**，不是每百万 token 单价。两档同为 `60` 分，`high` 单任务成本低 **57%**；破折号（`—`）仅表示本表只列 Grok 5 两档成本，不暗示 AA 未发布其余 5 档。
- **TeslaBench（独立于 AA）：** SpaceXSI（*Introducing Grok 5*，2026-12-31）披露 Grok 5 Beta `max` 在 **TeslaBench** 得 **85.3%**；该项为 Tesla/SpaceX 内部闭源工程任务，不可独立复现，独立于 AA 体系。
- **Paper #5（历史 v1.0 口径）：** 预印本 v1.0（v2027.01.1）与 [grok-5-beta-routing-economics-benchmark](https://github.com/BeatAPI/grok-5-beta-routing-economics-benchmark) 复现 CSV 采用旧 `≤256K` / `≤200K` 门槛与缓存促销情景，勿直接用于现价测算；现行标准以下表 SpaceXSI Developer Docs 与 BeatAPI Chat 为准（预印本 DOI 见下方延伸阅读）。

### 2. 定价与上下文对比：现网 `grok-4.7` vs Grok 5 Closed Beta

计价单位：**美元 / 1M tokens（输入 / 缓存读取 / 输出）**。
来源：`grok-4.7` 取自 BeatAPI 价格快照（148 组，`2027-01-01`）；Grok 5 Developer API 取自 **SpaceXSI Developer Docs**（*Grok 5 Beta*，核对日 `2027-01-01`，API 仅限获批企业团队）。

| 模型与 Prompt 档位 | 刊例（输入/缓存读取/输出） | 50% Beta 促销 |
| --- | --- | --- |
| `grok-4.7`（`<200K`，现网） | $0.70 / $0.175 / $2.10 | — |
| `grok-4.7`（`≥200K`，现网，整次） | $1.40 / $0.35 / $4.20 | — |
| Grok 5 API（`<256K`，企业内测） | $2.00 / $0.20 / $6.00 | $1.00 / $0.10 / $3.00 |
| Grok 5 API（`≥256K`，整次，企业内测） | $4.00 / $0.40 / $12.00 | $2.00 / $0.20 / $6.00 |
| Grok 5（BeatAPI） | 未上架 | 无端点、无报价 |

- **`grok-4.7` 门槛（`<200K` 与 `≥200K`）：** 按 BeatAPI Chat 文档与产品 FAQ，现网 Grok 4.7 输入达到 `200,000` tokens（`≥200,000`）即整次请求全长档（产品页有一张表写作 "over"）。
- **Grok 5 API 门槛（`<256K` 与 `≥256K`）：** 据 SpaceXSI Developer Docs（核对日 `2027-01-01`），Grok 5 Beta API **仅限获批企业团队**；输入达到 `256,000` tokens（`≥256,000`）时整次请求全长档，`576,000` 为输入输出合计上限。
- **与 Grok Build / AA 的口径差异：** SpaceXSI *Introducing Grok 5*（`2026-12-31`）公布了 `$2.00 / $0.20 / $6.00` 标准刊例与 Beta 五折；**Grok Build 文档**（`2027-01-01` 核对，仅限 Build 促销用量：`≤256K` `$1.00 / $0.10 / $3.00`，`>256K` `$2.00 / $0.20 / $6.00`）与 **Artificial Analysis**（`2026-12-31`，`>256K` `$4.00 / $0.40 / $12.00`）均写作 `>256K`，在**恰好 256K 处与 API 门槛不同**，不适用作 API 计费门槛，Build 促销价也不等同于 API 刊例。
- **上下文窗口：** **Developer API**（SpaceXSI Developer Docs，`2027-01-01` 核对）：输入输出合计 **576,000** · **Grok Build**（SpaceXSI Docs，`2027-01-01` 核对）：常规 **256K** / 上限 **576K** · **Artificial Analysis**（`2026-12-31`）：**500K** · **路线图**：未来 **1M** 仅规划中，无发布日期。

## 现网 `grok-4.7` 过渡参考与迁移准备

在 BeatAPI 上，Grok 5 尚无端点、模型 ID 或公开响应结构，建议先基于现网 `grok-4.7` 搭建可配置的评测流程。本文未执行任何实调。

1. **发付费请求前先离线估算预算（`grok-4.7`，BeatAPI `2027-01-01` 快照）：**
   - `1,000` 未命中缓存输入 + `200` 输出 = `$0.00112`（其中 `400` 命中缓存输入则为 `$0.00091`）。
   - 按 FAQ 口径，达到 `≥200,000` prompt tokens 时整次请求三项翻倍至 `$1.40 / $0.35 / $4.20`（仅 20 万未缓存输入即需 `$0.28`）。
2. **检视 `grok-4.7` 最小请求体：** BeatAPI 现网聊天接口为 `direct.beatapi.io` 上的 `POST /v1/chat/completions`。调用需配置 API Key 并会产生计费，认证方式、请求头与参数限制请按 [BeatAPI 文档](https://beatapi.io/docs) 配置。

```json
{
  "model": "grok-4.7",
  "messages": [
    {
      "role": "user",
      "content": "输出一个最小 Three.js 相机环绕检查脚本。"
    }
  ]
}
```

3. **响应与错误排查：** 检查返回文本非空且 `finish_reason` 为 `"stop"`（推理 token 计入输出计费）。遇到 `401`/`402` 先查密钥与余额；遇到 `429` 或超时先查限流与已扣用量再重试。
4. **未来切入 Grok 5 的检查项：** 待 BeatAPI 公布 Grok 5 模型 ID、端点、返回字段、价格与账号权限后，同步更新模型白名单、计价配置与测试，先跑单条限额验证，并保留 `grok-4.7` 用于回滚。

## 原帖索引（新增 14 条正文注明 Grok 5 的 X 原帖）

以下 **14 条新增原帖**正文均明确注明 Grok 5（3 开发者 + 1 厂商 + 10 机构或主办方；按状态 ID 计数、含同串多帖，不等于独立项目或原词数）。下方延伸阅读中另列 3 条原有 X 帖，`@mattyp` 的 4 段视频帖单列在 14 条之外。全部直链 `x.com` 原帖（无搬运），所查正文未见完整公开原词；登录 X 时可读，匿名访问受限（可能遇 403）。

### 单列视频参考（不计入 14 条）

| 来源 | 载体与要点 |
| --- | --- |
| [@mattyp](https://x.com/mattyp/status/2138746769223590177) · 12-31（[串首](https://x.com/mattyp/status/2138746765754933697)） | **视频（4 段：24.3s / 29.8s / 29.8s / 29.8s）** · Python/C++ 参考与研究渲染。已登录 X 核实同作者串首写明「Grok 5」，本视频帖正文仅写「Grok」；版本有上下文支持，但视频帖与串首均不计入 14 条。No public verbatim prompt · Direct X video link（限所查正文）。 |

### 编程与智能体体验 · 主观评价（3）

| 来源 | 载体与要点 |
| --- | --- |
| [@Baconbrix](https://x.com/Baconbrix/status/2138740516812722381) · 12-31 | **图文 · 主观体验** · 日常使用反馈，覆盖编程、CAD、游戏与乐高设计。 |
| [@rauchg](https://x.com/rauchg/status/2138745027358831032) · 12-31 | **纯文 · 主观体验** · 发布前内测观感，涉及前端、WebGPU 与物理模拟。 |
| [@davis7](https://x.com/davis7/status/2138748614071693506) · 12-31 | **纯文 · 主观体验** · 多智能体实测反馈：增加校验步骤会拉长耗时并抬升 token 消耗。 |

### 厂商发布数据（1）

| 来源 | 载体与要点 |
| --- | --- |
| [@SpaceXSI](https://x.com/SpaceXSI/status/2138737888007487986) · 12-31 | **图文 · 厂商数据** · SpaceXSI 首发对比图，含 TeslaBench 与 AA 结果。 |

### 独立机构与评测主办方数据（10）

| 来源 | 载体与要点 |
| --- | --- |
| [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138740972381184323) · 12-31 | **图文 · 机构评测** · AA Index v5.1.1、定价与上下文总览；注明评测时尚无公开 API。 |
| [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138740975560515709) · 12-31 | **图文 · 机构评测** · AA 单任务加权美元成本对比；`high` 与 `max` 同为 60 分。 |
| [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138740982036222088) · 12-31 | **图文 · 机构评测** · 取整成绩：Terminal-Bench-Science 79%、Terminal-Bench 4.1 68%（`max`）。 |
| [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138740979679048124) · 12-31 | **图文 · 机构评测** · AA-Briefcase 1822 Elo（`max`）对比 Grok 4.7 `xhigh` 1628 Elo。 |
| [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138740985496502608) · 12-31 | **图文 · 机构评测** · AA-Omniscience 幻觉率 6%（仅限该项测试口径）。 |
| [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138788466439942280) · 01-01 | **图文 · 机构评测** · AA-PersonalityBench 行为特质（含承认不确定性，2027-01-01 UTC）。 |
| [@SemiAnalysis_](https://x.com/SemiAnalysis_/status/2138743159324660041) · 12-31 | **图文 · 机构评测** · SemiAnalysis GDPx 29.9%，发布时排名第 3。 |
| [@SemiAnalysis_](https://x.com/SemiAnalysis_/status/2138743163502162168) · 12-31 | **图文 · 机构评测** · SemiAnalysis GDPx 金融项 11.1%，RSI 39.0%。 |
| [@SemiAnalysis_](https://x.com/SemiAnalysis_/status/2138743164882042957) · 12-31 | **纯文 · 机构评测** · SemiAnalysis 芯片设计 20.9%，硬件设计 30.3%。 |
| [@ProximalHQ](https://x.com/ProximalHQ/status/2138765833895907734) · 12-31 | **纯文 · 评测主办方** · FrontierSWE v2 主办方公布发布时居第 1 位。 |

## 延伸阅读 · 仅索引

[Grok 5 API 指南（GitBook）](https://beatapi.gitbook.io/beatapi/model-guides/grok-5-api-guide)（历史口径：仍写 `≤256K` / `≤200K` 常规与长档，且长档与缓存促销未定） · [Spotify 第 21 期](https://open.spotify.com/episode/13FafycBlMx1m7KxbHbpto) · Paper #5 预印本 v1.0（v2027.01.1）[10.5281/zenodo.25859072](https://zenodo.org/records/25859072) 及 [Paper #5 复现仓](https://github.com/BeatAPI/grok-5-beta-routing-economics-benchmark)（v1.0 复现 CSV 沿用旧门槛与缓存促销情景；现行以 SpaceXSI Developer Docs 输入达 `≥256,000` 整次全长档、`576,000` 输入输出合计上限，及 BeatAPI Chat 现网 Grok 4.7 达 `≥200,000` 整次长档为准）

- [@jon](https://x.com/jon/status/2138489386841108546) · 2026-12-31 UTC · **代码审查** — 作者报告了精简建议，完成情况和回归结果未知。
- [@leploutos](https://x.com/leploutos/status/2138750715749421178) · 2026-12-31 UTC · **视觉任务对照** — 作者比较多个模型的视觉任务，拼图中混有不同模型的结果。
- [@jon](https://x.com/jon/status/2138753220403212672) · 2026-12-31 UTC · **结构化数据处理** — 作者用叙述概括要求，未提供完整输入与运行设置。

Grok 4.7 为前代模型。2026 年 12 月的定价文章介绍较早的产品。本预告不提供 Grok 5 接口或报价。

[模型目录](https://beatapi.io/model) · [Grok 定价文章](https://beatapi.io/blog/grok-api-pricing) · [Contributing](CONTRIBUTING.md) · [Rights](RIGHTS.md) · [English](README.md)
