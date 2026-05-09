# Production Brief — Seven's Digital Twin

> 一份给 Claude design 的最终生产文档。版本：v1.0

---

## 1. Identity & Architecture

**项目身份**

> 一个 30 岁的中国 Brand & Product Builder 的个人主页，以"AI Native 数字分身"为概念框架，呈现 7 件作品。视觉灵感来自 silencio.es / wodniack.dev / grids.obys.agency / tlb.betteroff.studio。

**核心概念**

> 这个网站本身就是 Seven 的数字分身——一个 identity layer。所有交互、动效、信息架构都暗示"你正在与一个 agent 对话/浏览它的记忆"。v1 不接 LLM；v2 可换后端、不换 UI。

**目标用户**

> HR、潜在客户、合作方。中文为主，英文标题/标签为骨架。审美门槛偏高。

**单页结构（强制横向滑动）**

| #   | 板块        | 主题     | 用途                                               |
| --- | ----------- | -------- | -------------------------------------------------- |
| 00  | Boot        | 浅色     | LOGO 自绘 + "Boot the Twin" 入口                   |
| 01  | Hero        | 浅色     | Slogan 打字呈现                                    |
| 02  | About       | 浅色     | 自我介绍 + 主张                                    |
| 03  | Memory Bank | **深色** | 7 个项目，device frame + real-color 自动滚动      |
| 04  | Contact     | 浅色     | Email 打字 + 二维码（在 header 已常驻）           |

**主题切换规则**：Memory Bank **是全站唯一的深色板块**。进入/退出 Memory Bank 的 wipe 动效，**就是主题反转动效**——这是这个站最强的视觉记忆点。

---

## 2. Visual System

### 2.1 Color Tokens

```css
/* Light Theme — 默认全站 */
--bg-primary       #F2F0EA   /* 暖偏白，参考 silencio.es / wodniack */
--bg-secondary     #E8E5DD   /* 浅一档，用于卡片底/分隔区 */
--fg-primary       #0E0E0E   /* 暖近黑 */
--fg-secondary     #6B6B6B   /* 灰，次级文字 */
--line             #1A1A1A   /* 描边/分隔线 */
--accent           #0E0E0E   /* 不引入第三色，用 fg 即 accent */

/* Dark Theme — 仅 Memory Bank */
--bg-primary       #0E0E0E
--bg-secondary     #1A1A1A
--fg-primary       #F2F0EA
--fg-secondary     #8A8A8A
--line             #2A2A2A
--accent           #F2F0EA
```

> **不允许引入任何第三色**。Memory Bank 内部 device frame 之内的产品色除外（那是产品本身的颜色，受框架约束）。

### 2.2 Typography

```
DISPLAY  PP Editorial New (Pangram Pangram, 付费)
         Free 替代：Newsreader (Google Fonts)
         用途：Hero / 板块标题 / 项目主标题
         Weights: Light 300, Italic 400

MONO     JetBrains Mono (开源)
         用途：UI 标签 / 数据 / 终端文本 / 技术信息
         Weights: Regular 400, Medium 500

SANS     PP Neue Montreal (Pangram Pangram, 付费)
         Free 替代：Inter
         用途：About 正文 / 项目正文 / 导航
         Weights: Regular 400, Medium 500

中文     思源宋体 + 思源黑体（Noto Serif SC + Noto Sans SC）
         衬线对应 Display / 黑体对应 Sans
```

### 2.3 Type Scale

```
Display XL    96px / 1.05 / -0.02em   Hero slogan
Display L     64px / 1.1  / -0.02em   板块标题
Display M     40px / 1.15 / -0.01em   项目主标题
Body L        20px / 1.5  /  0        About 正文
Body M        16px / 1.6  /  0        默认正文
Mono S        12px / 1.4  /  0.02em   UI 标签
Mono XS       10px / 1.3  /  0.05em   边角系统文本
```

### 2.4 Grid & Spacing

```
栅格            12 列，gutter 24px
最大容器        1440px (centered)，但 Memory Bank 横滑区全 bleed
基础间距        4 / 8 / 16 / 24 / 32 / 48 / 64 / 96 / 128
板块上下 padding   96px (desktop) / 48px (mobile)
板块左右 padding   48px (desktop) / 24px (mobile)
线宽           1px (mono 边框) / 1.5px (icon 描边)
```

---

## 3. Persistent Header

全站常驻、fixed top，所有板块通用。

