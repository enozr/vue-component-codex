# 云平台前端组件规划（中文版）

本文档沉淀云平台 Web 前端的基础组件规划与页面级信息架构（IA），用于统一建设顺序、组件边界与交付验收标准。

## 1) 设计系统基础

### 1.1 设计 Token
- 颜色：品牌色/中性色/语义色（成功/警告/错误/信息）
- 字体：字体族、字号、字重、行高
- 间距：2/4/8/12/16/24/32/48/64
- 圆角：2/4/8/12
- 阴影：层级 1-4
- 动效：时长（快/中/慢）+ 缓动（进入/退出/通用）
- Z-index：tooltip/popover/modal/toast/overlay

### 1.2 布局原子
- Container（最大宽度 + 响应式边距）
- 栅格（12 栏响应式）
- Stack/Inline（布局间距工具）
- 分割线

### 1.3 图标与插画
- 图标集（导航、状态、操作、产品）
- 空状态插画（可选）

## 2) 全局布局与导航

### 2.1 App Shell
- 顶部导航栏
- 侧边栏（可折叠 + 多级）
- 面包屑
- 页头（标题 + 描述 + 操作区）
- 页脚（可选）

### 2.2 导航组件
- 菜单（纵向、多级）
- Tabs（顶级/页内）
- Steps（创建向导）
- Anchor（长表单定位）

## 3) 核心 UI 元素

### 3.1 基础控件
- Button（主/次/幽灵/危险）
- Icon Button
- Link
- Badge/Tag
- Chip
- Avatar
- Tooltip
- Popover
- Dropdown Menu

### 3.2 表单系统
- 输入框（text/number/password）
- Textarea
- Select（单选/多选）
- Radio/Checkbox
- Switch
- Date/Time Picker
- Slider
- Upload
- 表单布局（行内/纵向/网格）
- 校验提示与辅助文案

## 4) 数据展示

### 4.1 表格系统
- 表格（排序/筛选/分页）
- 列显隐
- 行选择 + 批量操作
- 行内操作（菜单）
- 展开行
- 固定表头/列

### 4.2 卡片与列表
- Card
- List（简单/媒体/元信息）
- 统计卡/KPI
- Timeline

### 4.3 图表容器
- 折线/面积
- 柱状/堆叠
- 饼图/环图
- 热力图/直方图
- 图例 + tooltip
- 时间范围选择器

## 5) 反馈与状态

### 5.1 弹层
- Modal
- Drawer
- Fullscreen Panel

### 5.2 通知
- Toast
- Banner
- Inline Message

### 5.3 加载/空/错误
- Spinner
- Skeleton
- Empty State
- Error State
- Retry Panel

## 6) 搜索与筛选

- 全局搜索
- 筛选面板 + 条件标签
- 高级查询构建器（可选）
- 保存筛选条件

## 7) 认证、权限与用户

- 登录/SSO
- 个人头像菜单
- RBAC 管理界面
- 组件级权限门控
- 会话超时提示

## 8) 云平台领域模块

### 8.1 资源管理
- 资源列表（实例/存储桶/网络）
- 资源详情页
- 创建向导
- 状态徽标 + 健康
- 标签系统

### 8.2 可观测性
- 监控总览
- 日志检索/查看
- Trace 列表与详情
- 告警列表与创建

### 8.3 计费
- 用量概览
- 成本分解
- 账单列表与详情
- 预算与告警

### 8.4 IAM 与安全
- 用户/组/角色
- 策略编辑器
- 访问密钥
- 审计日志

### 8.5 运维
- 操作记录
- 任务中心
- 维护公告
- 工单支持

## 9) 系统页面

- 401/403/404/500
- 维护页
- 状态页

## 10) 跨领域要求

- 响应式（桌面优先 + 移动适配）
- 可访问性（键盘/ARIA/对比度）
- 国际化（多语言 + RTL 预留）
- 主题（亮/暗）
- 性能（虚拟列表/懒加载）
- 安全（XSS 防护 + 权限校验）

