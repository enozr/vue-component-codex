<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import {
  UiAlert,
  UiBadge,
  UiBanner,
  UiButton,
  UiCheckbox,
  UiColumnConfigModal,
  UiContainer,
  UiDivider,
  UiEmpty,
  UiFilterChips,
  UiFullscreenPanel,
  UiInline,
  UiInput,
  UiModal,
  UiNotificationPrefs,
  UiQueryBuilder,
  UiSelect,
  UiSpinner,
  UiStack,
  UiSwitch,
  UiTable,
  UiTextarea,
  UiToastStack,
  UiUpload,
  UiAvatar,
  UiDrawer,
} from '@/components/ui'

const name = ref('')
const service = ref('')
const agreed = ref(false)
const isPublic = ref(true)
const description = ref('')
const showModal = ref(false)
const showDrawer = ref(false)
const showPanel = ref(false)
const panelSelectedKeys = ref<string[]>([])
const showBanner = ref(true)

type NotificationPrefs = {
  inApp: boolean
  email: boolean
  sms: boolean
  webhook: boolean
  frequency: string
}

type ColumnConfig = {
  key: string
  title: string
  visible: boolean
}

type QueryCondition = {
  field: string
  op: string
  value: string
}

const toasts = ref([
  { id: '1', title: '已连接', message: '控制台已连接到演示集群。', tone: 'success' as const },
])

const addToast = () => {
  const id = Math.random().toString(36).slice(2, 9)
  toasts.value = [
    ...toasts.value,
    { id, title: '已保存', message: '配置已提交到队列。', tone: 'info' as const },
  ]
}

const dismissToast = (id: string) => {
  toasts.value = toasts.value.filter((item) => item.id !== id)
}

const columns = [
  { key: 'name', title: '资源名称' },
  { key: 'status', title: '状态' },
  { key: 'region', title: '区域' },
  { key: 'cpu', title: 'CPU' },
]

const rows = [
  { name: 'api-gateway-01', status: '运行中', region: '华北-1', cpu: '42%' },
  { name: 'worker-03', status: '扩容中', region: '华东-2', cpu: '65%' },
]

const baseAdvancedColumns = [
  { key: 'name', title: '资源名称', sticky: 'left', width: 200 },
  { key: 'status', title: '状态', width: 120 },
  { key: 'region', title: '区域', width: 140 },
  { key: 'owner', title: '负责人', width: 120 },
  { key: 'cpu', title: 'CPU', width: 100, align: 'right', sticky: 'right' },
]

const advancedRows = [
  { name: 'api-gateway-01', status: '运行中', region: '华北-1', owner: '陈琳', cpu: '42%' },
  { name: 'worker-03', status: '扩容中', region: '华东-2', owner: '王浩', cpu: '65%' },
  { name: 'billing-core', status: '运行中', region: '华南-1', owner: '刘雯', cpu: '38%' },
  { name: 'metrics-hub', status: '维护中', region: '华北-2', owner: '赵伟', cpu: '12%' },
]

const selectedKeys = ref<string[]>([])
const showColumnConfig = ref(false)

const columnStorageKey = 'demo.columnConfig'
const canUseStorage = typeof window !== 'undefined' && typeof window.localStorage !== 'undefined'
const defaultColumnConfig: ColumnConfig[] = baseAdvancedColumns.map((col) => ({
  key: col.key,
  title: col.title,
  visible: true,
}))

const loadColumnConfig = (): ColumnConfig[] => {
  try {
    if (!canUseStorage) return defaultColumnConfig.map((col) => ({ ...col }))
    const raw = window.localStorage.getItem(columnStorageKey)
    if (!raw) return defaultColumnConfig.map((col) => ({ ...col }))
    const parsed = JSON.parse(raw)
    if (!Array.isArray(parsed)) return defaultColumnConfig.map((col) => ({ ...col }))
    const baseMap = new Map(defaultColumnConfig.map((col) => [col.key, col]))
    const used = new Set<string>()
    const normalized: ColumnConfig[] = []
    parsed.forEach((item) => {
      if (!item || typeof item !== 'object') return
      const key = (item as ColumnConfig).key
      if (typeof key !== 'string') return
      if (used.has(key) || !baseMap.has(key)) return
      const base = baseMap.get(key)
      if (!base) return
      normalized.push({
        key,
        title: base.title,
        visible:
          typeof (item as ColumnConfig).visible === 'boolean'
            ? (item as ColumnConfig).visible
            : base.visible,
      })
      used.add(key)
    })
    defaultColumnConfig.forEach((col) => {
      if (!used.has(col.key)) normalized.push({ ...col })
    })
    return normalized
  } catch {
    return defaultColumnConfig.map((col) => ({ ...col }))
  }
}

