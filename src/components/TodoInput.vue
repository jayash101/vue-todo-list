<template>
  <section class="add-todo-section">
    <section class="input-section">
      <input type="text" :placeholder="placeholder" v-model="modelValue" />

      <button @click="handleAdd">{{ btnText }}</button>
    </section>

    <span :class="{ hidden: !error }">{{ error }}</span>
  </section>
</template>

<script setup lang="ts">
const props = defineProps<{
  btnText: string;
  error: string;
  placeholder?: string;
}>();

const modelValue = defineModel<string>();

const emit = defineEmits<{
  (e: "add"): void;
  (e: "reset", value: string): void;
}>();

const handleAdd = () => {
  if (!modelValue) return;

  emit("add");
  emit("reset", "");
};
</script>

<style scoped>
.add-todo-section {
  display: flex;
  flex-direction: column;
  gap: 1vh;
}

.add-todo-section span {
  color: #cc0202;
  font-weight: 500;
  text-indent: 0.5vw;
}

.input-section {
  display: flex;
  align-items: center;
  gap: 1vw;
}

.input-section input {
  padding: 1vh 0.5vw;
  text-indent: 0.1rem;
  border: none;
  border-radius: 0.25vw;
  color: #2929bd;
  outline: 1px solid #29293d;
}

input:focus {
  outline: 2px solid #2929bd;
}

button {
  background-color: #2929bd;
  color: white;
  cursor: pointer;
  padding: 1vh 0.75vw;
  border: none;
  border-radius: 0.2vw;
}

button:hover {
  opacity: 0.8;
  filter: contrast(1.1);
}

.hidden {
  display: none;
}

@media (max-width: 768px) {
  .input-section {
    flex-direction: column;
    gap: 2vh;
  }

  .input-section input {
   padding: 1vh 1vw; 
   width: 90vw;
  }
  
  button {
    padding: 1vh 2vw;
    width: 90vw;
  }
}
</style>
