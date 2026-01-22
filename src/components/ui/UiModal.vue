<script setup lang="ts">
import { onBeforeUnmount, watch } from 'vue'

const props = withDefaults(
  defineProps<{
    open: boolean
    title?: string
    closeOnBackdrop?: boolean
    closeOnEsc?: boolean
  }>(),
  {
    closeOnBackdrop: true,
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
    <div v-if="open" class="ui-modal__backdrop" @click.self="closeOnBackdrop ? close() : null">
      <div class="ui-modal">
        <header class="ui-modal__header">
          <h3>{{ title }}</h3>
          <button class="ui-modal__close" type="button" @click="close">×</button>
        </header>
        <section class="ui-modal__body">
          <slot />
        </section>
        <footer class="ui-modal__footer">
          <slot name="footer" />
        </footer>
      </div>
    </div>
  </Teleport>
</template>

<style scoped>
.ui-modal__backdrop {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.45);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  z-index: 50;
}

.ui-modal {
  width: min(640px, 90vw);
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-3);
  overflow: hidden;
}

.ui-modal__header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 20px;
  border-bottom: 1px solid var(--color-border);
}

.ui-modal__header h3 {
  margin: 0;
  font-size: var(--font-size-lg);
}

.ui-modal__close {
  border: none;
  background: transparent;
  font-size: 22px;
  cursor: pointer;
  color: var(--color-text-muted);
}

.ui-modal__body {
  padding: 20px;
}

.ui-modal__footer {
  padding: 16px 20px;
  border-top: 1px solid var(--color-border);
  display: flex;
  justify-content: flex-end;
  gap: 12px;
}
</style>
