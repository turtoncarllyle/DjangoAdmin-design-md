---
version: "2.8.0"
upstream_tag: "v2.8.0"
upstream_commit: "b44c482c44b9462642fa7045ca7d71c34da6ff7c"
evidence: "static-source-audit"
name: "DjangoAdmin Django+Layui"
description: "A source-derived design specification for the compact DjangoAdmin 2.8.0 admin shell, its default navy-and-blue theme, Layui components, iframe tabs, and data-dense workflows."
colors:
  primary: "#1890FF"
  primary_hover: "#40A9FF"
  primary_soft: "#F0FAFF"
  sidebar: "#001529"
  legacy_primary: "#009688"
  legacy_success: "#5FB878"
  info: "#1E9FFF"
  warning: "#FFB800"
  danger: "#FF5722"
  surface: "#FFFFFF"
  workspace: "#F5F7F9"
  border: "#E6E6E6"
  text: "#595959"
  heading: "#333333"
  muted: "#8C8C8C"
typography:
  font_family: '"Helvetica Neue", Helvetica, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "微软雅黑", Arial, sans-serif'
  base_size: "14px"
  base_line_height: "normal"
  compact_size: "12px"
  dialog_title_size: "16px"
  metric_size: "36px"
---

# DjangoAdmin Django+Layui 2.8.0 Design System

## 1. Overview

DjangoAdmin Django+Layui 2.8.0 is a compact administration interface built from Django templates, EasyWeb iframe shell behavior, Layui 2.5.6, and project-specific extension modules. Its default visual identity is a `#001529` navy sidebar, a white `50px` utility header, a blue `#1890FF` action language, a pale `#F5F7F9` workspace, white task surfaces, and a persistent iframe tab strip.

This file describes the visual result and composition rules that an AI coding agent must preserve. It does not replace URL routing, permissions, Django views, template tags, menu data, iframe lifecycle, Layui module APIs, or application business logic.

### 1.1 Scope

Use this specification for:

- Dashboards, metrics, charts, shortcuts, activity, and status summaries
- CRUD filters, tables, tree tables, pagination, bulk actions, and row actions
- Create, edit, detail, login, password, profile, and settings forms
- The main shell, collapsible navigation, iframe tabs, theme selection, and feedback
- Built-in extensions for upload, date, city, tree, steps, tags, multi-select, notices, and loading

Do not use it as the basis for a marketing landing page, editorial site, consumer storefront, or replacement component framework.

### 1.2 Source hierarchy

When rules conflict, use this order:

1. The consuming project's existing templates, DOM, classes, permissions, and runtime behavior
2. DjangoAdmin 2.8.0 application templates and business-specific overrides
3. EasyWeb styles in `public\static\assets\module\admin.css` and active theme styles
4. Bundled Layui 2.5.6 base styles and extension modules
5. This normalized design guidance

Preserve a working local override unless the task explicitly asks to change it. Do not modernize markup by replacing Django template tags, Layui classes, or iframe navigation with unrelated abstractions.

### 1.3 Visual character

The interface should feel operational, orderly, and information-dense. Use small type, aligned controls, neutral surfaces, thin borders, and restrained shadows. Color identifies actions and states; it is not page decoration. The user should be able to scan many records and repeat actions without crossing oversized cards or excessive whitespace.

### 1.4 Reading and evidence labels

Read sections 2 and 25 before generating UI, then the relevant component/page sections and sections 27-28. This file is self-contained for visual guidance; the adjacent [audit record](AUDIT.md) explains corrections and publication history.

- **Source:** a declaration, template, or application handler present in the pinned snapshot.
- **Inherited:** behavior supplied by the bundled Layui/EasyWeb/extension implementation, not proof that every page enables it.
- **Guidance:** a rule for new work, not a claim that upstream already implements or passes it. Unqualified imperatives such as "must", "keep", and "do not" are guidance.
- **Unverified:** missing source, unconfirmed wiring, or behavior requiring an actual browser/server test.

Source identifiers `S01-S14` resolve to pinned files in section 26. Paths are relative to the upstream snapshot, not this documentation repository. Do not infer component usage merely from a bundled file, or turn guidance into new routes or business contracts.

## 2. Version and Runtime Contract

- DjangoAdmin: `2.8.0`, displayed by `templates\index.html`, `templates\index2.html`, and `templates\main.html`
- Upstream tag: `v2.8.0`; annotated tag object `edc768481d7ea8aa645e0c7451acc3de065fefd1`, peeled source commit `b44c482c44b9462642fa7045ca7d71c34da6ff7c`. These are different Git objects.
- Bundled Layui: `2.5.6`, declared by `public\static\assets\libs\layui\layui.js`
- Admin shell: EasyWeb iframe `3.1.8`, declared by `public\static\assets\module\admin.css`
- Default theme: `theme-cyan`, configured by `public\static\assets\js\common.js`
- Module loading: `layui.use(...)`, with extension base `assets/module/`
- Content model: iframe multi-tab by default; single-view behavior remains supported by the shell
- Menu model: server-rendered Django template data with `lay-href`, `ew-href`, and external `target` handling

Generated UI must use the component versions already installed in the project. Do not assume APIs from current Layui releases, introduce a second CSS framework, replace the icon font, or add a SPA router unless the task explicitly requests a migration.

### 2.1 Loading, cascade, and source boundary

**Source, S01-S05:** `index.html` and `index2.html` load `layui.css`, then `admin.css?v=318`, then `theme-all.css?v=318`. `common.js` configures the module path and loads `admin`, `base`, `common`, and `func`. The value `318` is a cache identifier, not a Layui or document version. `requirements.txt` pins `Django==4.1.3`; no frontend package manifest/lockfile is present in this snapshot. Bundled file headers, not current online API docs, establish frontend versions.

The source hierarchy in section 1.2 is an ownership rule, not a substitute for CSS cascade: inspect `!important`, selector specificity, source order, inherited properties, and minimum dimensions. Token names in front matter and `space-*` below are documentation aliases, not CSS custom properties exported by this application.

**Unverified, S06/S07:** `templates\public` and `widget` each contain only `.gitignore`; `public/layout.html`, `public/form.html`, `public/header.html`, and `public/footer.html` are absent. CRUD pages extend/include them. Preserve the visible `content` block, template tags, `tableList`, `toolBar`, `lay-filter`, and the application globals `A`/`cUrl`; do not invent the missing renderers or assume the complete app runs from this snapshot. Missing `dict/edit.html` and `config/edit.html` are also referenced by views, although the normal dual-table UI uses embedded form templates.

## 3. Design Principles

1. **Operations before decoration.** Optimize filtering, comparison, editing, confirming, and returning to context.
2. **Compact but legible.** Keep operational text at `12-14px` and common controls at `28-38px`, with consistent alignment.
3. **One stable shell.** The sidebar, header, footer, and iframe tab strip stay stable while work views change.
4. **Use the active theme.** Selection and primary actions follow the current theme class; new views must not hard-code a conflicting accent.
5. **Keep semantics stable.** Info, warning, danger, disabled, and success states retain meaning across themes.
6. **Show common actions first.** Keep primary filters and commands visible; move secondary choices into expanded filters, dropdowns, layers, or right drawers.
7. **Preserve source contracts.** Reuse Django blocks, custom template tags, Layui DOM, event attributes, and module calls.

## 4. Color System

### 4.1 Default `theme-cyan`

