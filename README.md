# 详情页规范

> **定位**：声明式约束，确保 AI 生成的详情页符合项目规范。

## 1. 页面形态选择

| 形态 | 适用 | 结构 |
|------|------|------|
| **头部信息条 + 分区 Tab**（默认） | 单据详情、跟踪单，分区 ≤5 个 | 头部 + el-tabs + 分区组件 |
| 左导航 + 子路由 + keep-alive | 分区多、单区内容重（表格/图表成页） | 左侧导航 + 右侧子路由 |

## 2. 文件结构

```
src/views/{module}/detail/
├── index.vue               # 头部 + 分区导航
├── components/
│   ├── base-info.vue       # 基础信息分区（查看/编辑双态）
│   ├── detail-section.vue  # 其他分区
│   └── history-dialog.vue  # 历史记录弹窗
└── api/index.js            # 详情/保存/历史接口
```

## 3. 头部信息条

- 标题（页面名称 + 单号）
- 状态 `el-tag`（状态→type 映射放 computed map，**禁散落三元**）
- 元信息（创建人 / 创建时间 / 最后修改人 / 最后修改时间）
- 操作按钮区（编辑 / 删除 / 打印 / 导出等）

```javascript
// 状态→type 映射（computed map，禁散落三元）
const statusTypeMap = {
  'DRAFT': 'info',
  'APPROVING': 'warning',
  'APPROVED': 'success',
  'REJECTED': 'danger'
}
const statusType = computed(() => statusTypeMap[detailData.value.status] || 'info')
```

## 4. 查看/编辑双态

- 🔴 分区组件内 `isEdit` 切换：
  - **查看态**：渲染文本（`|| '--'` 兜底），不用表单控件
  - **编辑态**：渲染表单控件
- 提交走 `validate().catch(() => false)`（element-ui 校验失败是 reject）
- 成功后退出编辑态并刷新详情

```javascript
// 查看态
<span>{{ detailData.name || '--' }}</span>

// 编辑态
<el-input v-model="formData.name" :disabled="!isEdit" />
```

## 5. 分区组件

- 每个分区独立组件（`base-info.vue` / `detail-section.vue`）
- 分区标题 + 内容区（表单/表格/图表）
- 分区内可编辑时，标题右侧显示"编辑"按钮
- 编辑态提交后刷新整个详情页数据

## 6. 历史记录弹窗

- `el-dialog` 六件套（见 component-dialog.md）
- 内嵌 `u-base-table`（列配置 `label` / `value` / `'min-width'` 连字符）
- 分页器：操作人 / 操作时间 / 操作内容 / 前后值对比
- 数据为 0 时分页器自动隐藏

## 7. 路由

```javascript
{
  path: '/{module}/detail/:id',
  component: () => import('@/views/{module}/detail/index.vue'),
  meta: { title: '详情' }
}
```

- 进入详情页时根据 `:id` 请求数据
- 返回列表时刷新列表（`onActivated` 或 `watch $route`）

## 8. 按钮权限

- 操作按钮默认全部渲染
- 页面属权限体系时用 `$auth`（全局 mixin mapState 'pub' 注入）
- 生成前确认权限粒度（页面级 / 按钮级）

## 9. 移动端详情页

- 顶部导航栏 50px（红底白字），`padding-top: 50px`
- 分区用卡片堆叠（不用 Tab），间距 12px
- 底部操作栏固定（编辑/删除/返回）
- 状态色：`--status-doing-dot` 必须是红 `#F02C38`（PC 是蓝）
# 弹窗（Dialog/Modal）规范

> **定位**：声明式约束，确保 AI 生成的弹窗组件符合项目规范。

## 1. el-dialog 六件套（PC 端，缺一不可）

```html
<el-dialog
  :visible.sync="dialogVisible"          <!-- 1. visible.sync 绑定计算属性（完整 getter/setter） -->
  :title="$t('module.title') || '标题'"
  :close-on-click-modal="false"          <!-- 2. 禁止点击遮罩关闭 -->
  append-to-body                          <!-- 3. 挂载到 body（避免被父容器 overflow 裁切） -->
  destroy-on-close                        <!-- 4. 关闭时销毁（避免状态残留） -->
  :width="650"                            <!-- 5. 明确宽度（form 650px / table 800px） -->
  :class="{'movable': true}"             <!-- 6. 可拖拽（movable） -->
  @closed="handleClosed"                  <!-- 关闭后重置数据（不碰 refs，子组件已销毁） -->
>
```

> ⚠️ `destroy-on-close` + `@closed` 触发时子组件已销毁，`formRef.value` 为 null——`@closed` 只重置数据，不碰 refs。

## 2. 两种模式

### 2.1 form 模式（新增/编辑/详情查看）

- 宽度：650px
- `destroy-on-close` / `movable` / `reset-position-on-closed`
- 回显经 `formData` prop，重置经 `initialValues` prop（关闭自动重置）
- `type="VIEW"` 进入查看模式：表单项全禁用、footer 不显示
- 提交防抖（按钮 loading 态）

### 2.2 table 模式（单选/复选/树形数据选择）

