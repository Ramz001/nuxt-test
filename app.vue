<script setup lang="ts">
import { ref } from "vue";
import { useTodos } from "~/composables/useTodos";

const { todos, addTodo, toggleTodo, removeTodo } = useTodos();
const newTodo = ref("");

function submit() {
  if (newTodo.value.trim() === "") return;
  addTodo(newTodo.value);
  newTodo.value = "";
}
</script>

<template>
  <div>
    <NuxtRouteAnnouncer />
    <h1>Nuxt 3 Todo App</h1>

    <form @submit.prevent="submit">
      <input v-model="newTodo" placeholder="Add a todo" />
      <button type="submit">Add</button>
    </form>

    <ul>
      <ToDoItem
        v-for="todo in todos"
        :key="todo.id"
        :todo="todo"
        :onToggle="toggleTodo"
        :onRemove="removeTodo"
      />
    </ul>
  </div>
</template>