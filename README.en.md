<div align="center">

# dsh-better-reasoning-effort-fish

<p>
  <a href="README.md">简体中文</a> · <a href="README.en.md"><b>English</b></a>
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

<p><b>DSH Plugin (<code>dsh-better-reasoning-effort</code> Fork)</b><br/>
Edit per-model reasoning effort (<code>reasoningEfforts</code>) and input modalities (<code>input</code>) directly inside DSH's official Models page cards, with one-click auto-adapt, eight runner themes, and slot-free DOM injection.</p>

</div>

> [!WARNING]
> **Maintenance Status: Archived** — This repository is archived and read-only for historical reference. For flagship projects, visit [Fish-under-sea](https://github.com/Fish-under-sea).

> [!IMPORTANT]
> **Deprecation & Removal Notice**: This package (`@fish-under-sea/dsh-better-reasoning-effort-fish`) is archived and **scheduled to be removed from the [`@fish-under-sea/dsh-fish`](https://github.com/Fish-under-sea/dsh-fish) aggregation package and deprecated/archived on npm in the next release**. For ongoing upstream development, please refer to [HaoyueQin/dsh-better-reasoning-effort](https://github.com/HaoyueQin/dsh-better-reasoning-effort).

---

## 📜 Original Author & Attribution

| Item | Details |
| :--- | :--- |
| Upstream plugin | **dsh-better-reasoning-effort** — declares reasoning effort & input modalities for third-party models |
| Original author | **HaoyueQin** ([@HaoyueQin](https://github.com/HaoyueQin)) |
| Upstream repo | <https://github.com/HaoyueQin/dsh-better-reasoning-effort> |
| Upstream / Fork npm | `dsh-better-reasoning-effort` (original author) / `@fish-under-sea/dsh-better-reasoning-effort-fish` |
| Fork baseline | Upstream `master` **v0.5.4** ([`2d68b65`](https://github.com/HaoyueQin/dsh-better-reasoning-effort/commit/2d68b65cc641cd85e95384c859a2bc3de23d9e08), synced from v0.5.2 `52b584c`) |
| License & notice | **MIT**; retains upstream [`LICENSE`](LICENSE), [`README.original.md`](README.original.md), [`README_ZH.original.md`](README_ZH.original.md), and [`NOTICE.md`](NOTICE.md) |

---

## ✨ Key Capabilities & Runner Themes

`llm-pi-ai` natively supports `reasoningEfforts` and `input` per model, but DSH's official Models page does not expose them in the UI. This plugin surfaces both controls inline:

| Capability | Description |
| :--- | :--- |
| **In-page editor** | Injects an *Options* block into each model row (reasoning effort, input modalities, endpoint compatibility) that commits on **Save** and discards on **Cancel** |
| **Auto-adapt & auto-fill** | Built-in knowledge base (65 entries across 15 vendors) + wire-protocol inference + same-origin `/models` probe; auto-fills curated matches on boot without overwriting explicit user settings |
| **Catalog-safe writes** | Preserves installed `modelOverrides` catalogs and supports unset (inherit), `off`-only (disable reasoning), and explicit effort ladders |
| **Composer effort slider** | Eight model-family runner themes (DeepSeek, OpenAI, Claude, Gemini, Kimi, GLM, Qwen, MiniMax) with drag/keyboard controls, optimistic commit + rollback, per-session memory, and per-model defaults |
| **Request headers & UA** | Edit `headers` inside the provider card (masked display) with per-origin fetch-layer `user-agent` override |
| **Slot-free defensive injection** | Yields the keyed `settings.models.provider-card` slot to `@linxin666/dsh-client-ui-model-capabilities` and mounts inside the card's own editor container; pauses safely if official DOM changes |

### Runner Theme Attribution

The eight runner themes are adapted from [HanaAyane/dsh-reasoning-effort PR #9](https://github.com/HanaAyane/dsh-reasoning-effort/pull/9) (contributed by [xihucuyudaichi](https://github.com/xihucuyudaichi), commit [`651d24e`](https://github.com/HanaAyane/dsh-reasoning-effort/commit/651d24edc1ff45fbce5339700b40f32c5ff3ddea)), embedded into `lib/client.js` via esbuild `dataurl`, using a unified light track and honoring `prefers-reduced-motion: reduce`. Full MIT license at [`assets/third-party/dsh-reasoning-effort.LICENSE`](assets/third-party/dsh-reasoning-effort.LICENSE).

---

## 🖼️ Preview

<p align="center">
  <img src="assets/readme/all-themes.jpg" alt="Eight-theme reference preview from asset PR #9, not a live DSH screenshot" width="900">
</p>

> The banner above is the reference preview from asset PR #9, not a live DSH runtime screenshot. Editor illustrations follow below.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/banner-zh-dark.svg">
    <img src="docs/banner-zh.svg" alt="DSH Better Reasoning Effort" width="720">
  </picture>
</p>

<p align="center">
  <img src="assets/models-page-effort-editor.png" alt="Thinking-effort editor injected into a model row on the official Models page" width="720">
</p>

---

## 📦 Historical Installation & Configuration

> This repository is archived; the commands below are preserved solely for historical reference (`v0.5.10`).

```sh
# Historical npm install (scheduled for removal from dsh-fish & deprecation on npm)
dsh plugin --profile desktop add @fish-under-sea/dsh-better-reasoning-effort-fish@0.5.10
dsh plugin --profile web add @fish-under-sea/dsh-better-reasoning-effort-fish@0.5.10

# Historical GitHub Release tarball
dsh plugin --profile web add \
  https://github.com/Fish-under-sea/dsh-better-reasoning-effort-fish/releases/download/v0.5.10/fish-under-sea-dsh-better-reasoning-effort-fish-0.5.10.tgz
```

### Optional Host Config (`settings.yaml`)

| Key | Default | Description |
| :--- | :--- | :--- |
| `autofill` | `true` | Auto-fill undeclared curated knowledge-base models at boot / on add |
| `modalityAutofill` | `true` | Include input-modality declarations during boot auto-fill |
| `probeTimeoutMs` | `15000` | Timeout (ms) for same-origin `/models` probe |
| `bootRetryDelaysMs` | `[1000, 2000, 4000, 8000, 16000, 30000]` | Retry backoff delays (ms) after boot auto-fill failures |
| `defaultGuard` | `true` | Route effort-less calls on forced-thinking ladders to vendor defaults instead of `thinking: disabled` |
| `uaOverride` | `true` | Apply per-origin `user-agent` header overrides |

---

## 🛠️ Compatibility & Local Build

- **Key fork files**: [`src/client/injection/provider-card.ts`](src/client/injection/provider-card.ts), [`src/client/index.ts`](src/client/index.ts), [`src/client/injection/models-page.ts`](src/client/injection/models-page.ts); regression tests in [`tests/client.spec.tsx`](tests/client.spec.tsx) and [`tests/provider-card.spec.tsx`](tests/provider-card.spec.tsx).
- **Known limitations**: Auto-adapt probes only loopback/IP-literal hosts and never follows redirects; `headers` credentials are stored in plain text in the settings file; header UI relies on the official card's editor container DOM. See [`docs/compatibility-notes.md`](docs/compatibility-notes.md) and [`docs/supported-models.md`](docs/supported-models.md).
- **Historical build commands** (Node `^22.19.0 || >=24`; local `typecheck`, 24 vitest suites / 518 tests, and `build` passed prior to archiving; see [`GATES_REMOVED.md`](GATES_REMOVED.md) and [`FORK.md`](FORK.md)):

```sh
npm install
npm run typecheck   # strict tsc check
npm test            # vitest unit suite
npm run build       # builds lib/*.js and lib/client.js
```

---

## 📄 License

[MIT](LICENSE) — Preserves upstream attribution for **HaoyueQin** and runner asset attribution for **HanaAyane** / **xihucuyudaichi** (see [`LICENSE`](LICENSE), [`NOTICE.md`](NOTICE.md), and [`assets/third-party/dsh-reasoning-effort.LICENSE`](assets/third-party/dsh-reasoning-effort.LICENSE)).
