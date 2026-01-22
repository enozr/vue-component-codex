<script setup lang="ts">
import { computed, ref, watch } from 'vue'

type Column = {
  key: string
  title: string
  align?: 'left' | 'center' | 'right'
  width?: string | number
  sticky?: 'left' | 'right'
  visible?: boolean
}

const props = withDefaults(
  defineProps<{
    columns: Column[]
    rows: Record<string, unknown>[]
    rowKey?: string | ((row: Record<string, unknown>) => string)
    selectable?: boolean
    selectedKeys?: string[]
    visibleKeys?: string[]
    hiddenKeys?: string[]
  }>(),
  {
    rows: () => [],
    selectable: false,
    selectedKeys: () => [],
    visibleKeys: undefined,
    hiddenKeys: undefined,
  },
)

const emit = defineEmits<{
  (e: 'update:selectedKeys', value: string[]): void
}>()

const parseWidth = (width?: string | number) => {
  if (!width) return 0
  if (typeof width === 'number') return width
  const match = width.match(/(\d+(?:\.\d+)?)/)
  return match ? Number(match[1]) : 0
}

const getRowKey = (row: Record<string, unknown>, index: number) => {
  if (typeof props.rowKey === 'function') return props.rowKey(row)
  if (typeof props.rowKey === 'string') return String(row[props.rowKey])
  return String(index)
}

const tableRows = computed(() => props.rows ?? [])

const visibleColumns = computed(() => {
  return props.columns.filter((col) => {
    if (col.visible === false) return false
    if (props.hiddenKeys?.includes(col.key)) return false
    if (props.visibleKeys && !props.visibleKeys.includes(col.key)) return false
    return true
  })
})

const allRowKeys = computed(() => tableRows.value.map((row, index) => getRowKey(row, index)))

const selectedSet = computed(() => new Set(props.selectedKeys ?? []))

const selectedRows = computed(() =>
  tableRows.value.filter((row, index) => selectedSet.value.has(getRowKey(row, index))),
)

const selectedCount = computed(() => selectedSet.value.size)

const isAllSelected = computed(() =>
  allRowKeys.value.length > 0 && allRowKeys.value.every((key) => selectedSet.value.has(key)),
)

const isIndeterminate = computed(
  () => selectedCount.value > 0 && !isAllSelected.value && allRowKeys.value.length > 0,
)

const headerCheckbox = ref<HTMLInputElement | null>(null)

watch(
  isIndeterminate,
  (value) => {
    if (headerCheckbox.value) {
      headerCheckbox.value.indeterminate = value
    }
  },
  { immediate: true },
)

const toggleAll = () => {
  if (isAllSelected.value) {
    emit('update:selectedKeys', [])
  } else {
    emit('update:selectedKeys', allRowKeys.value)
  }
}

const toggleRow = (row: Record<string, unknown>, index: number) => {
  const key = getRowKey(row, index)
  const next = new Set(props.selectedKeys ?? [])
  if (next.has(key)) {
    next.delete(key)
  } else {
    next.add(key)
  }
  emit('update:selectedKeys', Array.from(next))
}

const leftOffsets = computed(() => {
  let offset = 0
  return visibleColumns.value.map((col) => {
    if (col.sticky !== 'left') return null
    const current = offset
    offset += parseWidth(col.width)
    return current
  })
})

const rightOffsets = computed(() => {
  let offset = 0
  const result = new Array(visibleColumns.value.length).fill(null)
  for (let i = visibleColumns.value.length - 1; i >= 0; i -= 1) {
    const col = visibleColumns.value[i]
    if (col.sticky !== 'right') continue
    result[i] = offset
    offset += parseWidth(col.width)
  }
  return result
})

