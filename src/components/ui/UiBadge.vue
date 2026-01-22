<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    tone?: 'neutral' | 'success' | 'warning' | 'danger' | 'info'
  }>(),
  {
    tone: 'neutral',
  },
)
</script>

<template>
  <span class="ui-badge" :class="`ui-badge--${props.tone}`">
    <slot />
  </span>
</template>

<style scoped>
.ui-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 2px 10px;
  border-radius: var(--radius-pill);
  font-size: var(--font-size-xs);
  font-weight: 600;
  background: var(--color-surface-alt);
  color: var(--color-text);
}

.ui-badge--success {
  background: rgba(47, 158, 68, 0.15);
  color: var(--color-success);
}

.ui-badge--warning {
  background: rgba(240, 140, 0, 0.15);
  color: var(--color-warning);
}

.ui-badge--danger {
  background: rgba(229, 72, 77, 0.15);
  color: var(--color-danger);
}

.ui-badge--info {
  background: rgba(28, 126, 214, 0.15);
  color: var(--color-info);
}
</style>