| Role | Value | Usage |
| --- | --- | --- |
| Primary | `#1890FF` | Primary buttons, active navigation, selected controls, pagination, dates, progress |
| Primary hover/focus | `#40A9FF` | Input focus and interactive hover boundaries |
| Primary soft | `#F0FAFF` | City-picker hover surface; not a universal selection background |
| Sidebar and logo | `#001529` | Expanded rail, logo block, collapsed flyout |
| Header | `#FFFFFF` | Global utility header |
| Surface | `#FFFFFF` | Cards, tables, forms, tabs, menus, layers |
| Workspace | `#F5F7F9` | Page canvas and gaps between task surfaces |
| Subtle surface | `#F6F6F6` / `#F2F2F2` | Tab hover, table headers, disabled or quiet regions |
| Border | `#E6E6E6` | Inputs, tables, panels, dropdowns, separators |
| Strong text | `#333333` | Titles and high-emphasis labels |
| Body text | `#595959` | Primary operational content |
| Secondary text | `#666666` / `#8C8C8C` | Descriptions, layer controls, secondary metadata |
| Placeholder | `#CCCCCC` | Input placeholder text |
| On color | `#FFFFFF` | Text and icons on solid action colors |

The default theme is blue, even though the bundled Layui base remains green. Do not treat `#009688` as the default DjangoAdmin 2.8.0 accent when `theme-cyan` is active.

### 4.2 Legacy and semantic colors

| Role | Value | Usage |
| --- | --- | --- |
| Layui legacy primary | `#009688` | Base fallback before a theme override; legacy title rule and floating action |
| Legacy success | `#5FB878` | Success text, transfer fallback, some older controls |
| Normal/info button | `#1E9FFF` | Informational or normal actions |
| Info text | `#01AAED` | Informational copy and indicators |
| Warning | `#FFB800` | Attention and reversible warning actions |
| Danger | `#FF5722` | Delete, destructive action, form danger state |
| Required marker | `#ED4014` | Required-field asterisk |
| Disabled text | `#C9C9C9` / `#D2D2D2` | Disabled labels and controls |

**Source, S04/S07:** `body .layui-btn.layui-btn-normal`, `-warm`, `-danger`, and `-primary` preserve semantic button backgrounds despite theme rules; disabled styles use `!important`. Some existing noninteractive category labels also reuse these classes, for example gender in `djangoadmin_user.js:67`. Preserve existing mappings when restyling; **guidance:** do not infer a destructive action from a red category label or introduce new ambiguous color-only meanings.

### 4.3 Theme extension contract

DjangoAdmin 2.8.0 bundles 12 visual choices: base Admin, blue, green, purple, red, cyan, white, pink, colorful, orange, light-green, and dark-green.

| Theme | Primary | Shell character |
| --- | --- | --- |
| Base Admin | `#009688` | `#191A23` dark shell with classic Layui green |
| Blue | `#3C8DBC` | Blue header and `#222D32` sidebar |
| Green | `#00A65A` | Green header and `#222D32` sidebar |
| Purple | `#722ED1` | Purple header and `#222D32` sidebar |
| Red | `#DD4B39` | Red header and `#28333E` sidebar |
| Cyan, default | `#1890FF` | White header and `#001529` sidebar |
| White | `#2D8CF0` | White header/sidebar with blue selection |
| Pink | `#FB7299` | White header/sidebar with pink selection |
| Colorful | `#2D8CF0` plus per-item colors | White shell with colored menu icons |
| Orange | `#FF7800` | Orange header and `#191A23` sidebar |
| Light green | `#00CED1` | Cyan-green header and dark sidebar |
| Dark green | `#009688` | Classic teal header and dark sidebar |

**Source, S02/S03:** `admin.changeTheme` adds the active class to each document's `body`, saves `defaultTheme`, and recursively visits accessible frames. It does not inject missing stylesheets. Saved settings override the `common.js` default on recovery; cross-origin/inaccessible frames are skipped by guarded calls. Base Admin means no theme class, not `theme-admin`. Orange/light-green/dark-green require `theme-all.css`; the other eight named themes are in `admin.css`. The selector template lists all 12 choices, but neither shipped shell exposes a theme-settings button. This is an available shell capability, not an always-visible workflow.

**Source, S04/S05:** themes also change geometry. Cyan/white/pink/colorful use `36px` default and `42px` large buttons, with `4px` control radii; base/blue/green/purple/red/orange/light-green/dark-green retain the base `38px`/`44px` and `2px` unless a component overrides them. White and pink cards remove the base shadow and use `4px` corners. Colorful uses `32px` tab items inset `8px` from the top, `6px` gaps, `4px` corners and no active underline, instead of the default `40px` tab treatment. Under cyan, the header and iframe-tab active rules are `#001529`, not primary blue; the date-range selection is `rgba(24,144,255,.1)`.

Theme selectors cover forms, pagination, laydate, transfer, progress, slider, steps, tagsInput, xmSelect, cascader, and city-picker, but do not establish automatic skinning for chart canvases, editor iframe content, zTree, or notices. `theme-all.css:212/504/796` mistakenly targets `.theme-colorful .layui-slider-wrap-btn` in the extra themes; do not promise complete theme consistency. Preserve the active implementation and flag these exceptions before any requested visual fix.

### 4.4 Contrast and state rules

- Source controls commonly use white text on solid backgrounds; this is not a contrast certification. White on `#1890FF` is approximately `3.24:1`, and white on `#FFB800` is `1.73:1`, below `4.5:1` for normal text. Any accessible color adjustment is a separately identified product override, not an upstream token.
- Use `#595959` or darker for normal text on white; reserve muted gray for secondary metadata.
- Show hover, selected, focused, disabled, loading, and danger states through more than color alone when practical.
- Keep borders visible against both white surfaces and the pale workspace.
- Preserve recognizable focus feedback; do not remove it to make controls look flatter.

## 5. Typography

### 5.1 Font family

Use the source stack:

```css
"Helvetica Neue", Helvetica, "PingFang SC", "Hiragino Sans GB",
"Microsoft YaHei", "微软雅黑", Arial, sans-serif
```

**Source, S04/S05:** this is `admin.css`'s universal element stack. The more specific Layui `body` rule retains `Helvetica Neue, Helvetica, PingFang SC, Tahoma, Arial, sans-serif`; do not report all elements as having one computed family. Use the bundled `layui-icon` font only for icons, never for ordinary text.

### 5.2 Type scale

| Role | Size | Weight / line height |
| --- | --- | --- |
| Default body | `14px` | `400`, `normal` line height |
| Components | `14px` | Explicit local metrics: form label `20px`, card body `24px`, table cell `28px` |
| Compact metadata, small button, close icon | `12px` | `400` |
| Admin dialog title | `16px` | regular to medium |
| Login title | `18px` | `400` |
| Large control or login button | `16px` | `400` |
| Dashboard metric | `36px` | `400`, `36px` line height |
| Dashboard metric unit | `24-26px` | `400` |
| Shortcut icon | `26-36px` | icon font |

Do not introduce viewport-scaled typography or marketing-sized headings. Keep letter spacing at `0` and favor familiar Chinese system fonts.

**Inherited, S05:** `body{line-height:24px;font:14px ...}` resets line height to `normal` through the later `font` shorthand. `24px` remains valid for `.layui-card-body`, not the global body. The `72px` error-code heading in `403.html` is a specific exception to the compact title scale, not a CRUD heading token.

### 5.3 Hierarchy

- Page identity comes from active navigation, tab title, optional body title, and breadcrumb, not an oversized H1.
- Card headers are `14px`, `42px` high, and separated by a quiet border.
- Labels and table headers use alignment and surface contrast rather than heavy weight.
- Helper text, timestamps, and inactive metadata use `12px` and a muted color.
- Numeric metrics may be large inside dashboard cards but must not redefine the scale of CRUD pages.

## 6. Spacing and Density

Use the source spacing rhythm rather than a new token system:

