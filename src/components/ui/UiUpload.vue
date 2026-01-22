<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    label?: string
    hint?: string
    error?: string
    disabled?: boolean
    accept?: string
    multiple?: boolean
  }>(),
  {
    disabled: false,
    multiple: false,
  },
)

const emit = defineEmits<{
  (e: 'change', files: FileList | null): void
}>()

const onChange = (event: Event) => {
  const target = event.target as HTMLInputElement
  emit('change', target.files)
}
</script>

<template>
  <div class="ui-field">
    <label v-if="label" class="ui-field__label">{{ label }}</label>
    <label class="ui-upload" :class="{ 'is-disabled': disabled }">
      <input
        type="file"
        :disabled="disabled"
        :accept="accept"
        :multiple="multiple"
        @change="onChange"
      />
      <span>选择文件</span>
    </label>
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

.ui-upload {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 40px;
  padding: 0 16px;
  border-radius: var(--radius-md);
  border: 1px dashed var(--color-border-strong);
  background: var(--color-surface);
  cursor: pointer;
  transition: border-color var(--transition-fast), background var(--transition-fast);
}

.ui-upload input {
  display: none;
}

.ui-upload:hover {
  border-color: var(--color-primary);
  background: rgba(47, 107, 255, 0.06);
}

.ui-upload.is-disabled {
  opacity: 0.6;
  cursor: not-allowed;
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
