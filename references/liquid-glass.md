# 液态玻璃类型与参数

## 按组件选材质

以下是工具箱按实现复杂度划分的三档。原帖描述的是一套复合折射材质，以及它的浅色、深色两套参数。

| 类型 | 视觉特点 | 适用场景 |
|---|---|---|
| 磨砂玻璃 | 半透明着色和背景模糊，轮廓平稳 | 搜索框、浮动工具栏、需要持续阅读的面板 |
| 通透玻璃 | 轻模糊、薄着色和细边光，保留较多背景细节 | 背景干净的播放器、导航或展示卡片 |
| 折射液态玻璃 | 边缘扭曲背景并有轻微色散，中间保持平整 | 有纹理背景上的小型焦点控件，如悬浮播放器或展示卡片 |

## Lumno 折射玻璃做法

将材质分六层处理：外投影形成体积，背景模糊加饱和度和亮度调整，SVG 位移贴图产生边缘折射和色散，半透明色层控制可读性，多道边缘光勾勒厚度，最后按需为文字加混合色。折射限制在边缘，文字区保持平整。

| 预设 | 着色 | 背景模糊 | 饱和度 | 亮度 |
|---|---|---|---|---|
| 浅色玻璃 | 白色，6%–22% | 2px | 180% | 1.06 |
| 深色玻璃 | `rgb(20 20 24)`，16%–38% | 2px | 160% | 0.8 |

原帖的折射参数是边宽 44px、位移约为边宽的 1.1 倍、色散约 ±15%。这些数值作为样片起点。小控件按尺寸缩小折射带，避免边缘效果占满内容区。原帖还提出多点采样背景亮度，均值低于 0.5 时切换到浅色方案。实际选择以合成后的文字对比度为准，无法可靠采样时使用主题预设。

## 实现与检查

- 先做半透明底色、模糊和描边，再在目标浏览器验证 SVG 折射效果。支持不足或渲染开销过大时使用磨砂预设，保留同一交互。
- 混合文字颜色属于可选装饰。背景复杂或对比度不足时，加深着色层或改用实色文字。对亮、暗、复杂背景分别检查文本、图标、焦点和悬停状态。
- 用实际组件尺寸和滚动场景检查边缘是否压住文字、控件是否掉帧。折射随指针或滚动变化时，为减少动态效果偏好保留静态版本。