- 宽度：800px
- `selectType`（none / single / checkbox）
- `treeMode` 树形
- `showSearch` 搜索
- `tableData` 外部数据源（传入则前端过滤、分页器自动隐藏）
- 单选 `@radio-change`；复选 `@checkbox-change` / `@checkbox-all`
- footer：分页器居左（`.footer-left`）、确定/取消居右（`.footer-right`）

## 3. footer 按钮规范

- 🔴 **确定在左，取消在右**（与 Western 惯例相反，项目统一）
- 两字按钮加 `auto-insert-space`（如"确定""取消"），`type="text"` 除外
- 🔴 删除按钮禁 `type="danger"`（视觉过重），用文字按钮或普通按钮
- 文字按钮用 `<el-button type="text">`

## 4. 响应码与防抖

```javascript
const SUCCESS_CODES = ['200', '0', '000000']
const isSuccess = (res) => SUCCESS_CODES.includes(res.code)

// 提交防抖
const submitLoading = ref(false)
const handleSubmit = async () => {
  if (submitLoading.value) return
  submitLoading.value = true
  try {
    const res = await api.save(formData)
    if (isSuccess(res)) {
      $message.success('保存成功')
      emit('confirm')
      dialogVisible.value = false
    }
  } finally {
    submitLoading.value = false
  }
}
```

## 5. 父页面接线（生成弹窗后必须同时给出）

```html
<!-- form 模式 -->
<EditDialog
  :visible.sync="dialogVisible"
  :formData="currentRow"
  :type="dialogType"
  @confirm="handleSubmit"
  @refresh="getData"
/>

<!-- table 模式（选择弹窗） -->
<SelectDialog
  :visible.sync="selectVisible"
  :selectedData="selectedList"
  :columns="selectColumns"
  @confirm="handleSelectConfirm"
/>
```

```javascript
const dialogVisible = ref(false)
const dialogType = ref('ADD')   // ADD / EDIT / VIEW
const currentRow = ref({})

const openAdd = () => { dialogType.value = 'ADD'; currentRow.value = {}; dialogVisible.value = true }
const openEdit = (row) => { dialogType.value = 'EDIT'; currentRow.value = { ...row }; dialogVisible.value = true }
```

## 6. 移动端弹窗

- 移动端用 `@hm/ui`（Vant 2）的 `Popup` / `Dialog`，**不用 el-dialog**
- 底部弹出（`position="bottom"`）为主，居中为辅
- 宽度 100% 或 90%，圆角 `--radius-lg`(12px)
- 关闭方式：点击遮罩（`close-on-popstate`）或关闭按钮
# 表单规范

> **定位**：声明式约束，确保 AI 生成的表单符合项目规范。

## 1. 表单布局

### PC 端（el-form）

- 标签位置：`label-position="top"`（标签在上）为主，复杂表单用 `label-position="left"`（标签在左，宽度 100~120px）
- 列数：单列为主，多字段（>6）用两列（`el-row` + `el-col :span="12"`）
- 间距：`label-width` 统一，行间距 24px（`@spacing-xl`）
- 🔴 必填项标 `*`（`required` prop），选填项不标

### 移动端（van-form）

- 标签在上（`label-align="left"`），单列
- 行间距 12px（`--spacing-md`）
- 底部操作栏固定（提交/取消），内容区留底 padding

## 2. 字段规范

### 2.1 字段类型映射

| 字段类型 | PC 组件 | 移动端组件 |
|---|---|---|
| 文本输入 | `el-input` | `van-field` |
| 多行文本 | `el-input type="textarea"` | `van-field type="textarea"` |
| 数字 | `el-input type="number"` | `van-field type="digit"` |
| 下拉选择 | `el-select` / `hi-dict-select` | `van-dropdown-menu` / 字典选择 |
| 日期 | `el-date-picker` | `van-date-picker` |
| 日期范围 | `el-date-picker type="daterange"` | 双 `van-date-picker` |
| 人员选择 | `hi-person-select` | 人员选择弹窗 |
| 部门选择 | `hi-dept-select` | 部门选择弹窗 |
| 附件上传 | `hi-upload-plus` | `van-uploader` |
| 开关 | `el-switch` | `van-switch` |
| 单选 | `el-radio-group` | `van-radio-group` |
| 多选 | `el-checkbox-group` | `van-checkbox-group` |
| 级联 | `el-cascader` | 级联选择弹窗 |
| 树形选择 | `el-tree-select` / `vxe-grid` 树形 | 树形选择弹窗 |

### 2.2 字段校验

- 🔴 必填项必须有校验规则（`required: true, message: '必填'`）
- 校验时机：`blur` 失焦校验 + 提交时全量校验
- 错误提示：字段下方红色文字（组件库默认），不用 Toast
- 查看态（`type="VIEW"`）：表单项全禁用，校验不触发

### 2.3 字段回显与重置

- 回显：经 `formData` prop 传入，`onMounted` 或 `watch` 赋值
- 重置：关闭弹窗时重置（`@closed` 或 `@close`），不用 `resetFields`（会清空手动修改）
- 编辑态：`{ ...row }` 浅拷贝，不直接引用（避免污染原数据）

## 3. 表单提交