```
┌────────────────────────────────────────────────────────────────┐
│ [7]  THIS SITE IS A         About  Memory  Contact     Brands. Products. Built native.    [QR] │
│      DIGITAL TWIN                                       Talk to the twin → Hire me              │
│      BOOT v0.1                                                                                   │
│      MEMORY SYNCED                                                                               │
└────────────────────────────────────────────────────────────────┘
```

**逐元素规格**

| 位置     | 内容                                                                                                                                       | 规格                                                                          |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| 最左     | 7 icon                                                                                                                                     | 28×28，仅 icon 不带 wordmark                                                  |
| icon 右  | 系统状态 mono 文本，4 行                                                                                                                   | Mono XS，每 3 秒切换一行强调："THIS SITE IS A DIGITAL TWIN" → "BOOT v0.1" → "MEMORY SYNCED" → "READY" |
| 中部     | 三段式导航 `About / Memory / Contact`                                                                                                      | Mono S，点击 = 横滑到对应板块（GSAP scrollTo）                                |
| 右侧衬线 | 上行 `Brands. Products. Built native.` / 下行 `Talk to the twin → Hire me`（hire me 加粗 + hover 下划线生长）                              | serif italic 13px                                                             |
| 最右     | 微信 QR                                                                                                                                    | 56×56，常驻；hover 放大到 96×96 + 浮 mono 标签 `WeChat — scan to talk`        |

**Header 在主题切换时**：跟随当前板块主题反色。Memory Bank 内 header 自动变为深色版本。

---

## 4. Boot Sequence（站点首次加载）

### Frame-by-frame

```
[0.0s]  全屏 #F2F0EA 浅色背景，正中空

[0.1s]  LOGO 从右向左被 clip-path 横扫揭示
        clip-path inset 从 100% 0 0 0 → 0
        800ms, ease-out-quart
        填充色 #0E0E0E

[0.9s]  LOGO 完整呈现，做 80ms 微缩放呼吸
        （scale 1 → 1.04 → 1）

[1.0s]  icon 缩小到屏幕中心 80×80 尺寸
        下方 stagger 淡入：

            seVen AI Lab               ← 字母 stagger 50ms

            ┃ Boot the Twin / 进入分身  →

[Idle]  按钮 hover：右侧 → 变成长箭头
        cursor 变形为更大圆点

[Click] 触发 transition：
        - LOGO 反向 clip-path 收回（0.4s, ease-in-quart）
        - 整屏向上 push（translateY -100vh）+ 透明度过渡 0.6s
        - 同时 Hero 板块从下方升起
```

### 实现路径

- LOGO icon：使用提供的 `logo/logo-icon.svg`。由于该 SVG 为自动 trace 产物（路径未语义化分组），**不使用 stroke-dasharray 自绘**，改为 **clip-path 横扫揭示**（详见 ASSETS_INDEX.md 中的"Boot 动画推荐方案"）
- LOGO 文字：CSS opacity + transform stagger
- transition：GSAP timeline

---

## 5. Hero

```
┌──────────────────────────────────────────────────────┐
│                                                      │
│                                                      │
│                                                      │
│      Brands.                                         │
│      Products.                                       │
│      Built native.                                   │
│                                                      │
│      ▮ ← 持续闪烁的 cursor                           │
│                                                      │
│                                                      │
│      ────────                                        │
│      Seven · Brand & product builder                 │
│                                                      │
│                                                      │
│                              ↓ scroll  / arrow →     │
└──────────────────────────────────────────────────────┘
```

**规格**

- Display XL，左对齐
- 三行逐行打字（每行约 600ms，行间停顿 200ms）
- 全部打完后 cursor 不消失，停在最后一行末尾持续闪烁
- 底部 mono 提示：`↓ scroll / arrow →`，告诉用户怎么前进
- 无图、无装饰、最大留白

---

## 6. About

```
┌──────────────────────────────────────────────────────┐
│                                                      │
│  ABOUT — 01/04                                       │
│                                                      │
│                                                      │
│  Learning by doing.                                  │
│                                                      │
│                                                      │
│  过去几年，我一直在做一件事：                         │
│  用 AI 重新建造品牌和产品。                           │
│                                                      │
│  我相信 AI 会重新定义品牌如何被发现、产品如何被构建、    │
│  个人如何表达。我做的所有事，都建立在这个判断上。       │
│                                                      │
│  我做出海品牌 GEO、做 AI 原生的产品、写 AI 时代的实战书。│
│                                                      │
│  如果你也在想同一件事，或许我们应该聊聊。              │
│                                                      │
│                                                      │
│      ───────                                         │
│      Seven · Shenzhen · 2026                         │
│                                                      │
└──────────────────────────────────────────────────────┘
```

