<script setup>
import { onMounted, onUnmounted } from "vue";

onMounted(() => {
  console.log("Alert onMounted");
});
onUnmounted(() => {
  console.log("Alert unmounted");
});
</script>

<template>
  <div class="alert">
    <div>
      <div class="alert-icon">
        <slot name="icon" />
      </div>
      <div class="alert-content">
        <slot />
      </div>
      <div class="alert-actions">
        <slot name="actions" />
      </div>
    </div>
  </div>
</template>

<style>
.alert {
  display: flex;
  gap: 12px;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  max-width: 200px;
  align-items: center;
  justify-content: center;
  margin: 0 auto;
}
.alert-icon {
  flex-shrink: 0;
  text-align: center;
}
.alert-content {
  flex: 1;
}
.alert-actions {
  flex-shrink: 0;
}
</style>
