---
name: ui-design-toolkit
description: Design, implement, and review web and app UI. Use for UI 设计工具箱、ui-design-toolkit、页面设计、落地页、后台、仪表盘、表单与表格、图表、UI 组件、DESIGN.md、暗色模式、中文排版、移动端 App、多语言界面、液态玻璃、反 AI 味、界面精修和 UI 评审.
---
# UI 设计工具箱

用户指定的风格、品牌规范和现有设计系统优先。按当前任务读取对应文件。局部精修从受影响的组件和状态入手。

## 需求、结构与资源

| 任务 | 读取文件 |
| --- | --- |
| 新设计、重做界面或梳理需求 | [五步设计流程](references/toolkit-workflow.md) |
| 确定落地页、后台、文档或作品展示页的结构 | [按页面模式的结构与检查](references/page-patterns.md) |
| 查找设计资源或搭配设计 Skill | [按问题选择资源](references/toolkit-resource-directory.md)，[设计工具与 Skill 选型](references/design-tool-selection.md) |
| 建立设计系统或适配品牌参考 | [DESIGN.md 模板](references/design-md-template.md)，填写方式见 [示例](examples/DESIGN.example.md) |

## 视觉、排版与平台

| 任务 | 读取文件 |
| --- | --- |
| 调整层级、排版、间距或组件外观 | [20 条 UI 设计原则](references/principles.md) |
| 选视觉方向或去除模板感 | [反 AI 模板味清单](references/anti-slop.md) |
| 做亮、暗两套主题 | [暗色模式](references/dark-mode.md) |
| 做中文或中英混排界面 | [中文界面排版](references/chinese-typography.md) |
| 做图表、指标卡或仪表盘 | [数据可视化](references/data-visualization.md) |
| 做 iOS、Android 原生 App | [移动端原生 App 界面](references/mobile-native.md) |
| 支持多语言或多地区 | [国际化与多语言界面](references/i18n.md) |
| 做扁平、极简或 claude.ai 风格界面 | [Claude 风格参考](references/claude-design-system.md) |

## 材质与动效

| 任务 | 读取文件 |
| --- | --- |
| 做液态玻璃或磨砂效果 | [液态玻璃](references/liquid-glass.md) |
| 选动画样例或滚动参考 | [动效参考用法](references/design-resources.md) |
| 设计弹簧/手势、苹果风展示、小组件编排或按帧导出 | [动效设计与导出](references/motion-design.md) |

## 实现与验收

| 任务 | 读取文件 |
| --- | --- |
| 实现或评审交互、无障碍与响应式 | [可访问性、状态、动效与响应式](references/accessibility-states-motion.md) |
| 使用 Codex、Claude Code、shadcn/ui 或 Tailwind v4 | [助手与组件库约定](references/agent-usage.md) |
| 只评审或需要书面评审结论 | [UI 评审输出模板](references/review-template.md)，写法见 [示例](examples/review-example.md) |
| 交付评审、视觉精修或限次迭代 | [八维视觉自评](references/visual-self-review.md) |
| 探索社区设计方法 | [社区方法与核实范围](references/community-methods.md) |

任务未匹配时，从 [五步设计流程](references/toolkit-workflow.md) 中选择适用步骤。参考文件有分歧时，先满足用户明确要求、项目约束和适用的无障碍要求，再用当前组件或任务的专门规则细化通用原则。

交付实现时渲染页面并验证相关交互。报告实际验证范围和仍待检查的事项。

采用 Liquid Glass、Dinggao 或 D3 导出前，查看 [固定版本运行验收与已知限制](examples/runtime-verification-2026-12-10.md)。按当前环境重新验证，不把历史通过或失败推广到其他版本。