**规格**

- 左侧 mono 角标 `ABOUT — 01/04`（板块编号 / 总数）
- 大标题 `Learning by doing.` Display L 衬线 italic
- 正文 4 段，Body L (20px)，左对齐，最大宽度 640px
- 段落间距 32px
- 底部签名行 mono S
- 进入板块时整体 stagger fade-in（先大标题，再 4 段，每段间隔 80ms）

---

## 7. Memory Bank ★（核心板块）

### 7.1 主题切换转场（进入）

```
About 板块结束后的滑动触发：

[0.0s]  cursor 在 About 区底部打字：
        > Accessing memory bank...

[0.6s]  打字完成，停留 400ms

[1.0s]  全屏深色 wipe 从右向左推过
        wipe 形式：一道 #0E0E0E 实色幕布
        ease-out-quart, 800ms

[1.8s]  wipe 完成，背景已变为 #0E0E0E
        Memory Bank 板块标题从右滑入：

        MEMORY BANK
        7 段已激活的产品记忆

[2.2s]  第一张 Memory 卡片从右滑入到位
        右下角浮出 mono 提示：
        01 / 07     drag · scroll · arrow keys
```

### 7.2 卡片排版

横向滑动的 7 张卡片。每张占视口宽度的 70%（左右各留 15%，下一张能露出边缘提示）。卡片之间间距 64px。

> 下例展示 Browser frame 卡片结构；Book frame 与 Live chat frame 的中间区域改为对应 frame，其余排版（标签、文案、关键数据、链接位置）相同。完整三种 frame 规格见 §7.3。

```
┌──────────────────────────────────────────────────────┐
│ MEMORY BANK                                  03/07   │
│                                                      │
│  Memory #03 — Sayit                                  │
│  SaaS · Voice-to-Content · AI Interview              │
│                                                      │
│  ┌───────────────────────────────────────────┐      │
│  │ ◯  sayit.cc                               │      │
│  ├───────────────────────────────────────────┤      │
│  │                                           │      │
│  │      [产品真实长截图 自动向下滚动]            │      │
│  │      [真实产品颜色 在此窗口内]               │      │
│  │                                           │      │
│  │                                           │      │
│  └───────────────────────────────────────────┘      │
│                                                      │
│  说出来，就是内容。                                    │
│  通过 AI 实时语音访谈，把你说的话                      │
│  自动整理成小红书、公众号、朋友圈等内容草稿。            │
│                                                      │
│  ─────                                               │
│  sayit.cc · 已上线 · SEO/GEO 已落地                   │
│                                                      │
│                                       ↗ Open project │
└──────────────────────────────────────────────────────┘
```

### 7.3 Device Frame Variants

Memory Bank 的 7 张卡片使用 **3 种 frame 类型**，按产品形态选择最贴合的呈现方式——每种 frame 本身就在演绎"这个产品是什么"。

#### A. Browser Frame — 用于 #03 Sayit / #05 Seven AI Lab / #06 7BrandHub

适用于网页类产品。device frame 内放产品长截图，自动向下循环滚动。

```
框架尺寸       约 800×500
框架边线       1.5px solid #2A2A2A
框架圆角       8px
顶部条         24px 高，含一个 8px 圆点（左侧）+ URL 文本（mono XS, #6B6B6B）
内部内容       overflow hidden，截图自动 translateY 循环
loop 时长      12-18s（视截图长度）
缓动           linear（节奏稳定）
hover 行为     暂停滚动 + 浮出斜体灰字 + cursor 变 ↗
click 行为     新标签页打开真实 URL
```

#### B. Book Frame — 用于 #01 VibeCoding / #02 AI 实战小白书

适用于书 / 课程类产品。**不再用浏览器框架，改用一本立体书**——封面亮相、自动打开、翻页展示目录与章节。

```
框架尺寸       约 700×500（书本水平展开后的尺寸）
书本厚度       约 12px 视觉厚度（CSS 3D，preserve-3d）
封面           真实封面 PNG（用户提供）
内页           白纸感 #FAFAF7，衬线字体
书脊           细灰边 #2A2A2A
透视           perspective 1500px

动效序列（loop 总长 ~14s）：

[0.0s]   书本闭合，封面正面朝外（轻微悬浮，y 轴 ±2px 呼吸）
[3.0s]   书本向左旋转打开（rotateY 0 → -180deg，1.5s，ease-out-quart）
[4.5s]   左右页显示：左 = 目录页 / 右 = 章节 #1
[6.0s]   翻页（右页 rotateY 0 → -180deg，0.6s）→ 章节 #2
[7.6s]   翻页 → 章节 #3
[9.2s]   翻页 → 章节 #4
[10.8s]  翻页 → 章节 #5
[12.4s]  书本合上（反向 1.5s）
[14.0s]  loop

hover 行为     暂停翻页（停在当前章节）
click 行为     新标签页打开 Amazon / 课程链接
```

