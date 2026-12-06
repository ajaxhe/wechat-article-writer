# 公众号配图生成提示词模板

## 一、封面图生成

### 1.0 优先方式：原文直出（适用于 ChatGPT Images 等强理解工具）

使用网页版 ChatGPT 生成封面图时，**必须直接访问 `https://chatgpt.com/images/`**，确认已进入图片生成模式后再填写内容生成图片；不要仅访问 `https://chatgpt.com/` 并在普通聊天会话里生图（生成效果明显较差）。

在 `https://chatgpt.com/images/` 模式下，**不需要额外编写冗长的视觉提示词**，直接将文章正文原文喂给模型并附一句话指令即可：

```text
基于以下公众号文章原文内容，生成一张适合公众号头条（2.35:1 横版构图）的封面图：

<完整文章原文>
```

> 仅在使用纯文生图 API（不支持长文语义理解）或需要精确指定具体视觉隐喻、配色与版式时，才使用下方 1.3 节的结构化提示词模板。

### 1.1 标准封面图规格

**微信公众号封面图尺寸：**
- 头条封面：900 × 383 像素（2.35:1）或 1080 × 459 像素
- 次条封面：200 × 200 像素（正方形）
- 分享封面：500 × 400 像素

### 1.2 封面图风格指南

**推荐风格：**
- 简约科技风：适合AI、技术类文章
- 温暖生活风：适合育儿、生活类文章
- 商务专业风：适合行业分析、职场类文章
- 手绘插画风：适合观点表达、故事类文章

**配色建议：**
- 科技蓝：#0066FF、#00AAFF
- 暖橙色：#FF6B35、#FFB347
- 深邃紫：#6B5B95、#9B59B6
- 清新绿：#2ECC71、#27AE60
- 专业灰：#34495E、#7F8C8D

### 1.3 封面图提示词模板

**模板A：科技产品类**
```
Create a minimalist tech-style cover image for a WeChat article:
- Subject: [产品名称/技术概念]
- Style: Clean, modern, futuristic
- Color scheme: [主色调], with subtle gradients
- Elements: Abstract geometric shapes, circuit patterns, glowing effects
- Composition: Left or center-weighted, leaving space for text overlay
- Mood: Professional, innovative, trustworthy
- Size: 900x383 pixels
- No text on the image
```

**模板B：生活场景类**
```
Create a warm, lifestyle-focused cover image for a WeChat article:
- Subject: [场景描述，如：家长辅导孩子学习]
- Style: Warm, relatable, illustrative
- Color scheme: Soft [颜色] tones, comfortable and inviting
- Elements: [相关元素，如：书本、台灯、温馨的室内环境]
- Composition: Eye-level perspective, intimate framing
- Mood: Empathetic, understanding, supportive
- Size: 900x383 pixels
- No text on the image
```

**模板C：行业洞察类**
```
Create a professional business-style cover image for a WeChat article:
- Subject: [主题，如：AI市场趋势分析]
- Style: Corporate, data-driven, authoritative
- Color scheme: [主色调] with accent colors
- Elements: Abstract data visualization, graphs, upward trends
- Composition: Dynamic diagonal lines suggesting growth
- Mood: Insightful, analytical, forward-looking
- Size: 900x383 pixels
- No text on the image
```

**模板D：观点表达类**
```
Create an editorial illustration style cover image:
- Subject: [核心观点的视觉表达]
- Style: Thoughtful, conceptual, slightly abstract
- Color scheme: [情绪对应的色调]
- Elements: Metaphorical imagery representing the concept
- Composition: Bold central element with clean background
- Mood: Thought-provoking, engaging, memorable
- Size: 900x383 pixels
- No text on the image
```

## 二、内容配图生成

### 2.1 概念解释图

用于解释抽象技术概念或原理

**提示词模板：**
```
Create an explanatory diagram for the concept of [概念名称]:
- Purpose: Help readers understand [具体要解释的内容]
- Style: Clean infographic style, educational
- Visual metaphor: [类比物，如：将Agent比作助手]
- Elements: 
  - Core concept in the center
  - Related components around it
  - Connection lines showing relationships
- Color coding: Use colors to differentiate categories
- Annotations: Space for labels (will add text separately)
- Size: 800x600 pixels
- Background: White or light gray
```

### 2.2 流程图/步骤图

展示工作流程或操作步骤