```javascript
const formRef = ref()
const submitLoading = ref(false)

const handleSubmit = async () => {
  // 1. 校验
  try {
    await formRef.value.validate()
  } catch {
    return  // element-ui 校验失败是 reject，不能落进接口异常 catch
  }

  // 2. 防抖
  if (submitLoading.value) return
  submitLoading.value = true

  try {
    const res = await api.save(formData)
    if (['200', '0', '000000'].includes(res.code)) {
      $message.success('保存成功')
      emit('confirm')
      dialogVisible.value = false
    } else {
      $message.error(res.message || '保存失败')
    }
  } catch (e) {
    $message.error('网络异常，请重试')
  } finally {
    submitLoading.value = false
  }
}
```

> ⚠️ element-ui 的 `validate()` 校验失败是 **reject**，必须单独 catch，不能落进接口异常的 catch。

## 4. 查看/编辑双态（详情页分区组件）

- 🔴 分区组件内 `isEdit` 切换：
  - 查看态：渲染文本（`|| '--'` 兜底），不用表单控件
  - 编辑态：渲染表单控件
- 提交走 `validate().catch(() => false)`
- 成功后退出编辑态并刷新详情

## 5. 移动端表单特殊约束

- 🔴 勿用 `$message` / `$confirm`（未挂载 TypeError），用 `Toast` / `Dialog`
- 请求走 `@/utils/http`（内置超时/网络错误处理）
- 键盘弹出时注意底部操作栏被遮挡（`adjust-position`）
- 数字输入用 `type="digit"`（带小数点），`type="number"` 纯整数

## 6. 搜索表单（列表页高级搜索）

- 默认收起，显示 3~4 个高频字段 + "展开/收起"
- 展开后显示全部字段（两列布局）
- 查询/重置按钮居右
- 字段值变更不自动查询（点"查询"才请求）
- `fieldTransform` 方法：将表单值转为接口参数（日期范围拆分、人员 ID 提取等）
# 表格规范

> **定位**：声明式约束，确保 AI 生成的数据表格符合项目规范。

## 1. 组件选型

| 场景 | 组件 | 说明 |
|---|---|---|
| 基础展示 | `el-table` | 简单列表，无编辑 |
| 配置式表格（推荐） | `u-base-table` | 列配置驱动，带分页/导出/左导航 |
| 复杂可编辑 | `vxe-grid` | 行内编辑、树形、大数据量 |
| 移动端 | `van-list` + 自定义行 | 无 vxe，用 van 组件 |

## 2. 列配置

### 2.1 u-base-table（列配置驱动）

```javascript
// 列配置字段名
const columns = [
  { label: '流程号', value: 'processNo', 'min-width': 120 },
  { label: '项目名称', value: 'projectName', 'min-width': 200 },
  { label: '状态', value: 'status', width: 100, type: 'tag' },
  { label: '操作', value: 'action', width: 150, fixed: 'right' }
]
```

> ⚠️ `u-base-table` 用 `label`（列头）+ `value`（字段 key）+ `min-width`（连字符，`minWidth` 不生效）

### 2.2 vxe-grid（列配置驱动）

```javascript
// 列配置字段名
const columns = [
  { field: 'processNo', title: '流程号', minWidth: 120 },
  { field: 'projectName', title: '项目名称', minWidth: 200 },
  { field: 'status', title: '状态', width: 100, slots: { default: 'status' } }
]
```

> ⚠️ `vxe-grid` 用 `title`（列头）+ `field`（字段 key）。**两个组件命名勿混用**。

### 2.3 通用列规则

- 🔴 序号列：`type="index"`，宽度 60px
- 操作列：`fixed="right"`，宽度 150~200px，文字按钮（`type="text"`）
- 状态列：用 `el-tag` / `hi-dict-tag`，颜色走状态色 token
- 日期列：格式化 `YYYY-MM-DD` 或 `YYYY-MM-DD HH:mm`
- 长文本列：`min-width` + `show-overflow-tooltip`（悬浮显示全文）
- 列头排序：`sortable` + 后端排序（`sort-change` 事件）

## 3. 分页

- 🔴 数据为 0 时分页器自动隐藏（`v-if="total > 0"`）
- 页大小：默认 20，可选 10/20/50/100
- 分页器位置：表格下方右对齐
- 移动端：页大小 30（`van-list` 加载更多）

## 4. 表格高度

- 🔴 用 `TableHeightMixin` / `$tableHeight` 自动计算，禁写死 `height`
- 公式：`window.innerHeight - 导航栏(50) - 面包屑(40) - 搜索区 - 分页器(50) - 页间距`
- 移动端：`flex: 1` 撑满剩余高度

## 5. 操作列

- 文字按钮（`<el-button type="text">`），不用实心按钮
- 操作顺序：查看 / 编辑 / 删除
- 🔴 删除按钮禁 `type="danger"`，用普通文字按钮
- 删除二次确认：`$confirm('确认删除？', '提示', { type: 'warning' })`
- 权限：操作按钮默认全部渲染，权限体系页面用 `$auth` 控制

## 6. 高级搜索（列表页）

- 默认收起，显示 3~4 个高频字段
- 展开/收起切换（`v-if` 控制隐藏字段）
- 查询/重置按钮居右
- `fieldTransform` 方法：表单值 → 接口参数
- 搜索字段类型：字典多选 / 日期范围 / 人员选择 / 文本输入 / 下拉

