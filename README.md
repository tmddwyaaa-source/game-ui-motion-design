# Game UI & Motion Design

游戏界面与动效设计 Skill。根据游戏的气质、材质和世界里的力量，构思按钮、卡片和开关的形态与运动，再把它们做成真正可操作的控件。

当前版本 v1.2.0 · [更新记录](CHANGELOG.md)

[极坠线源码研读](references/fall-line-study.md) · [Messenger 源码研读](references/messenger-study.md)

## 从哪里读

- [页面与场景](references/screen-motion.md) 讨论视觉身份、选择联动、镜头和输入交接。
- [动态 HUD](references/dynamic-hud.md) 讨论信息优先级、前瞻提示、惯性与真实运行验收。

- [SKILL.md](SKILL.md) 是 Skill 的入口，包含创意发散、组件实现和实测方法。
- [组件设计与实现示例](references/component-design.md) 解释如何让外轮廓、文字与图标共同形变，以及如何交接给真实按钮。
- [风桥通行牌源码](references/deformation-button.html) 演示局部网格形变和按钮落位。用浏览器打开下载的 HTML，点击「重播形变」，再按 Enter 确认通行。
- [轻量控件示例](references/component-motion.html) 演示电闸和回波档案的状态反馈。适合看滑动和显露各如何服务不同用途。
- [Skyroom 界面观察](references/skyroom-study.md) 是设计参考记录，帮助理解控件材质和动效从哪里来。

## 评审时看什么

先读 Skill 和组件设计说明，再看形变示例的中间帧。换一种游戏气质时，先构思不同的受力、节奏和材料变化，再挑一个实现。检查轮廓与图文是否仍属于同一控件，落位后是否能够点击或用键盘操作。

把整个文件夹交给评审者，方便他们同时读取设计说明和源代码。两个 HTML 文件均可单独在本地浏览器打开。
