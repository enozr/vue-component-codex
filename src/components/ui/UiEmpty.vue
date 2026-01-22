<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    title?: string
    description?: string
  }>(),
  {
    title: '暂无内容',
    description: '可以尝试调整筛选条件或创建新的资源。',
  },
)
</script>

<template>
  <div class="ui-empty">
    <div class="ui-empty__icon"></div>
    <h3 class="ui-empty__title">{{ title }}</h3>
    <p class="ui-empty__description">{{ description }}</p>
    <slot />
  </div>
</template>

<style scoped>
.ui-empty {
  text-align: center;
  padding: 32px 24px;
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  border: 1px dashed var(--color-border);
  color: var(--color-text-muted);
}

.ui-empty__icon {
  width: 60px;
  height: 60px;
  margin: 0 auto 16px;
  border-radius: 18px;
  background: linear-gradient(135deg, rgba(47, 107, 255, 0.2), rgba(122, 163, 255, 0.35));
}

.ui-empty__title {
  font-size: var(--font-size-lg);
  color: var(--color-text);
  margin: 0 0 6px;
}

.ui-empty__description {
  margin: 0 0 12px;
  font-size: var(--font-size-sm);
}
</style>
