---
name: kimi-design-spec
description: Apply Kimi（月之暗面 Moonshot AI）产品设计规范 when designing or implementing Kimi-style UI. Covers color, typography, spacing, radii, shadows, motion, and core components. Use for Kimi design system, Kimi UI 规范, 月之暗面设计, or Kimi 风格 requests.
---

# Kimi 设计规范 (Design Specification)

> 本规范基于 Kimi 官网 (kimi.com) 实际 CSS 提取，覆盖色彩、字体、间距、圆角、阴影、动效及组件样式。适用于需要遵循 Kimi 视觉风格的 UI 设计与前端开发。

---

## 1. 色彩系统 (Color System)

Kimi 的色彩系统采用语义化 CSS 变量命名，每个颜色包含 `默认` / `-hover` / `-active` 三态。

### 1.1 品牌色 (Brand Colors)

| 变量名 | 色值 | 用途 |
|--------|------|------|
| `--Colors-KMBlue` | `#1783FF` | 品牌主色（KM Blue），用于按钮、链接、选中态 |
| `--Colors-KMBlue-hover` | `#167FF7` | 主色悬停态 |
| `--Colors-KMBlue-active` | `#167CF2` | 主色激活态 |

### 1.2 功能色 (Functional Colors)

| 变量名 | 色值 | 用途 |
|--------|------|------|
| `--Colors-Red` | `#FF3849` | 危险/错误/删除操作 |
| `--Colors-PositiveGreen` | `#16C456` | 成功/正向操作 |
| `--Colors-Green` | `#32FF7D` | 亮绿色（状态指示） |
| `--Colors-Yellow` | `#FFD230` | 警告/提示 |
| `--Colors-Orange` | `#FF9500` | 橙色强调 |
| `--Colors-Purple` | `#985FFB` | 紫色强调 |

> 每个功能色均含 `-hover` / `-active` 变体，命名规则为 `--Colors-{Name}-hover` / `--Colors-{Name}-active`。

### 1.3 背景色 (Background)

| 变量名 | 色值 | 用途 |
|--------|------|------|
| `--Bg-Primary` | `#FFFFFF` | 主背景（卡片、面板） |
| `--Bg-Secondary` | `#F5F5F5` | 次级背景（分组面板） |
| `--Bg-Tertiary` | `#FFFFFF` | 第三级背景 |
| `--Bg-Quaternary` | `#FFFFFF` | 第四级背景 |
| `--Bg-GroundPC` | `#FBFAF9` | 桌面端底层背景（暖白调） |
| `--BgGp-Primary` | `#F5F5F5` | 分组主背景 |
| `--BgGp-Secondary` | `#FFFFFF` | 分组次级背景 |
| `--BgGp-Tertiary` | `#F5F5F5` | 分组第三级背景 |

> 所有背景色含 `-hover` / `-active` 变体，以及 90% / 70% 透明度变体（如 `--Bg-Primary90: #FFFFFFE6`）。

### 1.4 文字色 (Labels)

| 变量名 | 色值 | 透明度 | 用途 |
|--------|------|--------|------|
| `--Labels-Primary` | `#000000E6` | 90% | 主要文字 |
| `--Labels-Secondary` | `#00000099` | 60% | 次要文字 |
| `--Labels-Tertiary` | `#00000073` | 45% | 辅助文字 |
| `--Labels-Quaternary` | `#0000004D` | 30% | 占位/禁用文字 |

### 1.5 填充色 (Fills)

| 变量名 | 色值 | 透明度 | 用途 |
|--------|------|--------|------|
| `--Fills-F1` | `#00000008` | 3% | 最浅填充（hover 底色） |
| `--Fills-F2` | `#0000000D` | 5% | 浅填充（按钮 plain 底色） |
| `--Fills-F3` | `#00000026` | 15% | 中填充（禁用按钮底色） |
| `--Fills-F4` | `#00000040` | 25% | 深填充 |

### 1.6 分割线 (Separators)

| 变量名 | 色值 | 用途 |
|--------|------|------|
| `--Separators-S1` | `#00000021` | 通用分割线（13% 黑） |

### 1.7 遮罩色 (Mask Background)

