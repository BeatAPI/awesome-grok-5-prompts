![Grok 5 · BeatAPI 原创示意图](assets/cover.webp)

# Grok 5 提示词

[Grok 4.7 API](https://beatapi.io/grok-4-7) · [提示词库](https://beatapi.io/prompts) · [文档](https://beatapi.io/docs) · [English](README.md)

**受限 Beta** · 点图看 Inspired 练习和来源。全部配图均为原创示意图，未展示 Grok 输出，未通过 BeatAPI 实调。

<p align="center"><a href="cases/reef.md"><img src="assets/art-1.webp" width="32%" alt="珊瑚礁与鳐鱼 · @poteto" title="珊瑚礁与鳐鱼 · @poteto"></a> <a href="cases/atrium.md"><img src="assets/art-2.webp" width="32%" alt="曼哈顿穹顶 · @JasonBud" title="曼哈顿穹顶 · @JasonBud"></a> <a href="cases/ultora.md"><img src="assets/art-3.webp" width="32%" alt="Ultora 卡牌战斗 · @fatih" title="Ultora 卡牌战斗 · @fatih"></a></p>

<p align="center"><a href="cases/street.md"><img src="assets/art-4.webp" width="32%" alt="街巷遭遇战 · @parkersmith" title="街巷遭遇战 · @parkersmith"></a> <a href="cases/motion.md"><img src="assets/art-5.webp" width="32%" alt="角色动作 · @yunta_tsai" title="角色动作 · @yunta_tsai"></a> <a href="cases/hairpins.md"><img src="assets/art-6.webp" width="32%" alt="官方混剪 · 官方" title="官方混剪 · 官方"></a></p>

Grok 5 Prompt Gallery (Coming soon: `beatapi.io/grok-5-prompts`)

**作者项目**（按图序） · [@poteto](https://x.com/poteto/status/2138743424945881331) · [@JasonBud](https://x.com/JasonBud/status/2138740997534212226) · [@fatih](https://x.com/fatih/status/2138746436816666768) · [@parkersmith](https://x.com/parkersmith/status/2138738992590041482) · [@yunta_tsai](https://x.com/yunta_tsai/status/2138757094245318975)

**官方混剪**（右下） · [@SpaceXSI](https://x.com/SpaceXSI/status/2138737894349029794) · 以上来源均发布于 2026 年 12 月 31 日（UTC）。

**Inspired** 表示 BeatAPI 根据主题另写的练习，尚未实测。来源帖描述了项目，未提供完整原词。

## 哪些可以比较？

| 来源 | 已披露 | 仍未知 |
| --- | --- | --- |
| [珊瑚礁](cases/reef.md) | 一帖四景 | 本机帧率 |
| [曼哈顿](cases/atrium.md) | 单次会话，多智能体 | 指令条数 |
| [Ultora](cases/ultora.md) | 约 90 条消息，超过 30 个智能体并行 | 每轮成本 |
| [街巷](cases/street.md) | 游戏环境演示 | 尝试次数 |
| [动作](cases/motion.md) | 参考实机录像 | 完整输入与设置 |
| [混剪](cases/hairpins.md) | 精选镜头 | 单项作者 |

## 测试速查

| 方向 | 保持一致 | 检查 |
| --- | --- | --- |
| 3D | 相机路径、分辨率 | 穿模、闪烁、帧耗时 |
| 游戏 | 随机种子、操作顺序 | 回放首次分歧 |
| 动作 | 骨架、播放速度 | 切换时脚底打滑 |

比较耗时前，先记录硬件、工具、人工修改和重试次数。分别记录完整运行耗时与演示片长。

## 延伸阅读 · 仅索引

[Grok 5 API 指南（GitBook）](https://beatapi.gitbook.io/beatapi/model-guides/grok-5-api-guide) · [Spotify 第 21 期](https://open.spotify.com/episode/13FafycBlMx1m7KxbHbpto)

- [@jon](https://x.com/jon/status/2138489386841108546) · 2026-12-31 UTC · **代码审查** — 作者报告了精简建议，完成情况和回归结果未知。
- [@leploutos](https://x.com/leploutos/status/2138750715749421178) · 2026-12-31 UTC · **视觉任务对照** — 作者比较多个模型的视觉任务，拼图中混有不同模型的结果。
- [@jon](https://x.com/jon/status/2138753220403212672) · 2026-12-31 UTC · **结构化数据处理** — 作者用叙述概括要求，未提供完整输入与运行设置。

Grok 4.7 为前代模型。2026 年 12 月的定价文章介绍较早的产品。本预告不提供 Grok 5 接口或报价。

[模型目录](https://beatapi.io/model) · [Grok 定价文章](https://beatapi.io/blog/grok-api-pricing) · [Contributing](CONTRIBUTING.md) · [Rights](RIGHTS.md)
