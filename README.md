# UI-DESIGN.md — IRDMS 3.0 视觉设计规范

> 来源：基于 14 个参考页面 HTML（IRDMS3.0 首页、项目列表、Charter 管理、产品需求库、无锡评审总览 / 计划&任务、工作流详情、成果物清单 / 详情、新产品导入工作站、缺陷分析管理平台、资源负荷、产品资料库、物料数字主线）的完整 CSS 抽取与归一化。
>
> 约束：不改变业务逻辑、功能交互、字段与信息架构，仅用于统一视觉与组件样式。

---

## 1. 设计基线

| 项 | 值 |
|---|---|
| 最小宽度 | `1250px`（`body { min-width: 1250px }`），首页 `.container` 进一步约束为 `80% / 1200–1500px` |
| 全局字体 | `Arial, "Helvetica Neue", "Microsoft YaHei", 微软雅黑, "PingFang SC", "Hiragino Sans GB", sans-serif` |
| 字号根 | 14px（`.el-input { font-size: 14px }` 等大量使用） |
| 字重体系 | 300 / 400 / 500 / 600 / 700（400 默认，500 次级强调，600 卡片/折叠头，700 标题） |
| 行高基线 | 18 / 20 / 22 / 24 / 26 / 28 / 32 / 36 / 40 / 48px 与 1.15 / 1.4 / 1.76923 |
| 边框 | 1px 实线，主色 `#ebeef5`，次级 `#e0e0e0`，强调 `#dcdcdc`，深灰 `#bbb` |
| 圆角体系 | 2 / 3 / 4 / 5 / 6 / 8 / 10 / 12 / 20 / 60 / 100 / 50%（4px 为主流，45 处 4px，213 处；5px 84 处） |
| 阴影 | 见 §7.6，共 4 级（极轻 / 轻 / 中 / 重） |
| 动效 | `transition: all .3s`（51 处）、`.2s cubic-bezier(.645,.045,.355,1)`（边框）、`.1s`（按钮）、`cubic-bezier(.4,0,.2,1)`（通用） |
| 图标 | `element-icons`（Element 内置）+ `hi-icons`（项目自定义）+ `iconfont` + `vxeiconfont` |

---

## 2. 色彩体系

### 2.1 功能色

| Token | HEX | 用途 | 出现频次 |
|---|---|---|---|
| `--primary` | `#0080FF`（简写 `#08f`） | 主色：链接、激活态、按钮、Tab 选中、焦点环 | 377 |
| `--primary-hover` | `#1F96FF` | 主按钮 hover / 焦点 | 20 |
| `--primary-active` | `#0078E0` | 主按钮 active | 18 |
| `--primary-soft` | `#F2F9FF` | 主色浅底（info Tag、树选中） | 15 |
| `--primary-border` | `#C9E5FF` | 主色浅描边（info Tag、焦点环） | 14 |
| `--primary-soft-2` | `#E5F3FF` | 主色极浅底（次级高亮） | 9 |
| `--primary-soft-3` | `#ECF5FF` | 白底按钮 hover 背景（Element 默认） | 9 |
| `--danger` | `#E0363B` | 危险 / 删除 / Badge 红 | 12 |
| `--success` | `#1CAA30` | 成功 / 通过状态 | — |
| `--success-soft` | `#F0FFF1` | 成功浅底 | — |
| `--success-border` | `#D0F2D5` | 成功浅描边 | — |
| `--warning` | `#F28018` | 警告 / 待处理 | — |
| `--warning-soft` | `#FDF4E9` | 警告浅底 | — |
| `--warning-border` | `#FEEDD1` | 警告浅描边 | — |
| `--info-blue` | `#3194FF` | 链接 hover（旧 Element 色） | 7 |
| `--info-blue-active` | `#1275E0` | 链接 active | 7 |
| `--info-blue-alt` | `#1585FF` | 文字按钮（`.el-button--text`） | 15 |
| `--info-blue-deep` | `#2661BF` | 深强调蓝 | 12 |
| `--star` | `#E6A23C` | 星标 hover 橙 | — |

### 2.2 中性色（灰阶）

