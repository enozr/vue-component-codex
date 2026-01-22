<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    src?: string
    name?: string
    size?: 'sm' | 'md' | 'lg'
  }>(),
  {
    size: 'md',
  },
)

const initials = (() => {
  if (!props.name) return ''
  return props.name
    .split(' ')
    .map((part) => part[0])
    .slice(0, 2)
    .join('')
    .toUpperCase()
})()
</script>

<template>
  <div class="ui-avatar" :class="`ui-avatar--${size}`">
    <img v-if="src" :src="src" :alt="name || 'avatar'" />
    <span v-else>{{ initials }}</span>
  </div>
</template>

<style scoped>
.ui-avatar {
  border-radius: 50%;
  background: linear-gradient(135deg, #2f6bff, #7aa3ff);
  color: #ffffff;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  overflow: hidden;
}

.ui-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.ui-avatar--sm {
  width: 28px;
  height: 28px;
  font-size: 12px;
}

.ui-avatar--md {
  width: 36px;
  height: 36px;
  font-size: 14px;
}

.ui-avatar--lg {
  width: 48px;
  height: 48px;
  font-size: 16px;
}
</style>
