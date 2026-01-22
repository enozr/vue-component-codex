<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(
  defineProps<{
    modelValue?: string
    label?: string
    hint?: string
    error?: string
    placeholder?: string
    disabled?: boolean
    rows?: number
    id?: string
  }>(),
  {
    modelValue: '',
    disabled: false,
    rows: 4,
  },
)

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void
}>()

const uid = Math.random().toString(36).slice(2, 9)
const textareaId = computed(() => props.id ?? `ui-textarea-${uid}`)

const onInput = (event: Event) => {
  const target = event.target as HTMLTextAreaElement
  emit('update:modelValue', target.value)
}
</script>

<template>
  <div class="ui-field">
    <label v-if="label" class="ui-field__label" :for="textareaId">{{ label }}</label>
    <textarea
      :id="textareaId"
      class="ui-textarea"
      :value="modelValue"
      :placeholder="placeholder"
      :disabled="disabled"
      :rows="rows"
      @input="onInput"
    ></textarea>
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

.ui-textarea {
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
  background: var(--color-surface);
  padding: 10px 12px;
  resize: vertical;
  font-family: inherit;
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast);
}

.ui-textarea:focus {
  outline: none;
  border-color: var(--color-focus);
  box-shadow: 0 0 0 3px rgba(47, 107, 255, 0.15);
}

.ui-textarea:disabled {
  background: var(--color-surface-alt);
  opacity: 0.7;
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
