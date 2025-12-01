<script setup lang="ts">
// TypeScript "на льоту" визначає тип пропсів
// Тепер VUE буде очікувати, що 'username' - це ЗАВЖДИ рядок
// а 'isActive' - ЗАВЖДИ булеве значення.
defineProps<{
  username: string
  isActive: boolean
}>()
</script>

<template>
  <div class="user-card" :class="{ active: isActive }">
    <h3>{{ username }}</h3>
    <p>Статус: {{ isActive ? 'Онлайн' : 'Офлайн' }}</p>
  </div>
</template>

<style scoped>
.user-card {
  border: 1px solid var(--color-border);
  border-left: 4px solid #999;
  padding: 12px;
  margin-top: 10px;
  border-radius: 6px;
  background-color: var(--color-background);
  transition: all 0.3s ease;
}

.user-card h3 {
  margin: 0 0 5px 0;
  color: var(--color-heading);
  font-size: 1.1em;
}

.user-card p {
  margin: 0;
  color: var(--color-text);
  font-size: 0.95em;
}

.user-card.active {
  border-left-color: #52c41a;
  background: linear-gradient(
    to right,
    rgba(82, 196, 26, 0.1),
    transparent
  );
  box-shadow: 0 2px 6px rgba(82, 196, 26, 0.2);
}

.user-card.active h3 {
  color: #52c41a;
}

/* Темна тема */
@media (prefers-color-scheme: dark) {
  .user-card {
    border-color: var(--color-border);
  }

  .user-card.active {
    background: linear-gradient(
      to right,
      rgba(82, 196, 26, 0.15),
      transparent
    );
    box-shadow: 0 2px 6px rgba(82, 196, 26, 0.15);
  }
}

/* Hover ефект */
@media (hover: hover) {
  .user-card {
    cursor: pointer;
  }

  .user-card:hover {
    box-shadow: 0 4px 12px var(--color-border-hover);
    transform: translateY(-2px);
  }
}
</style>
