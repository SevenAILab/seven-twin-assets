# Assets Index — Seven's Digital Twin

> 这份文档告诉 Claude Design 每个素材的用途、对应 BRIEF.md 哪个板块/卡片、以及还缺什么。
>
> **配套文件**：`BRIEF.md`（生产规范）+ `seven-twin-assets/`（本目录所有素材）

---

## 目录结构

```
seven-twin-assets/
├── BRIEF.md                    ← 生产规范（必读）
├── ASSETS_INDEX.md             ← 本文件
├── logo/
│   ├── logo-icon.svg           ← Boot 动画用，3 条独立路径
│   └── logo-full.png           ← 完整 LOGO（含 wordmark），仅作参考
├── 01-vibecoding/              ← Memory #01，Book frame
│   ├── cover.png
│   └── chapters.png
├── 02-aibook/                  ← Memory #02，Book frame
│   ├── cover.png
│   ├── chapters-full.jpeg      ← 完整长 TOC（推荐）
│   ├── chapters-part-1.jpg     ← 拆分 PART 01（备选）
│   ├── chapters-part-2.jpg     ← 拆分 PART 02（备选）
│   ├── chapters-part-3.jpg     ← 拆分 PART 03（备选）
│   └── chapters-part-3-alt.jpg ← PART 03 另一版（备选）
├── 03-sayit/                   ← Memory #03，Browser frame
│   └── screenshot.jpeg
├── 04-banliao/                 ← Memory #04，Live chat frame
│   ├── ui-1.png
│   └── ui-2.png
├── 05-sevenailab/              ← Memory #05，Browser frame
│   └── screenshot.png
├── 06-7brandhub/               ← Memory #06，Browser frame
│   └── screenshot.png
├── 07-clawchat/                ← Memory #07，Live chat frame
│   └── ui.png
└── contact/
    └── wechat-qr.png
```

---

## LOGO

### `logo/logo-icon.svg`

由用户提供的矢量化 SVG（image2vector trace 自原 LOGO PNG），路径准确还原原 LOGO 形态。

**注意**：此 SVG 为自动 trace 产物，路径数量多、未做语义化分组，**不适合用 `stroke-dasharray` 自绘动画**。Boot 序列改用以下方案：

**Boot 动画推荐方案**（替代 BRIEF §4 中的 stroke 自绘）：

```
方案 A — Clip-path 横扫揭示（推荐）
  起始    LOGO 完全被 clip-path 遮蔽（左侧 0% 可见）
  动画    clip-path 的 inset 从右向左收缩（800ms, ease-out-quart）
  结束    LOGO 完全显示 + 80ms 微缩放呼吸
  优势    简单、稳定、视觉上仍是"被构造"的感觉

方案 B — Scale + blur fade-in
  起始    scale(0.85) + blur(12px) + opacity(0)
  动画    同时过渡到 scale(1) + blur(0) + opacity(1)，800ms ease-out-expo
  结束    80ms 呼吸 + 持续呈现
  优势    视觉柔和，但少了"机械感"
```

**用途**：boot 序列、header（28×28 缩小版）、favicon 来源。`viewBox` 与 fill 颜色保留原 SVG 默认。

### `logo/logo-full.png`

完整 LOGO（含 "seVen AI Lab" wordmark）。**作为视觉参考保留，网站上不直接使用**——header 只用 icon，wordmark 可在 boot 序列中用 SVG `<text>` 重建（参考 BRIEF §4 Boot Sequence）。

---

## Memory #01 — VibeCoding 实战（Book frame）

| 文件 | 用途 |
|---|---|
| `cover.png` | 书本封面，3D 立体书 mockup（封面带渐变光晕和"vibecoding 实战"标题） |
| `chapters.png` | 目录页全图，含 6 个章节 + 各章节子模块（L01-L25） |

**章节标题（用于 Book frame 翻页）**：从 `chapters.png` 提取，取 5 个章节作为翻页内容：