| 变量名 | 色值 | 用途 |
|--------|------|------|
| `--MaskBg-Light` | `#0000001A` | 轻量遮罩（10%） |
| `--MaskBg-Base` | `#00000066` | 基础遮罩（40%） |
| `--MaskBg-Dark` | `#00000099` | 深遮罩（60%） |
| `--MaskBg-Gray` | `#303030E6` | 灰色遮罩 |
| `--MaskBg-ToastPC` | `#2B2B2B` | PC 端 Toast 背景 |
| `--MaskBg-ToastIOS` | `#454545E6` | iOS Toast 背景 |

### 1.8 语境色 (Others)

| 变量名 | 色值 | 用途 |
|--------|------|------|
| `--Others-LightBlueBg` | `#E8F3FF` | 浅蓝背景（信息卡片） |
| `--Others-BubbleBlue` | `#1783FF` | 蓝色气泡背景 |
| `--Others-BubbleGray_PC` | `#F5F5F5` | 灰色气泡背景（PC） |
| `--Others-TextSelected` | `#1783FF33` | 文本选中色 |
| `--Others-LightRedBg` | `#FF4D4D1A` | 浅红背景 |
| `--Others-LightOrangeBg` | `#FF95001A` | 浅橙背景 |
| `--Others-LightGreenBg` | `#16C4561A` | 浅绿背景 |
| `--Others-LightYellowBg` | `#FFC80033` | 浅黄背景 |
| `--Others-SubLayerBg` | `#00000014` | 子层背景（8%） |

### 1.9 始终不变的色值 (Always)

| 变量名 | 色值 | 用途 |
|--------|------|------|
| `--Always-White` | `#FFFFFF` | 始终白色 |
| `--Always-Black` | `#000000` | 始终黑色 |
| `--Always-WhiteSecondary` | `#FFFFFFD6` | 次级白（84%） |
| `--Always-WhiteTertiary` | `#FFFFFF8F` | 第三级白（56%） |
| `--Always-TransparencyDarkFill` | `#00000099` | 深色透明填充 |

### 1.10 代码高亮色 (Syntax Highlighting)

| 变量名 | 色值 | 用途 |
|--------|------|------|
| `--Syntax-Keyword` | `#A626A4` | 关键字 |
| `--Syntax-String` | `#50A14F` | 字符串 |
| `--Syntax-Literal` | `#986801` | 字面量 |
| `--Syntax-Comment` | `#A1A1A1` | 注释 |
| `--Syntax-Metadata` | `#C18401` | 元数据 |
| `--Syntax-Punctuation` | `#E45649` | 标点符号 |
| `--Syntax-Mark` | `#526FFF` | 标记 |

---

## 2. 字体排印 (Typography)

### 2.1 字体族 (Font Family)

**主字体族：**
```css
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, Roboto,
  "Noto Sans", Ubuntu, Cantarell, "Helvetica Neue", sans-serif, Arial,
  "PingFang SC", "Source Han Sans SC", "Microsoft YaHei UI", "Microsoft YaHei",
  "Noto Sans CJK SC";
```

**中文字体族（回退）：**
```css
font-family: "PingFang SC", "Microsoft YaHei", "SimHei", sans-serif;
```

### 2.2 UI 字体阶梯

| 语义名 | 字号 | 行高 | 字重 | 用途 |
|--------|------|------|------|------|
| `ui-T1` | 18px | 26px | 600 | 页面标题 |
| `ui-T2` | 16px | 24px | 400/500 | 区块标题 |
| `ui-T2_Emphasized` | 16px | 24px | 500/600 | 区块标题（强调） |
| `ui-B1` | 15px | 22px | 400 | 正文 |
| `ui-B1_Emphasized` | 15px | 22px | 500/600 | 正文（强调） |
| `ui-B2` | 14px | 20px | 400 | 次要正文 |
| `ui-B2_Emphasized` | 14px | 20px | 500/600 | 次要正文（强调） |
| `ui-C1` | 12px | 18px | 400 | 标注/说明 |
| `ui-C1_Emphasized` | 12px | 18px | 500/600 | 标注（强调） |
| `ui-C2` | 10px | 14px | 400 | 最小文字 |

### 2.3 Markdown 字体阶梯

