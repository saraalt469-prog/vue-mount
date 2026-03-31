<script setup>
import { RouterLink, RouterView } from "vue-router";
import ALERT from "./components/ALERT.vue";
import UserProvider from "./components/UserProvider.vue";
</script>

<template>
  <div>
    <ALERT>
      <template #icon>
        <img
          class="icon"
          src="https://i.pinimg.com/736x/f3/17/9a/f3179a6adf4645ebd56336dce1120ad8.jpg"
          alt=""
        />
      </template>
      простое сообщение
      <template #actions>
        <button>Click</button>
      </template>
    </ALERT>
  </div>

  <div>
    <UserProvider v-slot="{ users }">
      <ul>
        <li v-for="user in users" :key="user.id">
          {{ user.name }}
          {{ user.age }}
        </li>
      </ul>
    </UserProvider>
  </div>
</template>

<style>
.icon {
  max-width: 100px;
}
li {
  border: 1px solid black;
  max-width: 100px;
}
ul {
  max-width: 130px;
  margin: 100px auto;
}
</style>