## 7. 左侧导航（列表页特有）

- 来自 Vuex store 的 `belongTo` 配置
- 列配置、筛选器均由后端按 `belongTo` 下发
- 🔴 `belongTo` 必须在菜单/视图配置侧注册，否则表格无列、导航为空
- 生成时主动说明此依赖，值不确定先问，**禁止臆造**

## 8. 移动端列表

- `pull-refresh-list`（`van-pull-refresh` + `van-list`）
- 上拉加载更多，下拉刷新
- 页大小 30
- 行高 60~80px，左图右文布局
- 点击行进入详情，不用行内操作按钮
# 设计 Token 规范（可复用于任意 AI 工具）

> **定位**：声明式约束，供 AI 生成 UI 代码时遵守。
> **适用范围**：新增/本次改动代码，存量不追溯。
> **使用方式**：作为 system prompt 片段、`.cursorrules`、`.windsurfrules`、Copilot instructions 等注入。

## 1. 色彩体系（三层模型）

### 1.1 三层分离（事实源唯一）

| 层 | 内容 | 业务代码可引用 |
|---|---|---|
| T1 Primitive（原语） | 纯数值，如 `@blue-500`、`#333333` | ❌ 禁止 |
| T2 Semantic（语义） | 按用途命名，如 `@text-secondary`、`@brand-color` | ✅ 唯一入口 |
| T3 Component（组件） | 按组件命名，如 `@tag-info-bg` | ✅ 仅组件内部 |

**🔴 硬约束**：
- 业务代码只引用 T2/T3，**禁止裸 hex / rgb() / rgba()**
- T3 只能引用 T2（否则主题切换漏改）
- 主题切换只改 T2 层的映射

### 1.2 色彩克制原则

- 🔴 品牌主色 ≤ 1 个
- 功能色固定 4 类：`success` / `warning` / `error` / `info`，**不新增第 5 类**
- 每类功能色固定 4 个变体：`-color` / `-bg` / `-border` / `-text-strong`
- 灰阶单调递增（数值越大越深），相邻档明度差 ≥ 3%
- 🔴 语义色缺 hover/disabled/bg 变体 → 先补 token 定义，不裸写野生值

### 1.3 跨端双品牌（若同时有 PC + 移动端）

🔴 双端是**独立品牌层**，token 机制、主色、功能色值全部不同：

| 维度 | PC 端 | 移动端 |
|---|---|---|
| 主色 | 品牌蓝 `#0088FF`（Less 变量 `@brand-color`） | 品牌红 `#F02C38`（CSS 变量 `--primary-color`） |
| 成功色 | `#449F2D` | `#07C160` |
| 警告色 | `#F5A92B` | `#F9A315` |
| 错误色 | `#E0363B` | `#F02C38` |
| 变量机制 | Less `@*`（全局 `variable.less`） | CSS 变量 `var(--*)`（`reset.less` 的 `:root`） |

🔴 跨端混用 = 直接错误：
- 移动端禁引 PC 功能色（语义同名值不同，视觉断层）
- PC 端禁 `var(--*)`（PC 无 CSS 变量事实源）

### 1.4 状态色（业务状态，独立于品牌色与功能色）

业务状态（未开始/进行中/审批中/已完成/已延期）是第三套色板，每态 3 值：

```
@status-{state}-dot / -text / -bg
```

- 🔴 同一状态全系统同色，禁止在不同模块换色
- 🔴 借功能色语义必须显式映射进 token
- 移动端若 `:root` 无 `--status-*`，**先补定义**，不裸写

### 1.5 标签色组（Tag/Badge）

每类（gray/info/warning/success/danger）需 `-bg` / `-border` / `-text` 三值，**禁止硬编码在全局样式文件**。

## 2. 排版规范

### 2.1 字号刻度

| 约束 | 规则 |
|---|---|
| 🔴 档位 | **≤ 9 档**，相邻差 1~2px |
| 刻度外字号 | 不得随手写，须先补 token 或走裁决 |
| 行高 | 同一 token 只能一种单位（全比例或全 px），**禁止混用** |
| 字重 | 🔴 **只允许 400 / 500 / 600 / 700**，禁 `550` / `650`（浏览器按最近标准值渲染，纯噪音） |

### 2.2 PC 端字号参考（6 档，基数 4px）

| token | 值 | 用途 |
|---|---|---|
| `@font-size-xs` | 12px | 辅助信息、时间戳、表格单元格（最高频） |
| `@font-size-sm` | 14px | 正文、表单标签 |
| `@font-size-md` | 16px | 小标题、强调正文 |
| `@font-size-lg` | 18px | 二级标题 |
| `@font-size-xl` | 20px | 一级标题 |
| `@font-size-xxl` | 22px | 页面标题 |

> 13px / 15px 无 token → 新代码用 12/14/16（缺口口径）

### 2.3 移动端字号（T0-T8，九档）