| 语义名 | 字号 | 行高 | 用途 |
|--------|------|------|------|
| `markdown-H1_Content` | 22px | 36px | 一级标题 |
| `markdown-H2_Content` | 20px | 32px | 二级标题 |
| `markdown-H3_Content` | 18px | 28px | 三级标题 |
| `markdown-B1_Content` | 16px | 26px | 正文主体 |
| `markdown-B2_Content` | 15px | 24px | 次级正文 |
| `markdown-B3_Content` | 14px | 22px | 小号正文 |
| `markdown-Codeblocks` | 14px | 22px | 代码块 |
| `markdown-InlineCode` | 16px | 26px | 行内代码 |

### 2.4 字重 (Font Weight)

| 字重值 | 用途 |
|--------|------|
| 400 (Regular) | 常规文字 |
| 500 (Medium) | 按钮、标签、强调文字 |
| 600 (Semibold) | 标题强调 |
| 700 (Bold) | 特殊强调 |

---

## 3. 圆角 (Border Radius)

| 圆值 | 用途 |
|------|------|
| 4px | 小元素（标签、输入框内元素） |
| 6px | 中小元素 |
| 8px | 按钮、输入框、小卡片 |
| 10px | 中等卡片 |
| 12px | 卡片、弹窗内元素、Tooltip |
| 16px | 大卡片、弹窗 |
| 20px | 胶囊型按钮 |
| 24px | 聊天输入框 |
| 50% / 100% | 圆形元素（头像、图标） |

---

## 4. 间距与布局 (Spacing & Layout)

### 4.1 布局变量

| 变量名 | 值 | 用途 |
|--------|-----|------|
| `--layout-header-height` | 52px | 顶部导航栏高度 |
| `--chat-input-height` | 130px | 聊天输入框高度 |
| `--chat-input-max-width` | 768px | 聊天输入框最大宽度 |
| `--chat-input-radius` | 24px | 聊天输入框圆角 |
| `--kimi-window-top-offset` | 48px | 窗口顶部偏移 |
| `--kimi-sidebar-main-offset` | 6px | 侧边栏主偏移 |
| `--sticky-header-height` | 112px | 粘性头部高度 |
| `--explore-inspiration-bar-height` | 52px | 探索灵感栏高度 |

### 4.2 常用内边距

| 场景 | 值 |
|------|-----|
| 按钮内边距 | 8px 12px |
| 卡片内边距 | 16px |
| 弹窗内边距 | 24px |
| 列表项内边距 | 10px 16px |

### 4.3 侧边栏

- 导航项图标尺寸：18px / 20px
- 侧边栏触发偏移：102px
- 固定栏左侧偏移：8px

---

## 5. 阴影 (Box Shadow)

| 阴影值 | 用途 |
|--------|------|
| `0 4px 16.4px #0000001A` | 卡片投影（主） |
| `0 4px 10px #0000001A` | 轻量投影 |
| `0 5px 16px -4px #00000012` | 微投影 |
| `0 2px 10px #0000001A` | 小元素投影 |
| `0 12px 32px #0000001F` | 弹窗投影 |
| `inset 0 0 0 1px var(--Labels-Primary)` | 焦点环（focus ring） |
| `inset 0 0 0 2px var(--Labels-Primary)` | 焦点环（侧边栏） |

---

## 6. 动效 (Motion)

### 6.1 过渡时长

| 时长 | 缓动函数 | 用途 |
|------|----------|------|
| 0.15s | ease | 快速反馈（侧边栏导航项） |
| 0.2s | ease-in-out | 通用过渡 |
| 0.3s | ease-in-out | 标准过渡（透明度、背景色、变换） |

### 6.2 常见过渡组合

```css
/* 颜色过渡 */
transition: background-color .15s ease, color .15s ease, box-shadow .15s ease;

/* 透明度过渡 */
transition: opacity .3s ease-in-out;

/* 变换过渡 */
transition: transform .3s ease-in-out;

/* 按钮过渡 */
transition: background-color .3s ease-in-out, box-shadow .3s ease-in-out,
            color .3s ease-in-out, opacity .3s ease-in-out;

/* 弹性缓动 */
transition: opacity .15s cubic-bezier(.23,1,.32,1),
            transform .15s cubic-bezier(.23,1,.32,1);
```

### 6.3 图标动画

