# Marc Márquez · 93

向 MotoGP 传奇车手**马克·马奎斯**致敬的纪念页面。9届世界冠军，从125cc到MotoGP，跨越15年的冠军之路。

## 快速预览

用任意现代浏览器打开 `marc-marquez.html`。无需依赖，无需构建。

## 功能

- **Hero 大屏** — 93号以 -12° 倾斜呈现弯道姿态，红色光晕脉动，背景图缓慢漂移
- **签名元素** — 右下角 SVG 倾角仪表，随滚动从 0° 增至 68°，还原马奎斯极限压弯角度
- **夺冠时间线** — 9个冠军节点（2010 → 2025），博物馆展品式布局：大幅图片配以简洁文字卡片
- **赛道图集** — 6张赛道瞬间，悬停显示赛道名称，点击进入全屏浏览
- **生涯数据** — 滚动触发数字递增动画，等宽数字排版
- **粒子背景** — 对角线飘移的红色粒子，模拟弯道出弯时扬起的砂石
- **响应式** — 适配手机、平板、桌面；支持 `prefers-reduced-motion` 减弱动画

## 设计 Token

| Token | 色值 | 用途 |
|-------|------|------|
| 赛道红 | `#c41e1e` | 主色调 |
| 冠军金 | `#c9a84c` | 第9冠专属（仅用一次） |
| 赛道沥青 | `#1a1a1c` | 页面底色 |
| 碳纤维 | `#262628` | 卡片表面 |
| 粉笔白 | `#e8e4dd` | 主文字 |
| 灰尘灰 | `#8a8680` | 辅助文字 |

## 冠军时间线

| 年份 | 组别 | 车队 | 关键数据 |
|------|------|------|----------|
| 2010 | 125cc | Ajo Motorsport | 10胜 · 310分 |
| 2012 | Moto2 | Catalunya Caixa Repsol | 9胜 · 324分 |
| 2013 | MotoGP | Repsol Honda | 6胜 · 334分 · 最年轻冠军 |
| 2014 | MotoGP | Repsol Honda | 13胜 · 362分 · 开季10连胜 |
| 2016 | MotoGP | Repsol Honda | 5胜 · 298分 |
| 2017 | MotoGP | Repsol Honda | 6胜 · 298分 |
| 2018 | MotoGP | Repsol Honda | 9胜 · 321分 · 提前3站夺冠 |
| 2019 | MotoGP | Repsol Honda | 12胜 · 420分 · 领先151分 |
| 2025 | MotoGP | Ducati Lenovo | 第9冠 · Ducati新时代 |

## 技术栈

- 单文件 HTML + CSS + 原生 JavaScript
- 系统字体栈，无外部字体依赖
- Intersection Observer 驱动滚动动画
- Canvas API 实现粒子系统
- SVG 实现倾角仪表

## 图片来源

所有照片来自 [Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:Marc_M%C3%A1rquez)，遵循 CC BY 2.0 许可协议。

## 许可

MIT