| Token | Value | Typical use |
| --- | --- | --- |
| `space-1` | `5px` | Icon gaps, compact metadata, nested details |
| `space-2` | `10px` | Button/dropdown gaps, filter row spacing, tab content |
| `space-3` | `15px` | Page padding, card padding, grid gutters, footer inset |
| `space-4` | `20px` | Body title inset, form row separation, dialog bottom spacing |
| `space-5` | `25px` | Model form top padding, login group spacing |
| `space-6` | `30px` | Model form horizontal padding, login panel padding |

Use `.layui-fluid` with `15px` padding and the Layui `layui-col-space15` grid for ordinary work pages. Keep filter controls on as few rows as practical. Dense tables are expected; create whitespace between functional groups, not inside every row.

## 7. Layout System

### 7.1 Application shell

| Region | Source value | Rule |
| --- | --- | --- |
| Header | `50px` | Fixed visual anchor across the top |
| Expanded logo/sidebar | `235px` | Left navigation and desktop content offset |
| Sidebar scroll track | `255px` | Accommodates native scrollbar while rail stays `235px` |
| Collapsed desktop rail | `60px` | Icons remain visible; labels move to hover flyouts |
| Iframe tab strip | `40px` | Persistent work-context navigation |
| Footer | `44px` | Compact copyright and version row when enabled |
| Content padding | `15px` | Default `.layui-fluid` page inset |

The shell uses absolute/fixed positioning and iframe views. Preserve the relationship between `.layui-header`, `.layui-side`, `.layui-body`, `.layui-footer`, and the `admin-nav-mini` class.

### 7.2 Sidebar navigation

- Use a hierarchical `layui-nav layui-nav-tree`; nested levels increase left padding from `50px` to `70px`, `90px`, and `110px`.
- Keep labels short enough to scan in `235px`. Use icons for top-level recognition, not decoration on every leaf.
- The active row uses the theme primary. The dark shell may use a translucent black nested-group surface.
- On desktop collapse, retain `60px` icons and reveal child navigation in a fixed flyout with at least `150px` width.
- Do not flatten permission-driven hierarchy or detach menu state from server-provided data.

### 7.3 Header and utilities

- Keep the logo region aligned with the sidebar width and the main nav aligned after it.
- Header items use `50px` line height, `0 15px` horizontal padding, and `16px` icons.
- Place collapse and refresh controls on the left; fullscreen, account, and session actions belong on the right.
- The user avatar is `26px` square. Dropdown commands remain compact and text-centered.
- Hide secondary desktop utilities on extra-small screens before reducing touch targets.

### 7.4 Work area and tabs

- The body starts at `left: 235px; top: 50px`; desktop collapse changes the left offset to `60px`.
- Iframe tabs are `40px` high. Each tab has a maximum width of `160px`, ellipsis, and a `16px` close control.
- Keep the home tab non-closable. Preserve previous/next/overflow controls as fixed `40px` squares.
- Active and hovered tabs use `#F6F6F6`; a `2px` theme-aware rule marks the active tab.
- The iframe fills the remaining view. Loading state overlays the iframe area without resizing the shell.

### 7.5 Grid

Use Layui's 12-column responsive grid and source boundaries:

- `xs`: base columns at all widths, normally the only active tier below `768px`.
- `sm`: `min-width:768px`; `md`: `min-width:992px`; `lg`: `min-width:1200px`.
- The optional `.layui-container` widths at these thresholds are `750px`, `970px`, and `1170px`; admin work pages normally use fluid layout.
- `max-width:450px` changes form labels/inline groups. It is not a grid tier.

The shell's mobile media query includes exactly `768px`, while the `sm` grid also starts at `768px`. `.layui-hide-xs` still hides elements there. Test `768px` and `769px` separately instead of assuming one universal breakpoint. Evidence: S04/S05.

### 7.6 Actual navigation variants

**Source, S01/S02:** `IndexView` renders `index.html`, a mixed top-group/side-tree layout. `menuList` top groups use `nav-bind="xt..."` and match sidebar `nav-id`; selecting a group hides the other trees. Top groups are `layui-hide-xs`. `index2.html` is an alternative all-in-sidebar template with its top-group loop commented out; no separate `index2` route or runtime layout selector is declared. Do not silently switch templates.

The shipped header contains collapse, refresh, fullscreen, profile, password and logout, not a global search box, notification center, or layout-mode control. A search-expander helper and theme/message/note/lock-screen templates exist as dependencies, not evidence of visible shell entries. On narrow screens, access to noninitial mixed-layout groups needs runtime verification because the header hides those group triggers.

## 8. Elevation and Surfaces

| Layer | Source shadow | Use |
| --- | --- | --- |
| Header divider | `0 1px 0 rgba(0,0,0,.03)` | Quiet shell separation |
| Card | `0 1px 2px rgba(0,0,0,.05)` | Task and dashboard surfaces |
| Tab strip | `0 1px 2px rgba(0,0,0,.1)` | Persistent work context |
| Dropdown/select | `0 2px 4px rgba(0,0,0,.12)` | Floating choices |
| Toast | `0 2px 12px rgba(0,0,0,.1)` | Temporary feedback |
| Admin layer | `1px 1px 50px rgba(0,0,0,.3)` | Modal separation |
| Floating action | `0 0 8px rgba(0,0,0,.2)` | Rare fixed circular command |

Use white surfaces over the pale workspace. Do not turn every page section into a floating card or place cards inside cards. A filter and its table may share one unframed task region.

**Source, S04/S05:** iframe loading is `z-index:997`, tabs/controls `998`, header `999`, sidebar/mobile shade `1000`, global `.page-loading` `19891017`, and lock screen `19891099`; the base select list is `899`. Layer allocates its own high index. These values apply within their document/stacking context: an iframe child cannot out-rank its parent overlay by increasing `z-index`. Use the existing top-window layer API when that is the workflow's owner, not arbitrary new global indices.

## 9. Shapes and Borders

- Base Layui controls and cards use `2px` radii.
- The default `theme-cyan` raises buttons, inputs, and admin dialogs to `4px`.
- Login controls keep `2px`; the login panel uses `4px`.
- Pills and circles are reserved for badges, avatars, switches, status dots, tab close controls, and explicit circular buttons.
- Use `1px solid #E6E6E6` for standard boundaries and `#F6F6F6` for quiet dividers.
- Do not introduce large rounded containers or soft capsule navigation into CRUD views.

## 10. Motion

- Use `.2s` for button backgrounds, tab hover, tab close, and small state changes.
- Use `.3s` for shell width/offset changes, navigation colors, dropdowns, and ordinary Layui transitions.
- Use `ease-in-out` for collapsed navigation flyouts and short reveal motion.
- Loading animations may loop; ordinary UI movement must stop after the state transition.
- Honor reduced-motion preferences in new custom CSS by removing nonessential transforms and long fades.
- Never animate table geometry, form label width, or content height in a way that impairs repeated operation.

## 11. Icons

Use the bundled `layui-icon` classes. Pair icons with text for commands whose meaning is not universally obvious. Icon-only shell controls must retain a `title` or `lay-tips` label. Keep ordinary icons near `14-16px`; dashboard shortcut icons may use `26-36px`.

Do not draw replacement SVGs, mix another icon library into the same toolbar, or use an icon without an accessible name when the action is ambiguous.

## 12. Buttons and Commands

### 12.1 Sizes

| Variant | Default cyan value | Typical role |
| --- | --- | --- |
| Large | `42px` | Rare high-emphasis dialog or form action |
| Default | `36px` | Primary form and toolbar actions |
| Small | `28px` | Table toolbar and compact commands |
| Extra small | `22px` | Row actions and status labels |
| Login | `48px` | Full-width authentication submit |