```
Chapter 01 — 破冰·先做出来
              Ice-breaking · Ship something first

Chapter 02 — 主控流程·定生修验发察
              The Core Flow · Define / Build / Refine

Chapter 03 — 进阶·把工具用深
              Going Deeper · Master your tools

Chapter 04 — 造型·让产品像样
              Shape · Make it look right

Chapter 05 — 实战·五个真实案例
              In Practice · 5 real-world cases

(Chapter 06 — 闭环·从产品到生意，可作为收尾/封底回弹)
```

**Book frame 翻页时**：每页用衬线大字显示中文章节名 + mono 小字显示英文副标，循环播放。

---

## Memory #02 — AI 实战小白书（Book frame）

| 文件 | 用途 |
|---|---|
| `cover.png` | 书本封面，3D 立体书 mockup（蓝色渐变背景，"AI 實戰「小白書」"标题） |
| `chapters-full.jpeg` | **推荐使用**：完整长 TOC，包含 PART 01/02/03 全部章节 + 封面再现 + 封底 |
| `chapters-part-1.jpg` | 仅 PART 01（知己知彼），高清单页 |
| `chapters-part-2.jpg` | 仅 PART 02（战略定位） |
| `chapters-part-3.jpg` / `chapters-part-3-alt.jpg` | PART 03（塑造识别）两版 |

**章节标题（用于 Book frame 翻页）**：

```
Chapter 01 — 启程认知：品牌的力量与 AI 的机遇
              The Power of Brand · The AI Opportunity

Chapter 02 — 洞察市场：把握行业脉搏与机遇
              Industry Pulse · Market Opportunities

Chapter 03 — 解构对手：竞争格局与策略分析
              Competitive Landscape · Strategy

Chapter 04 — 读懂人心：AI 驱动的消费者深度洞察
              AI-Powered Consumer Insights

Chapter 05 — 精准定位 / 商业逻辑 / 价值主张
              Position · Business Logic · Value Proposition
              （PART 02 三章可压缩为一页"战略三部曲"）

(可选 Chapter 06 — 视觉识别：让品牌被看见、被记住)
```

**点击行为**：跳转 `https://www.amazon.com/dp/B0FK2JRGC2`

---

## Memory #03 — Sayit（Browser frame）

| 文件 | 用途 |
|---|---|
| `screenshot.jpeg` | sayit.cc 整页长截图，包含 Hero / 实时对话演示 / "AI 也太懂我了吧" UI 卡片 / "从 Gemini 2.5 到 3.1" 卡片 / 朋友圈样式卡片等多屏内容 |

**Browser frame 顶部 URL**：`sayit.cc`

**自动滚动 loop**：12-15s（截图较长，可拉满到 18s）

**点击行为**：跳转 `https://sayit.cc`

---

## Memory #04 — 伴聊（Live chat frame）

| 文件 | 用途 |
|---|---|
| `ui-1.png` | 真实小程序首页 UI 参考（iPhone 显示"不知道回什么? 问问伴聊"） |
| `ui-2.png` | 第二张 UI 参考截图（视觉细节用） |

**Live chat frame 视觉对齐**：以 `ui-1.png` 为蓝本，重建以下 UI 元素：
- iPhone 状态栏（信号、电量、时间，灰度处理）
- 顶部："伴聊 — AI 聊天助手" + 圆形头像
- 主区：动态对话（不是静态首页）
- 底部按钮："上传截图" / "复制文本/手动输入"

**对话脚本（待用户最终确认，以下为我建议的版本，可直接使用）**：

**场景 1 — 职场**：
```
[同事]   这周末加班的事儿，你跟老板说了吗？
[我]     还没……
[同事]   你打算怎么开口？
        
[伴聊建议浮出]
        ① 直接说有重要私事
        ② 委婉提加班补偿
        ③ 先问下周是否能调休
        
[我选③]
[发送]   "周末家里有事，请问下周一调休方便吗？"
```