## 11) 推荐构建顺序

1. 设计 Token + 布局原子
2. App Shell + 导航
3. 表单控件 + 校验
4. 表格系统 + 列表卡片
5. 反馈状态 + 弹层
6. 领域模块（资源/可观测/计费/IAM）
7. 跨领域能力（i18n/主题/可访问性）

## 12) 组件验收清单（每个组件）

- 状态：default/hover/active/disabled/error
- 空/加载/错误状态
- A11y：键盘可用 + 标签
- RTL：布局/图标方向
- 响应式
- 单测/视觉回归（可选）

---

# 页面级信息架构（IA）

以下按“模块 → 页面 → 关键组件”列出最小可用的信息架构，可用于路由规划与组件优先级排期。

## A) 控制台首页
- 首页总览
  - KPI 统计卡、资源快捷入口、告警摘要、近期操作
  - 核心组件：统计卡、卡片列表、告警列表、时间范围选择

## B) 资源管理
- 实例列表
  - 表格（筛选/排序/分页）、批量操作、创建入口
- 实例详情
  - 基本信息、监控图表、配置与标签、操作记录
- 实例创建向导
  - 步骤条、表单校验、配置预览
- 存储桶列表
  - 表格 + 标签 + 访问策略入口
- 存储桶详情
  - 对象列表、权限配置、访问日志
- 网络/安全组列表
  - 表格 + 规则管理
- 网络/安全组详情
  - 规则编辑、关联资源

## C) 可观测性
- 监控总览
  - 关键指标卡、趋势图、告警统计
- 指标详情
  - 图表 + 维度筛选 + 采样间隔
- 日志检索
  - 搜索栏 + 条件筛选 + 日志列表
- 日志详情
  - 原始内容 + 上下文日志
- Trace 列表
  - 链路列表 + 延迟统计
- Trace 详情
  - 时间轴 + Span 树
- 告警列表
  - 表格 + 状态筛选 + 批量操作
- 告警详情
  - 告警规则 + 历史 + 关联资源

### C-1) 可观测性模块细化（查询与数据结构）

#### 1. 监控总览（Dashboard）
- 数据结构
  - 指标卡：`name`、`value`、`unit`、`delta`、`trend`、`status`
  - 图表：`series[]`、`timestamps[]`、`legend`、`unit`、`yAxis`
- 关键交互
  - 时间范围选择（最近 1h/6h/24h/7d/30d、自定义）
  - 维度筛选（region/az/cluster/service/instance）
  - 指标分组（按标签/资源类型）

#### 2. 指标详情页（Metrics）
- 查询能力
  - 指标名选择（metric selector）
  - 维度过滤（label filters）
  - 聚合函数（avg/sum/max/min/p95/p99）
  - 采样间隔（自动/1m/5m/15m/1h）
- 数据结构
  - `metric`、`labels`、`points[{ts, value}]`
  - 支持多序列（多条线）
- 页面组件
  - 查询面板 + 图表 + 维度表格（按标签拆分）\n
#### 3. 日志检索（Logs）
- 查询能力
  - 关键字搜索（全文）
  - 结构化字段过滤（level/service/host/trace_id）
  - 时间范围 + 持续刷新（tail）
  - 保存查询（Saved Searches）
- 数据结构
  - `log_id`、`timestamp`、`level`、`message`、`fields{}`、`trace_id`
- 页面组件
  - 查询栏（条件构造器 + 输入）
  - 结果表格（可展开查看原始 JSON）
  - 侧边栏过滤（字段统计 Top N）

#### 4. Trace 列表与详情（Tracing）
- 查询能力
  - `trace_id` 搜索
  - 延迟区间、错误过滤、服务/接口筛选