| Token | HEX | 用途 |
|---|---|---|
| `--text-1` | `#000000` | 主要正文、表头文字 |
| `--text-2` | `#333333` / `#303133` | 次级文字（弹窗、下拉、表单） |
| `--text-3` | `#606266` / `#666666` | 次要文字、按钮默认 |
| `--text-4` | `#757575` / `#999999` | 辅助文字、图标、占位符 |
| `--text-5` | `#BBBBBB` | 弱图标、面包屑分隔符 |
| `--border-1` | `#EBEEF5` | 表格行、卡片、下拉、Popover 描边 |
| `--border-2` | `#E0E0E0` | 主输入 / 下拉描边 |
| `--border-3` | `#DCDCDC` | 次级描边（mini 输入、分页按钮） |
| `--border-4` | `#C0C4CC` | 树展开图标 |
| `--border-5` | `#B4BCCC` | 输入内部滚动条 |
| `--border-strong` | `#BBBBBB` | 默认按钮描边、Radio / Checkbox 描边 |
| `--border-divider` | `#E4E7ED` | 侧边栏 header 分割线 |
| `--bg-page` | `#F0F1F2` | 页面背景 |
| `--bg-card` | `#FFFFFF` | 卡片 / 表头 / 输入 / 弹窗 |
| `--bg-soft` | `#F8F9FA` | 行 hover、菜单 hover、Tag 灰底 |
| `--bg-soft-2` | `#F6F7F9` | Tab 未选中底、Tab 灰底 |
| `--bg-soft-3` | `#F5F7FA` | 行 hover（次）、Tab 选中底、Tag 灰底 |
| `--bg-soft-4` | `#F2F4F7` | 次级高亮 |
| `--bg-soft-5` | `#FBFCFB` | 极浅底 |
| `--bg-disabled` | `#F8F9FA` + 边框 `#BBBBBB` | 禁用按钮 / Radio 底 |
| `--bg-menu` | `#FFFFFF` | 侧边菜单底（`:export { menuBg: #fff }`） |
| `--bg-menu-active` | `#0080FF` | 菜单激活底（文字 `#f4f4f5`） |
| `--bg-submenu` | `#1F2D3D` | 子菜单深色底（旧设计，保留） |
| `--bg-submenu-hover` | `#EEEEEE` | 子菜单 hover |
| `--bg-hover` | `#EEEEEE` / `#F8F9FA` | 通用 hover 底 |
| `--bg-scrollbar` | `#F0F0F0` | 滚动条轨道 |
| `--bg-scrollbar-thumb` | `#C8C8C8` | 滚动条拇指 |
| `--bg-scrollbar-thumb-hover` | `#B4B4B4` | 滚动条 hover |
| `--bg-banner` | `#ECF3FF` | 首页轮播底 |
| `--bg-loading` | `rgba(255,255,255,.9)` | Loading 遮罩 |

### 2.3 强调 / 渐变（首页 / 卡片）

| Token | 值 | 用途 |
|---|---|---|
| `--gradient-blue` | `#4EC28C → #9FE4C4`（SVG 内） | 首页图标渐变 |
| `--gradient-soft` | `#E7F6F9 → #D6EBF3`（SVG 内） | 首页图标渐变 |
| `--shadow-blue` | `rgba(36,107,201,.15)` | 首页 banner 箭头阴影 |
| `--shadow-deep-blue` | `rgba(167,184,219,.267)` | 次级内阴影 |
| `--shadow-card-deep` | `rgba(0,0,0,.35)` | 卡片 12px 12px 20px 阴影 |
| `--white-glass` | `rgba(255,255,255,.6)` / `.7` / `.8` / `.9` | 毛玻璃底（搜索条、banner 箭头） |

---

## 3. 字体

### 3.1 字体栈

| 场景 | 值 |
|---|---|
| 全局 body | `Arial, "Helvetica Neue", "Microsoft YaHei", 微软雅黑, "PingFang SC", "Hiragino Sans GB", sans-serif` |
| 备选（部分页面） | `Microsoft YaHei, 微软雅黑, sans-serif` |
| 图标 | `element-icons` / `hi-icons` / `iconfont` / `vxeiconfont` |
| 系统字体（少量现代组件） | `-apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Helvetica Neue", Helvetica, Arial, sans-serif` |

### 3.2 字号

| 用途 | 字号 / 行高 |
|---|---|
| 极小辅助 | 10–11px（极少） |
| 次级正文 / Tag / Breadcrumb / 分页 | 12px（119 处）/ 18–22px |
| 表格 / 输入 / 菜单 / 弹窗正文 | 14px（251 处，主流）/ 20–22px |
| 次级强调 | 15px |
| 主标题 / 一级 Tab / 头部 logo | 16px（57 处）/ 26–28px |
| 区块标题 | 18px（13 处）/ 26–28px |
| 大数字 / 关键指标 | 20–24px / 28–32px |
| Banner / 页面主标题 | 22–24px |

### 3.3 字重

| 字重 | 用途 |
|---|---|
| 300 | 极少（特殊展示） |
| 400 | 默认正文（94 处） |
| 500 | 次级强调、表头、Tab 未激活（35 处） |
| 600 | 卡片标题、折叠头（11 处） |
| 700 | 标题、logo、选中 Tab（51 处） |

### 3.4 行高

常用：`18 / 20 / 22 / 24 / 26 / 28 / 32 / 36 / 40 / 48px`；比例 `1 / 1.15 / 1.4 / 1.76923`。

---

## 4. 间距

### 4.1 Padding（高频）

`0`（86）· `0 8px`（25）· `12px`（20）· `0 6px`（19）· `0 12px`（12）· `12px 16px`（10）· `7px 11px`（按钮 mini，9）· `3px 0`（9）· `6px`（7）· `0 20px`（Tab，7）· `20px`（首页卡片，6）· `0 4px`（5）· `16px`（5）· `8px`（5）· `0 24px`（头部，4）· `0 16px`（4）· `16px 12px 12px`（el-card__body，4）· `0 36px 0 16px`（Tab 内边距，4）· `10px`（4）· `10px 16px`（3）· `0 3px`（4）。

### 4.2 Margin（高频）

`0`（100）· `0 auto`（19）· `5px 0`（下拉，18）· `auto`（13）· `0 0 4px`（菜单项，9）· `0 4px`（分页，6）· `0 14px`（首页 Tab，4）· `0 9px`（面包屑分隔符，2）· `0 24px`（头部，3）· `0 16px`（2）· `12px 0 0`（分页，1）· `6px 0` / `4px 0` / `0 10px` / `8px 0 0` / `0 8px 0 auto` / `12px auto 0`。

### 4.3 布局常量