| 等级 | 字号 | 行高 | 字重 | 用途 |
|---|---|---|---|---|
| T0 | 22px | 32px | **加粗** | 特大标题 |
| T1 | 20px | 30px | **加粗** | 内容标题 |
| T2 | 18px | 26px | **加粗** | 一级标题 |
| T3 | 17px | 26px | **加粗** | 二级标题 / 弹窗标题 |
| T4 | 16px | 24px | 加粗/标准 | 三级标题 / **默认正文**（最高频） |
| T5 | 14px | 20px | 加粗/标准 | 四级标题 / 正文辅助 |
| T6 | 13px | 18px | 标准 | 辅助信息 |
| T7 | 12px | 18px | 标准 | 次辅助（时间、Icon 名） |
| T8 | 10px | 14px | 标准 | 最小辅助 |

- 🔴 T0-T2 必须加粗；T6-T8 不得用于主内容
- 🔴 行高写 px 不写比例；同级标题样式必须完全相同

## 3. 间距与栅格

- 🔴 **单一基数**（4px 或 8px）的整数倍，**≤ 7 档**
- 🟡 布局间距用父容器 `gap` / `padding`，不用子元素 `margin`（塌陷/叠加）
- 同级间距一致

### 3.1 PC 端间距参考（6 档，基数 4px）

```
@spacing-xs   4px
@spacing-sm   8px
@spacing-md  12px
@spacing-lg  16px
@spacing-xl  24px
@spacing-xxl 36px（页面级）
```

### 3.2 移动端

- 间距基数 4px，最大 `--spacing-xl`(24px)
- 🔴 `--spacing-xxl`(36px) 新代码禁用
- 单位：写 px，让 `postcss-px-to-viewport`（375 基准）自动换算，**禁自行写 vw**

## 4. 圆角

- 🔴 值必须落在刻度上
- 按容器层级分档：

| 档位 | 值 | 用途 |
|---|---|---|
| 2xs | 2px | 标签、徽标、内联 chip |
| xs | 3px | 小输入、小天条 |
| sm | 4px | 标准容器、下拉、弹窗 |
| md | 8px | 详情卡片、数据概览 |
| lg | 12px | 定制弹窗、营销浮层 |
| btn | 20px | 胶囊按钮 |
| pill | 100px | 完全胶囊 |

> 6px / 5px / 10px 不在刻度 → 收敛到相邻档

## 5. 阴影

- 🔴 按**用途**命名（`-card` / `-popover` / `-panel` / `-sidebar`），不按大小（s1~s4 无引用即废弃）
- 🔴 多段阴影**必须写完整整串**，截断漏段会出硬边
- 🟡 hover 不必然提档，改边框/背景更轻

| token | 值 |
|---|---|
| `@shadow-card` | `0 4px 6px 4px rgba(0,0,0,.02)` |
| `@shadow-card-multi` | 三段完整串，**不可截断** |
| `@shadow-popover` | `0 2px 12px 0 rgba(0,0,0,.1)` |
| `@shadow-panel` | `0 12px 28px 12px rgba(0,0,0,.04)` |
| `@shadow-sidebar` | `0 2px 9px 0 rgba(0,0,0,.07)` |

> 移动端只有 `--shadow-light` 可用，`--shadow-medium` 新代码禁用；需要时先补 `--shadow-card` / `--shadow-popover`

## 6. 遮罩

| 档位 | 值 | 用途 |
|---|---|---|
| `@mask-light` | rgba(0,0,0,.1) | 轻遮罩 |
| `@mask-base` | rgba(0,0,0,.2) | 一般遮罩 |
| `@mask-dialog` | rgba(0,0,0,.4) | 弹窗遮罩 |
| `@mask-strong` | rgba(0,0,0,.6) | 强遮罩 / 图片预览 |

## 7. z-index 分级

🔴 **分级不分值**，禁随手写 999 / 9999 / 999999。

| 变量 | 值 | 用途 |
|---|---|---|
| `@z-base` | 1 | 流内元素 |
| `@z-sticky` | 10 | 吸顶 / 吸底 / 局部浮层 |
| `@z-nav` | 100 | 顶栏、侧栏 |
| `@z-dropdown` | 200 | 下拉、高级搜索浮层 |
| `@z-popper` | 1000 | select / tooltip / 日期面板 |
| `@z-dialog` | 2000 | 弹窗含遮罩 |
| `@z-fullscreen` | 3000 | 图片预览、全屏表格 |
| `@z-toast` | 4000 | 全局提示 |
| **`@z-top`** | **9999** | **兜底上限，禁止超过** |

> 压不住说明前面某层定错了，回改分级表，**不往上报**。

## 8. 聚焦环

- 🔴 用 `box-shadow` 实现（`outline` 在 `overflow: hidden` 内被裁）
- 写法：`box-shadow: 0 0 0 2px fade(@brand-color, 40%)`
- 🔴 `outline: none` 无替代 = 可访问性缺陷

## 9. 图表

- 🔴 色板走 token，禁裸色数组
- 全系统一套 10 色主序列（`@chart-1` ~ `@chart-10`），超 10 系列换图表类型
- 🟡 轴/图例比正文浅（轴轻数据重）；分割线 dashed + 浅灰
- 🔴 加载态用 `v-loading` 罩容器，不用原生 `showLoading()`
- 按需引入：`import * as echarts from 'echarts/core'` + 显式 `echarts.use([...])`，禁全量引入

## 10. 图标

