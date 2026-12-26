# Motion Extract · 动效抽取实验室

把各大厂「年度报告」里的惊艳动效**逐个抽出**，复刻成可独立运行、可直接取用的 demo。

> 年底各大厂年度报告轮番秀肌肉：QQ 音乐年度听歌报告、网易云年度报告、支付宝年度账单、B 站年度报告……本仓库把其中值得学习的动效**一个一个抽出来**：每个动效 = 1 篇拆解笔记 + 1 个开箱即跑的 HTML demo（双击即看，零构建）。既是开发者/AI 可复用的动效素材库，也是「动效复刻」系列视频的演示现场。

## 每个 demo 的固定形态

```
playgrounds/
  qq-music-vinyl/
    index.html     # 双击即跑，纯静态零依赖
    NOTES.md       # 拆解笔记：原效果来源、分镜、缓动参数、实现思路
```

- **index.html**：单文件自包含（内联 CSS/JS），浏览器直接打开即可看到复刻效果
- **NOTES.md**：来源链接、动效分镜表（每一幕的类型/时长/缓动）、技术方案、可调参数

## Demo 清单

### 01 · QQ 音乐年度听歌报告

来源：QQ 音乐 2026「重温属于你的 2026」（及官方 2023 设计总结：一镜到底看展、骨骼动画、前中后三景视差、AI+建模场景）

| # | 动效 | 技术点 | 状态 |
|---|------|--------|------|
| 01-1 | 一镜到底横滑叙事（卷轴拼接 + 前中后三景视差） | scroll 驱动 + parallax 分层 | 计划中 |
| 01-2 | 场馆门转场（开门/穿门） | clip-path / mask + 定时序 | 计划中 |
| 01-3 | 陀螺仪空间微动（前中后层错位系数） | DeviceOrientation + transform | 计划中 |
| 01-4 | 结果页玻璃质感数字艺术品入场 | 渐变光效 + 噪点纹理 + 入场缓动 | 计划中 |
| 01-5 | 纪念票根「打印」出场 | 位移裁切 + 步进动画 | 计划中 |

拆解笔记：[docs/qq-music-2026.md](docs/qq-music-2026.md)

### 02 · 网易云音乐年度听歌报告（官方团队公开实现，参考价值最高）

来源：网易云音乐技术团队《2023 年度听歌报告动效大揭秘》（官方自述：React + CSS Animation 为主，零重型依赖）

| # | 动效 | 技术点 | 状态 |
|---|------|--------|------|
| 02-1 | 淡入淡出翻页（背景色同步防闪白） | CSSTransition 思路 → 原生实现 | 计划中 |
| 02-2 | 文字逐行浮现（缓动曲线 + delay 错峰） | CSS keyframes + cubic-bezier | 计划中 |
| 02-3 | 星星从天而降 + 爆闪 + 循环闪烁（三层嵌套） | transform + 双动画拆分 | 计划中 |
| 02-4 | 雨/水滴随机分布下落 | 随机数组 + CSS 变量 | 计划中 |
| 02-5 | 花朵风中摇曳（transform-origin + skew 背景） | rotate/skeyframes | 计划中 |
| 02-6 | 极光明暗发光（双图层 blur + mix-blend-mode:screen） | filter + blend | 计划中 |
| 02-7 | CSS 手搓粒子系统（花瓣/落叶/雪，随机 CSS 变量） | CSS 变量 + 随机生成 | 计划中 |
| 02-8 | 3D 雨滴涟漪（perspective + rotateX 圆环） | CSS 3D | 计划中 |
| 02-9 | 多巴胺喷射精灵（360° 三角函数喷射 + mask 挖空） | 三角函数 + mask-image | 计划中 |
| 02-10 | 听歌时段山峰图（贝塞尔曲线 + clipPath + scaleY 生长） | SVG path + clip-path | 计划中 |
| 02-11 | 结果卡片翻转（preserve-3d + 手势触发 transition） | CSS 3D transition | 计划中 |

拆解笔记：[docs/netease-2023.md](docs/netease-2023.md)

## 参考资料

- [QQ音乐年度报告设计总结（腾讯 MUX，官方）](https://www.uisdc.com/qq-music)
- [云音乐 2023 年度听歌报告动效大揭秘（官方技术团队）](https://juejin.cn/post/7386568475487305780)
- [一文看完 20 家 App 年终总结](https://www.163.com/dy/article/GTGKIRJJ051181GK.html)

## License

MIT
