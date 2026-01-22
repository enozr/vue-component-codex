<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(
  defineProps<{
    modelValue?: boolean
    label?: string
    disabled?: boolean
    id?: string
  }>(),
  {
    modelValue: false,
    disabled: false,
  },
)

const emit = defineEmits<{
  (e: 'update:modelValue', value: boolean): void
}>()

const uid = Math.random().toString(36).slice(2, 9)
const checkboxId = computed(() => props.id ?? `ui-checkbox-${uid}`)

const onChange = (event: Event) => {
  const target = event.target as HTMLInputElement
  emit('update:modelValue', target.checked)
}
</script>

<template>
  <label class="ui-checkbox" :class="{ 'is-disabled': disabled }">
    <input
      :id="checkboxId"
      type="checkbox"
      :checked="modelValue"
      :disabled="disabled"
      @change="onChange"
    />
    <span class="ui-checkbox__box"></span>
    <span v-if="label" class="ui-checkbox__label">{{ label }}</span>
  </label>
</template>

<style scoped>
.ui-checkbox {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  color: var(--color-text);
  font-size: var(--font-size-sm);
}

.ui-checkbox input {
  position: absolute;
  opacity: 0;
  pointer-events: none;
}

.ui-checkbox__box {
  width: 18px;
  height: 18px;
  border-radius: 6px;
  border: 1px solid var(--color-border-strong);
  background: var(--color-surface);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: border-color var(--transition-fast), background var(--transition-fast);
}

.ui-checkbox input:checked + .ui-checkbox__box {
  background: var(--color-primary);
  border-color: var(--color-primary);
}

.ui-checkbox input:checked + .ui-checkbox__box::after {
  content: '';
  width: 8px;
  height: 8px;
  background: #ffffff;
  border-radius: 2px;
}

.ui-checkbox__label {
  color: var(--color-text);
}

.ui-checkbox.is-disabled {
  cursor: not-allowed;
  opacity: 0.6;
}
</style>
