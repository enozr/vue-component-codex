<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import UiModal from './UiModal.vue'
import UiButton from './UiButton.vue'

export type ColumnConfig = {
  key: string
  title: string
  visible: boolean
}

const props = withDefaults(
  defineProps<{
    open: boolean
    columns: ColumnConfig[]
    title?: string
    defaultColumns?: ColumnConfig[]
    showReset?: boolean
    resetText?: string
  }>(),
  {
    title: '列配置',
    showReset: false,
    resetText: '重置默认',
  },
)

const emit = defineEmits<{
  (e: 'update:open', value: boolean): void
  (e: 'update:columns', value: ColumnConfig[]): void
  (e: 'reset'): void
}>()

const openProxy = computed({
  get: () => props.open,
  set: (value) => emit('update:open', value),
})

const localColumns = ref<ColumnConfig[]>(props.columns.map((col) => ({ ...col })))
const dragIndex = ref<number | null>(null)
const dragOverIndex = ref<number | null>(null)

const syncFromProps = () => {
  localColumns.value = props.columns.map((col) => ({ ...col }))
}

watch(
  () => props.open,
  (value) => {
    if (value) syncFromProps()
  },
)

watch(
  () => props.columns,
  () => {
    if (!props.open) syncFromProps()
  },
  { deep: true },
)

const close = () => {
  emit('update:open', false)
}

const apply = () => {
  emit(
    'update:columns',
    localColumns.value.map((col) => ({ ...col })),
  )
  close()
}

const reset = () => {
  const base = props.defaultColumns?.length ? props.defaultColumns : props.columns
  const next = base.map((col) => ({ ...col }))
  localColumns.value = next
  emit('reset')
  emit(
    'update:columns',
    next.map((col) => ({ ...col })),
  )
}

const onDragStart = (index: number) => {
  dragIndex.value = index
}

const onDragOver = (event: DragEvent, index: number) => {
  event.preventDefault()
  if (dragIndex.value === null) return
  dragOverIndex.value = index
}

const onDrop = (index: number) => {
  if (dragIndex.value === null) return
  const from = dragIndex.value
  const to = index
  if (from === to) {
    dragIndex.value = null
    dragOverIndex.value = null
    return
  }
  const next = [...localColumns.value]
  const [moved] = next.splice(from, 1)
  next.splice(to, 0, moved)
  localColumns.value = next
  dragIndex.value = null
  dragOverIndex.value = null
}

const toggleVisible = (index: number) => {
  localColumns.value[index].visible = !localColumns.value[index].visible
}
</script>

<template>
  <UiModal v-model:open="openProxy" :title="title">
    <div class="ui-colcfg">
      <p class="ui-colcfg__hint">拖拽调整顺序，勾选决定是否显示。</p>
      <div class="ui-colcfg__list">
        <div
          v-for="(col, index) in localColumns"
          :key="col.key"
          class="ui-colcfg__item"
          :class="{ 'is-over': dragOverIndex === index }"
          draggable="true"
          @dragstart="onDragStart(index)"
          @dragover="(event) => onDragOver(event, index)"
          @drop="onDrop(index)"
        >
          <span class="ui-colcfg__handle">⠿</span>
          <span class="ui-colcfg__title">{{ col.title }}</span>
          <label class="ui-colcfg__toggle">
            <input type="checkbox" :checked="col.visible" @change="toggleVisible(index)" />
            <span>显示</span>
          </label>
        </div>
      </div>
    </div>
    <template #footer>
      <UiButton v-if="showReset" class="ui-colcfg__reset" variant="ghost" @click="reset">
        {{ resetText }}
      </UiButton>
      <UiButton variant="secondary" @click="close">取消</UiButton>
      <UiButton @click="apply">应用</UiButton>
    </template>
  </UiModal>
</template>

<style scoped>
.ui-colcfg {
  display: grid;
  gap: 12px;
}

.ui-colcfg__hint {
  margin: 0;
  color: var(--color-text-muted);
  font-size: var(--font-size-sm);
}

.ui-colcfg__list {
  display: grid;
  gap: 10px;
}

.ui-colcfg__item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 10px 14px;
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
  background: var(--color-surface);
}

.ui-colcfg__item.is-over {
  border-color: var(--color-primary);
  background: rgba(47, 107, 255, 0.08);
}

.ui-colcfg__handle {
  font-size: 18px;
  color: var(--color-text-muted);
  cursor: grab;
}

.ui-colcfg__title {
  flex: 1;
}

.ui-colcfg__toggle {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: var(--font-size-sm);
  color: var(--color-text-muted);
}

.ui-colcfg__reset {
  margin-right: auto;
}
</style>
