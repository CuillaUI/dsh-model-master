# Third-Party Notices

本文件按 MIT 许可的署名要求，列出本仓库中包含的第三方代码、其版权归属与许可条款。
适用于 npm 发布包、发行 tarball 与源码仓库。

## 原作者与 fork 声明

本项目最初由 **NEETnina** 创建并维护（[github.com/NEETnina/dsh-model-master](https://github.com/NEETnina/dsh-model-master)）。
**CuillaUI** 在此基础上进行了 fork 并大幅改造界面（详见下方「fork 改造记录」）。
原始代码的版权仍归 NEETnina 与原 contributors 所有；fork 改造部分的版权归 CuillaUI 所有。

## 组件清单

| 组件                       | 位置                    | 许可 | 版权                          |
| -------------------------- | ----------------------- | ---- | ----------------------------- |
| 推理档位滑条（`EffortFX`） | `client.js`             | MIT  | 见下方版权声明                |
| 本项目的其余代码           | `client.js`、`index.js` | MIT  | dsh-model-master Contributors |

## 推理档位滑条（`EffortFX`）

`client.js` 中的 `EffortFX` 模块由以下项目移植而来：

| 次序     | 项目                                                                                | 许可 |
| -------- | ----------------------------------------------------------------------------------- | ---- |
| 直接来源 | `dsh-better-panel` — https://github.com/Bai-2008/dsh-better-panel                   | MIT  |
| 上游     | `dsh-codex-effort-slider` — https://github.com/Microqian2th/dsh-codex-effort-slider | MIT  |

### 涵盖范围

该模块在 `client.js` 中以 IIFE 形式定义，包含：

- 轨道 / 旋钮几何（`TRACK_HEIGHT`、`KNOB_SIZE`、`knobOffsetOf`）
- 位置到颜色的映射（`fillColorFor`、`fillBackgroundFor`、`valueColorFor`、`energyFor`）
- 星尘粒子（`starHash01`、`starDurationFor`、`starDelayFor`、`starLayerOpacityFor` 及相关 CSS）
- 推理档位字典与解析（`LV`、`tiers`、`resolveModel`、`tiersForModel`）
- 禁用态渲染投影、`focusNoScroll`、`setView` 的滚动稳定化
- 官方菜单 DOM 桥（`findEffortRow`、`decorateMenu`、`createMenuBridge` 等）

### 版权声明

```
Copyright (c) 2026 dsh-codex-effort-slider contributors
Copyright (c) 2026 better-dsh-codex-effort-slider contributors
```

上述两行已并入本仓库根目录的 [LICENSE](./LICENSE)。

## 相对上游的修改

以下变更由本项目完成，非上游内容：

- 轨道 / 旋钮尺寸与对比度调整；对 DSH 全局超椭圆（superellipse）圆角显式 opt-out
- 拖动交互改为按档位步进，写回改为停顿去抖
- 移除上游的三处只读注记（档位徽标、provider 归属、API 取值）
- `prefers-reduced-motion` 下将粒子放缓而非冻结
- 上游的自建浮层（picker）分支已移除；本项目中滑条为唯一接线路径
  （`ENABLE_OFFICIAL_MENU_SLIDER` 恒为 `true`）

## 版本对应

上游公开版本线为 `1.0.0` → `1.1.0` → `1.2.0` → `1.3.0` … `1.3.10` → `2.0.0`。
本模块的移植内容与其中如下版本对应：

| 上游版本 | 对应内容                                                                                         |
| -------- | ------------------------------------------------------------------------------------------------ |
| `1.1.0`  | 球大于轨道（`TRACK_HEIGHT=20`、`KNOB_SIZE=28`）；超椭圆 opt-out；`COMMIT_SETTLE_MS=260` 停顿去抖 |
| `1.2.0`  | `LV` 档位字典、`tiers()` 校验、`resolveModel()` 三级检测；禁用态渲染投影；`setView` 滚动稳定化   |
| `1.3.7`  | 插件级 `inject` 补入 `remote` / `remote.session`                                                 |

> 注：源码内早期注释曾标注为「`dsh-better-panel` v3.1」。该版本号在上游公开版本线中不存在，
> 已更正为不标注具体版本号；上表为可核对的对应关系。

## fork 改造记录（CuillaUI fork）

以下改造由 CuillaUI 在 NEETnina 原版基础上完成，版本线 1.1.4 → 1.3.3：

### 界面皮肤（1.1.4）

整套 `STYLES` CSS 从原版 zinc 灰阶 + 天蓝配色，改为 ViNote 2.0 的
「Porcelain & Prism」设计语言：冷瓷白画布（`#f4f5f7` / 纯白模态 `#ffffff`）、
石墨墨色（`#171a21`）、钴蓝品牌色（`#2f5fe3` / 夜 `#7095ff`）、棱镜光谱
（顶部 2px 光谱线 + 选中标签光谱下划线 `--dmm-spectrum`）、色相系统
（榜单琥珀 / 推理对话紫 / 警告琥珀 / 成功绿红）、白瓷卡 + 双层柔影、
弹簧按钮物理（`cubic-bezier(0.34,1.56,0.64,1)`）、圆角体系（8–13px）。
全部 103 个 `.dmm-*` 类名与 DOM 结构零变更。

### 列表动态化（1.1.5）

模型卡片弹簧悬浮（`translateY(-2px)` 过冲回弹）、`dmmCardIn` 交错入场
（`nth-child` 递增 40ms）、选中态弹簧过渡、高亮态聚光环、榜单行同款弹簧 +
入场、标签条弹簧过渡、内容区子元素交错入场。`prefers-reduced-motion` 下禁用。

### 模态顶部让出原生标题栏（1.1.6–1.2.6）

DSH 桌面端 `titleBarStyle: hidden` 模式下原生最小化/最大化/关闭按钮叠在
网页上。`.dmm-backdrop` 加 `padding-top: var(--dmm-titlebar-h, 42px)` 让出
空间；`.dmm-backdrop::before` 同色帽檐盖住缝隙（浅色纯白 / 深色 `#0e1014`），
缝隙不再露出深色遮罩。模态顶部移除阴影（底色纯白匹配原生标题栏）。

### 头部精简（1.2.0）

移除头部 logo 图标（内联 SVG）与作者致谢块（B 站头像 + GitHub 点星按钮），
清理 `AUTHOR_AVATAR` / `AUTHOR_BILI_URL` / `AUTHOR_REPO_URL` 常量及
`.dmm-author` / `.dmm-star-btn` / `.dmm-header-icon` 死 CSS 规则。

### 按钮风格统一（1.2.1–1.2.2）

标签条前进/后退按钮从反相浮片改为跟随主题同色（浅=白、深=墨），删除浅色
主题硬编码覆盖块。TOP100 按钮从琥珀色改为与检查更新同款低调次级样式
（透明底 + 主题灰描边 + 灰文字），删除浅色主题琥珀覆盖死代码。

### 页脚版本号（1.2.3）

页脚在「选用模型」与「关闭」之间显示版本号 `v1.2.3`（`PLUGIN_VERSION`
常量，与 `package.json` 的 `version` 同步维护）。

### 右键隐藏模型/分组（1.3.0）

右键模型卡片弹出上下文菜单隐藏/恢复单个模型；右键分组标签弹出上下文菜单
隐藏/恢复整个分组。隐藏列表通过 `localStorage` 持久化
（`dsh_model_master_hidden_models` / `dsh_model_master_hidden_groups`）。
菜单用 `createPortal(Fragment(backdrop+modal, contextMenu), document.body)`
逃出模态的 transform/overflow 嵌套。

### 测速不通模型折叠（1.3.1）

测速失败（`success === false`，含超时/不可达/403/无密钥/空响应）的模型
默认折叠隐藏，列表上方显示折叠横幅「测速不通的模型已折叠 · 显示 N 个不通
模型」，点击可展开/折叠。

### 右键菜单修复（1.3.2–1.3.3）

1.3.2：菜单从模态内部移到 Fragment 内独立 portal，逃出 transform/overflow
嵌套。1.3.3：删除关闭 effect 里的 `contextmenu` 监听（它会跟打开事件冲突，
后者覆盖前者导致菜单永远 null），只保留 `mousedown`。

## 许可正文

两个上游项目均以 MIT 许可发布，其许可全文与本仓库 [LICENSE](./LICENSE) 一致。
再分发本仓库或其实质部分时，须保留 [LICENSE](./LICENSE) 中的全部版权声明。
