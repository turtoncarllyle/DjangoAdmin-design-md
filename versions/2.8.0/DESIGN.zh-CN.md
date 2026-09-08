---
version: "2.8.0"
upstream_tag: "v2.8.0"
upstream_commit: "b44c482c44b9462642fa7045ca7d71c34da6ff7c"
evidence: "static-source-audit"
name: "DjangoAdmin Django+Layui"
description: "从源码提取的 DjangoAdmin 2.8.0 设计规范，覆盖紧凑后台壳层、默认藏青蓝主题、Layui 组件、iframe 标签和数据密集型工作流。"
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

# DjangoAdmin Django+Layui 2.8.0 设计系统

## 1. 概述

DjangoAdmin Django+Layui 2.8.0 是一套由 Django 模板、EasyWeb iframe 后台壳层、Layui 2.5.6 和项目扩展模块共同组成的紧凑型后台界面。其默认视觉标识是 `#001529` 藏青侧栏、白色 `50px` 工具顶栏、蓝色 `#1890FF` 操作语言、浅灰 `#F5F7F9` 工作区、白色任务表面和持久的 iframe 标签栏。

本文描述 AI 编码 Agent 必须保留的视觉结果和组合规则，不替代 URL 路由、权限、Django View、模板标签、菜单数据、iframe 生命周期、Layui 模块 API 或应用业务逻辑。

### 1.1 适用范围

本规范适用于：

- 仪表盘、指标、图表、快捷入口、动态和状态概览
- CRUD 筛选、表格、树表、分页、批量操作和行内操作
- 新增、编辑、详情、登录、密码、个人资料和设置表单
- 主壳层、可折叠导航、iframe 标签、主题选择和反馈
- 上传、日期、城市、树、步骤、标签、多选、通知和加载扩展组件

不要把它用作营销落地页、内容站、消费端商城或替代组件框架的视觉基础。

### 1.2 来源优先级

规则冲突时按以下顺序处理：

1. 使用项目中已有的模板、DOM、类名、权限和运行时行为
2. DjangoAdmin 2.8.0 应用模板及业务专用覆盖
3. `public\static\assets\module\admin.css` 中的 EasyWeb 样式和当前主题样式
4. 内置 Layui 2.5.6 基础样式及扩展模块
5. 本文归一化后的设计指导

除非任务明确要求改变，否则保留正在工作的局部覆盖。不要以“现代化”为由替换 Django 模板标签、Layui 类名或 iframe 导航。

### 1.3 视觉气质

界面应当显得务实、有序、信息密集。使用小字号、对齐控件、中性表面、细边框和克制阴影。颜色用于标识操作和状态，而不是装饰页面。用户应能快速扫描大量记录并重复操作，不必穿越超大卡片或过量留白。

### 1.4 读取方式与证据分类

生成界面前先读第 2、25 节，再读对应组件/页面和第 27-28 节。本文可独立提供视觉指导；相邻的[审计记录](AUDIT.md)说明纠错及发布历史。

- **源码事实：** 固定源码快照中存在的声明、模板或应用事件处理。
- **依赖继承：** 内置 Layui/EasyWeb/扩展组件提供的行为，不代表每个页面都启用。
- **建议规则：** 新增工作的约束，不代表上游已经实现或通过验收。未单独标注的“必须”“保持”“不要”等指令均属于建议规则。
- **待验证：** 源码缺失、接入关系未确认，或需要实际浏览器/服务端测试的行为。

证据编号 `S01-S14` 对应第 26 节的固定版本文件。路径相对于上游源码快照，而不是本文档仓库。不要因为依赖文件存在就推断页面使用了它，也不要把建议规则转化为新增路由或业务契约。

## 2. 版本与运行时契约

- DjangoAdmin：`2.8.0`，由 `templates\index.html`、`templates\index2.html` 和 `templates\main.html` 显示
- 上游标签：`v2.8.0`；注释标签对象 `edc768481d7ea8aa645e0c7451acc3de065fefd1`，解引用后的源码提交 `b44c482c44b9462642fa7045ca7d71c34da6ff7c`。两者是不同的 Git 对象。
- 内置 Layui：`2.5.6`，由 `public\static\assets\libs\layui\layui.js` 声明
- 后台壳层：EasyWeb iframe `3.1.8`，由 `public\static\assets\module\admin.css` 声明
- 默认主题：`theme-cyan`，由 `public\static\assets\js\common.js` 配置
- 模块加载：`layui.use(...)`，扩展模块根路径为 `assets/module/`
- 内容模型：默认 iframe 多标签，同时保留壳层的单视图能力
- 菜单模型：Django 服务端模板数据，结合 `lay-href`、`ew-href` 和外链 `target`

生成的界面必须使用项目内已安装的组件版本。除非任务明确要求迁移，不要假设当前 Layui 新版本 API，不要引入第二套 CSS 框架、替换图标字体或增加 SPA 路由。

### 2.1 加载、级联与源码边界

**源码事实，S01-S05：** `index.html` 和 `index2.html` 依次加载 `layui.css`、`admin.css?v=318`、`theme-all.css?v=318`。`common.js` 配置模块路径并加载 `admin`、`base`、`common`、`func`。`318` 是缓存标识，不是 Layui 或文档版本。`requirements.txt` 固定 `Django==4.1.3`；这份快照没有前端包清单/锁文件。前端版本以随包文件头为准，不以当前在线 API 文档为准。

第 1.2 节是归属优先级，不替代 CSS 级联：仍需核对 `!important`、选择器权重、声明顺序、属性继承和最小尺寸。front matter 和下文 `space-*` 是文档归纳的别名，不是应用导出的 CSS 自定义属性。

**待验证，S06/S07：** `templates\public` 和 `widget` 都只有 `.gitignore`，缺少 `public/layout.html`、`public/form.html`、`public/header.html`、`public/footer.html`，而 CRUD 页面依赖它们。保留可见的 `content` block、模板标签、`tableList`、`toolBar`、`lay-filter` 和应用全局变量 `A`/`cUrl`；不得虚构缺失的渲染器，也不能假定这份快照可以完整运行。部分 View 还引用缺失的 `dict/edit.html`、`config/edit.html`，尽管常规双表界面使用内嵌表单模板。

## 3. 设计原则

1. **操作优先于装饰。** 优先优化筛选、比较、编辑、确认和返回上下文。
2. **紧凑但可读。** 操作文本保持 `12-14px`，常用控件保持 `28-38px`，并使用一致对齐。
3. **稳定的单一壳层。** 侧栏、顶栏、页脚和 iframe 标签栏保持稳定，工作视图在其中切换。
4. **遵循当前主题。** 选中和主要操作跟随当前主题类；新视图不得硬编码冲突的强调色。
5. **语义保持稳定。** 信息、警告、危险、禁用和成功状态不因主题改变而改变含义。
6. **常用操作优先显示。** 常用筛选和命令保持可见，次要选项放入展开筛选、下拉、弹层或右侧抽屉。
7. **保留源码契约。** 复用 Django block、自定义模板标签、Layui DOM、事件属性和模块调用。

## 4. 颜色系统

### 4.1 默认 `theme-cyan`

| 角色 | 数值 | 用途 |
| --- | --- | --- |
| 主色 | `#1890FF` | 主按钮、激活导航、选中控件、分页、日期、进度 |
| 主色悬停/聚焦 | `#40A9FF` | 输入聚焦和交互悬停边界 |
| 主色浅底 | `#F0FAFF` | 城市选择器悬停表面，不是全局选中背景 |
| 侧栏与 Logo | `#001529` | 展开侧栏、Logo 区和折叠浮层 |
| 顶栏 | `#FFFFFF` | 全局工具顶栏 |
| 表面 | `#FFFFFF` | 卡片、表格、表单、标签、菜单、弹层 |
| 工作区 | `#F5F7F9` | 页面画布和任务表面之间的间隔 |
| 次级表面 | `#F6F6F6` / `#F2F2F2` | 标签悬停、表头、禁用或弱强调区域 |
| 边框 | `#E6E6E6` | 输入框、表格、面板、下拉、分隔 |
| 强文本 | `#333333` | 标题和高强调标签 |
| 正文 | `#595959` | 主要操作内容 |
| 次级文本 | `#666666` / `#8C8C8C` | 描述、弹层控制、次级元数据 |
| 占位文本 | `#CCCCCC` | 输入框占位文字 |
| 彩色底前景 | `#FFFFFF` | 实色操作背景上的文字和图标 |

