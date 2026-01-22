<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div class="app">
    <header class="app-header">
      <div class="brand">
        <span class="brand__mark"></span>
        <div>
          <strong>Cloud Platform UI</strong>
          <span class="brand__subtitle">MVP Components</span>
        </div>
      </div>
      <nav class="app-nav">
        <RouterLink to="/">Components</RouterLink>
        <RouterLink to="/about">About</RouterLink>
      </nav>
    </header>
    <main class="app-main">
      <RouterView />
    </main>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
}

.app-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 36px;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--color-border);
  position: sticky;
  top: 0;
  z-index: 20;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 12px;
}

.brand__mark {
  width: 36px;
  height: 36px;
  border-radius: 14px;
  background: conic-gradient(from 120deg, #2f6bff, #7aa3ff, #2f6bff);
  box-shadow: var(--shadow-1);
}

.brand__subtitle {
  display: block;
  font-size: var(--font-size-xs);
  color: var(--color-text-muted);
}

.app-nav {
  display: flex;
  gap: 14px;
  font-size: var(--font-size-sm);
}

.app-nav a {
  padding: 6px 12px;
  border-radius: var(--radius-pill);
  color: var(--color-text);
  transition: background var(--transition-fast), color var(--transition-fast);
}

.app-nav a.router-link-exact-active {
  background: rgba(47, 107, 255, 0.12);
  color: var(--color-primary);
}

.app-main {
  padding: 32px 0 64px;
}
</style>
