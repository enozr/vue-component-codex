<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    gap?: number
    align?: 'start' | 'center' | 'end' | 'stretch'
    justify?: 'start' | 'center' | 'end' | 'space-between'
    wrap?: boolean
  }>(),
  {
    gap: 12,
    align: 'center',
    justify: 'start',
    wrap: false,
  },
)
</script>

<template>
  <div
    class="ui-inline"
    :style="{
      gap: `${gap}px`,
      alignItems: align,
      justifyContent: justify,
      flexWrap: wrap ? 'wrap' : 'nowrap',
    }"
  >
    <slot />
  </div>
</template>

<style scoped>
.ui-inline {
  display: flex;
}
</style>