const columnConfig = ref<ColumnConfig[]>(loadColumnConfig())

const advancedColumns = computed(() => {
  const columnMap = new Map(baseAdvancedColumns.map((col) => [col.key, col]))
  return columnConfig.value
    .map((config) => {
      const base = columnMap.get(config.key)
      if (!base) return null
      return {
        ...base,
        title: config.title,
        visible: config.visible,
      }
    })
    .filter((col): col is (typeof baseAdvancedColumns)[number] => Boolean(col))
})

watch(
  columnConfig,
  (value) => {
    if (!canUseStorage) return
    window.localStorage.setItem(columnStorageKey, JSON.stringify(value))
  },
  { deep: true },
)

const runBulkAction = (label: string) => {
  if (!selectedKeys.value.length) return
  const id = Math.random().toString(36).slice(2, 9)
  toasts.value = [
    ...toasts.value,
    {
      id,
      title: '批量操作',
      message: `已对 ${selectedKeys.value.length} 项执行${label}。`,
      tone: 'info' as const,
    },
  ]
}

const queryFields = [
  { label: '服务名称', value: 'service', type: 'text' },
  { label: '区域', value: 'region', type: 'select', options: [
    { label: '华北-1', value: '华北-1' },
    { label: '华东-2', value: '华东-2' },
    { label: '华南-1', value: '华南-1' },
  ] },
  { label: '状态', value: 'status', type: 'select', options: [
    { label: '运行中', value: '运行中' },
    { label: '扩容中', value: '扩容中' },
    { label: '维护中', value: '维护中' },
  ] },
  { label: '负责人', value: 'owner', type: 'text' },
]

const savedFilters = ref([
  {
    id: 'f-1',
    label: '异常实例',
    conditions: [
      { field: 'status', op: '!=', value: '运行中' },
    ],
  },
  {
    id: 'f-2',
    label: '华北-1',
    conditions: [
      { field: 'region', op: '=', value: '华北-1' },
    ],
  },
])

const activeFilterId = ref('f-1')

const queryConditions = ref<QueryCondition[]>([
  { field: 'status', op: '!=', value: '运行中' },
])

const notificationPrefs = ref<NotificationPrefs>({
  inApp: true,
  email: true,
  sms: false,
  webhook: false,
  frequency: 'realtime',
})

const applySavedFilter = (id: string) => {
  const selected = savedFilters.value.find((item) => item.id === id)
  if (selected) {
    queryConditions.value = selected.conditions.map((condition) => ({ ...condition }))
  }
}

const saveCurrentFilter = () => {
  const id = `f-${Math.random().toString(36).slice(2, 7)}`
  const label = `筛选-${savedFilters.value.length + 1}`
  savedFilters.value = [
    ...savedFilters.value,
    { id, label, conditions: queryConditions.value.map((item) => ({ ...item })) },
  ]
  activeFilterId.value = id
  addToast()
}

const clearFilter = () => {
  queryConditions.value = [{ field: '', op: 'contains', value: '' }]
  activeFilterId.value = ''
}

watch(activeFilterId, (value) => {
  if (!value) return
  applySavedFilter(value)
})

const serviceOptions = [
  { label: '网关服务', value: 'gateway' },
  { label: '订单服务', value: 'orders' },
  { label: '监控服务', value: 'observability' },
]
</script>

