<template>
  <div :class="['item', {item_clickable: clickable}, {item_selected: selected}]">
    <span class="item__title">
      Item id: {{ item?.id }}
    </span>
    <span class="item__content">
      {{ item?.name }}
    </span>
  </div>
</template>
<script setup>
  const props = defineProps({
    selected: {
      require: false,
      type: Boolean
    },
    item: {
      require: false,
      type: Object
    },
    clickable: {
      require: false,
      type: Boolean,
    }
  })
</script>
<style scoped lang="scss">
  $primary-color: #334155;
  $hover-color: #F1F4F8;

  .item{
    border: 1px solid $primary-color;
    color: $primary-color;
    border-radius: 8px;
    display: flex;
    flex-direction: column;
    max-width: 150px;
    width: fit-content;
    overflow: hidden;
    &__title{
      width: 100%;
      font-weight: 700;
      padding: 5px;
      border-bottom: 1px solid $primary-color;
      transition: background-color 0.1s, color 0.1s;
    }
    &__content{
      padding: 10px;
      overflow: auto;
    }
    &_clickable {
    cursor: pointer;
    
      &:hover {
        background-color: $hover-color;
      }
    }

    &_selected {
      .item__title {
        background-color: $primary-color;
        color: white;
      }
    }
  }
</style>