Kimi 大量使用 SVG 逐帧动画图标，动画时长 200ms ~ 833ms，采用 `linear` 或 `cubic-bezier` 缓动。图标动画通过 `data-animation-phase` 属性控制（`idle` / `enter` / `leave`）。

---

## 7. Z-Index 层级

| 值 | 用途 |
|----|------|
| 0 | 基础内容层 |
| 1 | 内容区子元素 |
| 2-5 | 覆盖元素、装饰层 |
| 10-30 | 悬浮元素、粘性头部 |
| 100 | 工具栏、浮层 |
| 1000 | 全屏遮罩、图片预览 |
| 6000+ | 最高优先级弹窗 |

---

## 8. 核心组件规范

### 8.1 按钮 (Button)

**基础样式：**
```css
.kimi-button {
  border-radius: 8px;
  min-width: 80px;
  padding: 8px 12px;
  font-size: 14px;
  font-weight: 500;
  line-height: 20px;
  border: 0.5px solid transparent;
  transition: background-color .3s ease-in-out, box-shadow .3s ease-in-out,
              color .3s ease-in-out, opacity .3s ease-in-out;
}
```

**按钮类型：**

| 类型 | 背景 | 文字色 | 用途 |
|------|------|--------|------|
| `primary` | `var(--Labels-Primary)` | `var(--Bg-Primary)` | 主操作 |
| `info` | `var(--Colors-KMBlue)` | `#FFF` | 信息操作 |
| `danger` | `var(--Colors-Red)` | `#FFF` | 危险操作 |
| `plain` | `var(--Fills-F2)` | `var(--Labels-Secondary)` | 次要操作 |
| `outline` | transparent | `var(--Colors-KMBlue)` | 轮廓操作 |
| `disabled` | `var(--Fills-F3)` | — | 禁用态（opacity: 0.5） |

### 8.2 聊天输入框 (Chat Input)

```css
{
  border-radius: 24px;
  max-width: 768px;
  height: 130px;
}
```

### 8.3 侧边栏 (Sidebar)

- 侧边栏导航项采用动画图标 + 文字标签结构
- 焦点环：`inset 0 0 0 2px var(--Labels-Primary)`
- 导航项图标默认 18px，特殊场景 20px
- 展开收起动画

### 8.4 弹窗 (Modal)

- 圆角：16px
- 内边距：24px
- 阴影：`0 12px 32px #0000001F`
- 背景色：`var(--BgGp-Primary)` 或 `var(--Bg-Primary)`

### 8.5 卡片 (Card)

- 圆角：12px（常用）/ 16px（大卡片）
- 背景：`var(--Bg-Primary)`
- 分割线：`0.5px solid var(--Separators-S1)`
- 投影：`0 4px 16.4px #0000001A`

### 8.6 Tooltip

- 圆角：12px
- 背景色：`var(--Always-Black)`
- 文字色：`#FFFFFF8F`
- 尺寸参考：64px × 36px，字号 12px

### 8.7 代码块

- 字号：14px / 行高 22px
- 使用 Syntax 高亮色系
- 圆角：8px ~ 12px

---

## 9. 暗色模式说明

当前规范基于亮色模式 (`light`) 提取。Kimi 同时支持暗色模式，暗色模式下对应的 CSS 变量会自动切换（如 `--Bg-Primary` 在暗色模式下变为深色）。设计时使用语义化变量而非硬编码色值即可自动适配。

---

## 10. 设计原则

1. **极简克制** — 大量留白，低对比度填充，视觉层次靠透明度而非色相变化
2. **语义化色彩** — 全部使用 CSS 变量，避免硬编码色值，确保主题切换一致性
3. **微动效** — 图标级 SVG 动画 + 0.15s~0.3s 过渡，营造细腻交互感
4. **三态覆盖** — 每个交互色都有 `默认 / hover / active` 三态
5. **暖白基底** — 桌面端底层背景使用 `#FBFAF9`（暖白）而非纯白，提升阅读舒适度
6. **0.5px 描边** — 分割线与按钮边框使用 0.5px 宽度，在 Retina 屏上更精致
7. **透明度分层** — 文字、填充、遮罩均通过黑色透明度分级（3% → 5% → 15% → 25% → 40% → 60% → 90%）
