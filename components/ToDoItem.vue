<script setup lang="ts">
import type { PropType } from "vue";

defineProps({
  todo: {
    type: Object as PropType<{ id: number; text: string; done: boolean }>,
    required: true,
  },
  onToggle: Function,
  onRemove: Function,
});
</script>

<template>
  <li>
    <input
      type="checkbox"
      :checked="todo.done"
      @change="onToggle && onToggle(todo.id)"
    />
    <span :style="{ textDecoration: todo.done ? 'line-through' : 'none' }">
      {{ todo.text }}
    </span>
    <button @click="onRemove && onRemove(todo.id)">✕</button>
  </li>
</template>