| 常量 | 值 |
|---|---|
| 头部高度 | `54px`（`.irdms-header-bar` / `.workstation-header-bar`） |
| 侧边菜单宽度 | `220px`（`:export { sideBarWidth: 220px }`） |
| 侧边栏切换按钮 | `14×48px`（`.sidebar-toggle`） |
| 主内容内边距 | `12px`（`.main-content[data-v-f23c8b82]`） |
| 容器宽度 | `80% / min 1200 / max 1500px`（首页 `.container`） |
| 首页 banner 箭头 | `28×28px`，圆角 100px |
| 搜索条 | `730×56px`，圆角 12px |
| Tab 项 | `32–36px` 高，`padding 6–7px 12–16px`，右距 8px |
| 首页卡片 | `padding 20px`，圆角 12px，`min-width 240px` |

---

## 5. 圆角

| 值 | 次数 | 典型场景 |
|---|---|---|
| `4px` | 213 | 按钮 / 输入 / 下拉 / Tag / 卡片（默认圆角） |
| `5px` | 84 | 次级组件、图标按钮 |
| `50%` | 45 | 圆形按钮、头像、状态点 |
| `3px` | 21 | 极小元素、focus 环 |
| `8px` | 17 | 大卡片、文件卡 |
| `12px` | 14 | 首页卡片、搜索条 |
| `10px` | 14 | Banner 箭头 |
| `6px` | 12 | 侧边栏切换、mini 输入 |
| `0` | 13 | 表格 / 无圆角区 |
| `2px` | 8 | 滚动条拇指 |
| `20px` | 6 | 滚动条（pill） |
| `60px` | 4 | 圆形切换按钮 |
| `100px` | 1 | Banner 箭头 |
| 混合 | 2 | `4px 0 0 4px` / `0 4px 4px 0`（输入组） |
| `50%` | 45 | 圆形 |

**原则**：4px 为默认；卡片 8–12px；图标 / 圆形 50%；输入组左 4 右 0。

---

## 6. 阴影（4 级）

| 级别 | 值 | 用途 |
|---|---|---|
| 极轻 | `0 4px 7px 4px rgba(0,0,0,.02), 0 2px 5px rgba(0,0,0,.04), 0 -1px 3px -2px rgba(0,0,0,.02)` | 首页卡片 / 菜单（23 处） |
| 轻 | `0 3px 6px -4px rgba(0,0,0,.12), 0 6px 16px rgba(0,0,0,.08), 0 9px 28px 8px rgba(0,0,0,.05)` | 下拉 / Popover / Tooltip / Card（53 处） |
| 中 | `0 12px 30px rgba(0,0,0,.2), 0 6px 15px rgba(0,0,0,.15), inset 0 -2px 4px rgba(255,255,255,.8), inset 0 2px 4px rgba(0,0,0,.05)` | 大弹窗 / 抽屉（7 处） |
| 重 | `0 8px 25px rgba(0,0,0,.15), 0 4px 12px rgba(0,0,0,.1), inset 0 -2px 4px rgba(255,255,255,.8), inset 0 2px 4px rgba(0,0,0,.05)` | 模态（6 处） |

其他常用：
- 焦点环：`0 0 2px 2px #08f`（24 处）
- 头部 hover：`0 0 8px rgba(0,0,0,.08)`
- 弹窗 header：`0 20px 30px #f5f5f5`
- 卡片深投影：`12px 12px 20px -12px rgba(0,0,0,.35)`
- Banner 箭头：`0 4px 16px rgba(36,107,201,.15)`
- 内阴影：`inset 0 0 14px 0 rgba(167,184,219,.267)` / `inset 6px 6px 14px -6px rgba(0,0,0,.5)`

---

## 7. 组件规范

### 7.1 按钮（`.el-button`）

**基础**
```css
background: #fff; color: #666; border: 1px solid #bbb;
border-radius: 4px; line-height: 1; transition: all .1s;
cursor: pointer; text-align: center; white-space: nowrap;
```

**尺寸**

| 尺寸 | 高 / 内边距 | 字号 | min-width |
|---|---|---|---|
| large | — | 14px | — |
| default | — | 14px | — |
| small | `padding: 9px 15px`（14px 高约 34px） | 14px | 80px |
| mini | `padding: 7px 11px`（12px 高约 28px） | 12px | 80px |

**变体**

| 变体 | 默认 | Hover | Active |
|---|---|---|---|
| default | `bg #fff, color #666, border #bbb` | `color #08f, border #08f` | `color #08f, border #08f` |
| primary | `bg #08f, color #fff, border #08f` | `bg #1f96ff, border #1f96ff` | `bg #0078e0, border #0078e0` |
| text | `color #1585ff, bg transparent, border transparent, padding 0` | 同色 | 同色 + `text-decoration: underline` |
| circle | `border-radius: 50%; min-width: 0` | — | — |

**状态**

| 状态 | 样式 |
|---|---|
| `:focus` | 同 hover；焦点环 `box-shadow: 0 0 2px 2px #08f` |
| `:active` | 主按钮 `bg #0078e0`；默认按钮 `color/border #08f` |
| `.is-disabled` | `color #999; bg #fff; border-color #e0e0e0; cursor: not-allowed` |
| `.is-loading` | 禁用点击 + 加载图标 |
| `.is-focus-visible:hover` | `color #1f96ff; border-color #1f96ff` |

### 7.2 表格（`.el-table` / `.vxe-table`）

