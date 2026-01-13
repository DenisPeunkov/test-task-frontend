<template>
  <div :class="['container', {container_horizontal : horizontal}]">
    <slot></slot>
  </div>
</template>
<script setup>
const props = defineProps({
  horizontal: Boolean,
})
</script>
<style scoped lang="scss">
  .container{
    display: flex;
    flex-direction: column;
    gap: 10px;
    &_horizontal{
      flex-direction: row;
    }
  }
</style>