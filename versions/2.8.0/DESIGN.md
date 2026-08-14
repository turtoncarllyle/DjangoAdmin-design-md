---
version: "2.8.0"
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
  font_family: '"Helvetica Neue", Helvetica, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", Arial, sans-serif'
  base_size: "14px"
  base_line_height: "24px"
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

## 2. Version and Runtime Contract

- DjangoAdmin: `2.8.0`, displayed by `templates\index.html`, `templates\index2.html`, and `templates\main.html`
- Upstream tag: `v2.8.0`, commit `edc768481d7ea8aa645e0c7451acc3de065fefd1`
- Bundled Layui: `2.5.6`, declared by `public\static\assets\libs\layui\layui.js`
- Admin shell: EasyWeb iframe `3.1.8`, declared by `public\static\assets\module\admin.css`
- Default theme: `theme-cyan`, configured by `public\static\assets\js\common.js`
- Module loading: `layui.use(...)`, with extension base `assets/module/`
- Content model: iframe multi-tab by default; single-view behavior remains supported by the shell
- Menu model: server-rendered Django template data with `lay-href`, `ew-href`, and external `target` handling

Generated UI must use the component versions already installed in the project. Do not assume APIs from current Layui releases, introduce a second CSS framework, replace the icon font, or add a SPA router unless the task explicitly requests a migration.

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
| Primary soft | `#F0FAFF` | Quiet selected and hover backgrounds |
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

Semantic color must not be reassigned to arbitrary categories. Destructive operations remain red even when the active theme is red, green, pink, or purple; use label text and icons to preserve meaning.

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

Apply one theme class at the shell root. Do not mix sidebar rules from one theme with buttons or dialogs from another. Product-specific theme overrides may replace this table, but they must remain internally consistent.

### 4.4 Contrast and state rules

- Use white text on solid primary, warning, danger, and dark navigation backgrounds.
- Use `#595959` or darker for normal text on white; reserve muted gray for secondary metadata.
- Show hover, selected, focused, disabled, loading, and danger states through more than color alone when practical.
- Keep borders visible against both white surfaces and the pale workspace.
- Preserve recognizable focus feedback; do not remove it to make controls look flatter.

## 5. Typography

### 5.1 Font family

Use the source stack:

```css
"Helvetica Neue", Helvetica, "PingFang SC", "Hiragino Sans GB",
"Microsoft YaHei", Arial, sans-serif
```

The bundled Layui fallback includes Tahoma. Existing project order takes precedence. Use the bundled `layui-icon` font only for icons, never for ordinary text.

### 5.2 Type scale

| Role | Size | Weight / line height |
| --- | --- | --- |
| Default body, controls, menu, table | `14px` | `400`, approximately `24px` body rhythm |
| Compact metadata, small button, close icon | `12px` | `400` |
| Admin dialog title | `16px` | regular to medium |
| Login title | `18px` | `400` |
| Large control or login button | `16px` | `400` |
| Dashboard metric | `36px` | `400`, `36px` line height |
| Dashboard metric unit | `24-26px` | `400` |
| Shortcut icon | `26-36px` | icon font |

Do not introduce viewport-scaled typography or marketing-sized headings. Keep letter spacing at `0` and favor familiar Chinese system fonts.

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

- `<450px`: extra-small phone behavior
- `450-767px`: small/mobile grid range
- `768-991px`: tablet and compact desktop range
- `992-1199px`: standard desktop range
- `>=1200px`: large desktop range

The admin shell changes at `768px`; that behavioral boundary is more important than merely wrapping grid columns.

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
- Loading buttons retain dimensions, hide prior children, show a size-matched loading label, reduce opacity, and block repeated clicks.
- A disabled button uses `#FBFBFB`, `#E6E6E6`, and `#C9C9C9`; never rely on opacity alone.

## 13. Forms and Selection Controls

### 13.1 Standard controls

- Default `theme-cyan` input, select, textarea shell, and xmSelect height is `36px`; the Layui base is `38px`.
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
- Status switches may show explicit text such as normal/disabled. Update state only after the server contract succeeds.
- Keep select dropdowns aligned to their trigger; use fixed positioning only where the existing `ew-select-fixed` behavior requires it.
- Use xmSelect for multi-selection and tree selection rather than building tags by hand.

## 14. Tables, Filters, and Pagination

