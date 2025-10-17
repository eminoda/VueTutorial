<template>
  <div class="todo-app">
    <h1 class="title">Todo List</h1>
    <div class="input-group">
      <input
        type="text"
        v-model="newTodo"
        @keyup.enter="addNewTask"
        placeholder="Add a new task..."
        class="todo-input"
      />
      <button @click="addNewTask" class="add-btn">Add</button>
    </div>
    <ul class="todo-list">
      <li v-for="(item, index) in todos" :key="index" class="todo-item">
        <span>{{ item }}</span>
      </li>
      <li v-if="todos.length === 0" class="empty">No tasks yet.</li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const todos = ref<string[]>([]);
const newTodo = ref<string>('');

const addNewTask = () => {
  if (newTodo.value.trim()) {
    todos.value.push(newTodo.value.trim());
    newTodo.value = '';
  }
};
</script>

<style scoped>

</style>
