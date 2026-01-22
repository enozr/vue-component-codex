<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    tone?: 'info' | 'success' | 'warning' | 'danger'
    title?: string
  }>(),
  {
    tone: 'info',
  },
)
</script>

<template>
  <div class="ui-alert" :class="`ui-alert--${props.tone}`">
    <div class="ui-alert__content">
      <strong v-if="title" class="ui-alert__title">{{ title }}</strong>
      <div class="ui-alert__message">
        <slot />
      </div>
    </div>
  </div>
</template>

<style scoped>
.ui-alert {
  padding: 14px 16px;
  border-radius: var(--radius-md);
  border: 1px solid transparent;
  background: var(--color-surface);
  box-shadow: var(--shadow-1);
}

.ui-alert__title {
  display: block;
  font-size: var(--font-size-sm);
  margin-bottom: 4px;
}

.ui-alert--info {
  border-color: rgba(28, 126, 214, 0.2);
  background: rgba(28, 126, 214, 0.08);
}

.ui-alert--success {
  border-color: rgba(47, 158, 68, 0.2);
  background: rgba(47, 158, 68, 0.1);
}

.ui-alert--warning {
  border-color: rgba(240, 140, 0, 0.2);
  background: rgba(240, 140, 0, 0.1);
}

.ui-alert--danger {
  border-color: rgba(229, 72, 77, 0.2);
  background: rgba(229, 72, 77, 0.1);
}
</style>