- Treat the table as the primary surface on CRUD list pages.
- Keep filters in a `.layui-form.toolbar` immediately above the table. Use inline labels, standard inputs, and visible query/add/batch commands.
- Long filter sets may use the existing expand/collapse pattern; keep common filters visible and mark hidden rows with the source class.
- Table cells use `14px`, `20px` line height, and dense `5px 0` view padding. Preserve fixed checkbox, identifier, and operation columns when present.
- Use explicit widths for fields that need stable scanning. Allow long text to ellipsize or wrap only when the content contract permits it.
- Use sorting only on meaningful fields. Keep selection, pagination, row actions, empty, loading, and error states visible.
- Pagination remains adjacent to the table and uses the active primary for the current page. Page input height is `26px` in the table footer.
- Use the mini table-toolbar treatment only when it does not overlap filters, headings, or narrow viewports.
- Do not replace a dense table with a card grid unless the information and workflow truly become object-centric.

## 15. Cards, Panels, and Dashboard Content

- A standard card has `15px` bottom margin, `2px` radius, a white surface, and a very light shadow.
- Card headers are `42px` high with `0 15px` padding and a `#F6F6F6` divider.
- Dashboard metric cards may use a `36px` number with compact labels and a small status badge.
- Shortcut blocks use `16px` padding, centered labels, and one colored `26-36px` icon. Their hover shadow is subtle.
- Use the 12-column grid to reflow four metric cards from `3` columns each to `6` and then `12` as width decreases.
- Charts live in stable-height regions and must include loading, no-data, and failed states.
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
- Dropdown menus align to their trigger, use white surfaces and thin borders, and close when focus moves away.
- Confirm destructive operations with explicit object and consequence language; do not use a generic confirmation for every harmless command.
- Trap focus in new modal behavior, return focus to the trigger on close, and keep keyboard dismissal consistent with existing Layer behavior.

## 18. Feedback, Status, and Loading

- Use message/toast feedback for short outcomes and inline feedback for field-specific errors.
- Use notice panels or persistent status rows for information the user may need to revisit.
- Loading indicators overlay the affected region, not the entire application unless startup or authentication is blocked.
- The shell includes ball, signal, rubik, and simple loaders; use one style consistently in a workflow.
- Success, warning, danger, info, and neutral states retain stable semantics across themes.
- Status badges should pair concise text with color. Do not communicate status with color alone.
- Keep retry, empty, permission-denied, and system-error states distinct.

## 19. Extended Components

- **Date and time:** use bundled laydate. On mobile, range panels become full-width within a `95%` maximum and stack their calendar sections.
- **Uploads:** preserve source upload validation, progress, preview, removal, and error behavior. Image and album controls use the Django template tags already present.
- **Trees and tree tables:** keep indentation, expansion, selection, loading, and permission state. Do not replace hierarchy with flat chips.
- **Steps:** use the active theme for completed/current steps and keep labels concise.
- **Tags and badges:** use tags for removable values and badges for compact state; they are not general navigation controls.
- **City/cascader:** keep active path and hierarchy visible. Dropdowns must stay within the viewport.
- **Rich text:** use the installed editor and its existing asset/configuration contract; do not introduce another editor casually.
- **Charts:** follow dashboard color usage, provide legends and tooltips, and avoid color-only differentiation for critical comparisons.

## 20. Responsive Behavior

### 20.1 Shell breakpoint

At `<=768px`:

- Shift the `235px` shell rail off canvas by default.
- Use the same collapse command to open it as a drawer.
- When open, shift the shell and show a translucent `rgba(0,0,0,.25)` shade over content.
- Close the drawer after an internal navigation choice.
- Hide nonessential header utilities before compressing account and navigation targets.
- Keep modal width within `calc(100% - 30px)` unless the layer explicitly owns the full screen.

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

## 25. Known Gaps

- Runtime theme selection can be changed or persisted by a consuming project; inspect the active class before applying the default palette.
- Bundled screenshots may reflect older application states and do not always match the v2.8.0 templates exactly.
- Some third-party modules carry their own visual rules and versions; preserve their local CSS where this document does not define a token.
- Accessibility behavior is not comprehensively documented by the source. New work should add labels, keyboard reachability, focus visibility, and appropriate contrast without breaking Layui behavior.
- This specification normalizes source values but does not document Python APIs, model fields, permissions, database behavior, or deployment.

## 26. Provenance

This specification was derived from the official DjangoAdmin Django+Layui `v2.8.0` source at commit `edc768481d7ea8aa645e0c7451acc3de065fefd1`. Primary evidence includes:

- `templates\index.html`, `templates\index2.html`, `templates\login.html`, and `templates\main.html`
- CRUD templates such as `templates\user\index.html` and `templates\user\edit.html`
- `public\static\assets\module\admin.css` and `public\static\assets\module\index.js`
- `public\static\assets\css\theme-all.css` and `public\static\assets\js\common.js`
- Bundled Layui 2.5.6 CSS and JavaScript under `public\static\assets\libs\layui`

This is an independent design-system document for AI coding agents. It is not official DjangoAdmin, Django, Layui, EasyWeb, or Google Stitch documentation. Use of the upstream software remains subject to its own license, README, copyright notices, and authorization requirements.
