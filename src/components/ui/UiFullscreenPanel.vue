<script setup lang="ts">
import { onBeforeUnmount, watch } from 'vue'

const props = withDefaults(
  defineProps<{
    open: boolean
    title?: string
    closeOnEsc?: boolean
  }>(),
  {
    closeOnEsc: true,
  },
)

const emit = defineEmits<{
  (e: 'update:open', value: boolean): void
  (e: 'close'): void
}>()

const close = () => {
  emit('update:open', false)
  emit('close')
}

const onKeydown = (event: KeyboardEvent) => {
  if (!props.closeOnEsc) return
  if (event.key === 'Escape') close()
}

watch(
  () => props.open,
  (value) => {
    if (value) {
      window.addEventListener('keydown', onKeydown)
    } else {
      window.removeEventListener('keydown', onKeydown)
    }
  },
  { immediate: true },
)

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <Teleport to="body">
    <div v-if="open" class="ui-fullscreen">
      <header class="ui-fullscreen__header">
        <div>
          <h2>{{ title }}</h2>
          <slot name="subtitle" />
        </div>
        <div class="ui-fullscreen__actions">
          <slot name="header-actions" />
          <button class="ui-fullscreen__close" type="button" @click="close">×</button>
        </div>
      </header>
      <section class="ui-fullscreen__body">
        <slot />
      </section>
      <footer class="ui-fullscreen__footer">
        <slot name="footer" />
      </footer>
    </div>
  </Teleport>
</template>

<style scoped>
.ui-fullscreen {
  position: fixed;
  inset: 0;
  background: var(--color-surface);
  display: flex;
  flex-direction: column;
  z-index: 70;
  animation: fade-in 200ms var(--transition-fast);
}

.ui-fullscreen__header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 28px;
  border-bottom: 1px solid var(--color-border);
  background: var(--color-surface);
}

.ui-fullscreen__header h2 {
  margin: 0 0 4px;
  font-size: var(--font-size-xl);
}

.ui-fullscreen__actions {
  display: inline-flex;
  align-items: center;
  gap: 10px;
}

.ui-fullscreen__close {
  border: none;
  background: transparent;
  font-size: 24px;
  cursor: pointer;
  color: var(--color-text-muted);
}

.ui-fullscreen__body {
  flex: 1;
  overflow: auto;
  padding: 24px 28px 32px;
  background: var(--color-bg);
}

.ui-fullscreen__footer {
  padding: 16px 28px;
  border-top: 1px solid var(--color-border);
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  background: var(--color-surface);
}

@keyframes fade-in {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}
</style>