- 数据结构
  - Trace: `trace_id`、`duration`、`start_time`、`service`、`status`
  - Span: `span_id`、`parent_id`、`name`、`duration`、`tags`
- 页面组件
  - Trace 列表（延迟分布 + 过滤）
  - Trace 详情（瀑布图/树状结构）

#### 5. 告警（Alerts）
- 查询能力
  - 状态过滤（已触发/已恢复/静默）
  - 严重级别（P1-P4）
  - 资源/服务筛选
- 数据结构
  - 规则：`name`、`condition`、`threshold`、`window`、`severity`
  - 事件：`alert_id`、`status`、`start_time`、`end_time`、`labels`
- 页面组件
  - 规则列表 + 创建/编辑向导
  - 告警事件列表 + 详情

#### 6. 通用查询/接口建议
- 统一查询参数
  - `timeRange`（start/end）
  - `filters`（key/op/value）
  - `groupBy`（labels）
  - `aggregate`（函数）
- 统一返回结构
  - `meta`（单位、精度、采样间隔）
  - `series`（多维度序列）
  - `labels`（维度字典）

### C-2) 接口草案（REST 风格）

#### 1) 监控与指标
- `POST /api/observability/metrics/query`\n  - 用于折线/柱状等时序数据\n  - Request\n    ```json\n    {\n      \"metric\": \"cpu_usage\",\n      \"timeRange\": {\"start\": 1737513600, \"end\": 1737600000},\n      \"filters\": [{\"key\": \"service\", \"op\": \"=\", \"value\": \"gateway\"}],\n      \"groupBy\": [\"instance\"],\n      \"aggregate\": \"avg\",\n      \"interval\": \"1m\"\n    }\n    ```\n  - Response\n    ```json\n    {\n      \"meta\": {\"unit\": \"%\", \"interval\": \"1m\"},\n      \"series\": [\n        {\"name\": \"instance=i-01\", \"points\": [{\"ts\": 1737513600, \"value\": 31.2}]}\n      ],\n      \"labels\": {\"instance\": [\"i-01\", \"i-02\"]}\n    }\n    ```\n- `GET /api/observability/metrics/catalog`\n  - 返回可用指标列表与标签\n\n#### 2) 日志检索\n+- `POST /api/observability/logs/search`\n  - Request\n    ```json\n    {\n      \"query\": \"error AND timeout\",\n      \"timeRange\": {\"start\": 1737513600, \"end\": 1737600000},\n      \"filters\": [{\"key\": \"service\", \"op\": \"=\", \"value\": \"orders\"}],\n      \"page\": {\"size\": 50, \"cursor\": \"abc\"}\n    }\n    ```\n  - Response\n    ```json\n    {\n      \"items\": [\n        {\n          \"log_id\": \"l-01\",\n          \"timestamp\": 1737513600,\n          \"level\": \"ERROR\",\n          \"message\": \"request timeout\",\n          \"fields\": {\"host\": \"h-1\", \"trace_id\": \"t-01\"}\n        }\n      ],\n      \"next_cursor\": \"def\"\n    }\n    ```\n+- `POST /api/observability/logs/tail`\n  - 长轮询/流式（视后端能力）\n\n#### 3) Trace\n+- `POST /api/observability/traces/search`\n  - Request\n    ```json\n    {\n      \"timeRange\": {\"start\": 1737513600, \"end\": 1737600000},\n      \"filters\": [{\"key\": \"service\", \"op\": \"=\", \"value\": \"checkout\"}],\n      \"duration\": {\"gte\": 200, \"lte\": 2000}\n    }\n    ```\n+- `GET /api/observability/traces/{trace_id}`\n  - 返回 trace + spans\n\n#### 4) 告警\n+- `GET /api/observability/alerts/rules`\n+- `POST /api/observability/alerts/rules`\n+- `PUT /api/observability/alerts/rules/{id}`\n+- `DELETE /api/observability/alerts/rules/{id}`\n+- `POST /api/observability/alerts/events/search`\n  - 支持状态/级别/资源过滤\n+