const getCellStyle = (col: Column, index: number) => {
  const style: Record<string, string> = {
    textAlign: col.align || 'left',
  }
  if (col.width) {
    style.width = typeof col.width === 'number' ? `${col.width}px` : col.width
  }
  if (col.sticky === 'left') {
    style.position = 'sticky'
    style.left = `${leftOffsets.value[index] ?? 0}px`
    style.zIndex = '2'
  }
  if (col.sticky === 'right') {
    style.position = 'sticky'
    style.right = `${rightOffsets.value[index] ?? 0}px`
    style.zIndex = '2'
  }
  return style
}

const columnsCount = computed(() => visibleColumns.value.length + (props.selectable ? 1 : 0))
</script>

<template>
  <div class="ui-table">
    <div v-if="$slots.toolbar || selectable" class="ui-table__toolbar">
      <div class="ui-table__toolbar-left">
        <span v-if="selectable && selectedCount" class="ui-table__selection">
          已选择 {{ selectedCount }} 项
        </span>
      </div>
      <div class="ui-table__toolbar-right">
        <slot name="toolbar" :selected-rows="selectedRows" :selected-keys="props.selectedKeys" />
      </div>
    </div>
    <table>
      <thead>
        <tr>
          <th
            v-if="selectable"
            class="ui-table__check-cell is-sticky"
            :style="{ position: 'sticky', left: '0px', zIndex: '3' }"
          >
            <input
              ref="headerCheckbox"
              type="checkbox"
              class="ui-table__checkbox"
              :checked="isAllSelected"
              @change="toggleAll"
            />
          </th>
          <th
            v-for="(col, index) in visibleColumns"
            :key="col.key"
            :class="{ 'is-sticky': col.sticky }"
            :style="getCellStyle(col, index)"
          >
            {{ col.title }}
          </th>
        </tr>
      </thead>
      <tbody v-if="tableRows.length">
        <tr v-for="(row, rowIndex) in tableRows" :key="getRowKey(row, rowIndex)">
          <td
            v-if="selectable"
            class="ui-table__check-cell is-sticky"
            :style="{ position: 'sticky', left: '0px', zIndex: '1' }"
          >
            <input
              type="checkbox"
              class="ui-table__checkbox"
              :checked="selectedSet.has(getRowKey(row, rowIndex))"
              @change="toggleRow(row, rowIndex)"
            />
          </td>
          <td
            v-for="(col, colIndex) in visibleColumns"
            :key="col.key"
            :class="{ 'is-sticky': col.sticky }"
            :style="getCellStyle(col, colIndex)"
          >
            <slot :name="`cell-${col.key}`" :row="row">
              {{ row[col.key] }}
            </slot>
          </td>
        </tr>
      </tbody>
      <tbody v-else>
        <tr>
          <td :colspan="columnsCount" class="ui-table__empty">
            <slot name="empty">暂无数据</slot>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.ui-table {
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-1);
  border: 1px solid var(--color-border);
  overflow: auto;
}

.ui-table__toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 16px;
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
}

.ui-table__selection {
  font-size: var(--font-size-sm);
  color: var(--color-text-muted);
}

.ui-table table {
  width: 100%;
  border-collapse: collapse;
}

.ui-table th,
.ui-table td {
  padding: 12px 16px;
  font-size: var(--font-size-sm);
  background: var(--color-surface);
}

.ui-table th {
  background: var(--color-surface-alt);
  color: var(--color-text-muted);
  text-transform: uppercase;
  letter-spacing: 0.06em;
  font-size: 11px;
}

.ui-table tbody tr {
  border-top: 1px solid var(--color-border);
}

.ui-table tbody tr:hover {
  background: rgba(47, 107, 255, 0.04);
}

.ui-table__empty {
  text-align: center;
  padding: 24px;
  color: var(--color-text-muted);
}

.ui-table__check-cell {
  width: 44px;
  text-align: center;
}

.ui-table__checkbox {
  width: 16px;
  height: 16px;
  accent-color: var(--color-primary);
}

.ui-table .is-sticky {
  background: var(--color-surface);
  box-shadow: 2px 0 0 rgba(15, 23, 42, 0.04);
}

.ui-table thead .is-sticky {
  background: var(--color-surface-alt);
}
</style>
