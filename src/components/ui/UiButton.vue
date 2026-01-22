<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(
  defineProps<{
    variant?: 'primary' | 'secondary' | 'ghost' | 'danger'
    size?: 'sm' | 'md' | 'lg'
    loading?: boolean
    disabled?: boolean
    block?: boolean
    type?: 'button' | 'submit' | 'reset'
  }>(),
  {
    variant: 'primary',
    size: 'md',
    loading: false,
    disabled: false,
    block: false,
    type: 'button',
  },
)

const classes = computed(() => [
  'ui-button',
  `ui-button--${props.variant}`,
  `ui-button--${props.size}`,
  props.block ? 'is-block' : '',
  props.loading ? 'is-loading' : '',
])
</script>

<template>
  <button
    :class="classes"
    :type="type"
    :disabled="disabled || loading"
    :aria-busy="loading ? 'true' : 'false'"
  >
    <span v-if="loading" class="ui-button__spinner" aria-hidden="true"></span>
    <span class="ui-button__content">
      <slot />
    </span>
  </button>
</template>

<style scoped>
.ui-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border-radius: var(--radius-md);
  border: 1px solid transparent;
  cursor: pointer;
  font-weight: 600;
  transition: transform var(--transition-fast), box-shadow var(--transition-fast),
    background-color var(--transition-fast), border-color var(--transition-fast),
    color var(--transition-fast);
  box-shadow: var(--shadow-1);
}

.ui-button--primary {
  background: linear-gradient(135deg, #2f6bff, #3d83ff);
  color: #ffffff;
}

.ui-button--secondary {
  background: var(--color-surface);
  border-color: var(--color-border);
  color: var(--color-text);
}

.ui-button--ghost {
  background: transparent;
  border-color: transparent;
  color: var(--color-text);
  box-shadow: none;
}

.ui-button--danger {
  background: linear-gradient(135deg, #e5484d, #f06564);
  color: #ffffff;
}

.ui-button--sm {
  height: 34px;
  padding: 0 14px;
  font-size: var(--font-size-sm);
}

.ui-button--md {
  height: 40px;
  padding: 0 18px;
  font-size: var(--font-size-md);
}

.ui-button--lg {
  height: 46px;
  padding: 0 22px;
  font-size: var(--font-size-lg);
}

.ui-button:hover:not(:disabled) {
  transform: translateY(-1px);
  box-shadow: var(--shadow-2);
}

.ui-button:active:not(:disabled) {
  transform: translateY(0);
}

.ui-button:disabled {
  cursor: not-allowed;
  opacity: 0.6;
  box-shadow: none;
}

.ui-button.is-block {
  width: 100%;
}

.ui-button__spinner {
  width: 16px;
  height: 16px;
  border-radius: 999px;
  border: 2px solid rgba(255, 255, 255, 0.6);
  border-top-color: rgba(255, 255, 255, 1);
  animation: spin 0.8s linear infinite;
}

.ui-button--secondary .ui-button__spinner,
.ui-button--ghost .ui-button__spinner {
  border-color: rgba(47, 107, 255, 0.4);
  border-top-color: rgba(47, 107, 255, 1);
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
</style>