默认主题是蓝色，即使内置 Layui 基础层仍然是绿色。启用 `theme-cyan` 时，不要把 `#009688` 误当成 DjangoAdmin 2.8.0 默认强调色。

### 4.2 旧版基础色与语义色

| 角色 | 数值 | 用途 |
| --- | --- | --- |
| Layui 旧版主色 | `#009688` | 主题覆盖前的基础回退、旧标题规则和浮动操作 |
| 旧版成功色 | `#5FB878` | 成功文本、穿梭组件回退及部分旧控件 |
| 普通/信息按钮 | `#1E9FFF` | 信息型或普通操作 |
| 信息文本 | `#01AAED` | 信息文字和指示 |
| 警告 | `#FFB800` | 需要注意且可撤销的操作 |
| 危险 | `#FF5722` | 删除、破坏性操作、表单危险状态 |
| 必填标记 | `#ED4014` | 必填字段星号 |
| 禁用文本 | `#C9C9C9` / `#D2D2D2` | 禁用标签和控件 |

**源码事实，S04/S07：** `body .layui-btn.layui-btn-normal`、`-warm`、`-danger`、`-primary` 在主题下仍保留语义按钮背景，禁用样式使用 `!important`。部分既有非交互分类标签也复用这些类，例如 `djangoadmin_user.js:67` 的性别。换肤时保留现有映射；**建议规则：** 不要根据红色分类标签推断存在破坏性操作，也不要引入新的含糊纯色语义。

### 4.3 主题扩展契约

DjangoAdmin 2.8.0 内置 12 种视觉选择：基础 Admin、蓝、绿、紫、红、藏青、白、粉、炫彩、橙、浅绿和深绿。

| 主题 | 主色 | 壳层特征 |
| --- | --- | --- |
| 基础 Admin | `#009688` | `#191A23` 深色壳层与经典 Layui 绿色 |
| 蓝色 | `#3C8DBC` | 蓝色顶栏与 `#222D32` 侧栏 |
| 绿色 | `#00A65A` | 绿色顶栏与 `#222D32` 侧栏 |
| 紫色 | `#722ED1` | 紫色顶栏与 `#222D32` 侧栏 |
| 红色 | `#DD4B39` | 红色顶栏与 `#28333E` 侧栏 |
| 藏青，默认 | `#1890FF` | 白色顶栏与 `#001529` 侧栏 |
| 白色 | `#2D8CF0` | 白色顶栏/侧栏与蓝色选中态 |
| 粉色 | `#FB7299` | 白色顶栏/侧栏与粉色选中态 |
| 炫彩 | `#2D8CF0` 加各菜单色 | 白色壳层与彩色菜单图标 |
| 橙色 | `#FF7800` | 橙色顶栏与 `#191A23` 侧栏 |
| 浅绿色 | `#00CED1` | 青绿色顶栏与深色侧栏 |
| 深绿色 | `#009688` | 经典青色顶栏与深色侧栏 |

**源码事实，S02/S03：** `admin.changeTheme` 给每个文档的 `body` 添加主题类，保存 `defaultTheme`，并递归访问可达 iframe，但不会注入缺失的样式表。状态恢复时已保存设置优先于 `common.js` 默认值；跨域/不可达 iframe 通过受保护调用跳过。基础 Admin 指没有主题类，不是 `theme-admin`。橙/浅绿/深绿依赖 `theme-all.css`，另八个命名主题位于 `admin.css`。选择模板列出全部 12 种，但两个壳层都没有主题设置按钮：这是可用的壳层能力，不是始终可见的工作流。

**源码事实，S04/S05：** 主题还会改变尺寸。藏青/白/粉/炫彩的默认按钮为 `36px`、大按钮 `42px`、控件圆角 `4px`；基础/蓝/绿/紫/红/橙/浅绿/深绿保留基础 `38px`/`44px` 和 `2px`，除非具体组件覆盖。白、粉主题的卡片取消基础阴影并改为 `4px` 圆角。炫彩标签项高 `32px`、顶部内缩 `8px`、间隔 `6px`、圆角 `4px`，取消激活下划线，不是默认的 `40px` 标签样式。藏青主题顶栏与 iframe 标签激活线是 `#001529`，不是主蓝色；日期范围选中底为 `rgba(24,144,255,.1)`。

主题选择器覆盖表单、分页、laydate、transfer、进度、滑块、steps、tagsInput、xmSelect、cascader 和 city-picker，但不能据此断言图表 canvas、编辑器 iframe 内容、zTree 或通知自动换肤。`theme-all.css:212/504/796` 在额外主题块中误写为 `.theme-colorful .layui-slider-wrap-btn`；不要承诺主题完全一致。保留当前实现，在请求视觉修复前指出这些例外。

### 4.4 对比度与状态规则

- 源码控件经常在实色背景上使用白字，但这不等于对比度合格。白字与 `#1890FF` 约为 `3.24:1`，与 `#FFB800` 约为 `1.73:1`，低于普通文本的 `4.5:1`。无障碍色彩调整应单独标为产品覆盖，不冒充上游令牌。
- 白色背景上的普通文本使用 `#595959` 或更深颜色；次要元数据才使用弱灰色。
- 在可行范围内，悬停、选中、聚焦、禁用、加载和危险状态不得只依赖颜色区分。
- 边框在白色表面和浅色工作区上都应清晰可见。
- 保留可识别的聚焦反馈，不要为了“更扁平”而删除它。

## 5. 字体排版

### 5.1 字体族

使用源码字体栈：

```css
"Helvetica Neue", Helvetica, "PingFang SC", "Hiragino Sans GB",
"Microsoft YaHei", "微软雅黑", Arial, sans-serif
```

**源码事实，S04/S05：** 这是 `admin.css` 的通用元素字体栈；权重更高的 Layui `body` 规则保留 `Helvetica Neue, Helvetica, PingFang SC, Tahoma, Arial, sans-serif`，不能声称全部元素的计算字体族相同。`layui-icon` 字体只用于图标，不得用于普通文本。

### 5.2 字号层级

| 角色 | 字号 | 字重 / 行高 |
| --- | --- | --- |
| 默认正文 | `14px` | `400`，行高 `normal` |
| 组件 | `14px` | 局部明确尺寸：表单标签 `20px`、卡片正文 `24px`、表格单元格 `28px` |
| 紧凑元数据、小按钮、关闭图标 | `12px` | `400` |
| 后台弹窗标题 | `16px` | 常规到中等 |
| 登录标题 | `18px` | `400` |
| 大控件或登录按钮 | `16px` | `400` |
| 仪表盘指标 | `36px` | `400`，`36px` 行高 |
| 指标单位 | `24-26px` | `400` |
| 快捷入口图标 | `26-36px` | 图标字体 |

不要引入随视口缩放的字号或营销式大标题。字间距保持 `0`，优先使用熟悉的中文系统字体。

**依赖继承，S05：** `body{line-height:24px;font:14px ...}` 的后置 `font` 简写把行高重置为 `normal`。`24px` 仍适用于 `.layui-card-body`，但不是全局正文行高。`403.html` 的 `72px` 错误码是紧凑标题尺度的特定例外，不是 CRUD 标题令牌。

### 5.3 文本层级

- 页面身份由当前导航、标签标题、可选正文标题和面包屑共同表达，不使用超大 H1。
- 卡片标题使用 `14px`、`42px` 高度和克制边框。
- 标签和表头依靠对齐及表面对比建立层级，不使用过重字重。
- 帮助文本、时间和非激活元数据使用 `12px` 及弱化颜色。
- 数字指标可以在仪表盘卡片内放大，但不得改变 CRUD 页面的整体字号尺度。

## 6. 间距与密度

沿用源码间距节奏，不另造一套令牌：

