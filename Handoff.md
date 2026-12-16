# Handoff — dsh-model-master 适配 DSH 0.3.0

> 日期：2026-12-13
> 状态：三层故障已全部修复，**待用户重启验证最终效果**
> 插件位置：`C:\Users\zuime\.dsh\dsh-model-master`（pnpm link 进 profile，符号链接 `node_modules\dsh-model-master`）

---

## 一、已完成

### 1.1 DSH 0.3.0 升级适配（三层故障，全部修复）

| # | 故障 | 根因 | 修复 | 文件 |
|---|------|------|------|------|
| 1 | 插件拒载 | `engines.dsh: ">=0.2.0 <0.3.0"` 排除运行版 0.3.0-rc.1 | 改为 `">=0.3.0-rc.1"`，peerDependencies 同步 | `package.json` |
| 2 | 桌面端不加载 | DSH 更新时自动把插件加入 `dsh.desktopDeselectedBundles`（取消勾选列表） | 从该数组移除 `"dsh-model-master"` | profile `package.json` |
| 3 | UI 无接管（React 19） | 0.3.0 客户端 React 19，`createRoot` 从 `react-dom` 包根移到 `react-dom/client` 子路径 | 新增 `require('react-dom/client')` → `ReactDOMClient.createRoot(host)` | `client.js` |

### 1.2 验证证据

- Host 侧：`plugin_manager` 显示 `model-master: enabled, fiberPhase: active`；probe 路由注册（401=需认证，路由存在）
- 登记表：`clientModules.graph()` 98 条目含 `dsh-model-master`（诊断 JSON 曾确认）
- 页面侧：诊断标记曾报 `MM:no-createRoot`（修复后已移除诊断代码）
- 语法：`vm.compileFunction` 通过（Electron-as-node）
- 备份：`D:\Programs\_backup\dsh-model-master_React19修复_20261213-132148\`（client.js + index.js + package.json）

### 1.3 早期任务成果（更早会话）

- **字体缩放**：client.js 全部 `font-size: Xpx` 单遍 +1px（正则一次扫描防级联），53 处全部精确 +1
- **全屏模态布局**：`.dmm-backdrop` stretch/padding:0；`.dmm-modal` max-width:none/height:100%/无边框无阴影；`@media (max-width:640px)` 同步紧凑
- **目录迁移**：`D:\dsh-local\dsh-model-master` → `C:\Users\zuime\.dsh\dsh-model-master`，D:/dsh-local 已删，pnpm link 重建
- **skill**：`~/.dsh/skills/fix-dsh-model-master-client/SKILL.md`（含大版本更新排查章节），已归档 `G:\SYSTEM\skill\fix-dsh-model-master-client\` + `.skill`

---

## 二、卡住的问题 / 待验证

1. **最终效果未确认**：React 19 修复后用户尚未重启验证。若点芯片仍弹原生下拉，需查 DevTools console（用户按 Ctrl+Shift+I 手动开——agent 浏览器通道被安全策略挡住，无法代开）
2. **EffortFX 模块**：独立 IIFE，只注册 slot 不 createRoot，理论上不受 React 19 影响；但若后续报错，检查其内部是否还有其他 React 18 API
3. **`desktopDeselectedBundles` 里还有一批插件被误取消**：dsh-m、dsh-ops、dsh-our-free-model、dsh-notify-me、dsh-purge-community、github-explore、dsh-context、dsh-global-rules 等——用户若发现其它插件"启用无效果"，同法移除即可（**未处理，等用户指令**）

---

## 三、下一步计划

1. 用户重启 DSH → 点模型芯片 → 确认弹出 Model Master 大面板（预期：成功）
2. 若失败：让用户开 DevTools console 截图/复述红色错误（尤其含 `dsh-model-master` 或 `createRoot` 的）
3. 成功后：更新 skill `fix-dsh-model-master-client`——补 React 19 修复章节（`require('react-dom/client')` 写法 + 三层故障清单），重新归档到 `G:\SYSTEM\skill\`（目录副本 + `.skill` 包）
4. 可选：把 `desktopDeselectedBundles` 其余被误取消的插件一并移除（先问用户）
5. 清理：`C:\Users\zuime\Desktop\fix-dsh-model-master-client\` 是旧路径副本，可删

---

## 四、踩过的坑（经验沉淀）

### 4.1 DSH 大版本更新后插件"启用无效果"三层故障清单

1. **`engines.dsh` 拒载**：运行版超出声明范围 → DSH 跳过 bundle（日志：`skipping profile bundle ... incompatible-version`）。查法：`cordis_inspect` getVersion vs package.json engines.dsh
2. **`desktopDeselectedBundles`**：更新时自动把不兼容插件加入取消勾选列表——**界面显示"已启用"但桌面端不加载**。查法：profile package.json 里 bundles 与 desktopDeselectedBundles 双重检查
3. **React 19 API 迁移**：`react-dom` 包根不再导出 createRoot（只剩 createPortal/flushSync 等），createRoot/hydrateRoot 移到 `react-dom/client`。正确写法：`require('react-dom/client')`（参照 0.3.0 下正常工作的 dsh-better-sidebar）

### 4.2 诊断方法论（本会话验证有效）

- **Host 侧证据**：`plugin_manager list_plugins`（enabled/active）+ clientModules 登记表（写 JSON 诊断文件）
- **页面侧证据**：client.js 里注入往 `document.body` 写固定 div 的诊断函数（黑底绿字 monospace），重启后 OCR 读标记——**绕过无法访问页面 console 的限制**
- **对照法**：新 API 写法不确定 → 搜全机已装插件里正常工作的同类 → 抄其 require 写法

### 4.3 环境限制

- agent 浏览器不能访问 DSH host 页面（安全策略），host 窗口键盘输入被拒，/plugins HTTP 全 404（认证）→ 页面 console 只能靠用户手动 DevTools
- 模型不支持图像输入 → 截图只能 OCR
- PowerShell 5.1：读 UTF-8 JSON 必须 `[System.IO.File]::ReadAllText(path, [System.Text.Encoding]::UTF8)`；`Start-Process` 无 `-Environment`；Electron 语法检查用 `ELECTRON_RUN_AS_NODE=1` + `vm.compileFunction`（index.js 是 ESM，`--check` 报 import 错是正常）

### 4.4 早期坑（字体/布局任务）

- 批量替换 CSS 值**必须单遍正则**（多轮 replace_all 会级联：10→11→12）
- link: 符号链接包在 pnpm reinstall 后保留，但 DSH 更新可能重新解析依赖 → 改完要验证符号链接还在