**容器**
```css
color: #000; background: #fff; border: none;
table-layout: fixed; position: relative; overflow: hidden;
```

**表头**
```css
color: #000; font-size: 14px; font-weight: 500;
background: #fff; user-select: none;
border-bottom: 1px solid #ebeef5;
.cell { padding: 0 10px; vertical-align: middle; }
.is-sortable { cursor: pointer; }
```

**行**
```css
tr { background: #fff; }
td.el-table__cell { border-bottom: 1px solid #ebeef5; }
tr:hover > td { background: #f8f9fa; }   /* 或 #f5f7fa */
.table-cell > div { text-overflow: ellipsis; white-space: nowrap; overflow: hidden; }
```

**固定列**
```css
.el-table__fixed-right:before { background: #ebeef5; height: 1px; }
.el-table__fixed-right-patch { background: #f8f9fa; border-bottom: 1px solid #e0e0e0; }
```

**vxe-table 补充**
```css
scrollbar-width: thin; scrollbar-color: #c8c8c8 transparent;
.vxe-cell { font-size: 14px; }
.vxe-table--border-line { border: 1px solid #ebebeb; }
```

### 7.3 表单

**输入框（`.el-input` / `.el-input__inner`）**
```css
/* 默认 */
color: #000; background: #fff; border: 1px solid #bbb;
border-radius: 4px; outline: 0; padding: 0 8px;
height: 32px; line-height: 32px; font-size: 14px;
transition: border-color .2s cubic-bezier(.645,.045,.355,1);

/* 次级（次常用） */
border-color: #dcdcdc; height: 32px;

/* hover / focus */
:hover, :focus { border-color: #666; }

/* 禁用 */
.is-disabled .el-input__inner { border-color: #e0e0e0; color: #999; cursor: not-allowed; }
.is-disabled .el-input__inner::placeholder { color: #999; }

/* 占位符 */
::placeholder { color: #999; }

/* 前 / 后缀图标 */
.el-input__prefix, .el-input__suffix { color: #999; right/left: 5px; }
.el-input__icon { width: 25px; line-height: 32px; }
```

**尺寸**

| 尺寸 | 高 | 字号 |
|---|---|---|
| large | — | 14px |
| default | 32px | 14px |
| small | 32px | 13px |
| mini | 28px | 12px |

**输入组（`.el-input-group`）**
```css
/* 左右附加区 */
.el-input-group__append { background: #f7f7f7; padding: 0 20px; }
/* 附加按钮嵌入 */
.el-input-group__append .el-button { margin: -1px -20px; }
/* 右侧附加：左圆角 0 */
.el-input-group--append .el-input__inner { border-top-right-radius: 0; border-bottom-right-radius: 0; }
```

**表单项（`.el-form-item`）**
```css
.el-form-item { margin-bottom: 0; }
.el-form-item__label { color: #000; font-size: 14px; }
.el-form-item__content { display: flex; justify-content: flex-start; flex-wrap: nowrap; }
```

**下拉选择（`.el-select` / `.el-select-dropdown`）**
```css
.el-select-dropdown {
  background: #fff; border: 1px solid #e0e0e0; border-radius: 4px;
  margin: 5px 0; position: absolute;
  box-shadow: 0 3px 6px -4px rgba(0,0,0,.12), 0 6px 16px rgba(0,0,0,.08), 0 9px 28px 8px rgba(0,0,0,.05);
}
.el-select__caret { color: #999; transition: transform .3s; }
.el-select__caret.is-reverse { transform: rotate(180deg); }
.el-select__input { color: #000; background: transparent; border: none; margin-left: 8px; }
```

**单选 / 复选（`.el-radio` / `.el-checkbox`）**
```css
/* Radio 焦点环 */
.el-radio:focus:not(.is-focus):not(:active):not(.is-disabled) .el-radio__inner { box-shadow: 0 0 2px 2px #08f; }
.el-radio { font-size: 14px; cursor: pointer; }
.el-radio-button:focus:not(.is-focus):not(:active):not(.is-disabled) { box-shadow: 0 0 2px 2px #08f; }

/* Checkbox */
.el-checkbox { color: #000; font-size: 14px; font-weight: 500; cursor: pointer; }
.el-checkbox:hover { color: #08f; }
.el-checkbox:hover .el-checkbox__inner { border-color: #08f; }
.el-checkbox__inner { border: 1px solid #bbb; }
.el-checkbox__label { font-size: 12px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }

/* 禁用 */
:disabled + .el-radio-button__inner { color: #999; cursor: not-allowed; background: #f8f9fa; border-color: #bbb; }
:disabled { color: #999; cursor: not-allowed; background: #fff; }
```

**文本域（`.el-textarea__inner`）**
```css
::placeholder { color: #999; }
```

### 7.4 弹窗（`.el-dialog` / `.el-message-box` / `.el-drawer`）

```css
/* 包裹层 */
.el-dialog__wrapper { position: fixed; top:0; bottom:0; left:0; right:0; overflow: auto; }

/* 标题栏 */
.el-dialog__header { box-shadow: 0 20px 30px #f5f5f5; }

/* 主体 */
.el-dialog__body { padding: 10px 16px; min-height: 300px; }

/* 动画 */
@keyframes dialog-fade-in  { 0% { opacity:0; transform: translateY(-20px);} to { opacity:1; transform: translate(0,0);} }
@keyframes dialog-fade-out { 0% { opacity:1; transform: translate(0,0);} to { opacity:0; transform: translateY(-20px);} }

/* 遮罩 */
@keyframes v-modal-in  { 0% { opacity:0; } }
@keyframes v-modal-out { to { opacity:0; } }
/* 遮罩背景：rgba(0,0,0,.5)（标准）；Loading 用 rgba(255,255,255,.9) */

/* 抽屉 */
.el-drawer__wrapper { position: fixed; top:0; bottom:0; left:0; right:0; overflow: hidden; }
```