| 令牌 | 数值 | 常见用途 |
| --- | --- | --- |
| `space-1` | `5px` | 图标间隔、紧凑元数据、嵌套细节 |
| `space-2` | `10px` | 按钮/下拉间距、筛选行、标签内容 |
| `space-3` | `15px` | 页面内边距、卡片内边距、网格间距、页脚内缩 |
| `space-4` | `20px` | 正文标题内缩、表单行、弹窗底部间距 |
| `space-5` | `25px` | 弹窗表单顶部、登录项间距 |
| `space-6` | `30px` | 弹窗表单横向、登录面板内边距 |

普通工作页使用带 `15px` 内边距的 `.layui-fluid` 和 Layui `layui-col-space15` 网格。筛选控件尽量控制在较少行内。密集表格是预期行为；在功能组之间留白，不要给每一行都增加大块空白。

## 7. 布局系统

### 7.1 应用壳层

| 区域 | 源码数值 | 规则 |
| --- | --- | --- |
| 顶栏 | `50px` | 横跨顶部的固定视觉锚点 |
| 展开 Logo/侧栏 | `235px` | 左侧导航与桌面内容偏移 |
| 侧栏滚动轨 | `255px` | 容纳原生滚动条，视觉侧栏仍为 `235px` |
| 桌面折叠侧栏 | `60px` | 保留图标，标签进入悬停浮层 |
| iframe 标签栏 | `40px` | 持久的工作上下文导航 |
| 页脚 | `44px` | 启用时显示紧凑版权和版本信息 |
| 内容内边距 | `15px` | 默认 `.layui-fluid` 页面内缩 |

壳层使用 absolute/fixed 定位与 iframe 视图。必须保留 `.layui-header`、`.layui-side`、`.layui-body`、`.layui-footer` 和 `admin-nav-mini` 之间的联动关系。

### 7.2 侧栏导航

- 使用层级 `layui-nav layui-nav-tree`；嵌套级别左侧内边距依次为 `50px`、`70px`、`90px` 和 `110px`。
- 标签应能在 `235px` 内快速扫描。图标用于顶层识别，不要给每个叶子节点都添加装饰图标。
- 当前项使用主题主色；深色壳层的子级分组可使用半透明黑色表面。
- 桌面折叠时保留 `60px` 图标，并在固定浮层中展示子导航，浮层最小宽度 `150px`。
- 不得拍平权限驱动的层级，也不得让菜单状态脱离服务端数据。

### 7.3 顶栏与工具

- Logo 区与侧栏宽度对齐，主导航从其后开始。
- 顶栏项使用 `50px` 行高、`0 15px` 横向内边距和 `16px` 图标。
- 收缩与刷新放在左侧；全屏、账户和会话操作放在右侧。
- 用户头像为 `26px` 方形，下拉命令保持紧凑且文字居中。
- 超小屏优先隐藏次要桌面工具，不要先压缩触控目标。

### 7.4 工作区与标签

- 正文从 `left: 235px; top: 50px` 开始；桌面折叠时左偏移改为 `60px`。
- iframe 标签栏高 `40px`。单个标签最大宽度 `160px`，使用省略号和 `16px` 关闭控件。
- 首页标签不可关闭。保留前进、后退、溢出三个固定 `40px` 方形控件。
- 当前和悬停标签使用 `#F6F6F6`，`2px` 主题色规则标识当前标签。
- iframe 填满剩余视图；加载状态覆盖 iframe 区域，不改变壳层尺寸。

### 7.5 网格

使用 Layui 12 栏响应式网格和源码边界：

- `xs`：所有宽度的基础列，通常也是 `768px` 以下唯一生效的层级。
- `sm`：`min-width:768px`；`md`：`min-width:992px`；`lg`：`min-width:1200px`。
- 可选的 `.layui-container` 在这些阈值下宽度分别为 `750px`、`970px`、`1170px`；后台工作页通常使用流式布局。
- `max-width:450px` 改变表单标签/行内组，不是网格层级。

壳层移动媒体查询包含恰好 `768px`，而 `sm` 网格也从 `768px` 开始；此时 `.layui-hide-xs` 仍隐藏元素。分别检查 `768px` 和 `769px`，不要假设存在统一断点。证据：S04/S05。

### 7.6 实际导航变体

**源码事实，S01/S02：** `IndexView` 渲染顶部组与侧栏树混合的 `index.html`。`menuList` 顶部分组通过 `nav-bind="xt..."` 对应侧栏 `nav-id`，选中分组会隐藏其他树；顶部分组使用 `layui-hide-xs`。`index2.html` 是全部菜单置于侧栏的备选模板，顶部分组循环已注释；没有独立 `index2` 路由或运行时布局选择器。不要擅自切换模板。

现有顶栏提供收缩、刷新、全屏、个人中心、密码和退出，没有全局搜索框、通知中心或布局模式控件。搜索展开辅助函数及主题/消息/便笺/锁屏模板属于依赖能力，不代表壳层有可见入口。窄屏隐藏了顶部分组触发器，因此混合布局中非首个分组的访问需要运行验证。

## 8. 层级与表面

| 层级 | 源码阴影 | 用途 |
| --- | --- | --- |
| 顶栏分隔 | `0 1px 0 rgba(0,0,0,.03)` | 克制的壳层分隔 |
| 卡片 | `0 1px 2px rgba(0,0,0,.05)` | 任务和仪表盘表面 |
| 标签栏 | `0 1px 2px rgba(0,0,0,.1)` | 持久工作上下文 |
| 下拉/选择 | `0 2px 4px rgba(0,0,0,.12)` | 浮动选项 |
| Toast | `0 2px 12px rgba(0,0,0,.1)` | 临时反馈 |
| 后台弹层 | `1px 1px 50px rgba(0,0,0,.3)` | 模态分层 |
| 浮动操作 | `0 0 8px rgba(0,0,0,.2)` | 少量固定圆形命令 |

在浅灰工作区上使用白色表面。不要把每个页面区块都变成浮动卡片，也不要嵌套卡片。筛选与对应表格可以共用一个无额外框架的任务区域。

**源码事实，S04/S05：** iframe 加载层为 `z-index:997`，标签/控制为 `998`，顶栏 `999`，侧栏/移动遮罩 `1000`，全局 `.page-loading` 为 `19891017`，锁屏 `19891099`；基础 select 列表为 `899`。Layer 自行分配高层级。这些数值只在各自文档/堆叠上下文内比较：iframe 子页不能通过提高 `z-index` 盖过父页遮罩。工作流由顶层负责时，应沿用顶层弹层 API，不随意新增全局层级。

## 9. 形状与边框

- Layui 基础控件和卡片使用 `2px` 圆角。
- 默认 `theme-cyan` 将按钮、输入框和后台弹层提高到 `4px`。
- 登录控件保持 `2px`，登录面板使用 `4px`。
- 胶囊和圆形只用于徽章、头像、开关、状态点、标签关闭控件和明确的圆形按钮。
- 标准边界使用 `1px solid #E6E6E6`，弱分隔使用 `#F6F6F6`。
- 不要在 CRUD 视图中引入大圆角容器或胶囊式导航。

## 10. 动效

- 按钮背景、标签悬停、标签关闭和小型状态变化使用 `.2s`。
- 壳层宽度/偏移、导航颜色、下拉和普通 Layui 过渡使用 `.3s`。
- 折叠导航浮层和短时显隐使用 `ease-in-out`。
- 加载动画可以循环；普通界面动画必须在状态切换后结束。
- 新增自定义 CSS 应响应 reduced-motion，移除非必要变换和长淡入淡出。
- 不要让表格几何、表单标签宽度或内容高度动画影响重复操作。

## 11. 图标

使用内置 `layui-icon` 类。不够通用的命令应使用图标加文字。仅图标的壳层控件必须保留 `title` 或 `lay-tips` 名称。普通图标保持 `14-16px`，仪表盘快捷图标可以使用 `26-36px`。

不要手绘替代 SVG、在同一工具栏混入另一套图标库，或让含义不明确的图标缺少可访问名称。

## 12. 按钮与命令

### 12.1 尺寸

| 规格 | 默认藏青主题数值 | 常见角色 |
| --- | --- | --- |
| 大 | `42px` | 少量高强调弹窗或表单操作 |
| 默认 | `36px` | 主表单和工具栏操作 |
| 小 | `28px` | 表格工具栏和紧凑命令 |
| 超小 | `22px` | 行内操作和状态标签 |
| 登录 | `48px` | 全宽认证提交 |

