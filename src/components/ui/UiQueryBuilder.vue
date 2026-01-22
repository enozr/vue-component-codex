<script setup lang="ts">
import { nextTick, ref, watch } from 'vue'
import UiButton from './UiButton.vue'
import UiInput from './UiInput.vue'
import UiSelect from './UiSelect.vue'

export type QueryField = {
  label: string
  value: string
  type?: 'text' | 'number' | 'select'
  options?: { label: string; value: string | number }[]
}

export type QueryCondition = {
  field: string
  op: string
  value: string
}

const props = withDefaults(
  defineProps<{
    modelValue?: QueryCondition[]
    fields: QueryField[]
    operators?: { label: string; value: string }[]
  }>(),
  {
    modelValue: () => [],
    operators: () => [
      { label: '等于', value: '=' },
      { label: '不等于', value: '!=' },
      { label: '包含', value: 'contains' },
      { label: '大于', value: '>' },
      { label: '小于', value: '<' },
      { label: '大于等于', value: '>=' },
      { label: '小于等于', value: '<=' },
    ],
  },
)

const emit = defineEmits<{
  (e: 'update:modelValue', value: QueryCondition[]): void
}>()

const createEmpty = (): QueryCondition => ({ field: '', op: 'contains', value: '' })

const conditions = ref<QueryCondition[]>(props.modelValue.length ? [...props.modelValue] : [createEmpty()])
const syncing = ref(false)

watch(
  () => props.modelValue,
  (value) => {
    syncing.value = true
    if (!value || value.length === 0) {
      conditions.value = [createEmpty()]
    } else {
      conditions.value = value.map((item) => ({ ...item }))
    }
    nextTick(() => {
      syncing.value = false
    })
  },
  { deep: true },
)

watch(
  conditions,
  () => {
    if (syncing.value) return
    emit('update:modelValue', conditions.value.map((item) => ({ ...item })))
  },
  { deep: true },
)

const addCondition = () => {
  conditions.value.push(createEmpty())
}

const removeCondition = (index: number) => {
  if (conditions.value.length === 1) {
    conditions.value = [createEmpty()]
  } else {
    conditions.value.splice(index, 1)
  }
}

const onFieldChange = (index: number) => {
  const field = props.fields.find((item) => item.value === conditions.value[index].field)
  if (field?.type === 'select' && field.options?.length) {
    conditions.value[index].value = String(field.options[0].value)
  } else {
    conditions.value[index].value = ''
  }
}
</script>

<template>
  <div class="ui-query-builder">
    <div v-for="(condition, index) in conditions" :key="index" class="ui-query-builder__row">
      <UiSelect
        v-model="condition.field"
        :options="fields.map((field) => ({ label: field.label, value: field.value }))"
        placeholder="选择字段"
        @update:modelValue="onFieldChange(index)"
      />
      <UiSelect v-model="condition.op" :options="operators" placeholder="运算符" />
      <div class="ui-query-builder__value">
        <UiSelect
          v-if="fields.find((f) => f.value === condition.field)?.type === 'select'"
          v-model="condition.value"
          :options="fields.find((f) => f.value === condition.field)?.options || []"
          placeholder="选择值"
        />
        <UiInput v-else v-model="condition.value" placeholder="输入值" />
      </div>
      <button type="button" class="ui-query-builder__remove" @click="removeCondition(index)">
        删除
      </button>
    </div>
    <div class="ui-query-builder__actions">
      <UiButton variant="secondary" size="sm" @click="addCondition">+ 添加条件</UiButton>
    </div>
  </div>
</template>

<style scoped>
.ui-query-builder {
  display: grid;
  gap: 12px;
  padding: 16px;
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  background: var(--color-surface);
}

.ui-query-builder__row {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr 1.4fr auto;
  gap: 12px;
  align-items: center;
}

.ui-query-builder__value {
  width: 100%;
}

.ui-query-builder__remove {
  border: none;
  background: transparent;
  color: var(--color-text-muted);
  font-size: var(--font-size-sm);
  cursor: pointer;
}

.ui-query-builder__remove:hover {
  color: var(--color-danger);
}

.ui-query-builder__actions {
  display: flex;
  justify-content: flex-start;
}

@media (max-width: 900px) {
  .ui-query-builder__row {
    grid-template-columns: 1fr;
  }
}
</style>