### 7.5 导航栏

**顶部栏（`.irdms-header` / `.workstation-header`）**
```css
.irdms-header { background: #fff; position: relative; z-index: 1000; }
.irdms-header-bar {
  display: grid; grid-template-columns: 1fr var(--right-width);
  width: 100%; height: 54px; margin: 0 auto; padding: 0 24px;
  align-items: center; box-sizing: border-box;
}
.irdms-header-left  { display: flex; align-items: center; min-width: 0; }
.irdms-header-right { flex: 1; display: flex; justify-content: flex-end; align-items: center; }
.irdms-header-logo  { flex-shrink: 0; }
.irdms-header-status img { width: 16px; height: 16px; cursor: pointer; }  /* 部分 22px */
```

**工作台 Logo**
```css
.workstation-header-logo {
  cursor: pointer; color: #333; font-size: 18px; font-weight: 700;
  text-align: left; letter-spacing: 0; min-width: 100px; margin-right: 68px;
  display: flex; justify-content: flex-start; align-items: center;
}
.workstation-logo { width: 100%; height: 54px; }
```

**菜单（`.el-menu` / `.el-menu-item` / `.el-submenu`）**
```css
.el-menu { background: #fff; margin: 0; padding: 4px 0 0; list-style: none; }
.el-menu-item {
  color: #000; font-size: 14px; cursor: pointer; white-space: nowrap;
  text-overflow: ellipsis; margin: 0 0 4px;
  transition: border-color .3s, background-color .3s, color .3s;
}
.el-menu-item:hover, .el-menu-item:focus { background: #f8f9fa; outline: 0; }
/* 选中（次级强调） */
.el-menu-item.is-active { color: #08f; background: #ecf5ff; }  /* 或 #e6f3ff */

.el-submenu { margin-left: 12px; margin-right: 12px; }
.el-submenu > .el-submenu__title { font-size: 12px; padding-right: 20px; margin-bottom: 0; }
.el-submenu__title i { width: 16px; height: 16px; line-height: 16px; }
.el-submenu__title i.el-submenu__icon-arrow { font-size: 12px; color: #999; }
.el-submenu__icon-arrow { transition: transform .3s; }
```

**`:export` 侧边栏 token**
```
menuText: #262626          /* 菜单文字 */
menuActiveText: #08f       /* 菜单激活文字 */
subMenuActiveText: #f4f4f5 /* 子菜单激活文字（深底） */
menuBg: #fff               /* 菜单底 */
menuHover: #eee            /* 菜单 hover */
subMenuBg: #1f2d3d         /* 子菜单底（深色，旧） */
subMenuHover: #eee         /* 子菜单 hover */
sideBarWidth: 220px
```

**顶部 Tab（`.nav-menu` / `.nav-item`，首页）**
```css
.nav-menu { display: flex; height: 26px; line-height: 26px; overflow: hidden; transition: all .3s; }
.nav-item { cursor: pointer; white-space: nowrap; text-align: center; min-width: 64px; margin: 0 14px; font-size: 16px; transition: opacity .3s; overflow: hidden; }
.nav-text { padding-bottom: 6px; }
.nav-text:hover { color: #08f; }
```

**侧边栏切换（`.sidebar-toggle`）**
```css
z-index: 99; background: #fff; border: 1px solid #e0e0e0; border-radius: 6px;
width: 14px; height: 48px; position: absolute; top: 50%; left: -19px;
transform: translateY(-50%); cursor: pointer;
i { color: #000; font-size: 14px; }
:hover { color: #08f; border-color: #08f; box-shadow: 0 2px 6px rgba(0,136,255,.15); }
```

**侧边栏 header**
```css
.sidebar-header { border-bottom: 1px solid #e4e7ed; padding: 12px 16px; }
.sidebar-title  { color: #303133; font-size: 14px; font-weight: 500; }
```

**Tab 项（业务 Tab，`.tab-item`）**
```css
color: #000; background: #f6f7f9; border-radius: 4px;
height: 36px; margin-right: 8px; padding: 7px 16px 7px 12px; font-size: 14px;
cursor: pointer; display: flex; align-items: center;
.tab-icon { margin-right: 8px; font-size: 16–18px; }
/* 选中 */
.tab-item.is-active { background: #fff; color: #08f; font-weight: 700; }
```

### 7.6 标签 / Tag

```css
.el-tag {
  display: inline-block; border-radius: 4px; font-size: 12px;
  border: 1px solid rgba(0,136,255,.2); white-space: nowrap;
}
.el-tag--small  { height: 24px; padding: 0 8px; line-height: 22px; }
.el-tag--medium { height: 28px; line-height: 26px; }
.el-tag--gray   { color: #666; background: #f5f7fa; border-color: #e0e3ea; }
.el-tag--info   { color: #08f; background: #f2f9ff; border-color: #c9e5ff; }
.el-tag--warning{ color: #f28018; background: #fdf4e9; border-color: #feedd1; }
.el-tag--success{ color: #1caa30; background: #f0fff1; border-color: #d0f2d5; }
```