<template>
  <UiToastStack :items="toasts" @dismiss="dismissToast" />
  <UiContainer size="lg">
    <UiStack :gap="32">
      <section class="page-hero">
        <UiInline :gap="16" align="center">
          <UiAvatar name="Cloud Ops" size="lg" />
          <div>
            <h1>云平台基础组件库</h1>
            <p>按 MVP 优先级实现的核心组件，服务资源管理与可观测场景。</p>
          </div>
        </UiInline>
      </section>

      <section class="page-section">
        <h2>按钮与状态</h2>
        <UiInline :gap="12" wrap>
          <UiButton>创建资源</UiButton>
          <UiButton variant="secondary">批量操作</UiButton>
          <UiButton variant="ghost">更多</UiButton>
          <UiButton variant="danger">删除</UiButton>
          <UiButton :loading="true">提交中</UiButton>
        </UiInline>
      </section>

      <UiDivider />

      <section class="page-section">
        <h2>表单控件</h2>
        <UiStack :gap="16">
          <UiInput v-model="name" label="实例名称" placeholder="输入资源名称" hint="仅支持字母、数字与短横线" />
          <UiSelect v-model="service" label="所属服务" placeholder="请选择" :options="serviceOptions" />
          <UiTextarea v-model="description" label="描述" placeholder="补充说明" />
          <UiInline :gap="16" wrap>
            <UiCheckbox v-model="agreed" label="允许自动扩容" />
            <UiSwitch v-model="isPublic" label="公网可访问" />
          </UiInline>
          <UiUpload label="上传配置" hint="支持 .json/.yaml" />
        </UiStack>
      </section>

      <UiDivider />

      <section class="page-section">
        <UiInline :gap="16" align="center" justify="space-between" wrap>
          <div>
            <h2>资源列表</h2>
            <p>以表格方式展示资源状态与基础指标。</p>
          </div>
          <UiInline :gap="10">
            <UiButton variant="secondary" @click="addToast">保存筛选</UiButton>
            <UiButton @click="showModal = true">新建实例</UiButton>
          </UiInline>
        </UiInline>
        <UiTable :columns="columns" :rows="rows">
          <template #cell-status="{ row }">
            <UiBadge :tone="row.status === '运行中' ? 'success' : 'warning'">
              {{ row.status }}
            </UiBadge>
          </template>
        </UiTable>
      </section>

      <UiDivider />

      <section class="page-section">
        <UiInline :gap="16" align="center" justify="space-between" wrap>
          <div>
            <h2>高级表格</h2>
            <p>支持列显隐、批量操作、固定列与拖拽排序。</p>
          </div>
          <UiInline :gap="10" wrap>
            <UiButton variant="ghost" @click="showColumnConfig = true">列配置</UiButton>
            <UiButton
              variant="secondary"
              :disabled="!selectedKeys.length"
              @click="runBulkAction('停止')"
            >
              批量停止
            </UiButton>
            <UiButton
              variant="secondary"
              :disabled="!selectedKeys.length"
              @click="runBulkAction('迁移')"
            >
              批量迁移
            </UiButton>
          </UiInline>
        </UiInline>
        <UiTable v-model:selectedKeys="selectedKeys" :columns="advancedColumns" :rows="advancedRows" selectable>
          <template #cell-status="{ row }">
            <UiBadge
              :tone="
                row.status === '运行中'
                  ? 'success'
                  : row.status === '扩容中'
                    ? 'warning'
                    : 'info'
              "
            >
              {{ row.status }}
            </UiBadge>
          </template>
        </UiTable>
      </section>

      <UiDivider />

      <section class="page-section">
        <UiInline :gap="16" align="center" justify="space-between" wrap>
          <div>
            <h2>高级搜索</h2>
            <p>支持保存筛选条件与可视化查询构建。</p>
          </div>
          <UiInline :gap="10">
            <UiButton variant="secondary" @click="saveCurrentFilter">保存筛选</UiButton>
            <UiButton variant="ghost" @click="clearFilter">清空</UiButton>
          </UiInline>
        </UiInline>
        <UiStack :gap="12">
          <UiFilterChips v-model="activeFilterId" :items="savedFilters" />
          <UiQueryBuilder v-model="queryConditions" :fields="queryFields" />
        </UiStack>
      </section>

      <UiDivider />

      <section class="page-section">
        <h2>反馈与空状态</h2>
        <UiInline :gap="16" wrap>
          <UiAlert tone="info" title="提示">可观测数据延迟约 2 分钟。</UiAlert>
          <UiAlert tone="warning" title="告警">CPU 使用率持续升高。</UiAlert>
        </UiInline>
        <UiInline :gap="16" align="center">
          <UiSpinner />
          <span class="muted">数据加载中…</span>
        </UiInline>
        <UiEmpty>
          <UiButton variant="secondary">创建第一个资源</UiButton>
        </UiEmpty>
      </section>

      <UiDivider />

      <section class="page-section">
        <UiInline :gap="16" align="center" justify="space-between" wrap>
          <div>
            <h2>通知系统</h2>
            <p>全局 Banner 用于系统级提醒，订阅设置用于控制推送渠道。</p>
          </div>
          <UiButton variant="secondary" @click="showBanner = !showBanner">
            {{ showBanner ? '隐藏' : '显示' }} Banner
          </UiButton>
        </UiInline>
        <UiStack :gap="16">
          <UiBanner
            v-if="showBanner"
            tone="warning"
            title="维护通知"
            description="华北-1 区域今晚 22:00-23:00 进行升级维护。"
            dismissible
            @dismiss="showBanner = false"
          >
            <template #actions>
              <UiButton variant="ghost">查看详情</UiButton>
            </template>
          </UiBanner>
          <UiNotificationPrefs v-model="notificationPrefs" />
        </UiStack>
      </section>

      <UiDivider />

      <section class="page-section">
        <UiInline :gap="16" align="center" justify="space-between" wrap>
          <div>
            <h2>抽屉与全屏面板</h2>
            <p>适合编辑配置、批量变更或复杂设置场景。</p>
          </div>
          <UiInline :gap="10">
            <UiButton variant="secondary" @click="showDrawer = true">打开抽屉</UiButton>
            <UiButton @click="showPanel = true">打开全屏面板</UiButton>
          </UiInline>
        </UiInline>
      </section>
    </UiStack>
  </UiContainer>

  <UiModal v-model:open="showModal" title="创建实例">
    <UiStack :gap="12">
      <UiInput label="实例名称" placeholder="例如 api-gateway-02" />
      <UiSelect label="实例类型" placeholder="请选择" :options="serviceOptions" />
      <UiTextarea label="备注" placeholder="可选" />
    </UiStack>
    <template #footer>
      <UiButton variant="secondary" @click="showModal = false">取消</UiButton>
      <UiButton @click="showModal = false">提交</UiButton>
    </template>
  </UiModal>

  <UiColumnConfigModal
    v-model:open="showColumnConfig"
    v-model:columns="columnConfig"
    :default-columns="defaultColumnConfig"
    show-reset
  />

  <UiDrawer v-model:open="showDrawer" title="快速配置">
    <UiStack :gap="12">
      <UiInput label="负责人" placeholder="输入负责人姓名" />
      <UiSelect label="所属区域" placeholder="请选择" :options="serviceOptions" />
      <UiTextarea label="变更说明" placeholder="可选" />
    </UiStack>
    <template #footer>
      <UiButton variant="secondary" @click="showDrawer = false">取消</UiButton>
      <UiButton @click="showDrawer = false">保存</UiButton>
    </template>
  </UiDrawer>

  <UiFullscreenPanel v-model:open="showPanel" title="资源批量变更">
    <template #subtitle>
      <p class="panel-subtitle">选择资源并批量应用策略或执行操作。</p>
    </template>
    <UiStack :gap="16">
      <UiAlert tone="info" title="提示">批量变更将在低峰期执行。</UiAlert>
      <UiTable
        v-model:selectedKeys="panelSelectedKeys"
        :columns="advancedColumns"
        :rows="advancedRows"
        selectable
      />
    </UiStack>
    <template #footer>
      <UiButton variant="secondary" @click="showPanel = false">返回</UiButton>
      <UiButton @click="showPanel = false">确认执行</UiButton>
    </template>
  </UiFullscreenPanel>
</template>

<style scoped>
.page-hero {
  padding: 28px 32px;
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-1);
}

.page-hero h1 {
  margin: 0 0 6px;
  font-size: clamp(24px, 3vw, 32px);
}

.page-hero p {
  margin: 0;
  color: var(--color-text-muted);
}

.page-section h2 {
  margin: 0 0 12px;
  font-size: var(--font-size-xl);
}

.page-section p {
  margin: 6px 0 16px;
  color: var(--color-text-muted);
}

.muted {
  color: var(--color-text-muted);
}

.panel-subtitle {
  margin: 0;
  color: var(--color-text-muted);
  font-size: var(--font-size-sm);
}
</style>
