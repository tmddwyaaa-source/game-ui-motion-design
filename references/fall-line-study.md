# 极坠线：从一个选项到比赛仪表

[实玩入口](https://meshy.land/zh/games/fall-line-x34scp663a2r)。记录来自 v1 的标题、菜单、换赛道、出发、骑行、俯身、暂停与骑行设置。软件渲染环境不能可靠评定流畅度。高速、结算、录像的细节来自客户端。链接指向观察时的公开文件，构建升级后从原页面核对文件名，压缩符号可用旁边的元素名重新定位。

## 1. 控件内部：选中不是整行一起放大

实玩：方向键切换时，暖白底、编号、图标、右侧箭头和强调块共同表达同一个选择。标题页旗纹持续运动，菜单内容保持易读。

源码路径：[app.js](https://fall-line-x34scp663a2r.meshy.art/landing-assets/3d-games/fall-line-x34scp663a2r/v1/Fall-Line-UI/app.js) 的 highlight、labelRow、swap → [navigation.css](https://fall-line-x34scp663a2r.meshy.art/landing-assets/3d-games/fall-line-x34scp663a2r/v1/Fall-Line-UI/navigation.css) 与 [style.css](https://fall-line-x34scp663a2r.meshy.art/landing-assets/3d-games/fall-line-x34scp663a2r/v1/Fall-Line-UI/style.css)。

- highlight 把当前行样式与可聚焦项一起更新，只有选项改变时才给切换声。焦点移动、指针经过和最终确认有不同语义。先决定悬停是否真的改变提交目标。
- labelRow 为文字区域生成第二套印刷层，允许底色扫过时同步切换字色。箭头条单独分层。swap 把两份图案放到同一条带中，移动整条带产生连续替换感。中途反向时检查是否跳回原点。
- 做这种多层显露时，真实文字只有一份语义。装饰副本不接收焦点，字体加载、翻译或尺寸变化后重新核对两层基线。截扫过文字一半的画面，检查明暗边界是否吞字。色彩本身若已能瞬间说明高频选择，就可以省去扫动。

## 2. 一组控件：用空间组织时间

查 [motion.js](https://fall-line-x34scp663a2r.meshy.art/landing-assets/3d-games/fall-line-x34scp663a2r/v1/Fall-Line-UI/motion.js) 中的 wave → depth → enterPage / switchLayer。

wave 先一次读可见部件边界，排除零尺寸项。从视口中心到各部件中心算距离，将最近到最远映射到同一个延迟范围。缩放原点也按相对中心偏移。整组看起来像来自共同空间。横竖屏变化时重新测量。若任务有严格阅读顺序，改用任务顺序，空间最近的元素未必最重要。

depth 分开控制缩放收尾、透明度和延迟。旧进入动画仍在慢慢收尾时，退出会读取当前变换、原点和透明度后再取消旧动画。注意这个方法处理已允许导航后的余动，不能据此推断所有阶段都可中断。switchLayer 在减少动态时走短淡变。复测连续返回、切页中改尺寸、只有一项可见和焦点环是否追上命中位置。

## 3. 从菜单到三维世界：遮住、接入、揭开

沿 changePage → raceWipe → [host.js](https://fall-line-x34scp663a2r.meshy.art/landing-assets/3d-games/fall-line-x34scp663a2r/v1/Fall-Line-UI/host.js) 查真实数据与交互接管。

- changePage 设置 busy 和 inert，避免重复确认。raceWipe 依据方向控制遮盖条先后，盖住后同时等待最短停留与场景准备，再揭开。退出清理放在 finally。复用时另核对加载失败后的可见画面和可返回入口，解除锁并不保证画面已恢复。
- selectMap 更新选择、图片、路线和文字；host.configure 用正式赛道描述替换预览并移除预览 HUD。菜单预览数据不能证明存档、计时或榜单已接通。快速 A→B→C 时检查最后图片、焦点、读出的名称和实际进入的目标一致。
- padInput 按当前页与对话框解释同一按键。home 返回手柄操作时恢复所选对象的焦点。finishHUD 与 showResults 分别处理仪表退出和成绩进入。复用时先用手柄以外的输入验证一遍，再专项测试长按确认、弹层关闭、场景重新获得控制的那一帧。
- [terrain.js](https://fall-line-x34scp663a2r.meshy.art/landing-assets/3d-games/fall-line-x34scp663a2r/v1/Fall-Line-UI/terrain.js) 的 makeTerrain 为标题、菜单和其他页面设不同目标强度，进入比赛停用背景动画，限制采样密度与像素比，提供 WebGL 与 Canvas 路径。设计中要写清背景何时退让、何时停算，验证隐藏、恢复与设备变化。

## 4. 进入骑行：找到正式仪表的更新点

查 [正式 HTML](https://fall-line-x34scp663a2r.meshy.art/landing-assets/3d-games/fall-line-x34scp663a2r/v1/index.html)、[比赛脚本](https://fall-line-x34scp663a2r.meshy.art/landing-assets/3d-games/fall-line-x34scp663a2r/v1/assets/index-UGVMWSZf.js)、[比赛 CSS](https://fall-line-x34scp663a2r.meshy.art/landing-assets/3d-games/fall-line-x34scp663a2r/v1/assets/index-BSfHXdd-.css)。

| 查找锚点 | 信号如何到画面 | 复用前检查 |
| --- | --- | --- |
| SC、hudShake、pulse | 镜头相邻朝向差与车体侧移、起伏、回弹共同驱动位置和滚转。冲击另给速度脉冲。计时、地图、速度、提示分别保存位置与速度，用阻尼回稳。 | 先单独启用持续跟随，再加一次性冲击。避免同次落地被镜头和仪表重复放大。该构建对长帧有重置分支，需测切镜、暂停与恢复。 |
| xC、speed、dial | 数字按位更新，速度约 75 km/h 以上在允许动态时叠加不同相位的微动。仪表条平滑跟随，刹车另有颜色反馈。 | 数字读真实值、趋势条可滞后。测试位数变化和关闭动态，保留制动状态的非颜色线索。 |
| Wv、mini | Canvas 绘制路线和高程，预热相邻段，按时间预算逐步生成附近缓存。 | 高速跨段和回放跳转时查旧图残留、空洞和帧耗时。 |
| notice、cueText、splitCard | 常规路段结合前方曲率与速度平方判断转向压力；特殊路段另有提示。分段成绩另计时退出。 | 在同一路段改变接近速度，比较玩家还能行动的最后时点。教学与危险同时发生时检查哪个应该退场。 |

把这条路径迁移到其他作品时，先定注意力去向，再挑机制。安静的策略界面可能只需要中断连续性与预览一致性。速度抖动、棋盘旗和高饱和强调色都不是必选项。
