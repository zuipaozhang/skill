# Design Tokens 模板

> 用于 Phase 0（项目宪法初始化）。根据项目类型和用户偏好调整具体数值。

## 1. 色彩系统

### 主色 (Primary)
用于主要操作按钮、链接、品牌元素。
```
primary-50:  #eff6ff   (最浅，用于浅色背景)
primary-100: #dbeafe
primary-200: #bfdbfe
primary-300: #93c5fd
primary-400: #60a5fa
primary-500: #3b82f6   (基准色，最常用)
primary-600: #2563eb   (hover 态)
primary-700: #1d4ed8   (active 态)
primary-800: #1e40af
primary-900: #1e3a8a   (最深，用于文字)
```

### 中性色 (Neutral)
用于文字、背景、边框、分割线。
```
neutral-50:  #fafafa
neutral-100: #f5f5f5
neutral-200: #e5e5e5
neutral-300: #d4d4d4
neutral-400: #a3a3a3
neutral-500: #737373
neutral-600: #525252
neutral-700: #404040
neutral-800: #262626
neutral-900: #171717
```

### 语义色
```
success: #16a34a (成功/通过)
warning: #d97706 (警告/注意)
error:   #dc2626 (错误/危险/删除)
info:    #2563eb (信息/提示)
```

### 使用规则
- 90% 的 UI 使用中性色
- 一个页面最多一个 Primary 按钮
- Destructive 操作（删除/不可逆）使用 error 色

---

## 2. 排版层级

```
层级        字号      字重      行高      用途
h1          30px      700       36px      页面主标题
h2          24px      600       32px      区块标题
h3          20px      600       28px      子区块标题
h4          18px      600       24px      卡片标题
body        16px      400       24px      正文
body-sm     14px      400       20px      辅助信息、表格内容
caption     12px      400       16px      标签、时间戳、元数据
```

---

## 3. 间距系统

基于 4px 的最小单位。**禁止使用不在阶梯中的任意值。**

```
4px   — micro: 图标间距、标签内边距
8px   — xs: 输入框内部 padding、紧凑间距
12px  — sm: 紧凑卡片 padding、列表项间距
16px  — md: 标准组件 padding、按钮内边距
24px  — lg: 区块内部间距
32px  — xl: 组件之间的间距
48px  — 2xl: 页面 section 间距
64px  — 3xl: 页面之间的大间距
```

---

## 4. 圆角

```
按钮 (button):  8px (md)
卡片 (card):    12px (lg)
输入框 (input): 6px (sm)
弹窗 (modal):   16px (xl)
头像 (avatar):  9999px (圆形)
```

---

## 5. 阴影

```
低 (card):    0 1px 3px rgba(0,0,0,0.1)
中 (dropdown): 0 4px 12px rgba(0,0,0,0.12)
高 (modal):    0 8px 30px rgba(0,0,0,0.18)
```

---

## 6. 组件状态预设

每个交互组件必须覆盖以下 9 种状态（按需）：

1. Default — 默认态
2. Hover — 鼠标悬停
3. Active/Pressed — 按下
4. Focus — 键盘聚焦（visible outline, 不设 `outline: none`）
5. Disabled — 禁用（灰色 + 禁止点击）
6. Loading — 加载中（skeleton 或 spinner）
7. Empty — 无数据（插画 + 引导文案 + CTA 按钮）
8. Error — 错误（红色提示 + 重试按钮）
9. Success — 成功（绿色确认）

**缺失的状态 = Bug，不是"后面再加的东西"。**