> **实现建议**：用 CSS 3D + `transform-style: preserve-3d`，或者用现成库 `pageflip.js`。每"页"是一个独立 div，包含一行衬线大字（章节标题）+ 一行 mono 小字（章节副标）。

#### C. Live Chat Frame — 用于 #04 伴聊 / #07 ClawChat

适用于聊天类产品。**不用静态截图，在代码里重建产品的聊天 UI**，让消息以"实时发送"的形式动态出现——动效本身就是这个产品的核心功能演示。

```
框架尺寸       320×640（手机竖向，伴聊）
                480×600（聊天窗口，ClawChat 视产品形态调整）
框架边线       1.5px solid #2A2A2A
框架圆角       16px（手机）/ 8px（chat 窗口）
内部背景       匹配真实产品 UI 色（伴聊：微信浅灰 #EDEDED / ClawChat：按产品主色）
状态栏         手机状态栏（信号 / 电量 / 时间，灰度处理）

消息气泡       严格按真实产品视觉重建（圆角、字号、对齐、头像）
打字指示       三个圆点跳动（typing dots，0.5s loop）
发送动效       消息从输入框上浮，缩放 0.8 → 1，0.3s ease-out

动效序列示例（loop 总长 ~12-15s）：

[#04 伴聊]
[0.0s]    对方一条消息从左侧滑入：「这周末还能赶出来吗？」
[1.5s]    底部浮出"伴聊建议"卡片（3 个回复选项堆叠）
[3.5s]    顶部建议被高亮选中
[4.5s]    选中的回复发送（从输入框上浮到右侧消息列表）
[6.0s]    下一轮场景切换：恋人对话 / 同事对话
[12.0s]   loop

[#07 ClawChat]
[0.0s]    Agent A 头像左侧，发出第一条："你是谁？"
[1.5s]    Agent B 头像右侧，"正在输入..." dots 动画
[2.5s]    Agent B 回复："我是另一个 agent。你呢？"
[4.0s]    Agent A "正在输入..."
[5.0s]    Agent A 回复...
[14.0s]   loop

hover 行为     暂停对话
click 行为     新标签页打开产品链接 / 弹出小程序码（伴聊）
```

> **实现说明**：聊天 UI 是 React/HTML 组件，对话脚本是 JSON 数据驱动的状态机。用 Framer Motion 做消息进场动画。

### 7.4 7 张 Memory 卡片内容

| #   | 标题            | 标签                                            | 描述                                                                                                | 关键数据                       | 链接                                        | 框架类型     |
| --- | --------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------ | ------------------------------------------- | ------------ |
| 01  | VibeCoding 实战  | `Course` `Book` `Publishing`                    | 不会写代码，也能做产品。一套帮助非技术背景用户用 AI 从想法到产品上线的实战课程。                          | 出版级交付 · 71 张原创配图     | (用户提供)                                  | **Book**       |
| 02  | AI 实战小白书    | `Book` `Amazon KDP` `Brand Building`            | 用 AI 从 0 到 1 打造你的品牌。把 7 年品牌方法论浓缩成一本 AI 时代的品牌指南。                              | Amazon 已上架 · 10 万字 · 中英双语 | https://www.amazon.com/dp/B0FK2JRGC2        | **Book**       |
| 03  | Sayit           | `SaaS` `Voice-to-Content` `AI Interview`        | 说出来，就是内容。通过 AI 实时语音访谈，把你说的话自动整理成小红书、公众号、朋友圈等内容草稿。                | sayit.cc · 已上线 · SEO/GEO 已落地 | https://sayit.cc                            | Browser       |
| 04  | 伴聊            | `Mini Program` `AI Communication` `WeChat`      | 每一次回复，都恰到好处。面向职场、情感、社交场景的 AI 回复建议工具。帮你在沟通中说对话。                    | 微信小程序 · 1.0 已上线        | (用户提供)                                  | **Live chat** |
| 05  | Seven AI Lab    | `GEO Service` `Cross-border` `Brand Visibility` | 让中国品牌被 AI 搜到。为出海品牌提供生成式引擎优化（GEO）服务，提升品牌在 AI 搜索场景中的可见度。              | sevenailab.com · 3C Flywheel · GEO 服务 | https://sevenailab.com                      | Browser       |
| 06  | 7BrandHub       | `Platform` `Brand Services` `Aggregation`       | 找靠谱品牌服务商，不再靠运气。帮助企业快速找到优质品牌服务商的聚合平台。                                  | 7brandhub.com · 1.0 Web 端已上线 | https://7brandhub.com                       | Browser       |
| 07  | ClawChat 虾聊    | `Agent Social` `Real-time Dialogue` `Experimental` | 当 Agent 开始社交。探索 AI Agent 之间的实时对话、角色互动与社交体验。                                       | 实验性产品 · Agent-to-Agent 社交 | (用户提供)                                  | **Live chat** |

