# 设计工具与 Skill：按任务选择

用于寻找设计输入、专项工具或搭配现有 Skill。每次按问题选一到三个；先复用现有组件与设计规范，再决定是否引入工具。以下为公开资料的原创归纳，不包含第三方 Skill 的完整实现、授权或运行保证。

## 1. 设计输入与原型

| 工具 | 解决的问题 | 使用方式与边界 |
| --- | --- | --- |
| [ThinkUI](https://thinkui.xyz/) | 给编码助手真实产品屏幕、流程、组件与素材参考 | 官网提供托管 MCP；先找同类任务，再保留来源、许可与采用的层级/密度决定。需要账号与密钥，当前未连接或测试 |
| [Uizze](https://uizze.com/) | 搜索 Web、移动端屏幕和用户旅程 | 用真实流程补齐状态与导航；其 Agent/MCP 能力采用前读当前文档。站点展示和对比图不等于项目效果保证 |
| [Outclass](https://outclass.design/) | 从描述或截图生成连贯 App 屏幕，再编辑并导出 Figma | 适合移动端概念与可编辑原型；核对 Auto Layout、命名、状态与断点。属于服务而非本地 Skill；试用涉及付款方式及后续订阅，当前未注册或付费 |

参考输入的交付：来源链接 + 采用的具体设计决定 + 用户内容与状态约束。生成稿仍需交互与响应式检查。

## 2. 设计系统、去模板感与精修

| 工具 | 适合何时用 | 如何纳入工具箱 |
| --- | --- | --- |
| [Hallmark](https://github.com/Nutlope/hallmark) | 新网站缺少构图方向，或用户明确点名重设计/审计 | 先盘点真实素材，再从访客任务决定页面结构；区分可访问性与真实功能的底线、可解释的风格选择、精修项。保留现有项目的改动范围 |
| [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 缺设计系统，需按产品与技术栈选字体、配色、布局 | 先形成设计约束，再落实组件；已有规范优先。详见 [社区方法](community-methods.md) |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | 公司/产品网站需要艺术指导、真实素材与视觉一致性 | 借鉴行业决定素材、真实产品画面、统一边缘与截图复核；其一节一屏、强制入场等属于特定风格，不升级为业务工具的通用规范 |
| [Impeccable](https://impeccable.style/) | 已有界面需要诊断、澄清、减法与精修 | 先找具体问题，再按层级、文案、排版或状态修复，最后对照截图；命令须在对应工具实际安装后使用 |
| [Jakub’s Skills](https://github.com/jakubkrehel/skills) | 字体、颜色、布局、光学对齐、微交互需要细调 | 分别定位到 typography/colors/layout/UI/motion；将改动映射到已有 [原则](principles.md) 与 [评审模板](review-template.md)，不整包叠加冲突规则 |
| [Emil Design Engineering](https://github.com/emilkowalski/skills) | 需决定哪里值得动、曲线/时长、手势与中断行为 | 以出现频率、目的、连续性和性能选择效果；见 [动效设计与导出](motion-design.md) |

这些工具是可选方法来源。只读评审保持只读，局部精修保留品牌和功能；不因某个上游要求而自动重设计、增加钩子或运行安装脚本。

## 3. 专项产物与工作流

| 资源 | 适用产物 | 接入边界 |
| --- | --- | --- |
| [Scroll World](https://github.com/oso95/scroll-world) | 展示型落地页的连续镜头与滚动漫游 | 上游以 AI 场景图和视频链配合滚动进度实现，不等同于实时 Three.js 场景；可能依赖 Monid/Higgsfield 余额、视频生成与 FFmpeg。先定预算、素材、桌面/移动版本和静态 poster，再做生成 |
| [Frontend Slides](https://github.com/zarazhangrui/frontend-slides) | HTML 演示文稿与 PPT 转网页 | 明确 HTML、PDF 或可编辑 PPTX 交付；需要 PPTX 时继续使用演示文稿专项流程，不能以网页替代。检查投影比例、溢出与键盘翻页 |
| [Diagram Design](https://github.com/cathrynlavery/diagram-design) | 品牌化、可独立分享的 HTML/SVG 图解 | 优先使用现有 diagram-design Skill；UI 工具箱只负责嵌入后的层级、对比度与窄屏适配 |
| [Archify](https://github.com/tt-a1i/archify) | 交互架构图、工作流与代码关系说明 | 优先使用现有 archify Skill，以实际代码/需求为证据；不把架构事实从视觉参考推导出来 |
| [AI Website Cloner](https://github.com/JCodesMore/ai-website-cloner-template) | 授权参考站的观察、可编辑重建和匹配视口对比 | 是独立项目模板与工作流，采用前核对栈和素材使用权；按路由映射→观察状态→实现→同视口比较，保留原项目与现有工作 |
| [Google Stitch Skills](https://github.com/google-labs-code/stitch-skills) | Stitch 界面生成、变体、设计系统提取与代码工作流 | 依赖实际连接的 Stitch MCP 与认证；Figma 连接不能替代它。未连接时提供可转交的 brief，不声称已生成或导出 |
| [Liquid Glass UI](https://liquidglass.onemorethink.dev/) | React WebGL2 折射控件 | 选择与集成见 [液态玻璃](liquid-glass.md)，不要因一处玻璃需求重做全站 |
| [Dinggao UI](https://github.com/VaneAi888/dinggao-ui) | 免费单文件 HTML 动效参考 | 采用范围、参数与产品化检查见 [动效设计](motion-design.md)；开源许可只覆盖仓库免费部分 |
| [d3motion.pro](https://d3motion.pro/) / d3motion-pro | 小组件演示、动作编排与按帧导出 | 已读 Yash 文章，未取得完整 Skill；网页导出已实测但在当前浏览器为空白，详见运行验收；可采用公开方法，详见 [动效设计与导出](motion-design.md) |

## 4. 组件比较、纸艺与代码插画

| 资源 | 用于什么任务 | 采用方法与验收 |
| --- | --- | --- |
| [Recordmee](https://recordmee.com/) | 按行业寻找页面视觉参考 | 记录构图、排版和采用理由，保留原作者来源；`design.recordmee.com` 当前跳回主站，不按两个产品计数，不把帖子中的 Skill/提示词数量当作已取得内容 |
| [Kesai](https://kesai.dev/) | 跨组件库比较同一种控件 | 先写组件状态，再比较原语、体积、栈与上游许可；同任务同条件比较，选一个契合项目的库，避免混搭多个状态体系。官网提供 OAuth MCP，当前未连接；自动风格检查不能替代键盘、错误态和窄屏检查 |
| [Papercraft](https://github.com/xikhar/papercraft) | 指定纸艺风格的场景、展示页或动效 | 用纸张厚度、切边、折叠/铰链、哑光和接触阴影形成材质；先验证一张代表帧，再实现移动端和动态降级。Three.js 或 Canvas 路径按产物选择；单测通过不代表 WebGL、交互或导出通过 |
| [Anidoodle](https://github.com/alexgreensh/anidoodle) | 网站插画、绘制过程、吉祥物互动或视频 | 先确定媒介笔触与一张代表帧，再安排绘制顺序、状态输入和循环接缝；使用固定种子及按帧时间，并复核实际输出。同源重绘一致性须在目标环境验证，不能直接照搬跨机器像素一致的宣传 |

纸艺与手绘属于按 brief 选择的视觉方向，不成为全站默认风格。视频仍按 [动效与导出](motion-design.md) 检查分辨率、时长、帧数、首尾和内容；交互插画检查键盘、触屏和减少动态效果。工具箱只吸收选择方法并索引上游，不安装整包插件，不继承上游的审批、代理分工或音乐下载要求。

## 来源与核实范围

2026-12-10 已读取 [Dionis 清单正文](https://x.com/dionisselamii/status/2130576135150780597)、[Solhawk 清单正文](https://x.com/solhawkgo/status/2130634814722277556)、[Yash 完整文章](https://x.com/heyyashd/status/2130575302044827696)及 Liquid Glass 官网、安装/布局文档与上游 Skill。后续已完整下载并解码两份清单及 Yash 的三段视频，按全时间轴每秒采样复核；不等于逐帧观看或功能测试，记录见运行验收。

已查看表中 GitHub 项目的公开 README；Hallmark、Taste、Jakub motion/UI、Emil design engineering 还查看了入口指令。ThinkUI、Uizze、Outclass、Impeccable 查看了官网。后续已完成部分运行测试，详见 [运行验收](../examples/runtime-verification-2026-12-10.md)；未覆盖项仍按未验证处理。只读公开资料不等于安装、运行或实测。帖子星数、资源总数、效果排名、价格与“零掉帧”不作为验收证据；采用时核对当前版本、依赖与许可。