### 7.7 面包屑（`.el-breadcrumb`）
```css
font-size: 12px; line-height: 1;
.el-breadcrumb__separator { color: #bbb; margin: 0 9px; }
.el-breadcrumb__item .is-link { color: #999; cursor: text; font-size: 12px; transition: color .2s cubic-bezier(.645,.045,.355,1); }
.el-breadcrumb__item .is-link:hover { color: #08f; cursor: pointer; }
.el-breadcrumb__item:last-child .is-link,
.el-breadcrumb__item:last-child .is-link:hover { color: #666; cursor: text; font-weight: 400; }
```

### 7.8 选项卡（`.el-tabs`）
```css
.el-tabs__item {
  color: #666; font-weight: 500; padding: 0 20px; display: inline-block;
  cursor: pointer; vertical-align: bottom;
}
.el-tabs__item.is-active { color: #08f; font-weight: 700; }
.el-tabs__item:hover { color: #08f; cursor: pointer; }
.el-tabs__active-bar {
  background: #08f; height: 2px; transition: transform .3s cubic-bezier(.645,.045,.355,1);
  position: absolute; bottom: 0; left: 0; z-index: 1;
}
.el-tabs__nav-wrap:after { background: #e0e0e0; height: 1px; position: absolute; bottom: 0; }
```

### 7.9 分页（`.el-pagination` / `.el-pager`）
```css
.el-pagination { color: #333; white-space: nowrap; }
.el-pager { padding: 0; font-size: 0; list-style: none; user-select: none; }
.el-pager li {
  min-width: 24px; height: 24px; font-size: 12px; line-height: 22px;
  margin: 0 4px; display: inline-flex; justify-content: center; align-items: center;
  vertical-align: top;
}
.el-pager li.active { color: #08f; border-color: #08f; cursor: default; }
.el-pagination .btn-prev, .el-pagination .btn-next {
  color: #000; background: #fff; border: 1px solid transparent; border-radius: 4px;
  margin: 0 4px; cursor: pointer;
}
.el-pagination .btn-prev .el-icon { font-size: 12px; font-weight: 700; display: block; }
.el-pagination button { background: 0 0; padding: 0 6px; }
.el-pagination button:hover { color: #08f; }
.el-pagination button:disabled { color: #999; cursor: not-allowed; background: #fff; }
```

### 7.10 卡片（`.el-card` / 首页卡片）
```css
.el-card {
  color: #000; background: #fff; border: 1px solid #ebeef5;
  transition: all .3s; overflow: hidden;
}
.el-card.is-always-shadow { box-shadow: 0 3px 6px -4px rgba(0,0,0,.12), 0 6px 16px rgba(0,0,0,.08), 0 9px 28px 8px rgba(0,0,0,.05); }
.el-card__body { padding: 16px 12px 12px; }

/* 首页卡片 */
.home-card-box {
  background: #fff; border-radius: 12px; min-width: 240px; padding: 20px;
  box-shadow: 0 4px 7px 4px rgba(0,0,0,.02), 0 2px 5px rgba(0,0,0,.04), 0 -1px 3px -2px rgba(0,0,0,.02);
}
.card-title { font-weight: 600; line-height: 22px; }
.card-des { background: #f5f7fa; border-radius: 4px; margin: 12px 0; padding: 12px; }
.card-file { border-radius: 8px; padding: 10px 16px 10px 22px; font-size: 14px; line-height: 18px; }
```

### 7.11 折叠面板（`.el-collapse`）
```css
.el-collapse-item__header {
  color: #333; font-size: 14px; font-weight: 600; line-height: 48px; height: 48px;
  background: #fff; cursor: pointer; display: flex; align-items: center;
  transition: border-bottom-color .3s; outline: 0;
}
.el-collapse-item__header.focusing:focus:not(:hover) { color: #08f; }
.el-collapse-item__header.is-active { border-bottom-color: transparent; }
.el-collapse-item__arrow { margin-right: 8px; font-weight: 300; transition: transform .3s; }
.el-collapse-item__arrow.is-active { transform: rotate(90deg); }
```

### 7.12 树（`.el-tree`）
```css
.el-tree { color: #000; cursor: default; background: #fff; }
.el-tree__drop-indicator { background: #08f; height: 1px; position: absolute; left: 0; right: 0; }
.el-tree-node { white-space: nowrap; outline: 0; }
.el-tree-node__content { cursor: pointer; align-items: center; display: flex; height: 38px; }
.el-tree-node__content:hover { background: #f8f9fa; }
.el-tree-node:focus > .el-tree-node__content { background: #f5f7fa; }
.el-tree-node.is-current > .el-tree-node__content { color: #08f; background: #f2f9ff; font-weight: 700; }
.el-tree-node__expand-icon { color: #c0c4cc; font-size: 14px; padding: 6px; transition: transform .3s ease-in-out; }
```

### 7.13 空状态 / 加载
```css
.el-empty { display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; }
.el-empty__image { width: 160px; }
.el-loading-mask { background: rgba(255,255,255,.9); z-index: 2000; transition: opacity .3s; }
```

### 7.14 Badge
```css
.el-badge__content {
  color: #fff; background: #e0363b; border: 1px solid #fff; border-radius: 10px;
  height: 18px; padding: 0 6px; font-size: 12px; line-height: 18px;
}
.el-badge__content.is-fixed { position: absolute; top: 0; right: 10px; transform: translateY(-50%) translate(100%); }
```

