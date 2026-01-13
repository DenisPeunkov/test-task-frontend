<template>
  <ContentWrapper>
  <div class="selected-items">
    <ItemsList v-if="selectedItemsMap.size" :items="selectedItems">
      <template #default="{ item }">
        <ItemCard 
          :item="item" 
        />
      </template>
    </ItemsList>
    <span v-else>Нет выбранных элементов</span>
    <span>Выбрано: {{ selectedItemsMap.size }}/{{ maxSelectedItems }}</span>
  </div>
  <ItemsList :items="items">
    <template #default="{ item }">
      <ItemCard 
        clickable
        :selected="selectedItemsMap.has(item.id)"
        :item="item" 
        @click="() => handleSelect(item)" 
      />
    </template>
  </ItemsList>
  </ContentWrapper>
</template>
<script setup>
import { ContentWrapper } from '@/shared/UI/content-wrapper';
import { useMultiSelected } from '../model/milti-selected-list.store';
import { ItemsList } from '@/shared/UI/items-list';
import { ItemCard } from '@/shared/UI/item-card';
import { computed } from 'vue';

const {items, selectedItemsMap} = useMultiSelected()
const  maxSelectedItems = 6

const selectedItems = computed(() => Array.from(selectedItemsMap.values()));

const handleSelect = (item) => {
  if (selectedItemsMap.has(item.id)) {
    selectedItemsMap.delete(item.id);
  } 
  else if (selectedItemsMap.size < maxSelectedItems){
    selectedItemsMap.set(item.id, item);
  } 
  else {
    console.log("Превышено количество элементов")
  }
}
</script>
<style scoped lang="scss">
.selected-items{
  border-bottom: 1px solid #334155;
  padding: 10px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
</style>
