<template>
<div class="items-list">
  <slot v-for="item in props.items" :item="item" :key="item.key"/>
</div>
</template>
<script setup>
const props = defineProps({
  items: Array
})
</script>
<style scoped lang="scss">
.items-list{
  display: flex;
  flex-direction: row;
  gap: 10px;
  flex-wrap: wrap;
  align-items: flex-start;
}
</style>