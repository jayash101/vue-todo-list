<template>
  <li>
    <div class="todo-content">
      <input v-model="todo.done" type="checkbox" />

      <span :class="{ done: todo.done }">
        {{ todo.text }}
      </span>
    </div>

    <button @click="emit('remove')">
      <ion-icon name="trash-outline"></ion-icon>
    </button>
  </li>
</template>

<script setup lang="ts">
import type { Todo } from "../types/todo.types";

defineProps<{
  todo: Todo;
}>();

const emit = defineEmits<{
  (e: "remove"): void;
}>();
</script>

<style scoped>
li {
  background: #2969ad;
  background: linear-gradient(
    270deg,
    rgba(41, 105, 173, 1) 0%,
    rgba(93, 93, 150, 1) 35%,
    rgb(52, 52, 203) 100%
  );
  color: #fff;
  padding: 1.2vh 1.5vh;
  border-radius: 4px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.todo-content {
  display: flex;
  align-items: center;
  gap: 0.5vw;
}

.todo-content input {
  border: none;
  accent-color: lightblue;
}

.todo-content input:hover {
  outline: none;
}

li button {
  background-color: #f23;
  padding: 1vh 0.6vw;

  ion-icon {
    font-size: 1rem;
  }
}

li button:hover {
  opacity: 0.9;
  filter: contrast(1.5);
}

.done {
  text-decoration: line-through;
}
</style>
