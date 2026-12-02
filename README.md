<div align="center">

# dsh-better-reasoning-effort-fish

<p>
  <a href="README.md"><b>简体中文</b></a> · <a href="README.en.md">English</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-Archived%20%7C%20%E5%B7%B2%E5%BD%92%E6%A1%A3-6e7681?style=flat-square" alt="Status: Archived" />
  <img src="https://img.shields.io/badge/Version-v0.5.10-1f6feb?style=flat-square" alt="Version v0.5.10" />
  <img src="https://img.shields.io/badge/DSH-%E2%89%A5%200.1.5--alpha.1-4b6ef6?style=flat-square" alt="DSH >= 0.1.5-alpha.1" />
  <img src="https://img.shields.io/badge/Node.js-%5E22.19.0%20%7C%7C%20%3E%3D24-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js ^22.19.0 || >=24" />
  <img src="https://img.shields.io/badge/License-MIT-6e7681?style=flat-square" alt="License MIT" />
</p>

<p>
  <img src="icon.svg" alt="dsh-better-reasoning-effort-fish" width="88" />
</p>

<p><b>DSH 插件（<code>dsh-better-reasoning-effort</code> Fork）</b><br/>
在官方「模型」页编辑卡内直接配置第三方模型的思考强度（<code>reasoningEfforts</code>）与输入模态（<code>input</code>），支持一键自动适配、八大模型家族角色主题与无席位冲突注入。</p>

</div>