Layui 基础默认是 `38px`；`theme-cyan` 把当前主题的普通按钮归一为 `36px`。遵循项目实际主题，不要强迫所有主题使用一个尺寸。

### 12.2 组合

- 每个局部决策组只保留一个主操作。
- 普通/信息操作使用 normal/info，需注意操作使用 warning，破坏性操作使用 danger。
- 查询、添加和批量删除按源码顺序紧邻筛选行。
- 行内操作使用超小按钮；已有表格保持固定操作列。
- 图标按钮使用 `0 10px`，小图标按钮使用 `0 6px`；陌生的纯图标命令必须有 Tooltip。
- 依赖 `admin.btnLoading` 添加 `.ew-btn-loading`、插入加载文案、隐藏原子元素、设置透明度 `.8`、`pointer-events:none` 及原生 `disabled`，但不锁定宽度，结束时也不保留原先的禁用状态。建议记录应恢复的禁用状态，对不同长度文案设置稳定宽度，并在所有结果分支成对结束加载。`common.submitForm` 不会自动调用此辅助函数。
- 禁用按钮使用 `#FBFBFB`、`#E6E6E6` 和 `#C9C9C9`，不能只依赖透明度。

## 13. 表单与选择控件

### 13.1 标准控件

- 默认藏青主题单行输入/选择高度为 `36px`；Layui 基础为 `38px`。虽然主题也给 textarea、xmSelect 声明 `height:36px`，textarea 仍有 `min-height:100px`、`line-height:20px`、纵向调整和 `6px 10px` 内边距；xmSelect 按自身最小尺寸/内容规则容纳标签。不要把多行字段画成 `36px` 单行框。
- 默认藏青主题使用 `4px` 圆角和 `#40A9FF` 聚焦边框。
- 基础表单标签宽 `80px`，横向内边距 `15px`，文字右对齐。
- 标准行内输入组宽 `190px`，右侧间距 `10px`。
- 必填标签前显示红色 `*`。错误控件使用 `#FF5722` 边框及相邻提示。
- 占位文字使用 `#CCCCCC`；禁用字段在 `#F6F6F6` 背景上仍应可读。

### 13.2 表单布局

- 弹窗表单使用 `.model-form`，内边距 `25px 30px 0 0`，最后一行底部保留 `20px`。
- 相关短字段使用 `.layui-inline` 成对排列；长文本、角色、地址、上传和备注独占一行。
- 新增与编辑模式保持标签、控件、必填标记和验证信息对齐。
- 只有源码行为已经提供固定底栏时才使用固定底栏；不要把提交命令藏到任意滚动区下方。
- 图片、选择、复选、开关、日期、城市和提交控件保留 Django `{% ... %}` 组件标签。

### 13.3 复选、单选、开关与选择器

- 独立选项使用复选框；可见的单选集合使用单选框；立即生效的二元状态使用开关。
- primary 风格复选框使用当前主题色作为边框和填充，勾选图标为白色。
- `djangoadmin_user.js:82` 的状态开关显示“正常/禁用”，`value` 绑定记录 ID。`common.formSwitch` 读取已经切换的复选框，默认以 `PUT` 向 `cUrl + '/status'` 发送字符串 `"1"`/`"2"`，失败不会回滚。经授权修改行为时，建议阻止重叠请求、失败后恢复并重新渲染最后确认值，或重载权威数据；不得把这种恢复描述成上游既有行为。
- 选择下拉与触发器对齐；只有既有 `ew-select-fixed` 行为需要时才使用固定定位。
- 使用目标页面实际采用的内置控件：用户角色是 Django checkbox 标签，角色权限是 zTree，菜单功能分配是 transfer。xmSelect 是可选依赖，不是全部选择控件的统一渲染器（S07/S11）。

## 14. 表格、筛选与分页

- CRUD 列表页把表格视为主要任务表面。
- 筛选放在表格正上方的 `.layui-form.toolbar` 内，使用行内标签、标准输入和可见的查询/添加/批量命令。
- 长筛选使用既有展开/收起模式；常用筛选保持可见，隐藏行使用源码类名。
- 源码 CSS 区分普通表格 `td/th`（`20px` 行高、`9px 15px` 内边距）和渲染后的 table-view：后者 `td/th` 内边距为 `5px 0`，内部 `.layui-table-cell` 高度/行高 `28px`、内边距 `0 15px`；`[lay-size=sm]` 内部单元格为 `20px`，`lg` 为 `40px`。这些是内部尺寸，不是整行总高。已有页面保留固定复选、标识和操作列。
- 需要稳定扫描的字段使用明确宽度。长文本只在内容契约允许时省略或换行。
- 只对有意义字段启用排序。选择、分页、行操作、空、加载和错误状态都要可见。
- 分页紧邻表格，当前页使用主题主色；表格页脚中的页码输入高 `26px`。
- 迷你表格工具栏不得与筛选、标题或窄屏内容重叠。
- 除非信息与工作流真正转为对象中心，否则不要用卡片网格替代密集表格。

**源码事实/依赖继承，S05/S07：** `func.tableIns` 请求 `GET cUrl + '/list'`，设置 `height:'full-100'`、`cellMinWidth:150`、斑马纹、加载、`limit:20`，可选页容量 `[20,30,40,50,60,70,80,90,100,150,200,1000]`。Layui 默认响应字段为 `code:0`、`msg`、`count`、`data`，请求字段为 `page`、`limit`，空文案为 `无数据`。`common.searchForm` 重置到第 `1` 页；行编辑关闭后通过既有分页器刷新。批量操作先检查选择（辅助函数的导出路径除外）、确认再刷新；单行删除仅在成功回调后移除记录。不要假设选择跨页保留。

`djangoadmin_user.js:55` 的 ID 宽 `80px`，头像列宽 `80px`、图片高 `26px`，时间列宽 `180px`，操作列宽 `250px`。应复用目标页面列定义，不把这些数值普遍套用。Layui 将请求错误与空数据分开渲染；应用没有通用重试按钮或乐观编辑回滚。`sort:true` 与可选服务端排序处理不是同一契约：只有 `func.tableIns` 最后一个开关启用时，才绑定 field/order 服务端重载。

## 15. 卡片、面板与仪表盘内容

- 标准卡片底部间距 `15px`、圆角 `2px`、白色表面和极轻阴影。
- 卡片标题高 `42px`，内边距 `0 15px`，底部分隔为 `#F6F6F6`。
- 指标卡片可以使用 `36px` 数字、紧凑标签和小状态徽章。
- 快捷入口使用 `16px` 内边距、居中标签和一个 `26-36px` 彩色图标，悬停阴影保持克制。
- 使用 12 栏网格，让四个指标卡片从每个 `3` 栏依次重排到 `6` 栏和 `12` 栏。
- `main.html` 和 `analysis/index.html` 的源码图表区高 `300px`。建议在实际数据工作流中补充加载、无数据和失败状态；这些演示布局并不保证已经实现。
- 避免卡片嵌套。卡片内部使用标题、分段、表格、标签或留白，而不是另一个浮动卡片。

## 16. 导航、标签与面包屑上下文

- 服务端权限和菜单数据决定导航可见性；样式不得暴露无权限目标。
- 当前顶部组、侧栏项、iframe 标签和可选面包屑保持同步。
- 多标签用于并行后台任务；按既有设置限制打开数量，默认上限为 `20`。
- 启用时保留标签缓存和上下文菜单操作。
- 单视图模式使用 `40px` 正文标题栏、`4px` 当前主题规则和可选右侧面包屑。
- 外部目标继续使用 `target="_blank"`；内部工作视图保留 `lay-href` 或 `ew-href` 行为。

## 17. 弹层、抽屉、下拉与遮罩

- 后台弹层使用 `50px` 标题栏。默认 `theme-cyan` 下标题栏为白色，文字 `16px`，带弱边框和 `4px` 顶部圆角。
- 默认藏青主题的弹层操作按钮高 `32px`，右对齐放在底部。
- 决策或紧凑编辑使用模态弹层；上下文详情或较长辅助表单使用右侧弹层。
- 依赖下拉与触发器对齐，通过文档点击关闭；悬停模式在鼠标移出 `300ms` 后关闭。此扩展没有通用的焦点离开关闭逻辑，不要与 Layui select 独立的键盘/blur 处理混淆（S10）。
- 破坏性操作的确认文案应说明对象和后果；不要给每个无害命令都加通用确认。
- 新增模态行为应限制焦点，关闭后把焦点还给触发器，并与既有 Layer 键盘关闭行为一致。