The Layui base defaults to `38px`; `theme-cyan` normalizes active themed buttons to `36px`. Follow the active project theme rather than forcing one size across all themes.

### 12.2 Composition

- Use one primary action per local decision group.
- Use normal/info for neutral operations, warning for attention, and danger for destructive actions.
- Keep query, add, and batch delete adjacent to the filter row in source order.
- Row actions use extra-small buttons and a fixed operation column where the table already expects it.
- Icon buttons use `0 10px` padding, or `0 6px` when small. Provide a tooltip for unfamiliar icon-only commands.
- Inherited `admin.btnLoading` adds `.ew-btn-loading`, inserts a loading label, hides previous children, sets opacity `.8`, `pointer-events:none`, and native `disabled`. It does not freeze width or preserve an already-disabled state when cleared. Guidance: capture the intended disabled state and set a stable width for varying labels; pair start/finish calls on every outcome. This helper is not automatically applied to `common.submitForm`.
- A disabled button uses `#FBFBFB`, `#E6E6E6`, and `#C9C9C9`; never rely on opacity alone.

## 13. Forms and Selection Controls

### 13.1 Standard controls

- Default cyan single-line input/select height is `36px`; the Layui base is `38px`. Although the theme also declares `height:36px` on textarea and xmSelect, textarea keeps `min-height:100px`, `line-height:20px`, vertical resizing and `6px 10px` padding; xmSelect may grow for tags according to its own minimum/content rules. Do not render a multiline field as a `36px` single-line box.
- Use `4px` radius in the default cyan theme and a `#40A9FF` focus border.
- The base form label is `80px` plus `15px` horizontal padding and right alignment.
- Standard inline input groups are `190px` wide with `10px` right spacing.
- Required labels use a red `*` before the label. Error controls use `#FF5722` borders and an adjacent tip.
- Keep placeholder text `#CCCCCC`; disabled fields remain readable on `#F6F6F6`.

### 13.2 Form layout

- Dialog forms use `.model-form` with `25px 30px 0 0` padding and `20px` bottom space on the last row.
- Pair related short fields in `.layui-inline` groups. Give long text, roles, addresses, uploads, and notes a full row.
- Keep labels, controls, required markers, and validation messages aligned between create and edit modes.
- Use a fixed footer only when source behavior already provides one; do not hide the submit command below an arbitrary scroll region.
- Preserve Django `{% ... %}` component tags for image, select, checkbox, switch, date, city, and submit controls.

### 13.3 Checkboxes, radios, switches, and selectors

- Use checkboxes for independent choices, radios for one visible choice set, and switches for immediate binary state.
- Primary-skin checkboxes use the active theme for border and fill, with a white check mark.
- Source status switches in `djangoadmin_user.js:82` show normal/disabled and bind record ID to `value`. `common.formSwitch` observes an already-changed checkbox, sends string `"1"`/`"2"` to `cUrl + '/status'` by default using `PUT`, and does not roll back failure. Guidance for an authorized behavior change: block overlapping requests, restore the last confirmed value and rerender on failure, or reload authoritative data. Do not describe this recovery as existing upstream behavior.
- Keep select dropdowns aligned to their trigger; use fixed positioning only where the existing `ew-select-fixed` behavior requires it.
- Choose the installed control actually used by the page: user roles use a Django checkbox tag; role permissions use zTree; menu function assignment uses transfer. xmSelect is a bundled option, not the universal renderer for all selections (S07/S11).

## 14. Tables, Filters, and Pagination

- Treat the table as the primary surface on CRUD list pages.
- Keep filters in a `.layui-form.toolbar` immediately above the table. Use inline labels, standard inputs, and visible query/add/batch commands.
- Long filter sets may use the existing expand/collapse pattern; keep common filters visible and mark hidden rows with the source class.
- Source CSS distinguishes plain table `td/th` (`20px` line height, `9px 15px` padding) from rendered table-view cells: `td/th` padding `5px 0`, inner `.layui-table-cell` height/line height `28px`, padding `0 15px`. `[lay-size=sm]` uses `20px` inner cells; `lg` uses `40px`. These are inner dimensions, not total row heights. Preserve fixed checkbox, identifier, and operation columns when present.
- Use explicit widths for fields that need stable scanning. Allow long text to ellipsize or wrap only when the content contract permits it.
- Use sorting only on meaningful fields. Keep selection, pagination, row actions, empty, loading, and error states visible.
- Pagination remains adjacent to the table and uses the active primary for the current page. Page input height is `26px` in the table footer.
- Use the mini table-toolbar treatment only when it does not overlap filters, headings, or narrow viewports.
- Do not replace a dense table with a card grid unless the information and workflow truly become object-centric.

**Source/inherited, S05/S07:** `func.tableIns` requests `GET cUrl + '/list'`, uses `height:'full-100'`, `cellMinWidth:150`, zebra rows, loading, `limit:20` and limits `[20,30,40,50,60,70,80,90,100,150,200,1000]`. Layui's response defaults are `code:0`, `msg`, `count`, `data`; request fields are `page` and `limit`, and the empty text is `无数据`. `common.searchForm` resets to page `1`; row edit closing refreshes through the existing pager. Batch actions require selection (except the helper's export path), confirm, then refresh; individual deletion removes a row only after a successful callback. Do not assume selection persists between pages.

`djangoadmin_user.js:55` fixes ID to `80px`, avatar to `80px` with a `26px` image, timestamps to `180px`, and the operation column to `250px`. Reuse the target page's column definitions rather than applying these widths universally. Layui renders request errors separately from empty data; the application has no general retry button or optimistic-edit rollback. Sorting with `sort:true` and an optional server-sort handler are different contracts: `func.tableIns` only binds server field/order reload when its final flag is enabled.

## 15. Cards, Panels, and Dashboard Content

- A standard card has `15px` bottom margin, `2px` radius, a white surface, and a very light shadow.
- Card headers are `42px` high with `0 15px` padding and a `#F6F6F6` divider.
- Dashboard metric cards may use a `36px` number with compact labels and a small status badge.
- Shortcut blocks use `16px` padding, centered labels, and one colored `26-36px` icon. Their hover shadow is subtle.
- Use the 12-column grid to reflow four metric cards from `3` columns each to `6` and then `12` as width decreases.
- Source chart regions in `main.html` and `analysis/index.html` are `300px` high. Guidance: add loading, no-data and failed states when implementing a real data workflow; their existence is not guaranteed by these demonstration layouts.
- Avoid nested cards. Within a card, use headers, sections, tables, tabs, or whitespace rather than another floating card.

## 16. Navigation, Tabs, and Breadcrumb Context

- Server permissions and menu data determine navigation visibility. Styling must not reveal unauthorized destinations.
- Keep the current top group, side item, iframe tab, and optional breadcrumb synchronized.
- Use the multi-tab context for parallel admin tasks; cap open tabs according to the existing setting (`20` by default).
- Preserve cached-tab behavior and context-menu operations when enabled.
- For single-view mode, use the `40px` body header with a `4px` active-theme rule and an optional right-aligned breadcrumb.
- External targets remain links with `target="_blank"`; internal work views retain `lay-href` or `ew-href` behavior.

## 17. Layers, Drawers, Dropdowns, and Overlays

- Admin layers use a `50px` title bar. Under `theme-cyan`, it is white with `16px` text, a quiet border, and `4px` top corners.
- Layer action buttons are `32px` high in the default cyan theme and align at the bottom right.
- Use modal layers for decisions or compact editing, and the right-side layer for contextual detail or longer supporting forms.
- Inherited dropdowns align to their trigger and close on document click; hover-mode dropdowns close after `300ms` on mouseleave. The extension does not implement general focus-leave dismissal. Do not confuse this with Layui select's separate keyboard/blur handlers (S10).
- Confirm destructive operations with explicit object and consequence language; do not use a generic confirmation for every harmless command.
- Trap focus in new modal behavior, return focus to the trigger on close, and keep keyboard dismissal consistent with existing Layer behavior.

