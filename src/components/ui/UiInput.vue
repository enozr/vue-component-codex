<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(
  defineProps<{
    modelValue?: string | number
    type?: string
    label?: string
    hint?: string
    error?: string
    placeholder?: string
    disabled?: boolean
    invalid?: boolean
    id?: string
  }>(),
  {
    type: 'text',
    modelValue: '',
    disabled: false,
    invalid: false,
  },
)

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void
}>()

const uid = Math.random().toString(36).slice(2, 9)
const inputId = computed(() => props.id ?? `ui-input-${uid}`)

const inputClasses = computed(() => [
  'ui-input__control',
  props.invalid || props.error ? 'is-invalid' : '',
  props.disabled ? 'is-disabled' : '',
])

const onInput = (event: Event) => {
  const target = event.target as HTMLInputElement
  emit('update:modelValue', target.value)
}
</script>

<template>
  <div class="ui-field">
    <label v-if="label" class="ui-field__label" :for="inputId">{{ label }}</label>
    <div :class="inputClasses">
      <slot name="prefix" />
      <input
        :id="inputId"
        class="ui-input__input"
        :type="type"
        :value="modelValue"
        :placeholder="placeholder"
        :disabled="disabled"
        @input="onInput"
      />
      <slot name="suffix" />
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

.ui-input__control {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 0 12px;
  height: 40px;
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
  background: var(--color-surface);
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast);
}

.ui-input__control:focus-within {
  border-color: var(--color-focus);
  box-shadow: 0 0 0 3px rgba(47, 107, 255, 0.15);
}

.ui-input__control.is-invalid {
  border-color: var(--color-danger);
  box-shadow: 0 0 0 3px rgba(229, 72, 77, 0.15);
}

.ui-input__control.is-disabled {
  background: var(--color-surface-alt);
  opacity: 0.7;
}

.ui-input__input {
  border: none;
  outline: none;
  flex: 1;
  background: transparent;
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
