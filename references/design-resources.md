# 设计参考、组件与动效资源用法

从 [资源表](../resources.csv) 查找 Motion Prompt、Scrolltide 或相关动效组件。按 [来源登记](../SOURCES.md) 核对收录依据。

1. 从页面目标选一个效果，记录名称或编号、链接和适用组件。滚动或 3D 示例先核对是否可访问，记录滚动触发点与区段衔接。
2. 写清触发方式、初末状态、时长、退出行为和移动端表现。例如首屏标题首次入视口时向上揭示，约 450ms，只播放一次。
3. 优先复用项目现有动效能力。按 [动效与验收规则](accessibility-states-motion.md#动效) 处理减少动态效果设置，实际检查键盘、触屏与滚动。

具体弹簧、手势、中断、状态交叉淡化及视频导出，见 [动效设计与导出](motion-design.md)；滚动漫游工具的生成视频依赖见 [专项选型](design-tool-selection.md)。


## 按交付任务选择站点

以下站点来自 Honey 的十项清单和 Nero 的九项清单，重叠后共 17 项。先确定需要的是参考图、可复用实现、图标还是视频产物，再按任务选一到三个；不要因清单同时推荐就把所有服务或组件库接进项目。

### 视觉与页面结构

| 资源 | 适合查什么 | 提炼与检查 |
| --- | --- | --- |
| [Recent（原 Godly）](https://recent.design/) | 综合界面、品牌、动效与整站视觉 | Godly 当前重定向到 Recent，资源表合并；记录原作者与源链接，从布局/视觉提炼决定 |
| [Inspora](https://www.inspora.design/) | Web、品牌、产品、动效、插画等分类 | 打开匹配作品和创作者来源；收藏需登录，公开可看不代表素材可直接发布 |
| [The Internet Designs](https://theinternetdesigns.com/) | 仪表盘、界面、字体和交互探索 | 聚合内容回到原出处，区分概念演示与真实上线产品；“Soon”分类不当成现成能力 |
| [Landdding](https://landdding.com/) | 按行业、模板平台查网站与落地页 | 比较内容顺序、构图和密度，不固定使用旧帖子里的资源总数 |
| [Land-book](https://land-book.com/) | 整站、产品页、作品集、定价页和区块 | 以页面任务筛选；参考截图之外补齐错误、空数据和手机状态 |
| [Saaspo](https://saaspo.com/) | SaaS 首屏、定价和产品叙事 | 学习价值说明、产品证据与行动入口，不能从画廊推荐推断转化率 |
| [CTA Gallery](https://cta.gallery/) | 按钮、表单、下载、订阅、定价等行动区 | 先写清点击后的结果、必要输入和风险，再比较文案/层级；不把营销表单套进操作界面 |
| [Footer Design](https://footer.design/) | 页脚的信息分组、网格和字级 | 先保证联系方式、导航和实际需要的法律链接，再选择表现形式；窄屏阅读顺序和焦点需验证 |

### 组件与设计系统

| 资源 | 适合查什么 | 接入边界 |
| --- | --- | --- |
| [HorizonX](https://horizonx.so/) | UI kit、代码和 Figma 资产 | 区分拿到的是可编辑设计、代码还是仅预览；对照项目组件和 tokens，检查单项许可与订阅条件 |
| [AffectUI](https://www.affectui.com/) | AI/Agent 运行状态、日志、屏幕和 React 区块 | 官网说明单文件 TSX 内含样式，非必须 Tailwind；逐项核实实际依赖。免费 MIT 与 Pro 分开，演示的 Agent 状态要接真实数据 |
| [Bencho](https://bencho.dev/) | Drag/Hover/Press/Type 等微交互 | 用“动作+初末状态”选组件；补触屏、键盘、快速反向、失败和减少动态效果检查，复制源码前确认许可 |
| [BoardUI](https://www.boardui.com/) | 仪表盘、图表与 Agent 操作界面 | 官网当前栈为 React 19/Tailwind v4；复用语义 tokens、密度与状态。实际图表的数据含义和对比度按 [数据可视化](data-visualization.md) 验收，免费/Pro 模板分开确认 |

局部缺一个控件时，优先已有组件或一个可独立引入的实现；不要同时叠加多套设计系统。同一个卡片中的字体、圆角、图标与交互状态仍由项目规范统一。

### 图标、动效与展示产物

| 资源 | 用途 | 验收边界 |
| --- | --- | --- |
| [Neat Icons](https://neaticons.com/) | 多风格 SVG、Figma 及 CSS/React 动效图标 | 同一界面选择一致风格；图标按钮有名称，触屏不依赖 hover；免费/付费及动效权限分别检查 |
| [60fps](https://60fps.design/) | 真实 iOS App 录屏、微交互与时序参考 | 记录触发、方向、连续状态和退出方式；站名和参考录屏不能证明你的实现达到 60fps；SwiftUI 与 Web 实现分别遵循平台约定 |
| [Motion in Design](https://motionin.design/) | Hero、作品集、沉浸区块的动作描述与实现参考 | 写清滚动/指针与画面变化的关系、取消与复位；Copy Prompt 不等于已经取得可分发代码，核对项目付费状态与许可 |
| [Scrolltide](https://scrolltide.co/) | 滚动驱动模板、提示词、组件与 shader | 与生成视频链的 Scroll World 分开；先核对实际所选技术和素材，再检查移动端性能、资源加载与静态替代。可预览不意味着源码或导出免费 |
| [Shotreel](https://shotreel.app/) | 图片/短片的作品展示、循环编排和视频输出 | 属于素材展示视频，不等于可交互产品或任意 HTML 的确定性导出；先核对画幅、裁切、循环接缝、编码文件与实际画面。官网有免费 720p 和 Pro 档位说明，本轮未执行其导出 |

## 本轮阅读与媒体范围

2026-12-10 已读 [Honey 完整正文](https://x.com/honeyoftoday/status/2130590525052842205) 和 [Nero 完整正文](https://x.com/neropursue/status/2130677305538171032)，以及以上站点公开首页/导航。Nero 自述在建设 Inspora，其推荐含自有产品；推荐与站点宣传均不作为独立性能或质量证明。

两帖视频已完整下载并通过全文件解码：Honey 10 秒、1440×900、30fps；Nero 21.233 秒、1734×1080、60fps。按全时间轴每秒抽帧查看，主要是设计聚合页的浏览与局部动效预览，没有逐项验证清单全部站点。未声称逐帧连续观看或音轨核实。站点阅读不等于组件安装、MCP 连接、付费下载或导出测试；此前 Liquid Glass/D3 的实测限制继续有效，见 [运行验收](../examples/runtime-verification-2026-12-10.md)。


## 本地双语设计拆解库：Awesome Design for Agents

[SpaceZephyr/awesome-design-for-agents](https://github.com/SpaceZephyr/awesome-design-for-agents)适合按场景检索参考、阅读设计拆解和双语术语，再形成项目设计决定。它是参考库，本轮检查的目录没有 `SKILL.md`，不作为另一个已安装 Skill；资源表只登记仓库入口，不把整个上游目录重复导入。

### 先选索引，再读匹配卡片

| 需要 | 上游入口 | 使用方式 |
| --- | --- | --- |
| 视觉、动效、产品、Web、品牌、3D、插画、印刷参考 | `data/index.json`、`catalog/*.md`、`inspirations/<category>/<id>.md` | 先搜关键词/标签/作者与类别，选一到三个匹配卡片，保留原作者和原帖 |
| 找专项 Skill | `data/skills.json`、`catalog/skills.md` | 按任务看候选，再到原始仓库核对当前说明；已有工具箱条目直接复用 |
| 找库、设计软件或工程工具 | `data/tools.json`、`catalog/tools.md` | 确认用途、实际版本和许可；目录推荐不等于工具已接入 |
| 高清媒体、完整风格系统或在线 MCP | 仓库卡片链接、README 的 SpaceDesign 服务入口 | 本地 Markdown/JSON 与站点媒体、完整源码、客户端/MCP 是不同范围，使用前另行确认连接和权限 |

有本地副本时，在上游目录运行：

```bash
node scripts/search.mjs "interruptible" --category motion --limit 3
node scripts/search.mjs "onboarding" --category product --limit 3
node scripts/search.mjs "液态玻璃" --limit 3
```

该脚本只搜索设计参考的 `data/index.json`，不搜索 Skills/Tools 两份目录；多个词是同时包含的字符串匹配，不是语义排序。无需全量下载素材或安装依赖；只读需求可直接读取 GitHub 中的索引和匹配 Markdown。

### 把拆解转为可验证规范

- 从卡片提取：服务的任务、层级/构图、触发与初末状态、实现候选、失败风险；结合用户真实内容与项目 tokens 重写 prompt，不把样例数字、品牌、宣传标签或设备外框照搬进产品。
- 卡片里的时长、圆角、模糊或物理参数区分为原作者/源码确认、整理者推测、项目新选择。静态图和编辑后的录屏不能证明精确 spring 参数；文中写“推测”或没有出处的数值作为待试起点。
- 例如可中断动画卡用于检查排序/面板在中途再次操作时能否连贯改道，与 [动效规则](motion-design.md)合并使用。饮品 App 卡中的动态岛和固定状态栏尺寸只属于样片，不替代平台 safe area 与实际设备布局。
- 目录中已有的 Hallmark、Taste、Impeccable、Emil 等回到工具箱既有方法，不叠加互相冲突的风格约束。
- MIT 明确覆盖整理分类、标签、拆解、索引和脚本；原作者的动画、截图和视觉作品版权另属原作者。可读取参考不等于可商用转载素材。

2026-12-10 固定检查提交 `1d4e13d33a3b1123e2d510f09da2811c6c64e27b`：索引实数 778 张参考卡、50 个 Skill 条目、97 个工具条目；778 个索引文件路径全部存在。英文 `interruptible + motion`、`onboarding + product` 与中文“液态玻璃”搜索已运行并返回结果；阅读了可中断动画和 Sipwave 两张完整拆解卡。未逐卡核验全部设计结论，未测试 SpaceDesign 网站/MCP、高清媒体或完整风格源码；这些数量仅属于该提交。
