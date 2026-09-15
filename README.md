# Translate for Zotero — Thinking level 构建（DeepSeek Flash 等混合推理模型）

非官方构建：官方 [windingwind/zotero-pdf-translate](https://github.com/windingwind/zotero-pdf-translate) 源码 + 未合并 PR [#1467](https://github.com/windingwind/zotero-pdf-translate/pull/1467)（*feat: add thinking level option for LLM translation services*）。

> 用途：DeepSeek V4、GLM 5、Kimi K2.5+ 这类"默认开思考"的模型，翻译时会白跑一遍推理（多花 0.2–4 秒、几百推理 token）。该 PR 在 GPT/Claude/Gemini 服务配置里加了一个 **思考等级** 下拉（default / off / low / medium / high），`off` 即让 API 直接给译文。

## 文件

| 文件 | 说明 |
|---|---|
| `dist/translate-for-zotero-2.4.7.2-thinking-level.xpi` | **推荐**：2.4.7 + PR #1467 + 弹窗字号滑杆 |
| `dist/translate-for-zotero-2.4.7-thinking-level.xpi` | 上一版（2.4.7 + PR #1467，无本地改动） |
| `source-d85e65b.tar.gz` | 上游源码快照（PR head 提交，便于复现/审查） |
| `patches/0001-popup-fontsize.patch` | 本仓库唯一的本地改动（选中弹窗字号控件），`git apply` 到上面的快照即可复现 2.4.7.1 |
| `SHA256SUMS.txt` | 校验和 |
| `LICENSE` | GNU AGPL-3.0（上游许可） |

## 溯源

| 项 | 值 |
|---|---|
| 上游版本 | 2.4.7（打上本地补丁后 manifest 版本为 `2.4.7.2`，便于 Zotero 识别为升级） |
| 源码提交 | `ouyangjiahong26/zotero-pdf-translate` @ `d85e65b`（= PR #1467 head；PR 作者的实测正是此提交） |
| 基线 | `windingwind/zotero-pdf-translate` @ `c9de29d` |
| 构建 | 2026-09-15，`npm install && npm run build`（Node 24.16 + zotero-plugin-scaffold 0.8.2）；源码 = `source-d85e65b.tar.gz` 解开后 `git apply patches/0001-popup-fontsize.patch` |
| 代码改动 | `patches/0001-popup-fontsize.patch`：`src/modules/popup.ts` +170、3 个 locale 各 +3、`typings/i10n.d.ts` +3（构建自动生成）、`package.json` 版本号 1 处（共 +183/−1），不改翻译请求/服务层 |
| 兼容 | Zotero `7.9.9 – 10.9.9`（manifest）；在 Zotero 9.0.6 上实测加载正常 |
| XPI sha256 | 见 `SHA256SUMS.txt` |

`dist/translate-for-zotero-2.4.7-thinking-level.xpi` 那一版无本地改动，逐字节等于该提交的构建产物；`2.4.7.2` 只在其上叠加了下述字号滑杆。

## 安装

1. 下载 `dist/…xpi`
2. Zotero → **工具 → 插件 → 齿轮 → Install Add-on From File…** → 选择该 xpi → 重启 Zotero

命令行侧载（把 xpi 直接放进 profile 的 `extensions/` 目录）**必须**同时满足两个 pref，否则 Zotero 启动时不会装载新插件（Zotero 不像 Firefox 有运行期侧载扫描）：

```js
user_pref("extensions.startupScanScopes", 1);  // 启动时扫描 profile 作用域
user_pref("extensions.autoDisableScopes", 0);  // 侧载项默认启用（默认 15 = 停用）
```

## 本构建新增：选中弹窗字号滑杆（2.4.7.2）

官方只有一个全局字号设置（**编辑 → 设置 → 翻译 → 用户界面 → 字体大小 / 行高**，默认 `12` / `1.5`），嫌小时要翻设置页。2.4.7.2 在**选中文字弹出的翻译框**底部加了一行字号控件：

```
[========|==================]  12px  [A-] [A+]
```

- **拖动滑杆**直接调 8–48px：拖动过程中只重绘当前弹窗（字号、行高、弹窗宽高实时跟着变），松手后再刷新右侧翻译栏与独立窗口，所以拖起来不卡；
- `A+` / `A-` 保留，用于 ±1px 微调；中间数字是当前字号；
- 写的是官方那个 pref `extensions.zotero.ZoteroPDFTranslate.fontSize`，因此后续弹窗、翻译栏、独立窗口、设置页显示的都是同一个值；
- 设置里关掉"在弹窗中显示翻译"时，该行随其它控件一起隐藏。

改动只在 `src/modules/popup.ts`（`getPopupFontSize()` / `setPopupFontSize()`、控件行与刷新时的同步）及 3 个 locale 文案（`typings/i10n.d.ts` 是构建自动生成的消息 ID 列表）。

验证方式（本次构建）：`tsc --noEmit` 通过；再用 jsdom + 真实 `zotero-plugin-toolkit` 的 `UITool` 加载 `src/modules/popup.ts` 做了 27 项冒烟检查——控件行与滑杆/按钮生成、滑杆边界 8–48、重复构建不重复插入、拖动时只重绘弹窗且不触发整轮刷新、松手后刷新、数字与滑杆联动、`A±` 步进与边界夹取、`enablePopup=false` 时隐藏——全部通过；与 2.4.7 构建逐文件 diff，差异只包含本补丁与版本号。

## 以 DeepSeek Flash 为例的配置

Zotero → 编辑 → 设置 → **翻译** → 自定义GPT1：

| 字段 | 值 |
|---|---|
| 接口 | `https://api.deepseek.com/v1/chat/completions`（完整路径，插件原样 POST） |
| 模型 | `deepseek-flash`（或 `deepseek-v4-pro`） |
| 密钥 | 你的 DeepSeek API key |
| 提示词 | 必须含 `${sourceText}`，如 `Translate the following text into Chinese. Output only the translation:\n\n${sourceText}` |
| 流式输出 | 开 |
| **思考等级** | `off` / `low` / `medium` / `high` |
| 自定义请求 | 留空（`*.deepseek.com` 会被自动识别） |

实测（`deepseek-flash`，同一句英文译中，非流式）：

| 思考等级 | 请求参数 | 推理 tokens | 耗时 |
|---|---|---|---|
| `off` | `thinking: {"type":"disabled"}` | 0 | ~0.4 s |
| `default` | 不发任何 thinking 参数 | 236 | ~0.4 s |
| `high` | `thinking: {"type":"enabled"}, reasoning_effort: "max"` | 184 | ~0.3 s |

其它端点方言（OpenAI / Azure / OpenRouter / GLM / Kimi / 豆包 / DashScope）由插件按 host 自动匹配；未识别的中转站不发任何参数，可用"自定义请求"手填。

## 已知限制

- 官方一旦合并该 PR，直接安装官方新版即可，本仓库即可弃用。
- 无法关闭推理的模型（OpenAI o 系列、部分 Claude、Gemini 3 Pro、Kimi K3）选 `off` 会返回服务商自身的报错——属于模型选择问题。
- Azure 需要较新的 `api-version` 才支持 `reasoning_effort`。
- DashScope 商用模型在开启思考时必须使用流式。
- 2.4.7.1 的 manifest 仍沿用官方的 `update_url`：官方发布 2.4.8 后 Zotero 会提示升级，升级会同时丢掉思考等级与弹窗字号两个功能。要长期保留，需把 `zotero-plugin.config.ts` 里的 `updateURL` 指向本仓库，或升级前先备份 `dist/` 里的 xpi。
- 弹窗字号的验收只做到"真实 ztoolkit + jsdom 的 DOM 断言"这一层；在 Zotero 界面里的观感（按钮宽窄、深浅色主题）请以实际使用为准。

## 许可

上游为 **AGPL-3.0**（见 `LICENSE`）。本仓库按该许可重新分发上游源码快照及其构建产物，并附上唯一的本地补丁 `patches/0001-popup-fontsize.patch`（AGPL 允许修改与再分发，修改部分同样以 AGPL-3.0 提供）；版权归原作者 windingwind 及 PR 作者所有。