**依赖继承，S02：** `admin.open` 默认宽 `360px`（iframe 默认 `360px` 乘 `300px`）、顶部偏移 `70px`、遮罩 `.1`、`fixed:false`、`resize:false`，皮肤为 `layui-layer-admin`。`popupRight` 默认宽 `336px`、右侧偏移、固定定位、无标题/关闭按钮、点击遮罩关闭，皮肤为 `layui-layer-adminRight`。两种皮肤尺寸规则不同，普通后台弹层的移动最大宽度不是通用抽屉规则。**源码事实，S07：** 业务 `common.showWin` 使用遮罩 `.4`，配置宽度为零时触发 Layer 全屏。焦点限制、Escape 和焦点返回需要验证，不能仅凭“模态”一词推断。

## 18. 反馈、状态与加载

- 短结果使用 message/toast，字段错误使用行内反馈。
- 用户需要回看的信息使用通知面板或持久状态行。
- 加载指示覆盖受影响区域；只有启动或认证被阻塞时才覆盖整个应用。
- 壳层包含球形、信号、魔方和简洁加载样式；同一工作流只选一种。
- 成功、警告、危险、信息和中性状态在不同主题中保持语义不变。
- 状态徽章使用简短文字配合颜色，不得仅靠颜色传达状态。
- 重试、空数据、无权限和系统错误应当互相区分。

### 18.1 可观察状态与恢复边界

| 工作流 | 源码事实/依赖继承 | 建议规则或待验证恢复 |
| --- | --- | --- |
| 输入校验 | 模板使用 `lay-verify`、required/phone/email、Layui danger 类和 `lay-verType='tips'` | 让持久错误文本关联标签；短暂提示不等于无障碍校验 |
| 通用保存 | `common.submitForm` 序列化字段组；新增 POST、更新 PUT，除非 form action 覆盖；code `0` 显示成功，并按配置关闭父页 iframe 弹窗 | 没有通用防重复提交锁；失败保留输入，所有结果分支清理 pending 状态 |
| 通用请求 | `common.ajaxPost` 关闭加载，非零 code 显示 `res.msg`，传输失败也提示；非零 code 不调用调用方回调 | 回滚不能只依赖该回调；`admin.ajax` 是另一辅助函数，会把 HTTP 错误送入其 success 链路 |
| 行开关/编辑 | UI 先改变再请求；行高亮与复选框选择不同 | 不保证回滚或跨页选择缓存 |
| 登录 | 禁用提交，code `0` 清理标签缓存并在 `2000ms` 后跳转；业务失败刷新验证码，`1000ms` 后恢复按钮 | 传输错误只提示，不关闭加载层或恢复按钮。应记录源码缺陷，不能声称重试可用 |
| 主从列表 | 渲染后选中主表第一行，选择主表行后按父 ID、第 `1` 页重载明细 | 空主表、删除最后父项、旧明细和父项请求失败需要明确处理 |
| 通知扩展 | 默认 `topRight`、`5000ms`、悬停暂停、关闭按钮和进度条，`closeOnEscape:false` | 使用独立 light/dark 通知皮肤；关键持久信息需要 `timeout:false` 和明确关闭操作 |

证据：S07-S10。这些是静态控制流观察，不是已完成的端到端测试。

## 19. 扩展组件

- **日期时间：** 使用内置 laydate。移动端范围面板在 `95%` 最大宽度内全宽显示，并堆叠日历区域。
- **上传：** 保留可见 image/album 标签参数；自定义渲染器缺失时，不能声称已确认完整校验、进度及移除行为。具体边界见下表。
- **树与树表：** 保留缩进、展开、选择、加载和权限状态，不要用扁平标签替代层级。
- **步骤：** 已完成和当前步骤使用主题色，标签保持简短。
- **标签与徽章：** 标签用于可移除值，徽章用于紧凑状态；二者不是通用导航。
- **城市/级联：** 当前路径和层级保持可见，下拉不得超出视口。
- **富文本：** 使用已安装编辑器及既有资源/配置契约，不随意引入另一编辑器。
- **图表：** 遵循仪表盘颜色用法，提供图例和 Tooltip；关键比较不得只靠颜色区分。

### 19.1 项目扩展组件契约

| 组件 | 源码证据与边界 |
| --- | --- |
| 树表 | `func.treetable` 使用随包 `treeTable`，不是新版 Layui 核心 API：`idName:'id'`、默认 `pidName:'pid'`、`isPidData:true`、`iconIndex:1`、`cellMinWidth:80`、`height:'full-50'`；`#collapse/#expand/#refresh/#search` 分别折叠/展开/刷新/过滤 |
| 角色授权 | `djangoadmin_role.js:71` 打开 `#roleAuthTree`，采用 zTree checkbox/simpleData 模式，内容最大高 `300px`；GET `/rolemenu/index/<id>`，POST `/rolemenu/save`，字段为 `role_id`、逗号拼接的 `menu_id`；不能替换为通用多选 |
| 菜单功能 | `djangoadmin_menu.js:119` 在菜单类型 `0` 显示 `.func`，节点类型 `1` 隐藏；`submitForm2` 将 `transfer.getData('func')` 的值以逗号拼接到 `func` |
| 单图/图集 | `user/edit.html:10` 指定 `90x90` 头像预览，建议 `450x450`；`config_web/index.html:98` 区分 `__image`、`__imgs`，图集数量参数 `20`、扩展名 `jpg,png,gif`。保留隐藏字段名；上传路由是 `/upload/uploadImage`、`/upload/uploadFile`、`/upload/uploadEditImage`，不是虚构的统一端点 |
| 表格文件导入 | `common.uploadFile` 配置 `xls\|xlsx`、`10240` KB、`auto:false`，但所查辅助函数没有提供 bind/手动上传触发器。上传启动及尺寸/错误处理仍待验证，不能称为可用导入 |
| 日期/城市 | 用户生日使用 date 模式；城市标签传入 `district_code`、深度 `3`。存储值与显示标签分离；仅靠 CSS 不能确认模板标签生成的 DOM |
| 编辑器/选择器 | `editor`、xmSelect、city-picker、cascader、Cropper/croppers、fileChoose 各有资源/配置。editor 标签实现缺失，存在 KindEditor/TinyMCE 文件不能证明某字段采用哪种编辑器 |
| 其他随包模块 | steps、tagsInput、notice、Split、introJs、formX、tableX、dataGrid、printer、excel、QRCode、Player 是能力，并非都有应用路由。只有使用项目的页面确实调用时，才保留对应本地 API |

证据：S03/S07/S09/S11。`notice` 公告 CRUD 应用不同于瞬时 `notice` 扩展及消息面板模板。

## 20. 响应式行为

### 20.1 壳层断点

在 `<=768px`：

- 默认把 `235px` 壳层侧栏移到画布外。
- 使用同一收缩命令把它作为抽屉打开。
- 打开时平移壳层，并在内容上显示 `rgba(0,0,0,.25)` 半透明遮罩。
- 选择内部导航后关闭抽屉。
- 在压缩账户和导航触控目标前，先隐藏非必要顶栏工具。
- 普通 `.layui-layer-admin` 使用 `max-width:calc(100% - 30px)`，带 `[area]` 时可能允许全宽。右侧抽屉使用独立皮肤，必须另行测量。

在 `>=769px` 恢复固定侧栏，并使用 `60px` 仅图标折叠行为。

### 20.2 网格行为

- 手机布局按内容复杂度使用 `layui-col-xs12` 或 `xs6`。
- 常见指标卡片使用 `xs12 sm6 md3`。
- 复杂仪表盘可使用 `md8` 和 `md4`，但图表或表格不可读时必须堆叠。
- 保留 `15px` 网格间距；不要把数据表格挤入狭窄装饰列。

### 20.3 组件重排