## D) 计费与成本
- 用量概览
  - 成本趋势图 + 关键账单卡
- 成本分析
  - 维度切分（产品/资源/标签）
- 账单列表
  - 月账单表格 + 下载
- 账单详情
  - 费用明细 + 计费规则说明
- 预算与告警
  - 预算创建、超额提醒

## E) IAM 与安全
- 用户列表
  - 表格 + 角色分配
- 用户详情
  - 基本信息 + 访问历史
- 角色列表
  - 角色 + 权限策略
- 策略编辑器
  - JSON 编辑 + 模板
- 访问密钥
  - 密钥列表 + 轮换
- 审计日志
  - 时间筛选 + 导出

## F) 运维与支持
- 操作记录
  - 操作日志表格
- 任务中心
  - 任务列表 + 状态
- 维护公告
  - 公告列表 + 详情
- 工单中心
  - 工单列表 + 详情 + 创建

## G) 系统与设置
- 个人设置
  - 资料、语言、主题
- 组织/项目设置
  - 成员、权限、密钥
- 通知设置
  - 邮箱/短信/IM 通知

## H) 系统页面
- 401/403/404/500
- 维护页
- 服务状态页

---

# 组件优先级与里程碑拆分（MVP / v1 / v2）

以下拆分以“先保证核心使用路径可闭环”为原则，优先覆盖资源管理、基础监控、登录与权限、表格与表单等高频能力。

## MVP（4-8 周）

### 目标
- 能完成核心资源的“列表 → 创建 → 查看 → 删除”闭环
- 提供最基础的监控与日志查看能力
- 登录、权限与基础异常状态可用

### 组件优先级（P0）
- 全局布局：顶栏、侧栏、面包屑、页头
- 表单系统：Input/Select/Radio/Checkbox/Switch/Upload/校验
- 表格系统：排序/筛选/分页/行操作
- 反馈状态：Modal/Toast/Loading/Empty/Error
- 搜索与筛选：基础搜索 + 条件筛选
- 权限与认证：登录、RBAC 入口、权限门控

### 页面与功能范围
- 首页总览（简版 KPI + 快捷入口）
- 资源管理：实例列表、实例创建、实例详情（基础信息 + 状态）
- 可观测性：监控总览（基础图表）、日志检索（基础查询）
- IAM：用户列表、角色列表
- 系统页面：401/403/404/500

## v1（8-16 周）

### 目标
- 覆盖主流模块与典型运维需求
- 强化可观测与计费的使用价值

### 组件优先级（P1）
- 高级表格：列显隐、批量操作、固定列
- 抽屉/全屏面板
- 图表容器完善（多序列、图例、tooltip）
- 高级搜索：保存筛选、查询构建器（简化版）
- 通知系统：Banner + 订阅设置

### 页面与功能范围
- 资源管理：存储桶/网络/安全组列表与详情
- 可观测性：指标详情、Trace 列表与详情、告警列表
- 计费：用量概览、账单列表与详情
- IAM：用户详情、策略编辑器、访问密钥
- 运维：操作记录、任务中心、维护公告
- 系统设置：个人设置、组织/项目设置

## v2（16-24 周）

### 目标
- 提升精细化管理与体验完整度
- 覆盖企业级高级功能与优化

### 组件优先级（P2）
- 高级日志：字段统计、可视化过滤、上下文追踪
- 复杂表单：向导/动态表单/条件联动
- 大数据性能：虚拟列表、懒加载、分片渲染
- 国际化 + 主题体系完善
- 组件级可访问性强化与视觉回归测试

### 页面与功能范围
- 计费：成本分析、预算与告警
- 可观测性：告警规则创建/编辑、日志详情与上下文
- 安全：审计日志、合规视图
- 支持：工单中心
- 状态页与多租户支持（如需要）
