<script setup>
import { ref } from "vue";

const users = ref([
  {
    id: 1,
    name: "Vasia",
    age: 30,
  },
  {
    id: 2,
    name: "Misha",
    age: 27,
  },
  {
    id: 3,
    name: "Lesha",
    age: 19,
  },
]);
</script>

<template>
  <slot :users="users"></slot>
</template>

<style></style>