- 筛选控件按逻辑组换行，操作按钮跟随其执行的筛选组。
- 标签或控件发生碰撞时，多列表单改为单列。
- 列无法安全删除时，表格沿用既有横向溢出；不要把关键值截断成歧义。
- 日期范围、弹层按钮和仪表盘区域堆叠时不得改变操作顺序。
- 在 320px、450px、768px、992px 和 1200px 参考宽度检查文字、图标和动态标签不重叠。

**源码事实，S04-S06/S09：** `<=450px` 时表单行内组转为块布局，input-inline 间距及标签省略发生变化，但这无法修复 `user/edit.html` 写死的 `625px` 备注行和配置页 `665px` 标签/编辑器区域。响应式实现建议约束这些区域不超出容器，并保留标签/字段顺序；不要声称上游已无溢出。登录在低高度窗口采用普通文档流，只有 `min-height:550px` 才启用绝对定位的垂直居中偏移。

每个 iframe 的媒体查询使用自身视口，不是外层浏览器宽度。浏览器宽 `1200px` 且展开 `235px` 侧栏时，内容 iframe 可能已低于 `992px` 网格阈值。分别检查壳层与子页宽度，并在对应边界附近检查 `449/450/451`、`767/768/769`、`991/992/993`、`1199/1200/1201px`。验收移动端前应测试横向滚动与固定列、长中英文标签、展开选择器及虚拟键盘。

## 21. 页面配方

### 21.1 CRUD 列表

1. 在 `.layui-fluid` 或既有 public layout 内渲染页面。
2. 把常用筛选放入 `.layui-form.toolbar`。
3. 查询、添加和批量操作放在最后一个行内组。
4. 渲染带选择、稳定列、排序、分页和必要固定操作列的 Layui 表格。
5. 行内命令使用超小按钮，破坏性操作使用明确确认。
6. 保留空、加载、错误、权限和选择状态。

### 21.2 编辑表单

1. 使用已有 public form 模板和 `.layui-form.model-form`。
2. 相关短字段成对排列；上传、长文本、角色和备注独占行。
3. 保留必填标记、占位文字、源码组件标签和验证行为。
4. 主保存位于关闭/取消之前，加载时阻止重复提交。
5. 把更新结果返回打开页，并保持当前表格和页码上下文。

### 21.3 仪表盘

1. 先在响应式网格中展示四个简洁指标。
2. 随后展示真正高频任务的快捷入口。
3. 图表、动态和版本/状态信息使用稳定高度卡片。
4. 图例、单位、时间范围、无数据、加载和错误保持可见。
5. 扫描效率优先，不使用装饰性 Hero 或超大插图。

### 21.4 登录

- 使用源码全视口背景图、深色半透明遮罩和居中表单面板。
- 面板最大宽 `420px`，内边距 `25px 30px`，保留 `46px` 输入框和 `48px` 提交按钮。
- 保留用户名、密码、验证码、记住密码和服务端验证行为。
- 认证周围不要增加产品营销、无关卡片或第二套导航。

**源码事实，S08：** 登录背景为 `bg-login.png`，黑色遮罩 `.2`；`420px` 限制包含 wrapper 的 `20px` 内边距，不只是白色表单。验证码 CSS 为 `120px` 乘 `46px`，覆盖 HTML 尺寸，所在组预留 `135px`。输入/按钮保持 `2px !important` 圆角。局部 `.layui-btn` 声明绿色 `#5FB878`，但 `.theme-cyan .layui-btn` 权重更高，`admin` 恢复主题后显示蓝色。登录不加载 `theme-all.css`，所以保存的额外主题在此不完整。不要复制硬编码演示凭据，也不要把“记住密码”复选框当成已验证的安全密码存储能力。

### 21.5 字典与配置主从页

**源码事实，S09：** 两份 index 模板均为 `md3` 主表 / `md9` 明细区，内部 padding `10px`。`dictTable` 选中主项、使用 `.layui-table-click` 高亮，再按 `dict_id` 加载 `dictDataTable`；配置页对应 `configTable`、`configDataTable`、`config_id`。内嵌编辑模板使用 `admin.open` 和 `form.val`，不全是 iframe CRUD。过滤、新增和分页必须保留父 ID。建议在选中主项前禁用依赖操作，主表为空时清空明细；源码处理函数可能解引用未设置的选中对象。

### 21.6 配置、个人中心与异常页

- **源码事实，S09：** 网站配置标签是 `/configweb/index?config_id=...` 链接，不是纯客户端标签。渲染分支覆盖 hidden/text/number/textarea/password/radio/checkbox/select/date/datetime/image/images/ueditor；`file`、`files`、`json` 分支只有注释，不能称为已实现控件。保留 `config_id` 和 `__checkbox`、`__image`、`__imgs`、`__ueditor` 字段后缀。
- **源码事实，S09：** `/userInfo` 为 `sm12 md3` 资料 / `sm12 md9` 编辑布局，头像 `110px`，brief 标签，表单最大宽 `400px`。脚本向 `/userInfo` 提交，但 `#userInfoHead` 点击仅返回 false，不能承诺头像编辑可用。个人资料在本页更新，不等同于管理员用户编辑弹窗；既有标签和资料文字不构成通用动态流契约。
- **源码事实，S12：** `403.html` 使用高 `260px` 的 `ic_403.png`、`72px` 错误码、`20px` 说明和 `ew-href='/main'` 恢复入口。public header/footer 缺失，路由接入及窄/矮屏渲染待验证。未发现专用的 `404.html`、`500.html` 应用模板。Django 内置 `/admin/` 是另一套 UI，不在本规范范围内。
- **源码事实/待验证，S12：** `generate/index.html`、example/example2 片段及脚本存在，但 `application/urls.py` 没有对应接入。生成器确认提示覆盖已有文件，批量生成先检查选择，不代表生成器路由可用。存在通用 `common.detail` 辅助函数，但没有独立业务详情模板。不要虚构这些页面或端点。

### 21.7 密码与会话命令

**源码事实，S01/S02/S08：** 账户菜单 `ew-event='psw'` 加载 `public\static\assets\libs\templets\tpl-password.html`。其 `.model-form` 包含 `oldPassword`、`newPassword`、`rePassword`、required/tips 校验，`formX` 提供 `psw`、`equalTo` 验证，使用 `lay-equalTo='input[name=newPassword]'`。`submit-psw` 通过 `func.ajaxPost` 向 `/updatePwd` 提交 JSON，成功回调关闭，取消使用 `ew-event='closeDialog'`。保留这些字段/校验，不替换为通用 CRUD 的 `password` 字段或虚构重置路由。用户表重置密码和账户退出是独立的确认命令，仍保留服务端会话/授权检查。pending/错误处理继承第 18 节的限制。

## 22. Do / Don't

### 应该

- 复用已有 Django 模板 block、自定义标签、Layui 类、模块和事件属性。
- 保持 CRUD 页面紧凑、对齐且支持键盘操作。
- 主色与选中态遵循当前主题，语义色保持稳定。
- 保留 iframe 标签、缓存状态、权限、路由和服务端验证。
- 提供加载、空、错误、禁用、确认和成功状态。
- 测试展开侧栏、折叠侧栏、移动抽屉、弹层和长中文标签。

### 不应该

- 不使用巨型标题、超大留白、营销 Hero 或装饰性卡片拼贴。
- 不增加大圆角、玻璃效果、重渐变或重复深阴影。
- 不在同一视图混用多套内置主题。
- 不在视觉改动中隐式升级 Layui API 或替换 EasyWeb 壳层行为。
- 不把常用操作藏在无标签的纯图标控件中。
- 不为“简化布局”而删除表格列、验证、权限或工作流状态。
- 当前 v2.8.0 模板与 CSS 和截图不一致时，不把截图当成唯一布局事实。

## 23. Agent 提示词指南

### 23.1 推荐提示词

```text
修改界面前先读取 DESIGN.md。使用既有 Django 模板、自定义模板标签、
Layui 2.5.6 类、EasyWeb iframe 壳层、默认 theme-cyan 令牌、紧凑信息
密度、组件状态和响应式规则实现这个 DjangoAdmin Django+Layui 2.8.0
后台工作流。保留路由、权限、菜单数据、DOM 钩子、模块加载、iframe
标签、验证和业务行为。增加 CSS 或 JavaScript 前先复用已安装组件。
```

### 23.2 决策清单

生成界面前回答：

