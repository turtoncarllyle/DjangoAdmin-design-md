# DjangoAdmin 2.8.0 文档审计 / Documentation Audit

审计日期 / Audit date: `2026-09-08`。本记录中英文等价，版本仍为 `2.8.0`，没有新增修订号。 / Both language sections are equivalent; the version remains `2.8.0`, with no new revision number.

## 中文

### 结论与边界

初版可以支持默认藏青壳层和基础 CRUD 视觉草稿，但不足以保证精确主题尺寸、完整失败恢复、主从工作流或移动端可用性。本次补充后，可以指导实际页面组合并明确保留的字段/事件约束；仍不能替代缺失的公共模板/自定义渲染器、真实数据和浏览器验收。

文档基线是首次发布提交 [`24b6018`](https://github.com/turtoncarllyle/DjangoAdmin-design-md/tree/24b60187db108170c9cd9a2c797617f32ca8efb6)。上游注释标签对象为 `edc768481d7ea8aa645e0c7451acc3de065fefd1`，真正源码提交是 `b44c482c44b9462642fa7045ca7d71c34da6ff7c`。审计开始时目标子仓库 `main` 干净，与远端一致；本地参考源码被 `.gitignore` 排除。本次不修改源码、依赖、数据库或其他子仓库。

证据编号对应[中文 DESIGN 第 26 节](DESIGN.zh-CN.md#26-溯源)的固定提交入口。问题中的文档节号针对初版；未发现需要阻断文档发布的 P0 问题。

### 问题与处理

| 级别 / 编号 | 问题及原文位置 | 可核实证据 | 影响、已实施文档修改与验证方法 |
| --- | --- | --- | --- |
| P1 / A01 | 第 13/19/21/25 节没有说明公共模板缺失，依赖能力与已实现页面混杂 | S06：`templates\public` 仅占位；S09：配置 file/files/json 仅注释；S12：路由无 generator/example，dict/config 编辑模板引用缺失 | 容易生成虚构的可运行页面。第 2/19/21/25/28 节区分源码、继承、建议及待验证；核对模板引用、实际路由和字段分支 |
| P1 / A02 | 第 12/13/17/18 节把锁宽、成功后开关更新、焦点离开关闭等写成通用行为，未说明失败恢复缺陷 | S02：`btnLoading` 不锁宽；S07：`formSwitch` 先变 UI 再请求、无回滚；S08：login error 只提示；S10：dropdown 点击/悬停关闭 | 容易生成不可恢复或重复提交的界面。增加第 18.1 节状态表并修正相关规则；逐分支追踪成功/非零 code/网络错误；真正恢复能力仍需运行测试 |
| P2 / A03 | 元数据和第 5/7/13/14 节误写 body 24px、450px 网格、36px 文本域、20px 普通渲染单元格 | S04/S05：body 后置 font 简写；textarea min-height 100px；table-cell 28px；sm/md/lg 为 768/992/1200 | 影响生成尺寸、排版及换行。修正双语令牌并解释级联、内部尺寸及 768/769 交界；按选择器和声明顺序核对，运行时再检查计算样式 |
| P2 / A04 | 第 2/26 节和双语首页把注释标签对象当作提交 | `git ls-remote` 返回 tag `edc7684...`、解引用提交 `b44c482...`；Gitee 固定 tree API | 原链接及复现基线不准确。修正元数据和全部源码提交链接；210 个选定文件 Git blob ID 与固定 tree 全部一致 |
| P2 / A05 | 第 4/7/16/20 节主题只列颜色，没有充分说明尺寸、传播和入口差异 | S01-S05：body/iframe 主题恢复；white/pink 卡片、colorful 32px 标签；theme-all 212/504/796 滑块误指向 colorful；登录未引入 theme-all | 可能混主题或误建布局设置。补全 12 种主题分组、例外、默认壳层与 index2 差异；分别核对模板引用、CSS 和 changeTheme |
| P2 / A06 | 第 20/21 节以理想重排代替实际固定宽度风险 | S06 `user/edit.html:120` 为 625px；S09 `config_web/index.html:23/116` 为 665px；S01 移动隐藏顶部分组 | 窄屏可能溢出或无法切换组。说明 iframe 自身视口、精确/相邻断点、低高度登录及长文本；列为后续运行验收，不声称已修复上游 |
| P2 / A07 | 第 19/21 节缺少主从、权限树、菜单穿梭、个人中心、配置类型及 403 的具体契约 | S09/S11/S12：dict/config 双表、role 的 zTree、menu 的 transfer、profile/403 模板 | 通用组件建议可能破坏字段或交互归属。补齐第 19.1/21.5/21.6 节及第 28 节逐模块矩阵；核对真实列、父 ID、请求路径及模板参数 |
| P2 / A08 | 第 4/11/25 节的可访问性和许可描述过于概括 | S01/S08 无 href 操作链接、缩放限制；S04 主色对比度；S13 Apache 文本与额外声明并存 | 容易误报无障碍或资源授权。补充第 26.1/27 节和对比度计算；键盘/辅助技术、逐项资源授权仍待验证 |
| P3 / A09 | 首页“旧版本不原地覆盖”未区分同版本文档维护、标签快照与上游升级 | 初版 README 版本段；既有 v2.8.0 tag/Release/main 均指初版 | 同号更新可能误导下载。双语首页及第 28.1 节说明 main 为维护版，tag/原始附件为初版，Release 给固定提交链接；发布后回读引用和附件摘要 |

### 覆盖与升级范围

详细矩阵在[中文规范第 28 节](DESIGN.zh-CN.md#28-覆盖矩阵)，按完整、部分覆盖、缺失、不适用、待验证标注实际模块，不以关键词或章节数作为覆盖率。

| 范围 | 初版 | 本次结果 |
| --- | --- | --- |
| 目的、后台场景、入口、Agent 提示词 | 已有清晰说明 | 保留并补充证据分类/缺口读取步骤 |
| 基础壳层、主色、按钮和布局尺度 | 大体覆盖 | 修正级联/几何，增加主题变体及定位层级 |
| 真正路由、主从表、权限选择、专用页面 | 部分泛化 | 增加来源化页面配方及逐模块状态 |
| 失败恢复、响应式、可访问性 | 建议与事实混用 | 纠正承诺，明确缺陷和运行测试边界 |
| 双语、版本、归属许可 | 已有框架，溯源有错 | 同步规则，纠正 tag/commit，保留历史发布 |

实际修改 `README.md`、`README.en-US.md`、`versions\2.8.0\DESIGN.md`、`versions\2.8.0\DESIGN.zh-CN.md`，新增本记录。优先顺序为 A01/A02 的边界与状态、A03-A07 的源码规则、A08 的内容/许可、A09 的发布说明；本次仅完成文档工作，不把记录的上游缺陷自动变成代码修复任务。

### 验收与未验证项

- 源码：Gitee 非截断固定 tree 中选取 210 个模板、业务脚本、壳层/扩展/Layui JS/CSS、URL/View、requirements 和 LICENSE，以完整字节计算 Git blob SHA-1，全部匹配。
- 文档：已检查 UTF-8、双语元数据及规则、Markdown 渲染、24 个本地链接和 4 个锚点、表格/围栏、14 个固定源码入口与关键源码断言。技术标识与出现次数一致，但不以此替代上述语义审计；发布前另检查源码排除和 Git diff，发布验证见同号 Release 说明。
- 未执行：安装依赖、运行 Django、访问数据库、上传/删除业务数据、浏览器截图或 UI 验收。第 24.3 节的运行清单全部保留未勾选。
- 待完整应用可用后：重点验证登录网络失败、重复保存、开关失败、空父项、所有主题/iframe 浮层、精确断点、长文本、键盘焦点及资源加载。静态文档通过不意味着这些 UI 已通过。
- 许可边界：只发布原创规范，不发布上游源码/图片/字体；未确认第三方资源可自由再分发，不提供许可兼容性法律结论。

## English

### Conclusion and Boundary

The initial specification supported default cyan-shell and basic CRUD visual drafts, but could not guarantee exact theme geometry, failure recovery, master/detail flows or mobile usability. This update provides concrete page composition and field/event constraints; it still cannot replace missing public templates/custom renderers, real data or browser acceptance.

The documentation baseline is the first publication, [`24b6018`](https://github.com/turtoncarllyle/DjangoAdmin-design-md/tree/24b60187db108170c9cd9a2c797617f32ca8efb6). Upstream annotated tag object: `edc768481d7ea8aa645e0c7451acc3de065fefd1`; actual source commit: `b44c482c44b9462642fa7045ca7d71c34da6ff7c`. The target subrepository started clean on `main`, matching its remote, with the reference snapshot ignored. No source, dependency, database or sibling repository changes are included.

Evidence identifiers resolve through [English DESIGN section 26](DESIGN.md#26-provenance). Document sections in findings refer to the initial edition. No P0 issue blocking publication of the documentation was identified.

### Findings and Treatment

| Priority / ID | Issue and original location | Verifiable evidence | Impact, implemented documentation change and validation |
| --- | --- | --- | --- |
| P1 / A01 | Sections 13/19/21/25 omit missing public templates and conflate dependencies with implemented pages | S06: placeholder-only public directory; S09: comment-only file/files/json branches; S12: no generator/example routes, missing referenced dict/config edit templates | Could generate fictitious runnable pages. Sections 2/19/21/25/28 distinguish source/inherited/guidance/unverified; verify template references, actual routes and branches |
| P1 / A02 | Sections 12/13/17/18 generalize fixed loading width, post-success switches and focus-leave closing, omitting recovery defects | S02: btnLoading does not freeze width; S07: switch UI changes first without rollback; S08: login error only displays a message; S10: dropdown click/hover handlers | Could produce stuck or repeat-submitting UI. Add section 18.1 and correct component rules; trace success/nonzero code/network failure; actual recovery still needs runtime tests |
| P2 / A03 | Metadata and sections 5/7/13/14 misstate body 24px, 450px grid, 36px textarea and 20px ordinary rendered cells | S04/S05: later body font shorthand; textarea min-height 100px; table-cell 28px; sm/md/lg at 768/992/1200 | Affects geometry and wrapping. Correct both editions with cascade, inner-size and 768/769 boundary explanations; verify selectors/order, then computed styles when running |
| P2 / A04 | Sections 2/26 and READMEs treat the annotated tag object as a commit | git ls-remote returns tag edc7684 and peeled commit b44c482; fixed Gitee tree API | Incorrect links/reproduction baseline. Correct metadata and source commit links; all 210 selected blob IDs match the fixed tree |
| P2 / A05 | Sections 4/7/16/20 list theme colors without sufficient geometry, propagation or entry-point differences | S01-S05: body/iframe recovery; white/pink cards; colorful 32px tabs; theme-all slider mistakes at 212/504/796; no theme-all in login | Could mix themes or invent settings. Document 12-choice groups, exceptions and index/index2 differences; inspect templates, CSS and changeTheme separately |
| P2 / A06 | Sections 20/21 substitute ideal reflow for actual fixed-width risks | S06 user/edit.html:120 is 625px; S09 config_web/index.html:23/116 is 665px; S01 hides top groups on mobile | Narrow overflow/inaccessible groups remain possible. Document iframe-local viewports, exact/adjacent thresholds, short login and long text; runtime criteria, not claimed upstream fixes |
| P2 / A07 | Sections 19/21 omit concrete master/detail, role tree, transfer, profile, configuration and 403 contracts | S09/S11/S12: dual tables, role zTree, menu transfer, profile/403 templates | Generic advice could break fields/ownership. Add sections 19.1/21.5/21.6 and the module matrix; verify columns, parent IDs, request paths and tag parameters |
| P2 / A08 | Sections 4/11/25 discuss accessibility and licensing only generally | S01/S08: non-href actions/zoom limits; S04: primary contrast; S13: Apache text plus additional notices | Risk of false accessibility/license claims. Add sections 26.1/27 and contrast calculation; keyboard/assistive technology and individual asset rights remain unverified |
| P3 / A09 | README's no-overwrite policy does not distinguish same-version maintenance, tagged snapshots and upstream upgrades | Initial README version paragraph; existing tag/Release/main point to first edition | Ambiguous same-version downloads. Both READMEs and section 28.1 distinguish maintained main, original tag/assets and Release commit links; reread refs/digests after publication |

### Coverage and Upgrade Scope

The detailed matrix in [English section 28](DESIGN.md#28-coverage-map) marks actual modules complete, partial, missing, not applicable or unverified. Keyword/heading counts are not coverage metrics.

| Area | Initial edition | Result |
| --- | --- | --- |
| Purpose, admin context, entry points, agent prompt | Already clear | Retained, with evidence labels/gap-reading steps |
| Base shell, primary palette, control/layout dimensions | Largely covered | Corrected cascade/geometry, added theme variants and stacking |
| Real routes, master/detail, permission controls, specialized pages | Partly generalized | Source-backed recipes and module status |
| Recovery, responsiveness, accessibility | Mixed guidance and fact | Corrected promises, explicit defects/runtime boundary |
| Bilingual/version/provenance/license | Framework present; provenance incorrect | Synchronized rules, corrected tag/commit, retained publication history |

Changed files are README.md, README.en-US.md, versions\2.8.0\DESIGN.md and DESIGN.zh-CN.md; this record is added. Priority order is A01/A02 boundaries/states, A03-A07 source rules, A08 content/license and A09 publication clarity. This is documentation work only; recorded upstream defects do not authorize automatic code fixes.

### Acceptance and Unverified Items

- Source: all 210 selected templates, business scripts, shell/extension/Layui JS/CSS, URL/View files, requirements and LICENSE match the nontruncated fixed Gitee tree using Git blob SHA-1 over complete bytes.
- Documents: checked UTF-8, bilingual metadata/rules, Markdown rendering, 24 local links and 4 anchors, tables/fences, 14 pinned source targets and focused source assertions. Technical identifiers/frequencies match, but do not replace the semantic audit above; check ignored source and Git diff before publishing. The same-version Release description records publication verification.
- Not performed: dependency installation, Django execution, database access, business uploads/deletions, browser screenshots or UI acceptance. Every runtime item in section 24.3 remains unchecked.
- With a complete app: prioritize login transport failure, repeated saves, switch failure, empty parents, all-theme/iframe overlays, exact breakpoints, long text, keyboard focus and asset loading. Passing static documentation checks does not imply those UIs pass.
- License boundary: publish original prose only, not upstream code/images/fonts; unrestricted third-party redistribution is unverified and no legal compatibility conclusion is provided.

## 同号发布记录 / Same-Version Publication Record

`main` 的 `versions\2.8.0` 是维护版，同一 Release 说明链接新的固定文档提交；以下历史对象和附件保留不变，不强推标签、不替换附件、不新增版本号。

The maintained edition stays at versions\2.8.0 on main; the same Release description links to the new fixed documentation commit. These historical objects/assets remain unchanged: no forced tag movement, attachment replacement or new version number.

| Item | Original value retained |
| --- | --- |
| Documentation commit | `24b60187db108170c9cd9a2c797617f32ca8efb6` |
| Documentation annotated tag object | `2a6680e8786bc4e92a28697a77a86b0a87d2f5d2` |
| GitHub tag / Release | [v2.8.0](https://github.com/turtoncarllyle/DjangoAdmin-design-md/releases/tag/v2.8.0), Release ID `370482696` |
| Original English asset | `DESIGN.md`, asset ID `514236796`, `32895` bytes |
| Original English SHA-256 | `905abeea1bc79de7eece85977b6fd0c39f8159856e7177e82c2197a573fc0f31` |
| Original Chinese asset | `DESIGN.zh-CN.md`, asset ID `514236795`, `29619` bytes |
| Original Chinese SHA-256 | `0df1adc0cc480f7feaaa7e6ea90b8231eb5d32e5ddd21e229ef177d5d7039d5a` |
