<div align="center">
  <img src="./nuxtify-banner.png" alt="Nuxtify" />
</div>

# Nuxtify

The open-source website framework for humans and AI agents—a modular collection of [Nuxt](https://nuxt.com/) and [Vuetify](https://vuetifyjs.com/) modules built around **progressive upgrading**: start with sensible defaults, override only what you outgrow, and keep everything upgradeable.

All content, configuration, and overrides live locally in Git (Markdown, TypeScript, Vue), giving both developers and AI coding agents clean constraints instead of generated boilerplate.

[![🌐 nuxtify.dev](https://img.shields.io/badge/%F0%9F%8C%90_Website-nuxtify.dev-00DC82?labelColor=020420)](https://nuxtify.dev)
[![📖 Docs](https://img.shields.io/badge/%F0%9F%93%96_Docs-nuxtify.dev/docs-00DC82?labelColor=020420)](https://nuxtify.dev/docs)
[![✨ Showcase](https://img.shields.io/badge/%E2%9C%A8_Showcase-Live_Sites-00DC82?labelColor=020420)](https://nuxtify.dev/showcase)

## 🧩 Modules

Install only the highest layer your project needs—upstream modules and dependencies are wired automatically:

| Module                                                   | What It Does                                                                         | Key Stack                          | Docs                                                                            |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------ | ---------------------------------- | ------------------------------------------------------------------------------- |
| [`@nuxtify/cms`](https://github.com/nuxtify-dev/cms)     | File-based CMS, blog, docs, and MDC page blocks                                      | Nuxt Content, Nuxt SEO, Zod        | [CMS Options](https://nuxtify.dev/docs/reference/configuration/cms-options)     |
| [`@nuxtify/pages`](https://github.com/nuxtify-dev/pages) | Responsive layouts, navigation, footers, and forms                                   | `@nuxtify/core`, Vuetify           | [Pages Options](https://nuxtify.dev/docs/reference/configuration/pages-options) |
| [`@nuxtify/core`](https://github.com/nuxtify-dev/core)   | Foundation theme, UI primitives, and shared utilities                                | Vuetify, Nuxt Image                | [Core Options](https://nuxtify.dev/docs/reference/configuration/core-options)   |
| [`@nuxtify/app`](https://github.com/nuxtify-dev/app)     | Client-only SPA module for SaaS & AI tools _(v0.x deprecated; rewrite in progress)_  | `@nuxtify/core`, VueFire, Firebase | [Modules Overview](https://nuxtify.dev/docs/getting-started/modules)            |

## 🚀 Get Started

```bash
# Add the CMS (recommended for marketing sites, blogs, and docs)
npx nuxt module add @nuxtify/cms
```

- **[Why Nuxtify?](https://nuxtify.dev/why-nuxtify)** — Generating code is cheap; maintaining it isn't
- **[Documentation](https://nuxtify.dev/docs)** — Installation, progressive-upgrading guides, and API references
- **[Playgrounds](https://nuxtify.dev/docs/getting-started/playgrounds)** — Try each module directly in your browser on StackBlitz
- **[`nuxtify.dev` Source](https://github.com/nuxtify-dev/nuxtify.dev)** — Live production reference implementation built with `@nuxtify/cms`
