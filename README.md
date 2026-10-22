# Translate for Zotero 2.4.8.1 — 阅读器弹窗字号滑杆

非官方构建，基于上游 [`windingwind/zotero-pdf-translate`](https://github.com/windingwind/zotero-pdf-translate) **v2.4.8**。在 PDF 阅读器选中文字后弹出的翻译框里增加一行连续字号控件：

```
[========|==========]  20px  [A-] [A+]
```

![弹窗字号滑杆](screenshots/popup-slider.png)

> **2.4.8 上游已经包含 thinking level**（GPT / Claude / Gemini，原 PR [#1467](https://github.com/windingwind/zotero-pdf-translate/pull/1467)），所以本版不再需要 2.4.7 的 thinking 补丁，只叠加字号滑杆。

## 文件

| 文件 | 说明 |
|---|---|
| `dist/translate-for-zotero-2.4.8.1-fontsize.xpi` | **推荐**：2.4.8 + 弹窗字号滑杆 |
| `dist/backup-official-2.4.8.xpi` | 官方 2.4.8 原包，回滚用 |
| `patches/0001-popup-fontsize-2.4.8.patch` | 相对上游 v2.4.8 的全部源码改动（7 文件，+213/−7） |
| `screenshots/popup-slider.png` | Zotero 10.0.6 中的真实效果 |
| `dist/translate-for-zotero-2.4.7.2-thinking-level.xpi` | **Legacy**：2.4.7 + thinking level + 字号滑杆 |
| `dist/translate-for-zotero-2.4.7-thinking-level.xpi` | **Legacy**：2.4.7 + thinking level |
| `patches/0001-popup-fontsize.patch` | Legacy：2.4.7 的字号补丁 |
| `source-d85e65b.tar.gz` | Legacy：2.4.7 + PR #1467 源码快照 |
| `SHA256SUMS.txt` | 校验和 |
| `LICENSE` | GNU AGPL-3.0（上游许可） |

## 2.4.8.1 的行为

- 滑杆范围 **8–48px**，步进 1px；拖动时只重绘当前弹窗，松手后刷新右侧翻译栏 / 独立窗口。
- `A-` / `A+` 每次 ±1px，并做上下限夹取；中间显示当前 `px` 值。
- 写入官方 pref `extensions.zotero.ZoteroPDFTranslate.fontSize`，与设置页、翻译栏、独立窗口共用。
- 行高继续由 `lineHeight` × 字号计算。
- `enablePopup=false` 时整行（含滑杆）随其它控件一起隐藏。
- 文案覆盖 en-US / it-IT / zh-CN。

## 关键修正：`update_url` 不能删

交接文档原本的做法是“打包后删除 `manifest.json` 的 `update_url`”，以避免官方更新覆盖。实测 **Zotero 10.0.6 会直接删除没有 `update_url` 的 sideload 插件**：XPI 从 `extensions/` 消失，`extensions.json` 里的条目也被移除。

因此 2.4.8.1 保留 `update_url`，但指向保留域名下的死地址：

```json
"update_url": "https://example.invalid/zotero-pdf-translate/update.json"
```

效果：

- 插件能正常安装、加载，不会被 Zotero 删除。
- 官方 `update.json` 不会覆盖本构建。
- 自动更新关闭，升级需手动替换 `dist/` 中的 XPI。

如要恢复在线更新，把 `zotero-plugin.config.ts` 的 `updateURL` 改成你自己的 `update.json`，并发布对应 Release。

## 安装

推荐：Zotero → **工具 → 插件 → 齿轮 → Install Add-on From File…**，选择
`dist/translate-for-zotero-2.4.8.1-fontsize.xpi`，重启 Zotero。

也可以退出 Zotero 后直接替换 profile 中的 XPI：

- Linux：`~/.zotero/zotero/<profile>/extensions/zoteropdftranslate@euclpts.com.xpi`
- Windows：`%APPDATA%\Zotero\Zotero\Profiles\<profile>\extensions\zoteropdftranslate@euclpts.com.xpi`

安装后确认：工具 → 插件中显示 **Translate for Zotero 2.4.8.1**，已启用。

> 旧 README 里提到命令行侧载还需要 `extensions.startupScanScopes=1`、`extensions.autoDisableScopes=0`。Zotero 10 对没有 `update_url` 的插件还会额外删除，所以优先用“Install Add-on From File…”。

## 回滚

退出 Zotero，把 `dist/backup-official-2.4.8.xpi` 复制回
`extensions/zoteropdftranslate@euclpts.com.xpi`，重启即可。

## 构建复现

需要 Node.js 20+（本项目在 Node 24 上验证）。

```bash
curl -L -o v2.4.8.tar.gz \
  https://github.com/windingwind/zotero-pdf-translate/archive/refs/tags/v2.4.8.tar.gz
tar -xzf v2.4.8.tar.gz
cd zotero-pdf-translate-2.4.8

git apply /path/to/patches/0001-popup-fontsize-2.4.8.patch
npm ci
npm run build
```

产物：`build/translate-for-zotero.xpi`。构建后检查 manifest：

```bash
python3 - <<'PY'
import json, zipfile
z = zipfile.ZipFile("build/translate-for-zotero.xpi")
m = json.loads(z.read("manifest.json"))
print(m["version"])
print(m["applications"]["zotero"])
PY
```

期望：

```
2.4.8.1
{'id': 'zoteropdftranslate@euclpts.com',
 'update_url': 'https://example.invalid/zotero-pdf-translate/update.json',
 'strict_min_version': '7.9.9',
 'strict_max_version': '10.9.9'}
```

补丁涉及：

| 文件 | 改动 |
|---|---|
| `src/modules/popup.ts` | +195：字号 helper、滑杆行、`updateReaderPopup()` 同步、禁用时显式隐藏 |
| `addon/locale/{en-US,it-IT,zh-CN}/addon.ftl` | 各 +3 条文案 |
| `typings/i10n.d.ts` | +3 个消息 ID |
| `package.json` | `2.4.8` → `2.4.8.1` |
| `zotero-plugin.config.ts` | 死地址 `updateURL`，移除旧的去 `update_url` 打包 hook |

## 验收记录（2026-10-22，Zotero 10.0.6，Linux）

- `npm ci`、`tsc --noEmit`、`npm run build` 通过。
- 补丁在上游 v2.4.8 干净解压后 `git apply` 成功；重新构建与已发布 XPI 逐文件一致（仅 `preferences.xhtml` 的构建时间戳不同）。
- DOM 冒烟测试通过：控件存在、min/max/value 正确、拖动写 pref 且不触发全局刷新、`change` 触发一次刷新、`A±` 步进与 48px 夹取、外部改 pref 能回同步、`enablePopup=false` 时整行 `display:none`、重复构建不重复插入。
- 真实 Zotero 10.0.6 中安装 `2.4.8.1`：`extensions.json` 显示 `2.4.8.1 / active`，bootstrap 正常启动。
- 在真实 PDF 阅读器 iframe 中通过 `renderTextSelectionPopup` 事件（已确认插件监听器注册在 `Zotero.Reader._registeredListeners`）渲染弹窗：
  - 弹窗 438×153，滑杆行 416×24，滑杆 305×16，`A-` / `A+` 可见；
  - 初始 27px，textarea 计算样式 27px / 40.5px；
  - 拖到 20：pref、滑杆、读数、textarea 均变为 20，行高 30px；
  - 松手后触发刷新；
  - `A+` → 21，`A-` → 20；
  - 外部把 pref 改为 30 后刷新，滑杆/读数/textarea 同步为 30；
  - `enablePopup=false` 时 `display:none`、`getClientRects()` 为 0；恢复后 `display:flex`；
  - 48px 上限夹取正确；
  - 测试结束恢复用户原值 27px，并移除测试弹窗。

> 测试机是 Wayland 会话，XTEST 无法注入真实鼠标拖选；因此使用 Zotero 自身的 `renderTextSelectionPopup` 事件路径触发弹窗，DOM、样式、pref、刷新均在真实 Gecko/Zotero 中执行，而不是 jsdom。唯一未覆盖的是“鼠标在 PDF 上拖出选区”这一 Zotero 原生动作。

## 以 DeepSeek Flash 为例的配置

> 以下配置与耗时来自 2.4.7 构建的实测；2.4.8 的 thinking 实现来自上游 PR #1467，本轮未重新计时。

Zotero → 编辑 → 设置 → **翻译** → 自定义 GPT：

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

其它端点方言（OpenAI / Azure / OpenRouter / GLM / Kimi / 豆包 / DashScope）由插件按 host 自动匹配；未识别的中转站不发任何参数，可用“自定义请求”手填。

## 已知限制

- 死地址 `update_url` 关闭了自动更新；需要手动替换 XPI。
- 每次上游发新版，需要把补丁 rebase 到新 tag，版本号改成 `x.y.z.1`，重新构建。
- 不要把版本写成 `2.4.8-1`：Firefox/Zotero 版本规则会把它当成预发布，语义不同。
- 旧版 2.4.7.x 的 manifest 仍指向官方 `update_url`，可能被官方 2.4.8+ 覆盖；长期使用请升级到 2.4.8.1。
- 无法关闭推理的模型（OpenAI o 系列、部分 Claude、Gemini 3 Pro、Kimi K3）选 `off` 会返回服务商自身的报错——属于模型选择问题。
- Azure 需要较新的 `api-version` 才支持 `reasoning_effort`。
- DashScope 商用模型在开启思考时必须使用流式。

## 许可

上游为 **AGPL-3.0**（见 `LICENSE`）。本仓库按该许可重新分发上游源码快照及其构建产物，并附上本地补丁 `patches/0001-popup-fontsize-2.4.8.patch`（AGPL 允许修改与再分发，修改部分同样以 AGPL-3.0 提供）；版权归原作者 windingwind 及 PR 作者所有。