> [!WARNING]
> **维护状态：已归档（Archived）** — 本项目已停止维护并设为只读归档，代码与文档仅作历史参考。核心主力项目请见 [Fish-under-sea 主页](https://github.com/Fish-under-sea)。

> [!IMPORTANT]
> **退役与移除计划**：本包（`@fish-under-sea/dsh-better-reasoning-effort-fish`）已归档，**计划在下一版本中从聚合包 [`@fish-under-sea/dsh-fish`](https://github.com/Fish-under-sea/dsh-fish) 移除，并在 npm 上标记弃用 / 归档**。如需继续使用原版插件，请前往上游仓库 [HaoyueQin/dsh-better-reasoning-effort](https://github.com/HaoyueQin/dsh-better-reasoning-effort)。

---

## 📜 原作者与授权（请先读）

| 项目 | 内容 |
| :--- | :--- |
| 上游插件名 | **dsh-better-reasoning-effort** — 为第三方模型声明思考强度与输入模态 |
| 原作者 | **HaoyueQin**（[@HaoyueQin](https://github.com/HaoyueQin)） |
| 原仓库 | <https://github.com/HaoyueQin/dsh-better-reasoning-effort> |
| 上游 / 本版 npm 包名 | `dsh-better-reasoning-effort`（归原作者） / `@fish-under-sea/dsh-better-reasoning-effort-fish` |
| Fork 基线 | 上游 `master` **v0.5.4**（[`2d68b65`](https://github.com/HaoyueQin/dsh-better-reasoning-effort/commit/2d68b65cc641cd85e95384c859a2bc3de23d9e08)，由 v0.5.2 `52b584c` 同步） |
| 许可证与署名 | **MIT**；完整保留上游 [`LICENSE`](LICENSE)、[`README.original.md`](README.original.md)、[`README_ZH.original.md`](README_ZH.original.md) 与 [`NOTICE.md`](NOTICE.md) |

---

## ✨ 核心能力与角色主题

`llm-pi-ai` 适配器原生支持每模型声明 `reasoningEfforts` 与 `input`，但官方「模型」页编辑卡默认不暴露这两项。本插件将其搬回官方 UI：

| 能力 | 说明 |
| :--- | :--- |
| **官方页内注入** | 模型行展开区提供「选项」编辑块（思考强度、输入模态、端点兼容），随卡片**保存**统一提交，**取消**一并丢弃 |
| **自动适配与填充** | 内置知识库（15 家厂商 65 条）+ 线协议推断 + 同源 `/models` 探测，按置信度推荐档位与模态；启动时仅自动补齐命中精选官方库的未声明模型 |
| **目录安全写入** | 保留 DSH 官方 `modelOverrides` 已有目录，仅写被编辑模型的 override；支持取消声明、仅 `off` 禁用推理、勾选档位三种意图 |
| **Composer 思考强度滑块** | 集成八模型家族奔跑角色主题（DeepSeek / OpenAI / Claude / Gemini / Kimi / GLM / Qwen / MiniMax），支持拖动与键盘选择、乐观提交与回滚、跨会话默认档与会话记忆 |
| **请求头与 User-Agent** | 提供商卡片内编辑 `headers`（掩码展示、路径合并）并按 origin 接管 fetch 层 `user-agent` |
| **防御式与无席位冲突注入** | 不占用官方 `settings.models.provider-card` keyed slot，完整让位给 `@linxin666/dsh-client-ui-model-capabilities`，改挂卡片自身编辑器容器；官方 DOM 变更时自动暂停注入，不影响官方页 |

### 角色主题来源

八款模型家族奔跑角色主题源自 [HanaAyane/dsh-reasoning-effort PR #9](https://github.com/HanaAyane/dsh-reasoning-effort/pull/9)（贡献者 [xihucuyudaichi](https://github.com/xihucuyudaichi)，commit [`651d24e`](https://github.com/HanaAyane/dsh-reasoning-effort/commit/651d24edc1ff45fbce5339700b40f32c5ff3ddea)），由 esbuild `dataurl` 内嵌进 `lib/client.js`，统一浅色轨道并尊重 `prefers-reduced-motion: reduce`。完整 MIT 许可见 [`assets/third-party/dsh-reasoning-effort.LICENSE`](assets/third-party/dsh-reasoning-effort.LICENSE)。

---

## 🖼️ 效果示意

<p align="center">
  <img src="assets/readme/all-themes.jpg" alt="来自素材 PR #9 的八主题参考预览，并非本插件真实运行截图" width="900">
</p>

> 上图为素材 PR #9 参考预览，非真实 DSH 运行截图；下方为既有编辑器示意。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/banner-zh-dark.svg">
    <img src="docs/banner-zh.svg" alt="DSH Better Reasoning Effort" width="720">
  </picture>
</p>

<p align="center">
  <img src="assets/models-page-effort-editor.png" alt="官方「模型」页模型行展开区内注入的思考强度编辑器" width="720">
</p>

---

## 📦 历史安装与配置参考

> 本仓库已归档，以下信息仅作历史版本（`v0.5.10`）参考。

```sh
# 历史 npm 安装命令（后续版本将从 dsh-fish 与 npm 归档移除）
dsh plugin --profile desktop add @fish-under-sea/dsh-better-reasoning-effort-fish@0.5.10
dsh plugin --profile web add @fish-under-sea/dsh-better-reasoning-effort-fish@0.5.10

# 历史 GitHub Release tarball
dsh plugin --profile web add \
  https://github.com/Fish-under-sea/dsh-better-reasoning-effort-fish/releases/download/v0.5.10/fish-under-sea-dsh-better-reasoning-effort-fish-0.5.10.tgz
```

### 可选 Host 配置（`settings.yaml`）

| 配置键 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `autofill` | `true` | 启动与新增模型时自动补齐命中精选官方库的未声明模型 |
| `modalityAutofill` | `true` | 自动填充时是否连带输入模态声明 |
| `probeTimeoutMs` | `15000` | 同源 `/models` 探测超时（毫秒） |
| `bootRetryDelaysMs` | `[1000, 2000, 4000, 8000, 16000, 30000]` | 启动自动填充失败后的重试间隔（毫秒） |
| `defaultGuard` | `true` | 无 `off` 的强制思考模型在无档位调用时回落厂商默认档而非发 `thinking: disabled` |
| `uaOverride` | `true` | 按 origin 接管 `user-agent` 请求头 |

---

## 🛠️ 兼容边界与本地构建

- **关键改动文件**：[`src/client/injection/provider-card.ts`](src/client/injection/provider-card.ts)、[`src/client/index.ts`](src/client/index.ts)、[`src/client/injection/models-page.ts`](src/client/injection/models-page.ts)，回归测试见 [`tests/client.spec.tsx`](tests/client.spec.tsx) 与 [`tests/provider-card.spec.tsx`](tests/provider-card.spec.tsx)。
- **已知限制**：自动适配探测仅应答回环与 IP 字面量且不跟随重定向；`headers` 凭据在设置文档中明文存储；请求头区依赖官方卡片编辑器容器 DOM；更多细节见 [`docs/compatibility-notes.md`](docs/compatibility-notes.md) 与 [`docs/supported-models.md`](docs/supported-models.md)。
- **历史构建命令**（Node `^22.19.0 || >=24`，v0.5.10 归档前本地 `typecheck` / `vitest` 24 文件 518 项 / `build` 均通过；质量门禁记录见 [`GATES_REMOVED.md`](GATES_REMOVED.md)，沙箱构建见 [`FORK.md`](FORK.md)）：

```sh
npm install
npm run typecheck   # tsc 严格检查
npm test            # vitest 单元测试
npm run build       # 构建 lib/*.js 与 lib/client.js
```

---

## 📄 许可证

[MIT](LICENSE) — 保留原作者 **HaoyueQin** 及角色素材来源 **HanaAyane** / **xihucuyudaichi** 的完整署名与许可声明（见 [`LICENSE`](LICENSE)、[`NOTICE.md`](NOTICE.md) 与 [`assets/third-party/dsh-reasoning-effort.LICENSE`](assets/third-party/dsh-reasoning-effort.LICENSE)）。