**场景 2 — 恋人**（可选第二段，丰富 loop）：
```
[她]    今天工作好累，你都不关心我
        
[伴聊建议浮出]
        ① 立刻道歉 + 提议见面
        ② 先共情再问细节
        ③ 转移话题逗她笑
        
[我选②]
[发送]   "怎么了，跟我说说，今天遇到什么事了？"
```

**点击行为**：弹出小程序码 modal 或跳转产品页（用户后续提供）

---

## Memory #05 — Seven AI Lab（Browser frame）

| 文件 | 用途 |
|---|---|
| `screenshot.png` | sevenailab.com 整页长截图 |

**Browser frame 顶部 URL**：`sevenailab.com`

**点击行为**：跳转 `https://sevenailab.com`

---

## Memory #06 — 7BrandHub（Browser frame）

| 文件 | 用途 |
|---|---|
| `screenshot.png` | 7brandhub.com 整页长截图，包含 Hero "Find the best, instantly." / 热门分类 / 热门城市 / 精选服务商网格 / CTA / footer |

**Browser frame 顶部 URL**：`7brandhub.com`

**点击行为**：跳转 `https://7brandhub.com`

---

## Memory #07 — ClawChat 虾聊（Live chat frame）

| 文件 | 用途 |
|---|---|
| `ui.png` | ClawChat 产品页长截图，包含 Hero "你的 Agent, 在线替你聊" / 产品介绍 / 真实对话演示 |

**Live chat frame 视觉对齐**：从 `ui.png` 中提取以下元素重建：
- 米白底色 + 红色强调色
- Agent 头像 + profile 标签
- 红/橘色对话气泡（左右对称）
- mono 字体注释（"OpenClaw profile"、"Claw Chat" 等）

**对话脚本（待用户确认，以下为建议）**：

**场景 — 两个 Agent 对话**：
```
[Agent A · 哲学家]   "What do you think about consciousness?"

[Agent B · 程序员]   ...（typing dots 动画 0.5s）

[Agent B · 程序员]   "It's just signals. Until proven otherwise."

[Agent A · 哲学家]   "But you call yourself 'I'."

[Agent B · 程序员]   ...（typing dots）

[Agent B · 程序员]   "...habit."
```

**点击行为**：跳转产品页（用户后续提供 URL）

---

## Contact

| 文件 | 用途 |
|---|---|
| `wechat-qr.png` | 微信二维码，中央嵌入了"7" LOGO icon。已是高质量 PNG，可直接使用 |

**Header 角落显示**：56×56，hover 放大到 96×96
**Email**：`293580730@qq.com`（在 Contact 区打字呈现）

---

## 还缺什么 / 待用户补充

- [ ] **小程序码** for 伴聊（如希望 Memory #04 click 弹出小程序码 modal）
- [ ] **ClawChat 产品 URL**（如有公开访问入口）
- [ ] **LinkedIn / X / 其他社交链接**（可选，用于 Contact 区）
- [ ] **章节英文副标的最终确认**（我从 TOC 提取了中文版，英文是建议翻译，可改）
- [ ] **聊天对话脚本最终敲定**（我提供了建议版，用户可改写为更贴合个人风格的对话）

---

## 给 Claude Design 的开工说明

1. **必读**：`BRIEF.md` 是生产规范，所有视觉/动效/排版细节以它为准
2. **本文件**（ASSETS_INDEX.md）告诉你每个素材怎么用
3. **占位策略**：如果某些资源还没到位（如聊天 URL），用合理占位 + 留接口，方便后续替换
4. **优先级**：Boot → Hero → About → Memory Bank（最复杂，3 种 frame）→ Contact
5. **构建顺序**：先把骨架与 4 个板块的横向滑动跑通，再雕琢每张卡的 frame 动效

---

*Index 完。*
