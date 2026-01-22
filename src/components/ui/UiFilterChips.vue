<script setup lang="ts">
type ChipItem = {
  id: string
  label: string
}

const props = withDefaults(
  defineProps<{
    items: ChipItem[]
    modelValue?: string | string[]
    multiple?: boolean
  }>(),
  {
    items: () => [],
    multiple: false,
  },
)

const emit = defineEmits<{
  (e: 'update:modelValue', value: string | string[]): void
}>()

const isSelected = (id: string) => {
  if (props.multiple) {
    return Array.isArray(props.modelValue) && props.modelValue.includes(id)
  }
  return props.modelValue === id
}

const toggle = (id: string) => {
  if (props.multiple) {
    const current = Array.isArray(props.modelValue) ? props.modelValue : []
    const next = current.includes(id) ? current.filter((item) => item !== id) : [...current, id]
    emit('update:modelValue', next)
    return
  }
  emit('update:modelValue', id)
}
</script>

<template>
  <div class="ui-filter-chips">
    <button
      v-for="item in items"
      :key="item.id"
      type="button"
      class="ui-filter-chips__item"
      :class="{ 'is-active': isSelected(item.id) }"
      @click="toggle(item.id)"
    >
      {{ item.label }}
    </button>
  </div>
</template>

<style scoped>
.ui-filter-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.ui-filter-chips__item {
  border: 1px solid var(--color-border);
  background: var(--color-surface);
  color: var(--color-text);
  padding: 6px 12px;
  border-radius: var(--radius-pill);
  font-size: var(--font-size-sm);
  cursor: pointer;
  transition: background var(--transition-fast), border-color var(--transition-fast),
    color var(--transition-fast);
}

.ui-filter-chips__item.is-active {
  border-color: rgba(47, 107, 255, 0.3);
  background: rgba(47, 107, 255, 0.12);
  color: var(--color-primary);
}
</style>