**Inherited, S02:** `admin.open` defaults to width `360px` (iframe default `360px` by `300px`), top offset `70px`, shade `.1`, `fixed:false`, `resize:false`, and skin `layui-layer-admin`. `popupRight` defaults to `336px`, right offset, fixed positioning, no title/close button, and shade-close enabled, with skin `layui-layer-adminRight`. Those skins have different sizing; the normal admin layer's mobile max-width is not a blanket drawer rule. **Source, S07:** business `common.showWin` instead uses shade `.4`; a zero configured width triggers full-screen Layer. Focus trapping, Escape handling and focus return must be checked, not inferred from the word "modal".

## 18. Feedback, Status, and Loading

- Use message/toast feedback for short outcomes and inline feedback for field-specific errors.
- Use notice panels or persistent status rows for information the user may need to revisit.
- Loading indicators overlay the affected region, not the entire application unless startup or authentication is blocked.
- The shell includes ball, signal, rubik, and simple loaders; use one style consistently in a workflow.
- Success, warning, danger, info, and neutral states retain stable semantics across themes.
- Status badges should pair concise text with color. Do not communicate status with color alone.
- Keep retry, empty, permission-denied, and system-error states distinct.

### 18.1 Observable states and recovery boundaries

| Workflow | Source/inherited behavior | Guidance or unverified recovery |
| --- | --- | --- |
| Input validation | `lay-verify`, required/phone/email rules; Layui danger class and `lay-verType='tips'` used in templates | Associate persistent error text with labels; a transient tip alone is not accessible validation |
| Generic save | `common.submitForm` serializes field groups; add uses POST, update uses PUT unless form action overrides it; code `0` shows success then closes the opener's frame when configured | No universal pending-submit lock; preserve fields on failure and clear pending state in all outcomes |
| Generic request | `common.ajaxPost` closes loading, reports `res.msg` for nonzero code, and reports transport failure; nonzero code does not invoke its caller callback | Do not rely solely on that callback for rollback; `admin.ajax` is a different helper that maps HTTP errors into its success pipeline |
| Row switch/edit | UI changes first; a request follows; row highlight is separate from checkbox selection | No guaranteed rollback or cross-page selection cache |
| Login | Disables submit, code `0` clears tab cache and redirects after `2000ms`; business failure refreshes captcha and reenables after `1000ms` | Transport error only shows a message; it does not close the loading layer or reenable submit. Record this source defect, do not claim retry works |
| Master/detail lists | First master row is selected after render; row selection reloads details using parent ID and page `1` | Empty master, deleting last parent, stale detail data and failed parent load need explicit handling |
| Notice extension | Default `topRight`, `5000ms`, pause on hover, close button and progress bar; `closeOnEscape:false` | Independent light/dark notice skin; critical persistent content needs `timeout:false` and explicit dismissal |

Evidence: S07-S10. These are static control-flow observations, not completed end-to-end tests.

## 19. Extended Components

- **Date and time:** use bundled laydate. On mobile, range panels become full-width within a `95%` maximum and stack their calendar sections.
- **Uploads:** preserve visible image/album tag parameters, but do not claim complete validation/progress/removal behavior when the custom renderer is absent. See the concrete boundaries below.
- **Trees and tree tables:** keep indentation, expansion, selection, loading, and permission state. Do not replace hierarchy with flat chips.
- **Steps:** use the active theme for completed/current steps and keep labels concise.
- **Tags and badges:** use tags for removable values and badges for compact state; they are not general navigation controls.
- **City/cascader:** keep active path and hierarchy visible. Dropdowns must stay within the viewport.
- **Rich text:** use the installed editor and its existing asset/configuration contract; do not introduce another editor casually.
- **Charts:** follow dashboard color usage, provide legends and tooltips, and avoid color-only differentiation for critical comparisons.

### 19.1 Project-specific extension contracts

| Component | Source evidence and boundary |
| --- | --- |
| Tree table | `func.treetable` uses bundled `treeTable`, not a newer Layui core API: `idName:'id'`, `pidName:'pid'` unless overridden, `isPidData:true`, `iconIndex:1`, `cellMinWidth:80`, `height:'full-50'`; `#collapse/#expand/#refresh/#search` call fold/expand/refresh/filter |
| Role authorization | `djangoadmin_role.js:71` opens `#roleAuthTree` with zTree checkbox/simpleData mode, content max-height `300px`; GET `/rolemenu/index/<id>`, POST `/rolemenu/save` with `role_id` and comma-joined `menu_id`; do not replace with a generic multi-select |
| Menu functions | `djangoadmin_menu.js:119` shows `.func` for menu type `0`, hides it for node type `1`, and serializes `transfer.getData('func')` values into comma-joined `func` on `submitForm2` |
| Images/albums | `user/edit.html:10` requests a `90x90` avatar preview and suggests `450x450`; `config_web/index.html:98` distinguishes `__image` and `__imgs`, an album count parameter `20` and `jpg,png,gif`. Preserve hidden field names; upload routes are `/upload/uploadImage`, `/upload/uploadFile`, `/upload/uploadEditImage`, not one invented universal endpoint |
| Spreadsheet import | `common.uploadFile` configures `xls\|xlsx`, `10240` KB and `auto:false`; the inspected helper does not supply a bind/manual upload trigger. Actual upload initiation and size/error handling need verification, not a claim of working import |
| Date/city | User birthday uses date mode; city tag carries `district_code`, depth `3`. Preserve stored values separately from formatted labels; CSS alone cannot establish the generated tag DOM |
| Editors/selectors | `editor`, xmSelect, city-picker, cascader, Cropper/croppers and fileChoose have separate assets/configuration. The editor tag implementation is missing; shipped KindEditor/TinyMCE files do not prove which renders a given field |
| Other bundled modules | steps, tagsInput, notice, Split, introJs, formX, tableX, dataGrid, printer, excel, QRCode and Player are capabilities, not all routed application features. Retain local APIs only when the consuming view actually uses them |

Evidence: S03/S07/S09/S11. The `notice` CRUD application is distinct from the transient `notice` extension and the message-panel template.

## 20. Responsive Behavior

### 20.1 Shell breakpoint

At `<=768px`:

- Shift the `235px` shell rail off canvas by default.
- Use the same collapse command to open it as a drawer.
- When open, shift the shell and show a translucent `rgba(0,0,0,.25)` shade over content.
- Close the drawer after an internal navigation choice.
- Hide nonessential header utilities before compressing account and navigation targets.
- Normal `.layui-layer-admin` uses `max-width:calc(100% - 30px)`; `[area]` may allow full width. Right drawers use their own skin and must be measured separately.

At `>=769px`, restore the fixed rail and use `60px` icon-only collapse behavior.

### 20.2 Grid behavior

- Use `layui-col-xs12` or `xs6` for phone layouts depending on content complexity.
- Common metric cards use `xs12 sm6 md3`.
- Complex dashboard columns may use `md8` and `md4`, but must stack when charts or tables become unreadable.
- Preserve `15px` gutters; do not squeeze data tables into narrow decorative columns.

### 20.3 Component reflow

- Let filter controls wrap by logical group. Keep actions with the filters they execute.
- Stack multi-column edit forms to one column when labels or controls collide.
- Allow tables to use their established horizontal overflow when columns cannot be removed safely; do not truncate critical values into ambiguity.
- Stack date ranges, layer buttons, and dashboard regions without changing action order.
- Verify that text, icons, and dynamic labels never overlap at 320px, 450px, 768px, 992px, and 1200px reference widths.