1. 哪个已有模板、布局 block、自定义标签和 JavaScript 模块负责此工作流？
2. 当前使用 `theme-cyan`、另一套内置主题，还是产品自定义主题？
3. 哪些操作属于主要、破坏性、批量、行内或次要操作？
4. 需要哪些加载、空、验证、权限、成功和错误状态？
5. 视图在 iframe、标签刷新和移动端中如何表现？
6. 哪些数值来自服务端契约，不能改名或重新格式化？

## 24. 验收清单

以下未勾选项是生成应用的验收要求，不是本次文档更新已执行的 UI 测试记录。

- [ ] 结果看起来属于 DjangoAdmin 2.8.0，而不是通用现代仪表盘。
- [ ] 默认壳层使用 `50px` 顶栏、`235px` 侧栏、`40px` 标签和 `60px` 桌面折叠。
- [ ] 默认主题使用 `#001529` 和 `#1890FF`，没有误认旧版 Layui 绿色。
- [ ] 排版保持紧凑，正文 `14px`，局部标题克制。
- [ ] 既有 Django block、模板标签、Layui DOM 和模块调用仍然有效。
- [ ] 筛选、表格选择、分页、行操作和操作列仍可使用。
- [ ] 表单保留标签、必填、验证、提交顺序和加载行为。
- [ ] 导航、权限、iframe 标签、缓存、路由和外链目标保持不变。
- [ ] 悬停、聚焦、激活、禁用、加载、空、错误和成功状态可见。
- [ ] 已检查桌面展开、桌面折叠和 `<=768px` 抽屉状态。
- [ ] 长中文、窄视口和动态数值不发生重叠。
- [ ] 没有引入无关框架、图标库、编辑器、路由或视觉语言。

### 24.1 文档检查

- [ ] 两种语言的 front matter、选择器、数值、状态、例外和证据分类一致，不只比较标题数量。
- [ ] 重要规则对应固定来源、依赖实现或明确建议；仅随包的能力不冒充有路由的页面。
- [ ] 版本保持 `2.8.0`，链接区分当前维护文件、固定提交文件和首次发布快照。
- [ ] 检查 UTF-8、Markdown 链接/表格/围栏、来源编号和覆盖矩阵；上游源码与本地凭据仍不纳入 Git。

### 24.2 源码核对

- [ ] 将上游注释标签解引用到提交，将审查文件与固定上游树核对。
- [ ] 核对 body 简写重置、textarea 最小高度、表格内部单元格、语义按钮权重和主题/iframe 传播的级联推导。
- [ ] 追踪登录、保存、删除、开关及主从选择的成功、非零业务状态、网络失败分支；缺少清理时明确记录，不声称已有。

### 24.3 完整应用可用后的运行验证

- [ ] 补齐缺失的 public 模板/渲染器，使用隔离测试数据；不使用生产数据库或真实危险操作验收。
- [ ] 检查实际桌面/移动截图及计算样式、全部 12 种主题和 iframe 弹层；只有项目开放对应入口时才测试两种壳层。
- [ ] 检查断点及相邻宽度、窄/矮屏登录、固定宽度表单、表格横向滚动和双语长文本。
- [ ] 检查正确/错误/网络失败请求、空主从表、重复提交、开关回滚、上传、授权、标签刷新/缓存/关闭及恢复。
- [ ] 验证键盘可达、焦点返回、弹窗关闭、可访问名称、缩放、减弱动效和对比度；静态检查不能替代这些项目。

## 25. 已知缺口

- public 模板/自定义渲染器缺失，无法完成静态重建；部分被引用的编辑模板不存在，生成器/示例未接入路由（第 2/21 节）。
- 本次审计未测试真实 UI 运行、业务数据、浏览器计算字体、所有主题接入、辅助技术及上传媒体；依赖存在不等于应用覆盖。
- 登录传输失败可能让提交/加载一直 pending；共享保存/状态辅助函数不保证防重复提交及回滚；双表空父项处理不完整（第 18 节）。
- 固定 `625px`/`665px` 表单区及隐藏的混合导航分组入口需要窄屏检查；登录不加载额外主题，额外主题滑块选择器存在跨主题误写（第 4/20 节）。
- 模板 viewport 限制缩放，多处操作链接缺少原生键盘语义，占位文字不等于关联标签；未确认完整的 reduced-motion/无障碍实现（第 27 节）。
- 随包截图可能展示旧版，只能辅助定位；编辑器选择、资源授权及模板标签完整实现仍待验证。
- 本文保留可见 UI 路由/字段作为集成约束，不是 Python API、授权、数据库或部署文档。本次文档更新不修改任何上游代码或依赖。

## 26. 溯源

本规范针对上游 `v2.8.0`，源码提交为 `b44c482c44b9462642fa7045ca7d71c34da6ff7c`；标签对象 `edc768481d7ea8aa645e0c7451acc3de065fefd1` 不是提交。2026-09-08，将本地选取的 210 个源码文件与未截断的固定上游树逐项核对，Git blob ID 全部一致，范围包括模板、业务脚本、壳层/扩展/Layui JS/CSS、URL/View、requirements 及 LICENSE。这确认的是审计源码基线，不是运行正确性。