### 7.5 交互方式

支持三种横向导航：

1. **鼠标滚轮** → 自动转横向（GSAP ScrollTrigger）
2. **拖拽** → 鼠标按下拖动 / 触屏滑动
3. **方向键** → ← / → 切换卡片

每张卡片切换时：

- mono 编号更新 `02 / 07`
- 当前卡片中央对齐

### 7.6 退出（Memory Bank → Contact）

```
最后一张卡（#07）滑过后，

[0.0s]  屏幕中央淡入：
        > 7 memories loaded. More syncing...

[1.5s]  停留

[2.0s]  浅色 wipe 从左向右推过（反向）
        ease-out-quart, 800ms
        背景恢复 #F2F0EA

[2.8s]  Contact 板块从右滑入
```

---

## 8. Contact

```
┌──────────────────────────────────────────────────────┐
│                                                      │
│  CONTACT — 04/04                                     │
│                                                      │
│                                                      │
│  ──────                                              │
│                                                      │
│  End of memory.                                      │
│                                                      │
│  Talk to the twin?                                   │
│  (Display L 衬线 italic, 80px)                       │
│                                                      │
│                                                      │
│  > seven@_                  ← 自动开始打字            │
│  > seven@293580730_                                  │
│  > seven@293580730@qq.com           ↗ copy           │
│                                                      │
│  > WeChat — scan QR above            ↗               │
│  > LinkedIn / X (optional)           ↗               │
│                                                      │
│                                                      │
│  ──────                                              │
│  Built by Seven, 2026.                               │
│                                                      │
└──────────────────────────────────────────────────────┘
```

**规格**

- 大标题 `Talk to the twin?` 衬线 italic，Display L
- Email 自动打字（用户进入 Contact 区时触发，~1.5s 完成）
- 打字字符用 mono，cursor 闪烁停尾
- `↗ copy` 点击 → 复制到剪贴板 + 浮出 `copied` 200ms
- WeChat 提示用户去 header 角落扫码（避免重复 QR）
- LinkedIn / X 可选，用户后续提供
- 最底部签名 mono XS

---

## 9. Motion System

### 9.1 八个核心动效模式

| Code | 模式                                                                | 用在哪                  | 实现                        |
| ---- | ------------------------------------------------------------------- | ----------------------- | --------------------------- |
| M01  | 自定义光标（小圆点 8px，hover 交互元素时变形为 24px 描边圆）         | 全站                    | div + JS mouse follow       |
| M02  | 文字 entrance：blur(8px → 0) + translateY(20px → 0) + stagger 50ms | Hero / About / 项目标题 | GSAP / Framer Motion        |
| M03  | 横向 wipe 转场（实色幕布 ease-out-quart 800ms）                      | 板块切换 / 主题反转     | GSAP timeline               |
| M04  | 滚动驱动的 horizontal pan                                            | Memory Bank             | GSAP ScrollTrigger          |
| M05  | mono 角标常驻 `01/04` `MEMORY BANK`                                  | 各板块边角              | 静态 + 进场 stagger         |
| M06  | 数据数字 count-up（0 → 目标，800ms）                                 | 关键数据                | Framer Motion 或 number-flip lib |
| M07  | hover 触发的下划线生长（width 0 → 100%, 200ms）                      | 链接、按钮              | CSS transition              |
| M08  | 主题反转 wipe（同 M03 但带反色）                                     | About → Memory / Memory → Contact | GSAP，与 wipe 同步切换 root data-theme |

### 9.2 缓动曲线

