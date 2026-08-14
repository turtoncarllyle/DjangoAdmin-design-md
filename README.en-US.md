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

- Reuse the existing language in user, role, menu, department, dictionary, log, and settings pages
- Keep the sidebar, header, iframe tabs, filters, tables, forms, and layers consistent when editing existing pages
- Review desktop, collapsed-sidebar, mobile-drawer, theme-switching, and responsive-grid states
- Select a specification matching the upstream tag during a DjangoAdmin upgrade

It does not define URLs, permissions, Django views, template tags, data models, or business processes. Those contracts remain governed by the consuming project.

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

The version directory follows the upstream `v2.8.0` tag; the Git tag and Release also use `v2.8.0`. English `DESIGN.md` is the canonical ecosystem-compatible edition. The Chinese edition preserves the same sections, tokens, values, and rules. Future releases use separate `versions\<version>` directories and never overwrite an older version in place.

## Usage

1. Select the directory matching your project's DjangoAdmin version.
2. Download either language edition to the project root and name it `DESIGN.md`.
3. Require the AI coding agent to read it before generating or changing admin UI, while preserving existing Django templates, Layui DOM, classes, module loading, and business behavior.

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
interaction contracts.
```

## Coverage

- The default `theme-cyan` dark menu and blue accent, plus an extension contract for 12 bundled themes
- Color roles, typography hierarchy, spacing, radii, borders, shadows, and motion
- The `235px` sidebar, `60px` collapsed state, `50px` header, and `40px` iframe tab strip
- Buttons, filters, forms, selectors, tables, tree tables, cards, menus, tabs, and pagination
- Layer, right drawer, loading, notice, upload, date, step, city, and multi-select extensions
- The `768px` admin-shell breakpoint and Layui `450 / 768 / 992 / 1200px` grid boundaries
- Page recipes, Do / Don't rules, prompts, and an acceptance checklist for AI agents

## Version and Sources

The current specification is based on [DjangoAdmin Django+Layui v2.8.0](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/tree/v2.8.0/), at upstream commit [`edc7684`](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/commit/edc768481d7ea8aa645e0c7451acc3de065fefd1). The templates display DjangoAdmin `v2.8.0`, the bundled `layui.js` declares Layui `2.5.6`, and `admin.css` declares EasyWeb iframe `3.1.8`.

Primary sources include `templates\index.html`, `templates\login.html`, `templates\main.html`, `public\static\assets\module\admin.css`, `public\static\assets\css\theme-all.css`, `public\static\assets\js\common.js`, and the bundled Layui styles. The default configuration selects `theme-cyan`, with sidebar `#001529` and primary accent `#1890FF`; the base layer retains Layui `#009688` and `#5FB878`. This specification keeps those roles distinct.

This repository publishes independently curated design-system documentation only. It does not copy upstream source and is not affiliated with or endorsed by DjangoAdmin, Django, Layui, EasyWeb, or Google Stitch. Their names and marks belong to their respective owners.

## License

Original documentation in this repository is released under the [MIT License](LICENSE). Use of DjangoAdmin and its third-party dependencies remains subject to the license, README, copyright notices, and authorization requirements in the upstream `v2.8.0` repository.
