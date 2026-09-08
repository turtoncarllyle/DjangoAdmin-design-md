# DjangoAdmin-design-md

[简体中文](README.md) | [English](README.en-US.md)

[![DjangoAdmin](https://img.shields.io/badge/DjangoAdmin-2.8.0-1890FF)](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/tree/v2.8.0/)
[![Layui](https://img.shields.io/badge/Layui-2.5.6-009688)](https://github.com/layui/layui/releases/tag/v2.5.6)
[![DESIGN.md](https://img.shields.io/badge/DESIGN.md-AI%20ready-001529)](https://stitch.withgoogle.com/docs/design-md/overview/)
[![License](https://img.shields.io/badge/license-MIT-595959)](LICENSE)

Versioned DjangoAdmin Django+Layui design-system documents for AI coding agents.

`DESIGN.md` is a design-system document format introduced by Google Stitch. It records a design system in plain-text Markdown so AI coding agents can generate visually consistent UI. It describes the visual result, admin shell, information density, component states, and responsive rules; it does not replace the API documentation for DjangoAdmin, Django, Layui, or EasyWeb.

This repository extracts real colors, typography, dimensions, spacing, radii, shadows, themes, layouts, and interaction states from the official DjangoAdmin Django+Layui `v2.8.0` tag and maintains each DjangoAdmin version independently.

## Purpose and Use

DjangoAdmin's visual rules are distributed across Django templates, the EasyWeb admin shell, Layui 2.5.6, theme styles, and business components. This specification turns those facts into context an AI coding agent can read directly. Use it to:

- Reuse the existing language in user, role, menu, department, dictionary, notice, and settings pages
- Keep the sidebar, header, iframe tabs, filters, tables, forms, and layers consistent when editing existing pages
- Review desktop, collapsed-sidebar, mobile-drawer, theme-switching, and responsive-grid states
- Select a specification matching the upstream tag during a DjangoAdmin upgrade

It does not introduce URLs, permissions, Django views, template tags, data models, or business processes. It records visible UI integration constraints only; those contracts remain governed by the consuming project.

## Design Context

This repository targets data-dense Admin management systems, not marketing sites, editorial portals, or consumer applications. It focuses on:

- A dark sidebar, light header, iframe multi-tab workspace, and collapsible navigation
- Dashboard metrics, charts, shortcuts, activity, status, and version information
- CRUD filters, data tables, tree tables, pagination, bulk actions, and row actions
- Create, edit, related selection, login, password, profile, and settings forms
- Layers, right drawers, notices, loading, dates, uploads, trees, steps, and extended selectors

The goal is to preserve DjangoAdmin v2.8.0's compact density, clear hierarchy, and repeated-task efficiency instead of applying an unrelated generic dashboard language.

## Supported Versions

| DjangoAdmin | Bundled Layui | Canonical English | Simplified Chinese | GitHub Release |
| --- | --- | --- | --- | --- |
| `2.8.0` | `2.5.6` | [DESIGN.md](versions/2.8.0/DESIGN.md) | [DESIGN.zh-CN.md](versions/2.8.0/DESIGN.zh-CN.md) | [v2.8.0](https://github.com/turtoncarllyle/DjangoAdmin-design-md/releases/tag/v2.8.0) |

The version directory follows the upstream `v2.8.0` tag. English `DESIGN.md` is the canonical ecosystem-compatible edition; Chinese preserves the same sections, tokens, values, and rules. A new upstream version gets a separate `versions\<version>` directory. Improvements to the current specification stay at `2.8.0`, without a new revision number.

The version directory on `main` is the maintained edition. The existing `v2.8.0` Git tag, original Release attachments and automatic source archives retain the initial snapshot without overwriting history. The same [v2.8.0 Release](https://github.com/turtoncarllyle/DjangoAdmin-design-md/releases/tag/v2.8.0) description links to the maintained document commit. Pin a documentation commit SHA for reproducibility; do not assume `main` and original attachments contain identical text.

## Usage

1. Select the directory matching your project's DjangoAdmin version.
2. Download either language edition to the project root and name it `DESIGN.md`.
3. Read sections 2, 25 and 28 for the version, gaps and coverage before the relevant page sections; distinguish source, inherited behavior, guidance and unverified items.
4. Require the agent to preserve Django templates, Layui DOM, classes, module loading and business behavior, without treating dependency capabilities as implemented pages.

Download the canonical English edition with Windows PowerShell:

```powershell
Invoke-WebRequest `
  -Uri "https://raw.githubusercontent.com/turtoncarllyle/DjangoAdmin-design-md/main/versions/2.8.0/DESIGN.md" `
  -OutFile ".\DESIGN.md"
```

Download the Simplified Chinese edition:

```powershell
Invoke-WebRequest `
  -Uri "https://raw.githubusercontent.com/turtoncarllyle/DjangoAdmin-design-md/main/versions/2.8.0/DESIGN.zh-CN.md" `
  -OutFile ".\DESIGN.md"
```

Example prompt:

```text
Read DESIGN.md in the project root. Implement this page using the DjangoAdmin
Django+Layui 2.8.0 shell, theme-cyan tokens, Layui/EasyWeb composition,
information density, and responsive rules. Preserve existing Django template
tags, DOM, classes, iframe tabs, module loading, permissions, and business
interaction contracts. Check sections 2, 25 and 28 first. Distinguish source
facts, inherited behavior and new guidance; do not invent missing templates
or implementations for unwired capabilities.
```

## Coverage

- The default `theme-cyan` dark menu and blue accent, plus an extension contract for 12 bundled themes
- Color roles, typography hierarchy, spacing, radii, borders, shadows, and motion
- The `235px` sidebar, `60px` collapsed state, `50px` header, and `40px` iframe tab strip
- Buttons, filters, forms, selectors, tables, tree tables, cards, menus, tabs, and pagination
- Layer, right drawer, loading, notice, upload, date, step, city, and multi-select extensions
- The `<=768px` shell, `768 / 992 / 1200px` grid and separate `<=450px` form reflow
- Table inner-cell metrics, textarea minimums, theme cascade and iframe-local viewport boundaries
- Dictionary/configuration master-detail, zTree permissions, menu transfer, profile and 403 patterns
- Actual login/save/switch failure branches, missing public templates and extension integration limits
- Page recipes, Do / Don't rules, prompts, and an acceptance checklist for AI agents

## Audit and Verification Scope

The [bilingual audit record](versions/2.8.0/AUDIT.md) lists severity-ranked findings, changes, acceptance results and the original release record. Sections 26-28 of the [English specification](versions/2.8.0/DESIGN.md) contain pinned evidence, accessibility/content contracts and a coverage matrix.

The 2026-09-08 static audit matched 210 selected source files to the Git blob IDs of the fixed upstream commit. The specification supports shell, ordinary CRUD composition and actual page-pattern guidance; it cannot supply missing `templates\public` templates/custom renderers or guarantee rollback, accessibility or mobile support for every upstream theme. This update did not run Django, install dependencies or perform browser UI acceptance.

The commands above download the maintained edition. For reproducible context, obtain the full commit SHA from the maintained-edition link in the Release, replace `main` in the raw URL with it, and record the file SHA-256 (PowerShell: `Get-FileHash .\DESIGN.md -Algorithm SHA256`). The original snapshot remains available at the [v2.8.0 tag](https://github.com/turtoncarllyle/DjangoAdmin-design-md/tree/v2.8.0).

## Version and Sources

The current specification is based on [DjangoAdmin Django+Layui v2.8.0](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/tree/v2.8.0/), at actual upstream commit [`b44c482`](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/commit/b44c482c44b9462642fa7045ca7d71c34da6ff7c). `edc7684` is the annotated tag object, not the commit. The templates display DjangoAdmin `v2.8.0`, the bundled `layui.js` declares Layui `2.5.6`, and `admin.css` declares EasyWeb iframe `3.1.8`.

Primary sources include `templates\index.html`, `templates\login.html`, `templates\main.html`, `public\static\assets\module\admin.css`, `public\static\assets\css\theme-all.css`, `public\static\assets\js\common.js`, and the bundled Layui styles. The default configuration selects `theme-cyan`, with sidebar `#001529` and primary accent `#1890FF`; the base layer retains Layui `#009688` and `#5FB878`. This specification keeps those roles distinct.

This repository publishes independently curated design-system documentation only. It does not copy upstream source and is not affiliated with or endorsed by DjangoAdmin, Django, Layui, EasyWeb, or Google Stitch. Their names and marks belong to their respective owners.

## License

Original documentation is released under the [MIT License](LICENSE), without relicensing upstream source or assets. Upstream LICENSE contains Apache-2.0 text, while application headers add copyright-mark, redistribution and authorization restrictions; EasyWeb and assets require separate checks. Confirm the applicable authorization before using the software and its dependencies; the documentation's MIT license is not an asset-wide license grant.
