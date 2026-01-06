<template>
  <section class="app">
    <header>
      <nav class="sidebar">
        <button
          style="text-transform: capitalize"
          v-for="f in filters"
          :key="f"
          :class="{ active: filter === f }"
          @click="
            {
              {
                filter = f as Filter;
              }
            }
          "
        >
          {{ f }}
        </button>

        <section class="output">
          {{ filter !== "all" ? filter : "total tasks" }}:
          {{ filteredTodos.length }} {{ filter !== "all" ? "/" : " " }}
          {{ filter !== "all" ? todos.length : "" }}
        </section>
      </nav>
    </header>

    <main>
      <TodoInput
        v-model="newTodo"
        :btn-text="'Add Todo'"
        :placeholder="'Add a todo here'"
        :error="error"
        @add="addTodo"
      />

      <section class="display-todo-section">
        <ul>
          <h2>{{ filter }} list</h2>

          <section class="all-lists">
            <TodoItem
              v-for="todo in filteredTodos"
              :key="todo.id"
              :todo="todo"
              @remove="deleteTodo(todo.id.toString())"
            />
          </section>

          <span class="empty-display" :class="{ hidden: todos.length > 0 }"
            >Empty</span
          >
        </ul>
      </section>
    </main>
  </section>
</template>

<script setup lang="ts">
import TodoItem from "./components/TodoItem.vue";
import TodoInput from "./components/TodoInput.vue";

import { computed, ref, watch } from "vue";
import type { Filter, Todo } from "./types/todo.types";

const filters = ["all", "active", "completed"];

const savedTodos = localStorage.getItem("todos");

const error = ref<string>("");

const newTodo = ref<string>("");

const todos = ref<Todo[]>(savedTodos ? JSON.parse(savedTodos) : []);

watch(
  todos,
  (newTodo) => {
    localStorage.setItem("todos", JSON.stringify(newTodo));
  },
  // deep mutation
  { deep: true }
);

const filter = ref<Filter>("all");

const addTodo = () => {
  error.value = "";

  if (!newTodo.value.trim()) {
    error.value = "Please enter some text";
    return;
  }

  todos.value.push({
    id: Date.now(),
    text: newTodo.value,
    done: false,
  });

  sortTodoByLatest();

  newTodo.value = "";
};

const sortTodoByLatest = () => {
  return todos.value.sort((a, b) => b.id - a.id);
};

const deleteTodo = (id: string) => {
  todos.value = todos.value.filter((todo) => todo.id.toString() !== id);
};

const filteredTodos = computed(() => {
  // only return todos which is not done
  if (filter.value === "active") {
    return todos.value.filter((todo) => !todo.done);
  }

  // only return todos which is done
  if (filter.value === "completed") {
    return todos.value.filter((todo) => todo.done);
  }

  return todos.value;
});
</script>

<style scoped>
.app {
  width: 100vw;
  min-height: 100vh;
  background-color: #f8fafc;
  display: flex;
  font-family: "Poppins", system-ui, sans-serif;
  color: #1e293b;
}

header {
  background-color: #fff;
  border-radius: 12px;
  box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  height: fit-content;
  width: 20vw;
  padding: 32px 16px;
  margin: 24px 0 24px 24px;
  border: 1px solid #e2e8f0;
}

.sidebar {
  display: flex;
  flex-direction: column;
  gap: 12px;
  width: 100%;
}

main {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 32px;
  padding: 48px;
}

.app button {
  background-color: #2563eb;
  color: white;
  cursor: pointer;
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  font-weight: 500;
  transition: all 0.2s ease;
  box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
}

.app button:hover:not(.active) {
  background-color: #f1f5f9;
  color: #1e293b;
}

.app button.active {
  background-color: #eff6ff;
  color: #2563eb;
  font-weight: 600;
  box-shadow: inset 4px 0 0 #2563eb;
}

.app button:hover {
  background-color: #1d4ed8;
  transform: translateY(-1px);
  box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
}

.app button:active {
  transform: translateY(0);
}

.display-todo-section {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  padding: 24px;
  min-height: 50vh;
  border: 1px solid #e2e8f0;
}

.display-todo-section ul {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 0;
  width: 35vw;
}

.display-todo-section ul h2 {
  color: #1e293b;
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 16px;
  letter-spacing: -0.025em;
  text-transform: capitalize;
}

.all-lists {
  display: flex;
  flex-direction: column;
  gap: 12px;
  width: auto;
  max-height: 60vh;
  overflow-y: auto;
  padding-right: 0.5rem;
}

.all-lists::-webkit-scrollbar {
  width: 6px;
}

.all-lists::-webkit-scrollbar-thumb {
  background-color: #cbd5e1;
  border-radius: 10px;
}

.all-lists .list-item.active {
  background-color: #eff6ff;
  border-left: 4px solid #2563eb;
}

.output {
  color: #2563eb;
  font-weight: 700;
  font-size: 1.1rem;
  text-transform: uppercase;
}

.hidden {
  display: none;
}

@media (max-width: 768px) {
  .app {
    flex-direction: column;
  }

  header {
    width: calc(100% - 32px);
    margin: 16px auto;
    position: sticky;
    top: 10px;
    z-index: 100;
  }

  .sidebar {
    width: fit-content;
    flex-direction: row;
    overflow-x: auto;
    padding-bottom: 8px;
    scrollbar-width: none;
    align-items: center;
  }

  .sidebar::-webkit-scrollbar {
    display: none;
  }

  .app button {
    white-space: nowrap;
    padding: 8px 16px;
    font-size: 0.85rem;
  }

  .app button.active {
    box-shadow: inset 0 -3px 0 #2563eb;
  }

  .output {
    display: none;
  }

  main {
    padding: 16px;
    gap: 20px;
    width: 100%;
  }

  .display-todo-section {
    width: 100%;
    padding: 16px;
    max-width: none;
  }

  .display-todo-section ul {
    width: 100%;
    padding: 0;
  }

  .all-lists {
    width: 100%;
    padding-right: 0;
  }
}
</style>
