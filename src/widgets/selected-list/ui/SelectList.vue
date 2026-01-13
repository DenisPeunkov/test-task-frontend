<template>
  <ContentWrapper>
    <div class="selected-item">
      <ItemCard 
        v-if="selectedItem?.id"
        :item="selectedItem" 
      />
      <span v-else>Нет выбранных элементов</span>
    </div>
    <ItemsList :items="items">
      <template #default="{ item }">
        <ItemCard 
          clickable
          :selected="item.id === selectedItem?.id"
          :item="item" 
          @click="() => handleSelect(item)" 
        />
      </template>
    </ItemsList>
  </ContentWrapper>
</template>
<script setup>
import { ContentWrapper } from '@/shared/UI/content-wrapper';
import { useSelected } from '../model/selected-list.store';
import { ItemCard } from '@/shared/UI/item-card';
import { ItemsList } from '@/shared/UI/items-list';
import { ref } from 'vue';

const { items } = useSelected()

const selectedItem = ref({})

const handleSelect = (item) => {
  if (selectedItem?.value.id === item.id) {
    selectedItem.value = {}
  } else {
    selectedItem.value = item
  }
}
</script>
<style scoped lang="scss">
.selected-item{
  border-bottom: 1px solid #334155;
  padding: 10px;
}
</style>