复合层与参数参考 [@kubai087 的 Lumno 液态玻璃笔记](https://x.com/kubai087/status/2117782193108082923)。


## Liquid Glass UI：使用现成 React 控件

用户选择 [bilalgursen/liquid-glass](https://github.com/bilalgursen/liquid-glass) 或要求与其演示一致时，走此集成分支；前文 Lumno 的 SVG 参数是另一种实现，不能当成此库的配置。

### 兼容与安装

- 已读官方安装说明与 Skill：React 19、Tailwind CSS v4、指向源码的 `@/` alias；Next.js 组件文件已有 `"use client"`。其他框架先评估适配，不能直接声称可用。
- 采用前重读当前 [llms.txt](https://liquidglass.onemorethink.dev/llms.txt)、[安装文档](https://liquidglass.onemorethink.dev/docs/installation.md) 和对应组件文档。此轮官网与仓库说明存在依赖口径差异（`controls/` 的 `three` 等）；按所选版本 registry、实际 imports 和 lockfile 核对，不能概括为“全库零依赖”。
- 官方当前命令：`npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/<item>.json`；按需选单组件，`liquid-glass` 为全集。保留对应版本与 UI SDK 的精确依赖，安装前检查将写入的文件。
- 若目标是复现上游效果，安装真实源文件并保留许可，使用文档 props、`className`、`--glass-tint` 定制。不要用自行重写的 shader 冒充此库；引擎改造属于另行明确的开发范围。

### 按任务选组件

| 任务 | 组件 |
| --- | --- |
| 普通按钮/路由链接；异步主动作 | `GlassButton`（链接用 `asChild`）；`GlassActionButton` |
| 分段选择、工具栏动作组 | `GlassTabs`；`GlassButtonGroup` |
| 小型内容卡片、短徽标 | `GlassCard`；`GlassBadge`（短词，中文实测是否完整显示） |
| 数值、即时开关、多选 | `RangeSlider`；`Switch`；`Checkbox` |
| 表单单选；简单动作菜单；复杂菜单 | `GlassSelect`；`GlassDropdownMenu`；`GlassMenu` |
| 轻量补充内容；需要聚焦的任务 | `GlassPopover`；`GlassDialog` |
| 搜索、输入、折叠、通知、日期时间 | `GlassSearch`；`GlassInput`；`GlassAccordion`；`GlassToaster`；`GlassDateReel` |
| 刻意滑动确认；整页展示转场 | `GlassSlideToConfirm`；`sweepPage`（函数） |

按组件文档确定导入路径：部分从 index，部分从自己的 `glass-*` 或 `controls/*` 文件导入。滑动确认仍需真实操作状态和键盘替代；不能用演示中的支付/删除文案直接触发实际业务。

### 整屏布局与限制

- 阅读 [Building a screen](https://liquidglass.onemorethink.dev/docs/layout.md)。玻璃放在控件、小型焦点卡片；侧栏、时间线、检查器等用普通面板，长文和密集表格保持稳定可读。
- 同一行通过 `size` 统一为 40 或 48px；含 Select/Search 的行按 48px 配置。紧凑尺寸还需检查实际点击区域。
- 分开的玻璃按钮至少留 8px，相关动作可用 Button Group，避免邻近表面意外融合。其余间距优先使用项目 tokens。
- 通透玻璃需要有背景可折射；单色背景可选 tinted。该库从 DOM 重绘背景，不是浏览器原生捕获：官方列出阴影、伪元素、conic gradient、mask、rotation、CSS filter 等限制，目标背景须实测。
- 官方说明共用一个 WebGL2 渲染器，静止时停止；无 WebGL2 或减少动态效果时使用 CSS 外观。这是上游设计说明，交付前仍要验证实际降级、可读性和操作，不添加与库重复的滤镜引擎。
- 核对亮/暗/复杂背景、滚动、窗口 resize、键盘焦点、触屏、禁用/加载/错误，以及低性能设备。无障碍行为依赖 UI SDK 不能代替实际测试。

2026-12-10 已读官网、安装/布局文档及官方 Skill；后续已在独立 React/Vite 应用集成并测试，范围与失败见 [运行验收](../examples/runtime-verification-2026-12-10.md)；仍未做真实低端设备或跨浏览器性能验收。


### 2026-12-10 实测修正

固定检查 `bd3f6213581817b8f376e4183882c1b5e5683b1c`：React 19.2.8、UI SDK 0.1.0-beta.13、Tailwind 4.3.3，`pnpm build` 的 58 页静态校验通过；该提交 controls 已不依赖 `three`。官网机器文档可能落后，安装前仍检查对应 registry 与 imports。

正常环境的 Tabs、Switch、Slider、Button、ActionButton 和文档 Dialog 已做代表性交互。**全库无 WebGL 降级未通过**：在加载前让 `getContext('webgl2')` 返回 null，独立夹具里 Switch、Slider 的值仍可变化，但 Canvas 表面消失；源码 controls runtime 在缺 WebGL2 时抛错。不能把 Button/Tabs 的降级推广到全部控件。实际产品使用这些控件前，应提供并验证可见的原生/CSS 替代或选择其他组件，避免出现透明但可操作的区域。尚未为上游修改或提交修复。

减少动态效果只做了加载前 `matchMedia` 模拟下的渲染和操作检查，不代表所有运动已逐帧停止。当前结论见运行验收，不能仅依赖官网说明判定通过。
