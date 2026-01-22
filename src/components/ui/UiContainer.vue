<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    size?: 'sm' | 'md' | 'lg' | 'xl'
  }>(),
  {
    size: 'lg',
  },
)
</script>

<template>
  <div class="ui-container" :class="`ui-container--${props.size}`">
    <slot />
  </div>
</template>

<style scoped>
.ui-container {
  margin: 0 auto;
  padding: 0 var(--space-6);
  width: 100%;
}

.ui-container--sm {
  max-width: 720px;
}

.ui-container--md {
  max-width: 960px;
}

.ui-container--lg {
  max-width: 1200px;
}

.ui-container--xl {
  max-width: 1400px;
}
</style>
