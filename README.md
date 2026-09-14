# Translate for Zotero — Thinking level 构建（DeepSeek Flash 等混合推理模型）

非官方构建：官方 [windingwind/zotero-pdf-translate](https://github.com/windingwind/zotero-pdf-translate) 源码 + 未合并 PR [#1467](https://github.com/windingwind/zotero-pdf-translate/pull/1467)（*feat: add thinking level option for LLM translation services*）。

> 用途：DeepSeek V4、GLM 5、Kimi K2.5+ 这类"默认开思考"的模型，翻译时会白跑一遍推理（多花 0.2–4 秒、几百推理 token）。该 PR 在 GPT/Claude/Gemini 服务配置里加了一个 **思考等级** 下拉（default / off / low / medium / high），`off` 即让 API 直接给译文。

## 文件

| 文件 | 说明 |
|---|---|
| `dist/translate-for-zotero-2.4.7-thinking-level.xpi` | 可直接安装的插件包 |
| `source-d85e65b.tar.gz` | 对应的源码快照（PR head 提交，便于复现/审查） |
| `SHA256SUMS.txt` | 校验和 |
| `LICENSE` | GNU AGPL-3.0（上游许可） |

## 溯源

| 项 | 值 |
|---|---|
| 上游版本 | 2.4.7 |
| 源码提交 | `ouyangjiahong26/zotero-pdf-translate` @ `d85e65b`（= PR #1467 head；PR 作者的实测正是此提交） |
| 基线 | `windingwind/zotero-pdf-translate` @ `c9de29d` |
| 构建 | 2026-09-13，`npm install && npm run build`（Node 24 + zotero-plugin-scaffold） |
| 代码改动 | 无（逐字节按该提交构建，未做任何本地修改） |
| 兼容 | Zotero `7.9.9 – 10.9.9`（manifest）；在 Zotero 9.0.6 上实测加载正常 |
| XPI sha256 | 见 `SHA256SUMS.txt` |

## 安装

1. 下载 `dist/…xpi`
2. Zotero → **工具 → 插件 → 齿轮 → Install Add-on From File…** → 选择该 xpi → 重启 Zotero

命令行侧载（把 xpi 直接放进 profile 的 `extensions/` 目录）**必须**同时满足两个 pref，否则 Zotero 启动时不会装载新插件（Zotero 不像 Firefox 有运行期侧载扫描）：

```js
user_pref("extensions.startupScanScopes", 1);  // 启动时扫描 profile 作用域
user_pref("extensions.autoDisableScopes", 0);  // 侧载项默认启用（默认 15 = 停用）
```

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

## 许可

上游为 **AGPL-3.0**（见 `LICENSE`）。本仓库仅重新分发该提交构建出的产物并附源码快照，未修改代码；版权归原作者 windingwind 及 PR 作者所有。