- 🔴 单一图标库，禁混用
- 尺寸落在字号刻度（12/14/16/20/24）
- 颜色走语义 token
- 🟡 与文字基线对齐，不用 margin 凑
- 点击热区 ≥ 32×32（移动 ≥ 44×44）
# 交互与动效规范

> **定位**：声明式约束，确保 AI 生成的交互和动画专业克制。

## 1. 动效原则

### 核心思想：动效是反馈，不是装饰

| 原则 | 说明 |
|---|---|
| 只在有意义处用动效 | 状态变化 / 加载 / 操作反馈 / 页面转场 |
| 时长克制 | 0.2s（微交互）/ 0.3s（标准）/ 0.4s（页面转场） |
| 🔴 禁止装饰性动画泛滥 | 每个元素都有 bounce/scale/rotate 入场动画 |
| 性能优先 | 只动画 `transform` / `opacity`，禁动画 `width` / `height` / `top` / `left` |

## 2. 标准时长（3 档）

| token | 值 | 用途 |
|---|---|---|
| `@transition-fast` | 0.2s | 按钮 hover/active、开关切换、tooltip |
| `@transition-normal` | 0.3s | 弹窗进出、下拉展开、Tab 切换 |
| `@transition-slow` | 0.4s | 页面转场、抽屉滑入 |

- 缓动函数：`ease`（默认）/ `ease-in-out`（对称进出）
- 🔴 禁 `cubic-bezier` 自定义曲线（除非设计稿明确要求）

## 3. 加载动效

| 场景 | 实现 | 说明 |
|---|---|---|
| 按钮提交 | 按钮 loading 态（spinner + 禁用） | 防重复提交 |
| 表格/列表 | `v-loading` 罩容器 | 不用原生 `showLoading()` |
| 页面级 | 骨架屏（结构占位） | 不显示假数据闪烁 |
| 移动端 | `van-loading` / `van-skeleton` | 不用 `$message` |
| 图表 | `v-loading` 罩图表容器 | echarts 自身无 loading |

## 4. 操作反馈

### 4.1 成功/失败提示

| 类型 | PC | 移动端 |
|---|---|---|
| 成功（轻量） | `$message.success('保存成功')` | `Toast('保存成功')` |
| 成功（重要） | `$message.success` + 刷新数据 | `Toast` + 刷新 |
| 失败 | `$message.error(res.message)` | `Toast('操作失败')` |
| 网络错误 | `$message.error('网络异常，请重试')` | `Toast('网络连接异常')` |
| 超时 | `$message.error('请求超时，请重试')` | `Toast('请求超时，请重试')` |
| 二次确认 | `$confirm('确认删除？', '提示', { type: 'warning' })` | `Dialog.confirm` |

- 🔴 移动端勿用 `$message` / `$confirm`（未挂载 TypeError）
- 全部 API try-catch + Toast，🔴 不能静默

### 4.2 微交互

| 元素 | 反馈 |
|---|---|
| 按钮 | hover 变色 / active 加深 / disabled 灰化 |
| 输入框 | focus 聚焦环（`box-shadow`）/ 错误态红边框 |
| Tab | 下划线滑动 / 文字变色 |
| 开关 | 滑块 + 背景色变化（0.2s） |
| 列表项 | hover 背景色（`@bg-hover`）/ 点击波纹（移动端） |

## 5. 页面转场

- PC：路由切换无转场（业务系统不需要），或淡入（0.2s opacity）
- 移动端：`van-transition` 或 keep-alive
- 弹窗：淡入 + 微缩放（0.3s）
- 抽屉：滑入（0.3s）

## 6. 滚动

- 自定义滚动条：用 `variable.less` 末尾的 `.scrollbar()` mixin（8px 宽高、滑块 `@n53`、4px 圆角），勿裸写
- 表格滚动：横向滚动条固定在表格底部
- 移动端：`-webkit-overflow-scrolling: touch`（惯性滚动）

## 7. 焦点管理

- 弹窗打开：焦点移到弹窗内第一个可交互元素
- 弹窗关闭：焦点返回触发按钮
- Tab 顺序：DOM 顺序，不随意 `tabindex`
- 🔴 `outline: none` 必须有 `box-shadow` 替代（可访问性）

## 8. 键盘支持

- 弹窗：`Esc` 关闭（`close-on-press-escape`）
- 表单：`Enter` 提交（搜索表单）/ 切换字段
- 表格：`Enter` 进入编辑（vxe-grid 可编辑列）
- 列表：`↑` `↓` 导航（可选）
# 技术栈硬约束（Vue 2.7）

> **定位**：声明式约束，防止 AI 使用 Vue 3 专属 API 导致编译失败。
> **适用范围**：Vue 2.7 项目（`<script setup>` 语法）。

## 1. 禁用 API（Vue 3 专属，Vue 2.7 不支持）

| 禁用 | 原因 | 替代方案 |
|---|---|---|
| 🔴 `defineOptions` | Vue 3.3+ 才支持 | 组件名走独立 `<script>` 的 `export default { name: 'XxxYyy' }` |
| 🔴 `watchEffect` | 语义与 Vue 2 不同，易踩坑 | 用 `watch` + 明确 source |
| 🔴 `defineModel` | Vue 3.4+ 才支持 | v-model 用 `props.value` + `emit('input')` |
| 🔴 `async setup()` | Vue 2 不支持 async setup | 异步逻辑放 `onMounted` 内调用 |
| 🔴 `useSlots` / `useAttrs`（Composition） | Vue 2 需用 `this.$slots` / `this.$attrs` | 选项式 API 或 `<script setup>` 中用 `getCurrentInstance()` |