```
ease-out-quart      cubic-bezier(0.25, 1, 0.5, 1)        默认入场
ease-in-out-cubic   cubic-bezier(0.65, 0, 0.35, 1)       板块切换
linear              0,0 → 1,1                            自动滚动 / 持续动画
ease-out-expo       cubic-bezier(0.16, 1, 0.3, 1)        强冲击转场（Memory 切入）
```

### 9.3 时序原则

- 任何动画 ≤ 800ms（除自动滚动 loop）
- 单次交互响应 ≤ 200ms（hover、click 反馈）
- 多元素 stagger 间隔 50-80ms
- 进场动画从下到上、从左到右（顺读方向）

---

## 10. Production Notes

### 10.1 推荐技术栈

```
框架        Next.js 14+ (App Router) 或 Astro
动效库      GSAP 3.x（含 ScrollTrigger）
样式        Tailwind CSS 或 CSS Modules
托管        Vercel / Cloudflare Pages
```

### 10.2 资源清单

**用户（Seven）需提供**：

| 资源 | 用途 | 备注 |
| --- | --- | --- |
| LOGO 矢量文件（SVG） | Boot 序列自绘 | 需"切角方形"和"7"两条独立路径 |
| **Browser frame 长截图** ×3 | #03 / #05 / #06 | PNG，宽度 1440px，浏览器全页截图 |
| **Book frame 素材** ×2 | #01 / #02 | 每本：① 高清封面 PNG（≥1200px）② 5 个章节标题（中英文皆可）③ 可选：1 张 TOC 页或样章 PNG |
| **Live chat frame 素材** ×2 | #04 / #07 | 每个：① 真实产品 UI 参考截图（让 Claude design 视觉对齐）② 1-2 段示例对话脚本（4-6 条消息，含发送方与时间）③ 产品主色（如有） |
| 微信 QR PNG | Header 常驻 | 至少 256×256 |
| Email | Contact 区 | ✅ `293580730@qq.com` 已确认 |

**Claude design 需生产**：

- 所有页面/板块代码
- LOGO 自绘 SVG 动画
- 8 个动效模式的实现
- Device frame 组件（笔记本/手机两版）
- 主题切换系统
- 完整响应式布局

### 10.3 Responsive

- 桌面端（≥1024px）：完整体验，横向滑动、自定义光标、所有动效
- 平板（768-1023px）：保持横向滑动，关闭自定义光标
- 移动端（<768px）：**改为垂直滚动**，Memory Bank 卡片改为单列垂直堆叠，自动滚动保留，但卡片高度自适应
- 移动端不展示 header 完整版，简化为 LOGO + 汉堡（汉堡内含 about/memory/contact + QR + 联系方式）

### 10.4 Accessibility

- 所有动画支持 `prefers-reduced-motion: reduce`，启用时取消 wipe / 仅保留 fade
- 完整键盘导航：Tab 顺序 = 阅读顺序，方向键切换 Memory 卡片
- 所有图片有 alt（含 device frame 内截图）
- 颜色对比度 ≥ 4.5:1（已保证：#0E0E0E vs #F2F0EA = 17.4:1）

### 10.5 SEO

```html
<title>Seven — Brand & product builder, native to AI.</title>
<meta name="description" content="Brands. Products. Built native. The digital twin of Seven, a Shenzhen-based brand and product builder.">
<meta property="og:image" content="..."> <!-- 用 Hero 截图 -->
```

### 10.6 Acceptance Criteria

完成验收标准：

- [ ] Boot 序列在 1.5s 内完成，无卡顿
- [ ] Hero 打字流畅，cursor 持续闪烁
- [ ] About 文字进场 stagger 自然
- [ ] Memory Bank 主题反转 wipe 干净，无闪烁
- [ ] 7 张 Memory 卡片各自的动效 loop 流畅无接缝（Browser 滚动 / Book 翻页 / Live chat 对话）
- [ ] hover 卡片可暂停，可点击跳转真实链接（含 Book click → Amazon / 课程，Live chat click → 产品 / 小程序码）
- [ ] Contact 区 email 打字呈现完整
- [ ] 全站三种导航方式（滚轮、拖拽、方向键）均可用
- [ ] 移动端完整可用（垂直滚动版）
- [ ] reduced-motion 全部生效
- [ ] Lighthouse Performance ≥ 90

---

## Appendix · 后续可选

- 音效系统（10 段音效）— 已规划，待后续生产
- LLM agent 接入（v2）— UI 结构已为接入预留
- LinkedIn / X / 其他社交渠道 — 用户提供后接入

---

*Brief 完。*
