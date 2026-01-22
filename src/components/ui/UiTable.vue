<script setup lang="ts">
import { computed } from 'vue'

type Column = {
  key: string
  title: string
  align?: 'left' | 'center' | 'right'
  width?: string
}

const props = withDefaults(
  defineProps<{
    columns: Column[]
    rows: Record<string, unknown>[]
    rowKey?: string | ((row: Record<string, unknown>) => string)
  }>(),
  {
    rows: () => [],
  },
)

const getRowKey = (row: Record<string, unknown>, index: number) => {
  if (typeof props.rowKey === 'function') return props.rowKey(row)
  if (typeof props.rowKey === 'string') return String(row[props.rowKey])
  return String(index)
}

const tableRows = computed(() => props.rows ?? [])
</script>

<template>
  <div class="ui-table">
    <table>
      <thead>
        <tr>
          <th
            v-for="col in columns"
            :key="col.key"
            :style="{ textAlign: col.align || 'left', width: col.width || 'auto' }"
          >
            {{ col.title }}
          </th>
        </tr>
      </thead>
      <tbody v-if="tableRows.length">
        <tr v-for="(row, index) in tableRows" :key="getRowKey(row, index)">
          <td
            v-for="col in columns"
            :key="col.key"
            :style="{ textAlign: col.align || 'left' }"
          >
            <slot :name="`cell-${col.key}`" :row="row">
              {{ row[col.key] }}
            </slot>
          </td>
        </tr>
      </tbody>
      <tbody v-else>
        <tr>
          <td :colspan="columns.length" class="ui-table__empty">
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
  overflow: hidden;
}

.ui-table table {
  width: 100%;
  border-collapse: collapse;
}

.ui-table th,
.ui-table td {
  padding: 12px 16px;
  font-size: var(--font-size-sm);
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
</style>
