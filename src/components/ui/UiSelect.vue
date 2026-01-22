<script setup lang="ts">
import { computed } from 'vue'

type Option = {
  label: string
  value: string | number
  disabled?: boolean
}

const props = withDefaults(
  defineProps<{
    modelValue?: string | number
    options: Option[]
    label?: string
    hint?: string
    error?: string
    placeholder?: string
    disabled?: boolean
    id?: string
  }>(),
  {
    modelValue: '',
    disabled: false,
  },
)

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void
}>()

const uid = Math.random().toString(36).slice(2, 9)
const selectId = computed(() => props.id ?? `ui-select-${uid}`)

const onChange = (event: Event) => {
  const target = event.target as HTMLSelectElement
  emit('update:modelValue', target.value)
}
</script>

<template>
  <div class="ui-field">
    <label v-if="label" class="ui-field__label" :for="selectId">{{ label }}</label>
    <div class="ui-select__control" :class="{ 'is-invalid': error }">
      <select
        :id="selectId"
        class="ui-select"
        :value="modelValue"
        :disabled="disabled"
        @change="onChange"
      >
        <option v-if="placeholder" value="" disabled>{{ placeholder }}</option>
        <option
          v-for="option in options"
          :key="String(option.value)"
          :value="option.value"
          :disabled="option.disabled"
        >
          {{ option.label }}
        </option>
      </select>
    </div>
    <p v-if="error" class="ui-field__error">{{ error }}</p>
    <p v-else-if="hint" class="ui-field__hint">{{ hint }}</p>
  </div>
</template>

<style scoped>
.ui-field {
  display: grid;
  gap: 6px;
}

.ui-field__label {
  font-size: var(--font-size-sm);
  color: var(--color-text-muted);
}

.ui-select__control {
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
  background: var(--color-surface);
  padding: 0 12px;
  height: 40px;
  display: flex;
  align-items: center;
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast);
}

.ui-select__control:focus-within {
  border-color: var(--color-focus);
  box-shadow: 0 0 0 3px rgba(47, 107, 255, 0.15);
}

.ui-select__control.is-invalid {
  border-color: var(--color-danger);
  box-shadow: 0 0 0 3px rgba(229, 72, 77, 0.15);
}

.ui-select {
  border: none;
  outline: none;
  background: transparent;
  width: 100%;
  color: var(--color-text);
}

.ui-field__hint {
  font-size: var(--font-size-xs);
  color: var(--color-text-muted);
}

.ui-field__error {
  font-size: var(--font-size-xs);
  color: var(--color-danger);
}
</style>
