<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    modelValue?: boolean
    disabled?: boolean
    label?: string
  }>(),
  {
    modelValue: false,
    disabled: false,
  },
)

const emit = defineEmits<{
  (e: 'update:modelValue', value: boolean): void
}>()

const toggle = () => {
  if (props.disabled) return
  emit('update:modelValue', !props.modelValue)
}
</script>

<template>
  <button
    type="button"
    class="ui-switch"
    :class="{ 'is-on': modelValue, 'is-disabled': disabled }"
    role="switch"
    :aria-checked="modelValue ? 'true' : 'false'"
    @click="toggle"
  >
    <span class="ui-switch__thumb"></span>
    <span v-if="label" class="ui-switch__label">{{ label }}</span>
  </button>
</template>

<style scoped>
.ui-switch {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  border: none;
  background: transparent;
  cursor: pointer;
  padding: 0;
  color: var(--color-text);
}

.ui-switch__thumb {
  width: 40px;
  height: 22px;
  border-radius: var(--radius-pill);
  background: var(--color-border);
  position: relative;
  transition: background var(--transition-fast);
}

.ui-switch__thumb::after {
  content: '';
  position: absolute;
  top: 3px;
  left: 3px;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--color-surface);
  box-shadow: var(--shadow-1);
  transition: transform var(--transition-fast);
}

.ui-switch.is-on .ui-switch__thumb {
  background: var(--color-primary);
}

.ui-switch.is-on .ui-switch__thumb::after {
  transform: translateX(18px);
}

.ui-switch__label {
  font-size: var(--font-size-sm);
}

.ui-switch.is-disabled {
  cursor: not-allowed;
  opacity: 0.6;
}
</style>
