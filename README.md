# DjangoAdmin-design-md

[简体中文](README.md) | [English](README.en-US.md)

[![DjangoAdmin](https://img.shields.io/badge/DjangoAdmin-2.8.0-1890FF)](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/tree/v2.8.0/)
[![Layui](https://img.shields.io/badge/Layui-2.5.6-009688)](https://github.com/layui/layui/releases/tag/v2.5.6)
[![DESIGN.md](https://img.shields.io/badge/DESIGN.md-AI%20ready-001529)](https://stitch.withgoogle.com/docs/design-md/overview/)
[![License](https://img.shields.io/badge/license-MIT-595959)](LICENSE)

面向 AI 编码 Agent、按上游版本维护的 DjangoAdmin Django+Layui 后台设计系统文档。

`DESIGN.md` 是 Google Stitch 提出的设计系统文档格式：用纯文本 Markdown 记录设计系统，让 AI 编码 Agent 能够生成风格一致的 UI。它描述界面的视觉结果、后台壳层、信息密度、组件状态和响应式规则，不替代 DjangoAdmin、Django、Layui 或 EasyWeb 的 API 文档。

本仓库从 DjangoAdmin Django+Layui 官方 `v2.8.0` 标签源码提取真实的颜色、字体、尺寸、间距、圆角、阴影、主题、布局与交互状态，并按 DjangoAdmin 版本独立维护。

## DESIGN.md 的目的与用途

DjangoAdmin 的视觉规则分散在 Django 模板、EasyWeb 后台壳层、Layui 2.5.6、主题样式和业务组件中。本规范把这些事实整理成 AI Agent 可直接读取的上下文，主要用于：

- 新建用户、角色、菜单、部门、字典、日志和设置页面时复用既有设计语言
- 修改既有页面时保持侧栏、顶栏、iframe 标签、筛选、表格、表单和弹层一致
- 评审桌面、折叠侧栏、移动抽屉、主题切换和响应式网格状态
- 升级 DjangoAdmin 时通过版本目录选择与上游标签匹配的规范

它不定义 URL、权限、Django View、模板标签、数据模型或业务流程；这些契约仍以实际项目代码为准。

## 设计场景

本仓库服务数据密集型后台 Admin 管理系统，不用于营销官网、内容型门户或消费端应用。规范重点覆盖：

- 深色侧栏、浅色顶栏、iframe 多标签工作区和可折叠导航
- 仪表盘指标、图表、快捷入口、动态、状态与版本信息
- CRUD 筛选、数据表格、树表、分页、批量操作和行内操作
- 新增、编辑、关联选择、登录、密码、个人资料和系统设置表单
- 弹层、右侧抽屉、通知、加载、日期、上传、树、步骤和扩展选择器

目标是保持 DjangoAdmin v2.8.0 原生的紧凑密度、清晰层级和高频操作效率，而不是套用另一套通用仪表盘视觉语言。

## 支持版本

| DjangoAdmin 版本 | 内置 Layui | 英文标准版 | 简体中文版 | GitHub Release |
| --- | --- | --- | --- | --- |
| `2.8.0` | `2.5.6` | [DESIGN.md](versions/2.8.0/DESIGN.md) | [DESIGN.zh-CN.md](versions/2.8.0/DESIGN.zh-CN.md) | [v2.8.0](https://github.com/turtoncarllyle/DjangoAdmin-design-md/releases/tag/v2.8.0) |

版本目录与上游官方标签 `v2.8.0` 对齐，Git 标签和 Release 同样使用 `v2.8.0`。英文 `DESIGN.md` 是默认的生态兼容版本；中文版保持相同章节、令牌、数值和规则。后续版本使用独立的 `versions\<版本号>` 目录，旧版本不原地覆盖。

## 使用方法

1. 选择与项目 DjangoAdmin 版本一致的目录。
2. 将英文版或中文版下载到项目根目录，并命名为 `DESIGN.md`。
3. 要求 AI 编码 Agent 在生成或修改后台界面前先读取该文件，同时保留现有 Django 模板、Layui DOM、类名、模块加载和业务行为。

Windows PowerShell 下载英文标准版：

```powershell
Invoke-WebRequest `
  -Uri "https://raw.githubusercontent.com/turtoncarllyle/DjangoAdmin-design-md/main/versions/2.8.0/DESIGN.md" `
  -OutFile ".\DESIGN.md"
```

下载简体中文版：

```powershell
Invoke-WebRequest `
  -Uri "https://raw.githubusercontent.com/turtoncarllyle/DjangoAdmin-design-md/main/versions/2.8.0/DESIGN.zh-CN.md" `
  -OutFile ".\DESIGN.md"
```

示例提示词：

```text
请读取项目根目录的 DESIGN.md，严格按照 DjangoAdmin Django+Layui 2.8.0
的后台壳层、theme-cyan 令牌、Layui/EasyWeb 组件组合、信息密度和响应式
规则实现这个页面。保留现有 Django 模板标签、DOM、类名、iframe 标签页、
模块加载、权限和业务交互契约。
```

## 规范覆盖范围

- 默认 `theme-cyan` 深色菜单与蓝色强调，以及 12 套内置主题的扩展契约
- 颜色角色、字体层级、间距、圆角、边框、阴影和动效
- `235px` 侧栏、`60px` 折叠态、`50px` 顶栏和 `40px` iframe 标签栏
- 按钮、筛选、表单、选择器、表格、树表、卡片、菜单、标签和分页
- Layer、右侧抽屉、加载、通知、上传、日期、步骤、城市与多选扩展组件
- `768px` 后台壳层断点与 Layui `450 / 768 / 992 / 1200px` 网格边界
- 面向 AI Agent 的页面配方、Do / Don't、提示词和验收清单

## 版本与来源

当前规范基于 [DjangoAdmin Django+Layui v2.8.0](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/tree/v2.8.0/) 标签源码，对应上游提交 [`edc7684`](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/commit/edc768481d7ea8aa645e0c7451acc3de065fefd1)。模板明确显示 DjangoAdmin `v2.8.0`，内置 `layui.js` 声明 Layui `2.5.6`，`admin.css` 声明 EasyWeb iframe `3.1.8`。

主要事实来源为 `templates\index.html`、`templates\login.html`、`templates\main.html`、`public\static\assets\module\admin.css`、`public\static\assets\css\theme-all.css`、`public\static\assets\js\common.js` 和内置 Layui 样式。默认配置采用 `theme-cyan`：`#001529` 侧栏与 `#1890FF` 主强调色；基础层仍保留 Layui 的 `#009688` 和 `#5FB878`，规范明确区分这些角色。

本仓库只发布独立整理的设计系统文档，不复制上游源码，不隶属于 DjangoAdmin、Django、Layui、EasyWeb 或 Google Stitch，也不代表其官方认可。相关名称和标识归各自权利人所有。

## 许可

本仓库原创文档采用 [MIT License](LICENSE) 发布。使用 DjangoAdmin 及其第三方依赖时，仍应遵守上游 `v2.8.0` 仓库中的许可证、README、版权声明和授权要求。