## 2. SFC 结构（双 `<script>`）

```vue
<template>
  <div class="xxx-yyy">
    <!-- 模板内容 -->
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue'

const props = defineProps({
  value: { type: String, default: '' }
})
const emit = defineEmits(['input'])

const loading = ref(false)
const formData = reactive({})
const displayText = computed(() => formData.name || '--')

const onChange = (val) => emit('input', val)

onMounted(() => { loadData() })

async function loadData() { /* ... */ }
</script>

<script>
export default { name: 'XxxYyy' }  // 组件名走这里，禁 defineOptions
</script>

<style lang="less" scoped>
/* 样式 */
</style>
```

**要点**：
- 双 `<script>`：setup 放逻辑，普通 script 放 `name`（禁 `defineOptions`）
- v-model 用 `props.value` + `emit('input')`
- 异步在 `onMounted` 内调用
- 路由用 `useRouter()`（Vue 2.7 支持）

## 3. 选项式 API（特定场景）

> 视图列表页（view-list）等**既定风格**用选项式 API，勿改 `<script setup>`。

```javascript
export default {
  name: 'XxxYyy',
  mixins: [TableHeightMixin],
  data() {
    return { loading: false, formData: {} }
  },
  computed: {
    ...mapState('views', ['columns']),
    ...mapGetters('views', ['leftNav'])
  },
  mounted() { this.loadData() },
  methods: {
    async loadData() { /* ... */ }
  }
}
```

## 4. 样式穿透

- 🔴 禁 `>>>`（less 非法语法，必编译失败，毒化全批次画布白屏）
- ✅ 用 `:deep(...)`（less 合法）

```less
/* ❌ 错误 */
.xxx >>> .el-input__inner { color: red; }

/* ✅ 正确 */
.xxx :deep(.el-input__inner) { color: red; }
```

## 5. 组件库按需引入

- echarts：`import * as echarts from 'echarts/core'` + 显式 `echarts.use([...])`，**禁全量引入**
- 组件库：按项目配置（`@hi/ui` 全量 / 按需），跟随项目既有方式
- 🔴 不引入项目未安装的 UI 库（如移动端引入 `element-ui` = 依赖不存在）

## 6. 请求封装

| 端 | 请求封装 | 说明 |
|---|---|---|
| PC | `global-utils/http` | 内置 token / 拦截器 / 错误处理 |
| 移动端 | `@/utils/http` | 内置超时 / 网络错误处理 |

- 🔴 移动端勿用 `global-utils/http`（拦截器不匹配）
- API 前缀常量按包名（见 config-table 的 API 前缀表）
- 接口路径以用户提供为准，**禁止臆造**，未确认前留 TODO 占位

## 7. 全局变量

| 变量 | 说明 |
|---|---|
| `$token` | 用户 token |
| `$deptTree` | 部门树 |
| `$tableHeight` | 表格自动高度 |
| `$t` | i18n 翻译（`$t('key') \|\| '中文'`） |
| `$auth` | 权限（全局 mixin mapState 'pub'） |
| `$message` / `$confirm` | PC 端消息/确认（移动端未挂载） |
# 视觉质量与反模式规范

> **定位**：声明式约束，防止 AI 生成"看起来能跑但不够专业"的 UI。
> **核心思想**：拒绝"AI 味"——紫粉渐变、千篇一律的圆角卡片、过度装饰。

## 1. 反 AI Slop 原则

### 🔴 禁止（AI 生成的典型"廉价感"）

| 反模式 | 说明 |
|---|---|
| 紫粉渐变背景 | `linear-gradient(135deg, #667eea, #764ba2)` 类 AI 默认色 |
| 千篇一律的圆角卡片 + 大阴影 | 所有元素都是 `border-radius: 12px; box-shadow: 0 4px 20px` |
| 过度使用 emoji 代替图标 | 用 📊💰📈 代替真实图标库 |
| 居中 Hero + 3 列 Feature | 千篇一律的 landing page 布局 |
| 无间距节奏 | 所有元素等间距，无层级感 |
| 所有按钮同一颜色 | 主/次/危险按钮无视觉区分 |
| 装饰性动画泛滥 | 每个元素都有 bounce/scale/rotate 入场动画 |
| 文字直接写死中文 | 未走 i18n，无法多语言 |
| 行内 style | `style="color: #333"` 散落在模板中 |
| `!important` | 覆盖组件库默认值，造成样式冲突 |

### ✅ 应该（专业感）

| 原则 | 说明 |
|---|---|
| 层级分明 | 用字号/字重/颜色深浅建立信息层级，不靠装饰 |
| 留白节奏 | 间距有基数（4/8px），块间 > 块内，有呼吸感 |
| 功能色克制 | 状态色只用于状态，不用于装饰 |
| 图标统一 | 单一图标库，尺寸落刻度，颜色走 token |
| 按钮分级 | 主按钮（品牌色）/ 次按钮（边框）/ 文字按钮 / 危险（红色但不用 `type="danger"`） |
| 动效克制 | 只在有意义处用动效（状态变化/加载/反馈），时长 0.2~0.4s |

