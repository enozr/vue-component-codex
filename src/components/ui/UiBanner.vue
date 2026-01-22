<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    tone?: 'info' | 'success' | 'warning' | 'danger'
    title?: string
    description?: string
    dismissible?: boolean
  }>(),
  {
    tone: 'info',
    dismissible: false,
  },
)

const emit = defineEmits<{
  (e: 'dismiss'): void
}>()

const dismiss = () => {
  emit('dismiss')
}
</script>

<template>
  <div class="ui-banner" :class="`ui-banner--${props.tone}`">
    <div class="ui-banner__content">
      <strong v-if="title" class="ui-banner__title">{{ title }}</strong>
      <p v-if="description" class="ui-banner__description">{{ description }}</p>
      <slot />
    </div>
    <div class="ui-banner__actions">
      <slot name="actions" />
      <button v-if="dismissible" class="ui-banner__close" type="button" @click="dismiss">×</button>
    </div>
  </div>
</template>

<style scoped>
.ui-banner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 14px 18px;
  border-radius: var(--radius-lg);
  border: 1px solid transparent;
  background: var(--color-surface);
  box-shadow: var(--shadow-1);
}

.ui-banner__title {
  display: block;
  font-size: var(--font-size-sm);
  margin-bottom: 4px;
}

.ui-banner__description {
  margin: 0;
  color: var(--color-text-muted);
  font-size: var(--font-size-sm);
}

.ui-banner__actions {
  display: inline-flex;
  align-items: center;
  gap: 12px;
}

.ui-banner__close {
  border: none;
  background: transparent;
  font-size: 20px;
  cursor: pointer;
  color: var(--color-text-muted);
}

.ui-banner--info {
  border-color: rgba(28, 126, 214, 0.2);
  background: rgba(28, 126, 214, 0.08);
}

.ui-banner--success {
  border-color: rgba(47, 158, 68, 0.2);
  background: rgba(47, 158, 68, 0.08);
}

.ui-banner--warning {
  border-color: rgba(240, 140, 0, 0.2);
  background: rgba(240, 140, 0, 0.08);
}

.ui-banner--danger {
  border-color: rgba(229, 72, 77, 0.2);
  background: rgba(229, 72, 77, 0.08);
}
</style>