### 7.15 提示 / Popover / Tooltip
```css
.el-popover {
  color: #333; background: #fff; border: 1px solid #ebeef5; border-radius: 4px;
  min-width: 150px; padding: 12px 16px; font-size: 14px; line-height: 1.4;
  box-shadow: 0 3px 6px -4px rgba(0,0,0,.12), 0 6px 16px rgba(0,0,0,.08), 0 9px 28px 8px rgba(0,0,0,.05);
  z-index: 2000;
}
.el-tooltip__popper { border-radius: 4px; min-width: 10px; padding: 10px; font-size: 12px; }
.el-tooltip__popper.is-light { background: #fff; border: 1px solid #e0e0e0; box-shadow: 0 3px 6px -4px rgba(0,0,0,.12), 0 6px 16px rgba(0,0,0,.08), 0 9px 28px 8px rgba(0,0,0,.05); }
```

### 7.16 下拉菜单（`.el-dropdown`）
```css
.el-dropdown { color: #333; font-size: 14px; display: inline-block; position: relative; }
.el-dropdown-menu {
  background: #fff; border: 1px solid #ebeef5; border-radius: 4px;
  margin: 5px 0; position: absolute; top: 0; left: 0; z-index: 10;
  box-shadow: 0 3px 6px -4px rgba(0,0,0,.12), 0 6px 16px rgba(0,0,0,.08), 0 9px 28px 8px rgba(0,0,0,.05);
}
.el-dropdown-menu--medium { padding: 6px 0; }
.el-dropdown-menu--small  { padding: 6px 0; }
.el-dropdown-menu--mini   { padding: 3px 0; }
```

### 7.17 链接
```css
a { color: #08f; text-decoration: none; outline: 0; }
a:hover { color: #3194ff; }
a:active { color: #1275e0; }
```

### 7.18 滚动条
```css
::-webkit-scrollbar { width: 12px; height: 10px; }
::-webkit-scrollbar-track-piece { background: #f0f0f0; }
::-webkit-scrollbar-thumb { background: #c8c8c8; border-radius: 20px; }
::-webkit-scrollbar-thumb:hover { background: #b4b4b4; }
::-webkit-scrollbar-corner { background: #c8c8c8; }

/* 输入内部 */
.el-input::-webkit-scrollbar { width: 6px; z-index: 11; }
.el-input::-webkit-scrollbar-thumb { background: #b4bccc; border-radius: 5px; width: 6px; }
.el-input::-webkit-scrollbar-track { background: #fff; }

/* 下拉 / 级联 / vxe */
::-webkit-scrollbar { width: 8px; height: 8px; }
::-webkit-scrollbar-thumb { background: #e0e0e0; border-radius: 4px; }
::-webkit-scrollbar-thumb:hover { background: #b4b4b4; }
::-webkit-scrollbar-track { background: 0 0; border-radius: 4px; }

/* vxe 现代 */
.vxe-table { scrollbar-width: thin; scrollbar-color: #c8c8c8 transparent; }
```

### 7.19 首页搜索条（`.search-bar`）
```css
backdrop-filter: blur(40px);
background: rgba(255,255,255,.7);
border: 2px solid rgba(255,255,255,.65);
border-radius: 12px;
width: 730px; height: 56px;
margin: 0 auto; padding: 8px;
display: flex; align-items: center;
box-shadow: 8px 10px 20px rgba(36,107,201,.15);
```

### 7.20 Banner 箭头（`.banner-arrow`）
```css
backdrop-filter: blur(54px);
background: rgba(255,255,255,.6);
border: 1px solid #fff;
border-radius: 100px;
width: 28px; height: 28px;
display: flex; justify-content: center; align-items: center;
position: absolute; top: 96px;
box-shadow: 0 4px 16px rgba(36,107,201,.15);
cursor: pointer; z-index: 2;
img { width: 16px; height: 16px; }
```

---

## 8. 交互状态（Hover / Active / Focus / Disabled）

### 8.1 通用状态色

| 状态 | 文字 | 背景 | 边框 | 阴影 |
|---|---|---|---|---|
| Default | `#000` / `#333` / `#666` | `#fff` | `#ebeef5` / `#bbb` | 无 |
| Hover | `#08f` | `#f8f9fa` / `#ecf5ff` | `#08f` | `0 0 2px 2px #08f`（焦点） |
| Active / Focus | `#08f` / `#0078e0` | `#ecf5ff` / `#f2f9ff` | `#08f` | `0 0 2px 2px #08f` |
| Selected | `#08f` + `font-weight: 700` | `#f2f9ff` / `#e6f3ff` / `#ecf5ff` | `#c9e5ff` | — |
| Disabled | `#999` / `#c0c4cc` | `#f8f9fa` / `#fff` | `#e0e0e0` / `#bbb` | 无，`cursor: not-allowed` |

### 8.2 组件级状态

**按钮**
- hover：`color #08f; border-color #08f`；primary：`bg #1f96ff`
- active：primary `bg #0078e0`；default `color/border #08f`
- disabled：`color #999; bg #fff; border #e0e0e0; cursor: not-allowed`

**输入**
- hover / focus：`border-color #666`
- 选中（Radio / Checkbox）：`box-shadow: 0 0 2px 2px #08f`
- disabled：`border #e0e0e0; color #999; cursor: not-allowed`

**菜单**
- hover：`background #f8f9fa`
- active：`color #08f; background #ecf5ff`

