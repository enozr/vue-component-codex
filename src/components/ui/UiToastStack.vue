<script setup lang="ts">
type ToastItem = {
  id: string
  title?: string
  message: string
  tone?: 'info' | 'success' | 'warning' | 'danger'
}

const props = withDefaults(
  defineProps<{
    items: ToastItem[]
  }>(),
  {
    items: () => [],
  },
)

const emit = defineEmits<{
  (e: 'dismiss', id: string): void
}>()

const dismiss = (id: string) => {
  emit('dismiss', id)
}
</script>

<template>
  <div class="ui-toast-stack">
    <div v-for="item in props.items" :key="item.id" class="ui-toast" :class="`ui-toast--${item.tone || 'info'}`">
      <div>
        <strong v-if="item.title" class="ui-toast__title">{{ item.title }}</strong>
        <div class="ui-toast__message">{{ item.message }}</div>
      </div>
      <button class="ui-toast__close" type="button" @click="dismiss(item.id)">×</button>
    </div>
  </div>
</template>

<style scoped>
.ui-toast-stack {
  position: fixed;
  top: 20px;
  right: 20px;
  display: grid;
  gap: 12px;
  z-index: 80;
}

.ui-toast {
  min-width: 260px;
  max-width: 340px;
  background: var(--color-surface);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-2);
  padding: 12px 14px;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  border-left: 4px solid var(--color-info);
}

.ui-toast__title {
  display: block;
  font-size: var(--font-size-sm);
  margin-bottom: 4px;
}

.ui-toast__message {
  font-size: var(--font-size-sm);
  color: var(--color-text-muted);
}

.ui-toast__close {
  border: none;
  background: transparent;
  font-size: 18px;
  cursor: pointer;
  color: var(--color-text-muted);
}

.ui-toast--success {
  border-left-color: var(--color-success);
}

.ui-toast--warning {
  border-left-color: var(--color-warning);
}

.ui-toast--danger {
  border-left-color: var(--color-danger);
}
</style>
