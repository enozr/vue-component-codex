<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    gap?: number
    align?: 'start' | 'center' | 'end' | 'stretch'
  }>(),
  {
    gap: 16,
    align: 'stretch',
  },
)
</script>

<template>
  <div class="ui-stack" :style="{ gap: `${gap}px`, alignItems: align }">
    <slot />
  </div>
</template>

<style scoped>
.ui-stack {
  display: flex;
  flex-direction: column;
}
</style>
