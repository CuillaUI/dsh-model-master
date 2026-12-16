---
display_name: 模型选择大师
display_name_en: Model Master
description_zh: 把 DSH 的模型下拉列表接管为可搜索、可测速、可对标全球榜单的 Spotlight 大面板。
description_en: Turns DSH's model dropdown into a searchable Spotlight panel with speed probes and a live leaderboard.
author: CuillaUI
homepage: cuillaui.github.io
---

# dsh-model-master · Model Master

[中文](README.md) | English

A Spotlight-style model switcher for **DeepSeek Harness (DSH)**. It keeps DSH's native model button and menu, and seamlessly takes over the moment the small dropdown would appear — replacing it with a centered, searchable panel.

## Features

- Real streaming speed probes (TTFT in ms, TPS in tok/s) using DSH's native LLM runtime — failures are shown honestly, never fabricated.
- Native provider grouping with smooth-scrolling tabs.
- Smart "optimal node" recommendation scoped to the active group.
- Live global leaderboard (up to 100 scored models) built from published benchmark data; clicking a row searches local channels.
- 15-language UI, dual Dark/Light themes.
- Inline reasoning-effort switching with subtle slide/flash effects.

> Fork notice: originally created by [NEETnina](https://github.com/NEETnina/dsh-model-master). This fork by [CuillaUI](https://github.com/CuillaUI) adds the ViNote 2.0 visual language, right-click hide/restore of models and groups, and failed-probe folding. Both are MIT licensed. See [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md).

## License

MIT