**Tab**
- hover：`color #08f`
- active：`color #08f; font-weight: 700`；底部 2px `#08f` 滑条

**表格行**
- hover：`background #f8f9fa`（或 `#f5f7fa`）

**树节点**
- hover：`background #f8f9fa`
- 当前：`color #08f; background #f2f9ff; font-weight: 700`

**面包屑**
- 链接 hover：`color #08f; cursor: pointer`
- 当前：`color #666; cursor: text`

**分页**
- 当前页：`color #08f; border-color #08f`
- 按钮 hover：`color #08f`
- disabled：`color #999; cursor: not-allowed`

**下拉 / Popover**
- 选中项：`background #f2f9ff; color #08f`
- hover 项：`background #f5f7fa`

**星标**
- hover：`color #e6a23c; transform: scale(1.2); transition: all 0.1s`

**侧边栏切换**
- hover：`color #08f; border-color #08f; box-shadow: 0 2px 6px rgba(0,136,255,.15)`

---

## 9. 动效

| 场景 | 值 |
|---|---|
| 通用 transition | `all .3s`（51 处） |
| 边框 | `border-color .2s cubic-bezier(.645,.045,.355,1)` |
| 按钮 | `all .1s` |
| 通用缓动 | `cubic-bezier(.4,0,.2,1)` |
| 弹性 | `cubic-bezier(.12,.4,.29,1.46)` |
| 展开 / 收起 | `transform .3s` / `transform .1s cubic-bezier(.12,.4,.29,1.46) .1s` |
| 颜色 | `color .15s cubic-bezier(.4,0,.2,1)` |
| 高度 | `height .2s ease` |
| Tab 滑条 | `transform .3s cubic-bezier(.645,.045,.355,1)` |
| 树展开图标 | `transform .3s ease-in-out` |
| 星标 hover | `all 0.1s` |
| 弹窗淡入 | `dialog-fade-in 0.3s ease-out`（opacity 0→1 + translateY -20→0） |
| 弹窗淡出 | `dialog-fade-out 0.3s ease-in` |
| 遮罩淡入 / 淡出 | `v-modal-in/out 0.3s` |
| 抽屉 | `el-drawer-fade-in`（opacity 0→1） |
| Loading | `opacity .3s` |

---

## 10. 图标

| 族 | 字体 | 说明 |
|---|---|---|
| `element-icons` | `element-icons`（base64 woff） | Element 内置图标 |
| `hi-icons` | `hi-icons`（项目自定义） | 业务图标（`hi-icon-search`、`hi-icon-message`、`hi-icon-date` 等） |
| `iconfont` | `iconfont` | 项目图标字体 |
| `vxeiconfont` | `vxeiconfont` | vxe-table 配套 |
| SVG `<symbol>` | — | 工作流、成果物等使用 inline SVG（如 `yunsuanfu_jia@irdms3`） |

**图标通用**
```css
[class^="el-icon-"], [class*=" el-icon-"] {
  -webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale;
  font-variant: normal; speak: none; text-transform: none; vertical-align: baseline;
  font-style: normal; font-weight: 400; line-height: 1; display: inline-block;
}
```

---

## 11. 可访问性与重置

```css
* { box-sizing: border-box; }
a, a:focus, a:active { outline: none; }
div:focus { outline: none; }
input:focus { outline-offset: 0; }
input::-ms-clear, input::-ms-reveal, input::-o-clear { display: none; }
input { -moz-appearance: none; -ms-appearance: none; }
```

---

## 12. 使用原则（仅视觉层面，不改业务）

1. **主色优先**：任何可交互元素 hover / focus / active 使用 `#08f` 系列。
2. **中性灰阶**：文字 `#000 → #333 → #666 → #999`；边框 `#ebeef5 → #e0e0e0 → #dcdcdc → #bbb`；底 `#fff → #f8f9fa → #f5f7fa → #f6f7f9 → #f0f1f2`。
3. **圆角统一**：4px 默认；卡片 8–12px；圆形 50%；输入组左 4 右 0。
4. **阴影分级**：轻（下拉 / Popover）/ 中（弹窗）/ 重（模态）；禁用状态无阴影。
5. **字号克制**：12 / 14 / 16 / 18 / 20–24；正文 14，标题 16–20，Banner 22–24。
6. **动效克制**：0.1s（按钮）/ 0.2s（边框）/ 0.3s（通用）；缓动优先 `cubic-bezier(.4,0,.2,1)` 或 `cubic-bezier(.645,.045,.355,1)`。
7. **禁用态**：`color #999; bg #f8f9fa; border #e0e0e0; cursor: not-allowed`，且移除阴影。
8. **焦点环**：可聚焦控件统一 `box-shadow: 0 0 2px 2px #08f`（Radio / Checkbox / 输入 focus）。
9. **行高**：正文 22 / 24 / 28 / 32；标题 26 / 32 / 40。
10. **信息架构**：字段、列、卡片布局保持原样，仅调整颜色 / 字号 / 间距 / 圆角 / 阴影 / 动效。

---

## 13. 文件结构

```
UI-DESIGN.md            ← 本文件
all_styles.css          ← 14 个 HTML 合并后的完整 CSS（2.1 MB）
extracted/              ← 每个 HTML 抽取的原始 CSS（00_物料数字主线.css … 13_IRDMS3.0首页.css）
home_styles.css         ← 首页单独抽取
```