## 2. 交互元素五态（a11y 硬约束）

🔴 每个可交互元素（button / link / input / tab / radio / checkbox）必须覆盖五态：

| 态 | 实现 | 常见缺陷 |
|---|---|---|
| **default** | 基础样式 | — |
| **hover** | 背景/颜色/边框变化 | 鼠标移入无反馈 |
| **active** | 按下态（比 hover 更深） | 只做了 hover 没做 active |
| **focus** | 聚焦环（`box-shadow` 实现） | 🔴 `outline: none` 无替代 = 可访问性缺陷 |
| **disabled** | 灰化 + 禁交互 | 只改颜色没禁 `pointer-events` |

- 🔴 键盘可聚焦：`tabindex` 正确，`outline: none` 必须有 `box-shadow` 替代
- 🔴 点击热区 ≥ 32×32（PC），≥ 44×44（移动端）
- 危险操作（删除/清空）必须二次确认，不靠红色按钮色单独承担警示

## 3. 空状态 / 加载 / 错误三态

### 3.1 加载态

- 🔴 用组件库的 loading（如 `v-loading` / `van-loading`），禁自旋 CSS 动画
- 表格/列表加载：loading 罩住容器，不用原生 `showLoading()`
- 骨架屏：结构占位，不显示假数据闪烁

### 3.2 空状态

- 🔴 空数据必须有占位提示（图标 + 文案），不能渲染空白表格
- 文案走 i18n：`$t('common.empty') || '暂无数据'`
- 可操作时提供引导按钮（如"去创建"）

### 3.3 错误态

- 🔴 请求失败必须 Toast / Message 提示，**不能静默**
- 移动端网络错误 `Toast('网络连接异常')`、超时 `Toast('请求超时，请重试')`
- 全部 API try-catch + Toast，🔴 移动端勿用 `$message`（未挂载 TypeError）
- 错误信息面向用户，不暴露技术细节（如 `TypeError: Cannot read...`）

## 4. 响应码统一

🔴 后端响应码判断统一写法：

```javascript
// 成功码集合（按项目实际调整）
const SUCCESS_CODES = ['200', '0', '000000']
const isSuccess = (res) => SUCCESS_CODES.includes(res.code)
```

- 表单提交防抖（按钮 loading 态 + 禁用重复提交）
- 删除操作二次确认（`$confirm` / `Dialog.confirm`）

## 5. 样式约束

### 🔴 禁止

- 行内 `style="..."`（模板中直接写）
- `!important`（覆盖组件库默认值）
- 裸 hex 色值（`color: #333`）
- 跨端引用对方端 token
- `>>>` 深度选择器（less 非法语法，必须用 `:deep(...)`）

### ✅ 应该

- 颜色走 token：PC `@*`（Less 变量）/ 移动端 `var(--*)`（CSS 变量）
- 间距/圆角/字号落刻度
- 穿透组件库样式用 `:deep(...)`（less 合法）
- 同类组件用事实众数（项目里 80% 用 `el-dialog` 就全用 `el-dialog`，不混用 `u-base-dialog`）

## 6. 文案与 i18n

- 🔴 所有用户可见文案走 `$t('module.key') || '中文'`（兜底中文）
- 🔴 不发明语言包没有的 key（先查语言包，缺 key 走 i18n-fix 流程）
- 存量裸中文页面保持原风格，不夹带 i18n 改造（渐进式）
- 按钮两字文案加 `auto-insert-space`（如"确定""取消"），`type="text"` 除外

## 7. 布局约束

### 7.1 PC 端

- 导航栏高度 50px，一级导航 40px
- 侧栏宽度 210px
- 页面级间距 36px（`@spacing-xxl`）
- 卡片：圆角 `@radius-sm`(4px)，阴影 `@shadow-card`，内边距 16px

### 7.2 移动端

- 顶部导航栏 50px（红底白字 17px/600），页面 `padding-top: 50px` 避让
- 底部操作栏固定，内容区留底 padding
- 列表页：`pull-refresh-list`（van-pull-refresh + van-list），页大小 30
- 单位：px（postcss 自动转 vw），375 基准

## 8. 组件选型原则

1. **事实众数优先**：项目里占比 >60% 的组件就是规范，新代码跟随
2. **优先级**：global-components/ → packages/*/components/ → UI 库（@hi/ui / @hm/ui）
3. **表格**：推荐 `u-base-table`（配置式）/ `vxe-grid`（复杂可编辑），基础用 `el-table`
4. **人员/部门选择**：`hi-person-select` / `hi-dept-select`（PC），移动端用 Vant 对应组件
5. **字典选择/标签**：`hi-dict-select` / `hi-dict-tag`
6. **附件上传**：`hi-upload-plus`

> ⚠️ 列配置字段名勿混淆：
> - `u-base-table` 用 `label`（列头）+ `value`（字段 key）+ `min-width`（连字符）
> - `vxe-grid` 用 `title`（列头）+ `field`（字段 key）