**Source, S04-S06/S09:** at `<=450px`, form inline groups become blocks, input-inline margins/label ellipsis change; this does not fix hard-coded `625px` note rows in `user/edit.html` or the `665px` configuration tab/editor region. Guidance for a responsive implementation: constrain those regions to their container and preserve label/field order; do not claim upstream is already overflow-free. Short login windows use normal flow; only `min-height:550px` activates the absolute vertical-centering offset.

Media queries inside each iframe use that frame's viewport, not the outer browser width. At a `1200px` browser with expanded `235px` rail, the content frame can be below the `992px` grid threshold. Validate outer-shell and inner-page sizes separately, also at `449/450/451`, `767/768/769`, `991/992/993`, and `1199/1200/1201px` around the relevant boundaries. Test horizontal scrolling plus fixed columns, long Chinese/English labels, open selectors, and virtual keyboards before calling a page mobile-ready.

## 21. Page Recipes

### 21.1 CRUD list

1. Render the page inside `.layui-fluid` or the existing public layout.
2. Place common filters in `.layui-form.toolbar`.
3. Keep query, add, and batch actions in the final inline group.
4. Render the Layui table with selection, stable columns, sorting, pagination, and a fixed operation column where needed.
5. Use extra-small row commands and an explicit destructive confirmation.
6. Preserve empty, loading, error, permission, and selection states.

### 21.2 Edit form

1. Use the existing public form template and `.layui-form.model-form`.
2. Pair related short fields; give uploads, long text, roles, and notes full rows.
3. Keep required marks, placeholders, source component tags, and validation behavior.
4. Put the primary save before close/cancel and prevent duplicate submission while loading.
5. Return updated data to the opener and preserve the current table/page context.

### 21.3 Dashboard

1. Start with four concise metrics in the responsive grid.
2. Follow with shortcuts that reflect real high-frequency tasks.
3. Use stable-height cards for charts, activity, and version/status information.
4. Keep legends, units, time ranges, no-data, loading, and errors visible.
5. Prefer scanability over decorative hero regions or oversized illustrations.

### 21.4 Login

- Use the source full-viewport image, dark translucent overlay, and centered form panel.
- Keep the panel within `420px`, use `25px 30px` internal padding, and preserve `46px` inputs and a `48px` submit button.
- Keep username, password, captcha, remember option, and server validation behavior intact.
- Do not place product marketing, unrelated cards, or a second navigation system around authentication.

**Source, S08:** login background is `bg-login.png` with `.2` dark overlay. The `420px` limit includes wrapper padding `20px`, not just the white form. CSS sets captcha `120px` by `46px`, overriding its HTML dimensions; the group reserves `135px`. Inputs/button keep `2px !important` radii. Local `.layui-btn` declares green `#5FB878`, but active `.theme-cyan .layui-btn` is more specific and yields blue once `admin` restores the theme. Login does not load `theme-all.css`, so saved extra themes are not fully skinned there. Do not copy hard-coded demonstration credentials or treat the remember checkbox as a verified secure password-storage feature.

### 21.5 Dictionary and configuration master/detail

**Source, S09:** both index templates use `md3` master / `md9` detail regions with `10px` inner padding. `dictTable` selects a master row, highlights it with `.layui-table-click`, then loads `dictDataTable` with `dict_id`; configuration uses `configTable`, `configDataTable` and `config_id`. Inline edit templates use `admin.open` plus `form.val`, not iframe CRUD exclusively. Preserve parent ID in filtering, creation and pagination. Guidance: disable parent-dependent actions until a parent is selected, and clear details when the master becomes empty; source handlers can dereference an unset selected object.

### 21.6 Configuration, profile, and exception pages

- **Source, S09:** website configuration tabs are links `/configweb/index?config_id=...`, not purely client-side tabs. Renderer branches cover hidden/text/number/textarea/password/radio/checkbox/select/date/datetime/image/images/ueditor. `file`, `files`, and `json` branches contain comments only. Do not claim these control types are implemented. Preserve `config_id` and the `__checkbox`, `__image`, `__imgs`, `__ueditor` field suffixes.
- **Source, S09:** `/userInfo` uses `sm12 md3` profile / `sm12 md9` edit layout, `110px` avatar, a brief tab and a form capped at `400px`. Its script posts to `/userInfo`, but the `#userInfoHead` click handler only returns false; do not promise working avatar editing. Update personal data in place; this is not the administrator's user-edit dialog. Existing tags and profile text are not a generalized activity-feed contract.
- **Source, S12:** `403.html` uses `ic_403.png` at `260px` height, a `72px` code, `20px` explanation and `ew-href='/main'` recovery. Public header/footer are missing; route integration and narrow/short-screen rendering are unverified. No dedicated `404.html` or `500.html` application template was found. The built-in Django `/admin/` is a different UI and outside this design specification.
- **Source/unverified, S12:** `generate/index.html` and example/example2 fragments plus scripts exist without matching includes in `application/urls.py`. Generator confirmation warns that files may be overwritten and batch action checks selection; this is not proof of a working generator route. A generic `common.detail` helper exists but no standalone business detail template is present. Do not invent those pages or endpoints.

### 21.7 Password and session commands

**Source, S01/S02/S08:** the account menu's `ew-event='psw'` loads `public\static\assets\libs\templets\tpl-password.html`. Its `.model-form` has `oldPassword`, `newPassword`, `rePassword`, required/tips validation, `psw` and `equalTo` validators supplied by `formX`, and `lay-equalTo='input[name=newPassword]'`. The `submit-psw` event posts JSON to `/updatePwd` via `func.ajaxPost`, then closes on the success callback; cancel uses `ew-event='closeDialog'`. Preserve these fields and validators, not the generic CRUD `password` field or an invented reset route. The separate user-table reset action and account logout are distinct confirmed commands; keep server-side session/authorization checks. Pending/error handling inherits the limitations in section 18.

## 22. Do / Don't

### Do

- Reuse existing Django template blocks, custom tags, Layui classes, modules, and event attributes.
- Keep CRUD pages dense, aligned, and keyboard-operable.
- Use the active theme for primary and selected states while preserving semantic colors.
- Preserve iframe tabs, cached state, permissions, routing, and server validation.
- Provide loading, empty, error, disabled, confirmation, and success states.
- Test the expanded rail, collapsed rail, mobile drawer, layers, and long Chinese labels.

### Don't

- Do not use giant headings, oversized empty space, marketing heroes, or decorative card mosaics.
- Do not add large radii, glass effects, heavy gradients, or repeated deep shadows.
- Do not mix several bundled themes in one view.
- Do not upgrade Layui APIs implicitly or replace EasyWeb shell behavior while making a visual change.
- Do not hide common actions in unlabeled icon-only controls.
- Do not remove table columns, validation, permissions, or workflow states merely to simplify the layout.
- Do not copy screenshots as layout truth when current v2.8.0 templates and CSS differ.

## 23. Agent Prompt Guide

### 23.1 Recommended prompt

```text
Read DESIGN.md before editing the UI. Implement this DjangoAdmin Django+Layui
2.8.0 admin workflow using the existing Django templates, custom template
tags, Layui 2.5.6 classes, EasyWeb iframe shell, default theme-cyan tokens,
compact density, component states, and responsive rules. Preserve routes,
permissions, menu data, DOM hooks, module loading, iframe tabs, validation,
and business behavior. Reuse installed components before adding CSS or JS.
```

### 23.2 Decision checklist

Before generating UI, answer:

1. Which existing template, layout block, custom tag, and JavaScript module own this workflow?
2. Is the current theme `theme-cyan`, another bundled theme, or a product override?
3. Which actions are primary, destructive, batch, row-level, or secondary?
4. Which loading, empty, validation, permission, success, and error states are required?
5. How does the view behave inside an iframe, after a tab refresh, and on mobile?
6. Which values come from server contracts and must not be renamed or reformatted?

## 24. Acceptance Checklist

The unchecked items below are acceptance criteria for a generated application, not a record of UI tests performed on this documentation update.

- [ ] The result looks like DjangoAdmin 2.8.0, not a generic modern dashboard.
- [ ] The default shell uses a `50px` header, `235px` sidebar, `40px` tabs, and `60px` desktop collapse.
- [ ] Default theme colors use `#001529` and `#1890FF`; legacy Layui greens are not misidentified.
- [ ] Typography remains compact, with `14px` body text and modest local headings.
- [ ] Existing Django blocks, template tags, Layui DOM, and module calls remain valid.
- [ ] Filters, table selection, pagination, row actions, and operation columns remain usable.
- [ ] Forms preserve labels, required state, validation, submit order, and loading behavior.
- [ ] Navigation, permissions, iframe tabs, cache behavior, routes, and external targets remain intact.
- [ ] Hover, focus, active, disabled, loading, empty, error, and success states are visible.
- [ ] Desktop expanded, desktop collapsed, and `<=768px` drawer states have been checked.
- [ ] Long Chinese text, narrow viewports, and dynamic values do not overlap.
- [ ] No unrelated framework, icon set, editor, router, or visual language was introduced.

### 24.1 Documentation checks

- [ ] Both editions agree on front matter, selectors, values, states, exceptions and evidence classifications, not merely heading counts.
- [ ] Every important rule maps to a pinned source, an inherited implementation or explicit guidance; bundled-only capabilities are not described as routed pages.
- [ ] Version remains `2.8.0`; links distinguish the current maintained files, commit-pinned files and the original release snapshot.
- [ ] UTF-8, Markdown links/tables/fences, source identifiers and the coverage matrix are checked; upstream source and local credentials remain excluded from Git.

### 24.2 Source checks

- [ ] Resolve the annotated upstream tag to its commit and compare reviewed files with the fixed upstream tree.
- [ ] Verify computed-rule reasoning for body shorthand reset, textarea minimum, table inner cells, semantic button specificity and theme/iframe propagation.
- [ ] Follow success, nonzero business status and network-error branches for login, save, delete, switches and master/detail selection; record absent cleanup rather than claiming it exists.

### 24.3 Runtime checks when a complete application is available

- [ ] Obtain the missing public templates/renderers and use isolated test data; do not use production databases or real destructive actions for verification.
- [ ] Inspect actual desktop/mobile screenshots and computed CSS, all 12 themes and iframe layers; exercise both shell variants only if the project exposes them.
- [ ] Test exact and adjacent breakpoints, narrow/short login, fixed-width forms, horizontal table scrolling and long text in both languages.
- [ ] Test valid/invalid/network-failed requests, empty master/detail, pending submits, switch rollback, uploads, authorization, tab refresh/cache/close and recovery.
- [ ] Verify keyboard reachability, focus return, dialog dismissal, accessible names, zoom, reduced motion and contrast. Static checks do not satisfy these items.

## 25. Known Gaps

- Missing public templates/custom renderers prevent a complete static reconstruction; some referenced edit templates are missing, and generator/example routing is not connected (sections 2/21).
- Actual UI runtime, business data, browser-computed fonts, all-theme integration, assistive technologies and uploaded media have not been tested in this audit. Dependency presence is not application coverage.
- Login transport failure can leave submit/loading pending; shared save and status helpers do not establish duplicate-submit prevention or rollback; dual-table empty-parent handling is incomplete (section 18).
- Fixed `625px`/`665px` form regions and hidden mixed-navigation group controls need narrow-screen checks. Extra themes are not loaded by login, and extra-theme slider selectors contain cross-theme mistakes (sections 4/20).
- Templates use zoom-limiting viewport metadata, many action anchors lack native keyboard semantics, and placeholders are not equivalent to associated labels. No complete reduced-motion/accessibility implementation was established (section 27).
- Shipped screenshots may show older versions; use them for orientation only. Editor selection, asset permissions and complete tag implementation remain unverified.
- This document preserves visible UI-facing routes/fields as integration constraints, but is not Python API, authorization, database or deployment documentation. No upstream code or dependency is changed by this document update.

## 26. Provenance

This specification targets upstream `v2.8.0`, source commit `b44c482c44b9462642fa7045ca7d71c34da6ff7c`. The tag object `edc768481d7ea8aa645e0c7451acc3de065fefd1` is not a commit. On 2026-09-08, 210 selected local source files matched their Git blob IDs in the nontruncated fixed upstream tree: templates, business scripts, shell/extension/Layui JS/CSS, URL/View files, requirements and LICENSE. This establishes the reviewed source baseline, not runtime correctness.

| ID | Pinned entry and related files in the same snapshot | Relevant evidence |
| --- | --- | --- |
| S01 | [templates/index.html](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/templates/index.html), `index2.html`, `application\index\views.py` and `urls.py` | Load order at 9-11; mixed navigation at 41/68; home at 123; View renders index at 77 |
| S02 | [module/admin.js](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/assets/module/admin.js), adjacent `index.js` | Minified line 1: `changeTheme`, `recoverState`, `btnLoading`, `popupRight`, `openTab`, cache and breadcrumb |
| S03 | [js/common.js](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/assets/js/common.js), `public\static\assets\libs\templets\tpl-theme.html` | Default at 4; extension registration; 12 choices and setting handlers |
| S04 | [module/admin.css](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/assets/module/admin.css) | Shell at 27/138/186/375; forms 1258; semantic buttons 1370; cyan 3395; colorful tabs 4852 |
| S05 | [layui/css/layui.css](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/assets/libs/layui/css/layui.css), sibling `layui.js`, `lay\modules\table.js`, `form.js`; `public\static\assets\css\theme-all.css` | Minified selectors/body shorthand, grid/forms, table response; extra-theme slider selectors at 212/504/796 |
| S06 | [templates/user/edit.html](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/templates/user/edit.html), `index.html`, `templates\public\.gitignore`, `widget\.gitignore` | Template inheritance, custom tags, fixed note width at 120; missing public files/renderers |
| S07 | [module/common.js](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/assets/module/common.js), adjacent `func.js`; `public\static\module\djangoadmin_user.js` | Minified `submitForm`, `ajaxPost`, `formSwitch`, `tableIns`, `treetable`; user columns at 55 |
| S08 | [templates/login.html](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/templates/login.html), `public\static\module\djangoadmin_login.js`, `public\static\assets\libs\templets\tpl-password.html` | Local CSS at 25-168; handlers: submit, success, error, captcha; password fields and submit |
| S09 | [templates/config_web/index.html](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/templates/config_web/index.html), `templates\dict`, `templates\config`, `templates\user_info`; matching `djangoadmin_dict/config/configweb/userInfo.js` | Master/detail selection; configuration type branches and field suffixes; profile layout |
| S10 | [module/notice/notice.js](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/assets/module/notice/notice.js), `module\dropdown\dropdown.js` | Notice defaults at 35-94; dropdown click/hover close handlers |
| S11 | [module/djangoadmin_role.js](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/module/djangoadmin_role.js), `djangoadmin_menu.js`, `application\upload\urls.py` | Role tree 71-107; menu transfer 119-150; upload endpoints 49-53 |
| S12 | [application/urls.py](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/application/urls.py), `templates\403.html`, `main.html`, `analysis\index.html`, `generate\index.html`, `example`, `example2` | Registered route families; 403 styling; chart/metric layout; disconnected fragments |
| S13 | [LICENSE](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/LICENSE), upstream README, file headers, `public\static\assets\images`, `libs\layui\font` | Apache-2.0 text, additional authorization notices, original asset locations |
| S14 | [requirements.txt](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/requirements.txt) | Python dependency pins, not a frontend lockfile or proof of installed runtime |

