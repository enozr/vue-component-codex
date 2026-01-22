<script setup lang="ts">
import { onBeforeUnmount, watch } from 'vue'

const props = withDefaults(
  defineProps<{
    open: boolean
    title?: string
    position?: 'left' | 'right'
    width?: string | number
    closeOnBackdrop?: boolean
    closeOnEsc?: boolean
  }>(),
  {
    position: 'right',
    width: 420,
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

const drawerWidth = typeof props.width === 'number' ? `${props.width}px` : props.width
</script>

<template>
  <Teleport to="body">
    <div v-if="open" class="ui-drawer__backdrop" @click.self="closeOnBackdrop ? close() : null">
      <aside
        class="ui-drawer"
        :class="`ui-drawer--${position}`"
        :style="{ width: drawerWidth }"
        role="dialog"
        aria-modal="true"
      >
        <header class="ui-drawer__header">
          <h3>{{ title }}</h3>
          <div class="ui-drawer__actions">
            <slot name="header-actions" />
            <button class="ui-drawer__close" type="button" @click="close">×</button>
          </div>
        </header>
        <section class="ui-drawer__body">
          <slot />
        </section>
        <footer class="ui-drawer__footer">
          <slot name="footer" />
        </footer>
      </aside>
    </div>
  </Teleport>
</template>

<style scoped>
.ui-drawer__backdrop {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.45);
  z-index: 60;
  display: flex;
  justify-content: flex-end;
}

.ui-drawer {
  height: 100%;
  background: var(--color-surface);
  box-shadow: var(--shadow-3);
  display: flex;
  flex-direction: column;
  animation: slide-in 220ms var(--transition-fast);
}

.ui-drawer--left {
  margin-right: auto;
  animation: slide-in-left 220ms var(--transition-fast);
}

.ui-drawer__header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 18px 20px;
  border-bottom: 1px solid var(--color-border);
}

.ui-drawer__header h3 {
  margin: 0;
  font-size: var(--font-size-lg);
}

.ui-drawer__actions {
  display: inline-flex;
  align-items: center;
  gap: 10px;
}

.ui-drawer__close {
  border: none;
  background: transparent;
  font-size: 22px;
  cursor: pointer;
  color: var(--color-text-muted);
}

.ui-drawer__body {
  flex: 1;
  overflow: auto;
  padding: 20px;
}

.ui-drawer__footer {
  padding: 16px 20px;
  border-top: 1px solid var(--color-border);
  display: flex;
  justify-content: flex-end;
  gap: 12px;
}

@keyframes slide-in {
  from {
    transform: translateX(100%);
  }
  to {
    transform: translateX(0);
  }
}

@keyframes slide-in-left {
  from {
    transform: translateX(-100%);
  }
  to {
    transform: translateX(0);
  }
}
</style>
