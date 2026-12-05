<script setup>
import { ref, onMounted } from "vue";

const isDark = ref(false);

const applyTheme = (dark) => {
  const root = document.documentElement;
  if (dark) {
    root.classList.add("dark");
    root.classList.remove("light");
  } else {
    root.classList.add("light");
    root.classList.remove("dark");
  }
  localStorage.setItem("theme", dark ? "dark" : "light");
};

const toggleTheme = () => {
  isDark.value = !isDark.value;
  applyTheme(isDark.value);
};

onMounted(() => {
  const saved = localStorage.getItem("theme");
  if (saved === "dark") {
    isDark.value = true;
    applyTheme(true);
  } else if (saved === "light") {
    isDark.value = false;
    applyTheme(false);
  } else {
    // No saved preference — follow system
    isDark.value = window.matchMedia("(prefers-color-scheme: dark)").matches;
  }
});
</script>

<template>
  <button
    type="button"
    class="theme-toggle"
    :aria-label="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
    :title="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
    @click="toggleTheme"
  >
    <span v-if="isDark" class="toggle-icon" aria-hidden="true">☀️</span>
    <span v-else class="toggle-icon" aria-hidden="true">🌙</span>
    <span class="toggle-label">{{ isDark ? "Light" : "Dark" }}</span>
  </button>
</template>

<style scoped>
.theme-toggle {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 18px;
  border-radius: 999px;
  border: 1px solid var(--border);
  background: var(--bg);
  color: var(--text-h);
  font: inherit;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease,
    transform 0.2s ease;
}

.theme-toggle:hover {
  border-color: var(--accent-border);
  box-shadow: 0 0 0 3px var(--accent-bg);
  transform: translateY(-1px);
}

.toggle-icon {
  font-size: 1.1rem;
  line-height: 1;
}

.toggle-label {
  line-height: 1;
}
</style>