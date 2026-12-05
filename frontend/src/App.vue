<script setup>
import PredictionComponent from "./components/PredictionComponent.vue";
import ThemeToggle from "./components/ThemeToggle.vue";
</script>

<template>
  <main class="app-shell">
    <div class="app-header">
      <ThemeToggle />
    </div>
    <PredictionComponent />
  </main>
</template>

<style scoped>
.app-shell {
  min-height: 100svh;
  display: flex;
  flex-direction: column;
}

.app-header {
  display: flex;
  justify-content: flex-end;
  padding: 20px 24px 0;
}
</style>