| 编号 | 固定版本入口及同一快照中的关联文件 | 相关证据 |
| --- | --- | --- |
| S01 | [templates/index.html](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/templates/index.html)、`index2.html`、`application\index\views.py` 及 `urls.py` | 9-11 行加载顺序，41/68 行混合导航，123 行首页，View 第 77 行渲染 index |
| S02 | [module/admin.js](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/assets/module/admin.js)、相邻 `index.js` | 压缩第 1 行：`changeTheme`、`recoverState`、`btnLoading`、`popupRight`、`openTab`、缓存及面包屑 |
| S03 | [js/common.js](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/assets/js/common.js)、`public\static\assets\libs\templets\tpl-theme.html` | 第 4 行默认主题，扩展注册，12 种选择与设置处理 |
| S04 | [module/admin.css](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/assets/module/admin.css) | 壳层 27/138/186/375，表单 1258，语义按钮 1370，藏青 3395，炫彩标签 4852 |
| S05 | [layui/css/layui.css](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/assets/libs/layui/css/layui.css)、同库 `layui.js`、`lay\modules\table.js`、`form.js`；`public\static\assets\css\theme-all.css` | 压缩选择器/body 简写、网格/表单、表格响应；额外主题滑块选择器 212/504/796 |
| S06 | [templates/user/edit.html](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/templates/user/edit.html)、`index.html`、`templates\public\.gitignore`、`widget\.gitignore` | 模板继承、自定义标签、第 120 行固定备注宽度；public 文件/渲染器缺失 |
| S07 | [module/common.js](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/assets/module/common.js)、相邻 `func.js`；`public\static\module\djangoadmin_user.js` | 压缩 `submitForm`、`ajaxPost`、`formSwitch`、`tableIns`、`treetable`；第 55 行用户列 |
| S08 | [templates/login.html](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/templates/login.html)、`public\static\module\djangoadmin_login.js`、`public\static\assets\libs\templets\tpl-password.html` | 局部 CSS 25-168；submit、success、error、captcha 处理；密码字段及提交 |
| S09 | [templates/config_web/index.html](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/templates/config_web/index.html)、`templates\dict`、`templates\config`、`templates\user_info`；对应 `djangoadmin_dict/config/configweb/userInfo.js` | 主从选择、配置类型分支/字段后缀、个人中心布局 |
| S10 | [module/notice/notice.js](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/assets/module/notice/notice.js)、`module\dropdown\dropdown.js` | 通知默认值 35-94；下拉点击/悬停关闭处理 |
| S11 | [module/djangoadmin_role.js](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/public/static/module/djangoadmin_role.js)、`djangoadmin_menu.js`、`application\upload\urls.py` | 角色树 71-107，菜单 transfer 119-150，上传端点 49-53 |
| S12 | [application/urls.py](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/application/urls.py)、`templates\403.html`、`main.html`、`analysis\index.html`、`generate\index.html`、`example`、`example2` | 已注册路由组、403 样式、图表/指标布局、未接入片段 |
| S13 | [LICENSE](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/LICENSE)、上游 README、文件头、`public\static\assets\images`、`libs\layui\font` | Apache-2.0 文本、额外授权声明、原始资源位置 |
| S14 | [requirements.txt](https://gitee.com/djangoadmin/DjangoAdmin_Django_Layui/blob/b44c482c44b9462642fa7045ca7d71c34da6ff7c/requirements.txt) | Python 固定依赖，不是前端锁文件或已安装运行环境证明 |

这是面向 AI 编码 Agent 独立整理的设计系统文档，不是 DjangoAdmin、Django、Layui、EasyWeb 或 Google Stitch 官方文档。使用上游软件仍须遵守其许可证、README、版权声明和授权要求。

### 26.1 资源与许可边界

应用已有引用时使用原始本地 `layui-icon` 字体及匹配 CSS、`logo.png`、`favicon.ico`、`bg-login.png`、`ic_403.png` 和主题缩略图。系统字体取决于用户操作系统，未取得相应授权时不要打包字体二进制。既有远程统计/兼容脚本属于部署依赖，不是新页面必须增加的视觉资源。

本文档仓库的 MIT 许可仅覆盖原创文案。上游 LICENSE 是 Apache-2.0 文本，但应用文件头另有版权标识、再分发及授权限制，`admin.css` 也标有 EasyWeb 许可来源。不能因此认定所有图片、字体、编辑器或扩展源码都属于 MIT/可自由再分发。逐项资源与第三方许可兼容性仍待验证，复制资源或发布衍生软件前应取得适用授权。本仓库不分发源码/资源快照。

## 27. 可访问性与内容契约

### 27.1 可访问性：事实与新增工作要求

| 范围 | 源码观察 | 经授权实施时的建议 |
| --- | --- | --- |
| 键盘 | 多处壳层操作是无 `href` 的 `<a ew-event>`，下拉悬停和图标提示由鼠标驱动 | 保留钩子并补充键盘激活、可见焦点及名称；`title`/`lay-tips` 不等于完整可访问性 |
| 表单 | 部分 label 缺少 `for`/匹配 ID，登录使用 placeholder；原生控件可能被 Layui DOM 替代 | 让持久标签/错误关联真正可聚焦的控件，保留原生值与表单渲染 |
| 弹窗 | 存在 Layer API/皮肤，未验证焦点限制/返回及 iframe 焦点顺序 | 测试 Tab/Shift+Tab、关闭、焦点返回和明确的可访问标题，不假设通用 Escape 已启用 |
| 对比度 | 源码色板含普通字号白字对比度不足的组合（第 4.4 节） | 测量真实状态，提出明确命名的覆盖；颜色之外保留文字/图标语义 |
| 缩放/动效 | 壳层/登录使用 `maximum-scale=1`，源码动画不构成完整减弱动效系统 | 新增工作允许缩放，支持 `prefers-reduced-motion`；上游标记/CSS 的修改另行记录 |

证据：S01/S04/S08/S10。不代表通过屏幕阅读器或合规认证。

### 27.2 数值、语言与长内容

- **源码事实，S07/S09/S11：** `create_time`/`update_time` 表格模板把 Unix 秒乘以 `1000`，经 `layui.util.toDateString` 格式化为 `yyyy-MM-dd HH:mm:ss`。必须区分秒和毫秒；没有确认的全局时区格式契约。生日是独立日期值，不自动当作时间戳。
- **源码事实：** 开关存储值是 `1/2`，不是布尔 `true/false`；不同页面显示“正常/在用/禁用”等不同文字。性别使用 `gender_name`；ID、手机号是标识，不应按数字加千位分隔。状态、菜单类型、target 和权限值与显示文字分离。
- **建议规则：** 只有数据负责人同意时，才用 `--` 等明确占位表示未知；不要把缺失值转为 `0`、真实日期或成功状态。服务端文本写入 HTML 前应转义；源码中的模板字符串拼接不代表允许注入不可信值。
- **源码事实：** iframe 标签标题最大宽 `160px` 并省略，渲染表格裁切单行内容，基础窄屏表单标签可能省略。**建议规则：** 关键完整文本通过既有详情/提示机制可达，长备注/URL 按场景换行，不修改存储值或隐藏操作。
- 中英文文档描述同一 UI，不代表应用提供语言切换、翻译目录、RTL 或区域格式能力。既有界面主要为中文；新增英文标签需要宽度检查及确认翻译，不能因为文档双语就改 API 字段或新增语言模式。

## 28. 覆盖矩阵

状态描述指定范围内的文档覆盖，不是运行成功记录。**完整**指相关可见契约已说明；**部分覆盖**指有可用证据，但接入/状态/渲染器仍有限制；**缺失**指实现不存在；**不适用**指不属于本 UI；**待验证**指无法确认集成。

| 模块 / 路由或模板 | 状态 | 证据与范围 |
| --- | --- | --- |
| `/index`、`/main`、混合壳层及备选 `index2.html` | 完整（静态） | S01/S02/S12，第 7/16/20/21 节；备选模板不等于路由 |
| 12 种主题、设置、iframe 传播 | 部分覆盖 | S02-S05；第 4 节说明尺寸、缺少可见设置入口及主题例外 |
| 排版、密度、表面、层级、动效 | 完整（静态） | S04/S05/S08，第 4-10 节；不承诺像素/对比度达标 |
| `user`、`role`、`level`、`position`、`member`、`memberlevel` CRUD | 部分覆盖 | 对应应用路由、模板目录及业务模块，第 13/14/18 节；缺少 public 渲染器 |
| `dept`、`menu`、`city`、`itemcate` 层级 | 部分覆盖 | `itemcate` 对应 `templates\item_cate`；S07/S11 及对应模块；第 19 节父 ID/选择 |
| `item`、`link`、`adsort`、`ad`、`notice` CRUD | 部分覆盖 | `adsort` 对应 `templates\ad_sort`；共享列表/编辑模式及图片/内容字段，不虚构工作流 |
| `/dict`、`/dictdata`、`/config`、`/configdata` | 部分覆盖 | S09；覆盖主从和内嵌表单，记录空父项恢复及被引用却缺失的编辑模板 |
| `/configweb/index`、`/userInfo` | 部分覆盖 | S09；覆盖类型分发、后缀和个人中心模式，记录渲染器/溢出限制 |
| `/login`、`/captcha`、`/updatePwd`、`/logout` | 部分覆盖 | S01/S02/S08 及密码模板；保留会话/认证 API，记录登录错误缺陷；不认证凭据存储 |
| `/analysis/index`、仪表盘指标/图表 | 部分覆盖 | S12；真实网格与图表容器，没有完整实时数据失败状态 |
| 角色权限弹窗、菜单 transfer | 完整（静态） | S11，第 19 节，保留请求/选择字段；运行授权仍待验证 |
| 上传/日期/城市/编辑器自定义标签 | 部分覆盖 | S06/S09/S11；可见调用及路由，缺少渲染器实现 |
| Steps/tags/xmSelect/cascader/notice 与工具扩展 | 部分覆盖（仅依赖） | S03/S10/S11；不声称每个模块都有页面使用 |
| `403.html` | 接入待验证 | S12；覆盖布局与首页链接，public include/HTTP 接入未确认 |
| 生成器/example/example2、通用 detail 辅助函数 | 接入待验证 | S12/S07；片段/辅助函数存在，没有对应独立路由页面 |
| 配置 `file`/`files`/`json` 字段 | 实现缺失 | S09，仅注释分支；不生成“已有可用控件” |
| 专用 404/500、应用级语言切换 | 实现缺失 | 所查模板/路由未发现，不虚构 |
| Django 内置 `/admin/`、业务后端内部实现 | 不适用 | 独立界面或超出本规范的契约归属 |
| 键盘/辅助技术/全状态响应式验收 | 待验证 | 第 24.3/27 节，需要完整运行应用 |

### 28.1 当前版本的维护方式

本次是 `versions\2.8.0` 内的文档完善，不升级上游依赖，也不新增修订版本号。`main` 保存持续维护的 `2.8.0` 文档，既有 Git 标签 `v2.8.0` 及原始 Release 附件保留首次发布；同一个 Release 说明链接更新后的提交。可复现下载使用完整文档提交 SHA，源码证据使用上述上游提交。基线及验证记录见 [AUDIT.md](AUDIT.md)。