This is an independent design-system document for AI coding agents. It is not official DjangoAdmin, Django, Layui, EasyWeb, or Google Stitch documentation. Use of the upstream software remains subject to its own license, README, copyright notices, and authorization requirements.

### 26.1 Assets and licensing boundary

Use the original local `layui-icon` font and matching CSS, `logo.png`, `favicon.ico`, `bg-login.png`, `ic_403.png`, and theme thumbnails where the application already references them. System fonts depend on the user's OS; do not bundle font binaries without appropriate rights. Existing remote analytics/compatibility scripts are deployment dependencies, not required new-page visual assets.

The documentation repository's MIT license covers its original prose only. Upstream LICENSE contains Apache-2.0 text, while application headers add restrictions on copyright marks, redistribution and authorization; `admin.css` names EasyWeb licensing. Do not resolve these differences by claiming that all bundled images, fonts, editors or extension code are MIT/free to redistribute. Asset-by-asset and third-party license compatibility remains unverified; obtain the applicable authorization before copying assets or publishing derived software. No source/asset snapshot is distributed here.

## 27. Accessibility and Content Contracts

### 27.1 Accessibility: evidence versus required new work

| Area | Source observation | Guidance for an authorized implementation |
| --- | --- | --- |
| Keyboard | Many shell actions are `<a ew-event>` without `href`; dropdown hover and icon tips are mouse-driven | Provide keyboard activation, visible focus and names while preserving hooks; do not equate `title`/`lay-tips` with complete accessibility |
| Forms | Some labels lack `for`/matching IDs; login uses placeholders; native controls may be replaced by Layui DOM | Associate persistent labels/errors with the actual focusable control; preserve native values and form rendering |
| Dialogs | Layer APIs and skins exist, but focus trapping/return and iframe focus order were not validated | Test Tab/Shift+Tab, dismissal, focus return and clear accessible dialog titles; do not assume Escape is universally enabled |
| Contrast | Source palettes include low-contrast normal-size white text (section 4.4) | Measure actual states and propose explicitly named overrides; keep text/icon meaning as well as color |
| Zoom/motion | Shell/login use `maximum-scale=1`; source animation rules are not a complete reduced-motion system | For new work permit zoom and honor `prefers-reduced-motion`; record any upstream markup/CSS change separately |

Evidence: S01/S04/S08/S10. No screen-reader or conformance certification is implied.

### 27.2 Values, language, and long content

- **Source, S07/S09/S11:** `create_time`/`update_time` table templates multiply Unix seconds by `1000` and format `yyyy-MM-dd HH:mm:ss` via `layui.util.toDateString`. Preserve seconds versus milliseconds; there is no confirmed global timezone-formatting contract. Birthday is a separate date value, not automatically a timestamp.
- **Source:** switch storage is `1/2`, not boolean `true/false`; visible text varies between normal/in-use/disabled by page. Gender uses `gender_name`; record IDs and phone numbers are identifiers, not numbers to reformat with thousands separators. Preserve status, menu type, target and permission values independently of display text.
- **Guidance:** use an explicit placeholder such as `--` for unknown values only when agreed with the data owner; never turn missing data into `0`, a real date or a success state. Escape server text before HTML insertion; the presence of template-string HTML in source is not permission to inject untrusted values.
- **Source:** iframe titles have a `160px` cap with ellipsis; rendered cells use clipped single-line content, and base narrow-form labels may ellipsize. **Guidance:** provide access to full critical text through the existing detail/tip mechanism; allow long notes/URLs to wrap where appropriate, without changing stored values or hiding actions.
- These English/Chinese documents specify the same UI. They do not mean the application has a language switch, translation catalog, RTL support or locale-aware formatting. Existing UI copy is primarily Chinese. New English labels need width checks and agreed translation; do not rename API fields or add a language mode just because both documents exist.

## 28. Coverage Map

Status describes documentation coverage at the stated scope, not a successful runtime test. **Complete** means the relevant visible contract is specified; **partial** means useful evidence exists but wiring/states/renderers remain limited; **missing** means implementation is absent; **not applicable** means outside this UI; **unverified** means integration cannot be established.

| Module / route or template | Status | Evidence and scope |
| --- | --- | --- |
| `/index`, `/main`, mixed shell; alternative `index2.html` | Complete (static) | S01/S02/S12; sections 7/16/20/21; alternate template is not a route |
| Twelve themes, settings, iframe propagation | Partial | S02-S05; section 4 documents geometry, missing visible settings entry and theme exceptions |
| Typography, density, surfaces, layers, motion | Complete (static) | S04/S05/S08; sections 4-10; no pixel/contrast conformance claim |
| `user`, `role`, `level`, `position`, `member`, `memberlevel` CRUD | Partial | Corresponding application routes, template folders and business modules; sections 13/14/18; missing public renderers |
| `dept`, `menu`, `city`, `itemcate` hierarchy | Partial | `itemcate` maps to `templates\item_cate`; S07/S11 and matching modules; tree parent IDs/selection, section 19 |
| `item`, `link`, `adsort`, `ad`, `notice` CRUD | Partial | `adsort` maps to `templates\ad_sort`; shared list/edit patterns plus image/content fields; no invented workflows |
| `/dict`, `/dictdata`, `/config`, `/configdata` | Partial | S09; master/detail and embedded forms covered, empty-parent recovery and referenced missing edit templates noted |
| `/configweb/index`, `/userInfo` | Partial | S09; field dispatch, suffixes and profile pattern covered; renderer/overflow limits noted |
| `/login`, `/captcha`, `/updatePwd`, `/logout` | Partial | S01/S02/S08 and password template; session/auth APIs retained, login error defect documented; no credential-store certification |
| `/analysis/index`, dashboard metrics/charts | Partial | S12; actual grid and chart containers, no complete live-data failure states |
| Role permission dialog, menu transfer | Complete (static) | S11; section 19, request/selection fields preserved; runtime authorization still unverified |
| Upload/date/city/editor custom tags | Partial | S06/S09/S11; visible calls and routes, absent renderer implementations |
| Steps/tags/xmSelect/cascader/notice and utility extensions | Partial (dependency only) | S03/S10/S11; no assertion of page-level use for every module |
| `403.html` | Unverified integration | S12; layout and home link covered; public includes/HTTP integration not confirmed |
| Generator/example/example2; generic detail helper | Unverified integration | S12/S07; fragments/helper exist without matching routed standalone pages |
| Configuration `file`/`files`/`json` fields | Missing implementation | S09, comment-only branches; not generated as working controls |
| Dedicated 404/500, application-wide language switch | Missing implementation | Not found in inspected templates/routes; do not invent |
| Django built-in `/admin/`, business backend internals | Not applicable | Separate interface or out-of-scope contract ownership |
| Keyboard/assistive technology/all-state responsive QA | Unverified | Section 24.3/27; requires a complete running application |

### 28.1 Maintaining this version

This is a documentation update within `versions\2.8.0`, not an upstream dependency upgrade or a new revision number. `main` carries maintained `2.8.0` documents. The existing Git tag `v2.8.0` and original Release attachments retain the first publication; the same Release description links to the updated commit. Use a full documentation commit SHA for reproducible downloads and the upstream commit above for source evidence. See [AUDIT.md](AUDIT.md) for the baseline and validation record.