**提示词模板：**
```
Create a process flow diagram showing [流程名称]:
- Number of steps: [步骤数量]
- Flow direction: [从左到右/从上到下]
- Style: Modern, clean, with [图标风格] icons
- Each step should have:
  - Icon representation
  - Clear visual boundary
  - Connection to next step
- Color scheme: Progressive colors showing advancement
- Size: 900x500 pixels
- Layout: [线性/循环/分支]
```

### 2.3 对比图

展示两种方案/方法的差异

**提示词模板：**
```
Create a comparison visual showing [对比主题]:
- Left side: [方案A名称] - representing [特点]
- Right side: [方案B名称] - representing [特点]
- Style: Split-screen design
- Visual contrast:
  - [方案A用什么视觉元素表示]
  - [方案B用什么视觉元素表示]
- Common elements in the middle showing transition
- Color scheme: [方案A颜色] vs [方案B颜色]
- Size: 800x500 pixels
- Clear visual hierarchy showing improvement/difference
```

### 2.4 数据可视化图

展示数据趋势或统计信息

**提示词模板：**
```
Create a data visualization showing [数据主题]:
- Chart type: [柱状图/折线图/饼图/雷达图]
- Data story: [数据要传达的故事]
- Style: Modern infographic, clean and professional
- Key highlight: Emphasize [重点数据点]
- Color scheme: Use [颜色] for primary data, [颜色] for secondary
- Include visual elements that reinforce the trend
- Size: 800x600 pixels
- Space for data labels
```

### 2.5 场景展示图

展示产品使用场景或效果

**提示词模板：**
```
Create a scene illustration showing [场景描述]:
- Setting: [环境描述，如：现代办公室/温馨书房]
- Subject: [主体，如：用户使用产品]
- Key elements: [关键元素列表]
- Perspective: [视角，如：用户视角/第三人称]
- Style: [写实/插画/扁平化]
- Lighting: [光线氛围]
- Mood: [情绪氛围]
- Size: 800x500 pixels
```

## 三、图标与装饰元素

### 3.1 功能图标

**提示词模板：**
```
Create a set of [数量] consistent icons for [主题]:
- Icons needed: [图标列表]
- Style: [线性/填充/双色]
- Design language: Consistent stroke width, rounded corners
- Color: [颜色] or monochrome
- Size: 128x128 pixels each
- Background: Transparent
- Usage: Feature highlights in article
```

### 3.2 分隔装饰

**提示词模板：**
```
Create a subtle decorative divider for article sections:
- Style: [几何/有机/抽象]
- Width: 600 pixels
- Height: 50-80 pixels
- Color scheme: [颜色] with transparency
- Should be subtle, not distracting
- Horizontal orientation
```

## 四、配图使用指南

### 4.1 配图原则

1. **相关性**：图片必须与内容直接相关
2. **简洁性**：避免过于复杂的视觉元素
3. **一致性**：同一篇文章的配图风格要统一
4. **可读性**：图片中的信息要清晰可辨
5. **原创性**：优先使用AI生成的原创图片

### 4.2 配图位置建议

- **开头**：封面图+引言配图
- **每个主要章节**：1张说明性配图
- **数据展示处**：数据可视化图
- **步骤说明处**：流程图或分步骤图
- **结尾**：可选的总结图或行动引导图

### 4.3 图片数量建议

| 文章长度 | 建议配图数量 |
|---------|-------------|
| 1000字以内 | 1-2张 |
| 1000-2000字 | 2-4张 |
| 2000-3000字 | 3-5张 |
| 3000字以上 | 4-6张 |

### 4.4 图片优化建议

1. **压缩**：确保图片大小适合网络加载
2. **尺寸**：宽度建议不超过1080像素
3. **格式**：JPG用于照片，PNG用于图标/透明图
4. **Alt文本**：为图片添加描述文字（可选）

## 五、风格参考

### 5.1 科技类文章配图风格

**特点：**
- 蓝色/紫色为主色调
- 几何图形、网格线
- 渐变和光效
- 简洁的图标和线条

**关键词：**
futuristic, minimal, clean lines, gradient, geometric, tech, digital

### 5.2 生活类文章配图风格

**特点：**
- 暖色调为主
- 手绘/插画风格
- 生活场景元素
- 温馨的光线

**关键词：**
warm, cozy, lifestyle, illustration, soft colors, home, family

### 5.3 商业类文章配图风格

**特点：**
- 专业的配色方案
- 数据可视化元素
- 商务场景
- 干净的背景

**关键词：**
professional, corporate, business, data, charts, modern office
