<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    size?: 'sm' | 'md' | 'lg'
  }>(),
  {
    size: 'md',
  },
)
</script>

<template>
  <div class="ui-spinner" :class="`ui-spinner--${props.size}`" aria-label="loading"></div>
</template>

<style scoped>
.ui-spinner {
  border-radius: 50%;
  border: 2px solid rgba(47, 107, 255, 0.2);
  border-top-color: var(--color-primary);
  animation: spin 0.8s linear infinite;
}

.ui-spinner--sm {
  width: 16px;
  height: 16px;
}

.ui-spinner--md {
  width: 22px;
  height: 22px;
}

.ui-spinner--lg {
  width: 30px;
  height: 30px;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
</style>
