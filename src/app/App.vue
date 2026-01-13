<template>
  <ContentWrapper horizontal>
    <MultiSelectedList/>
    <Divider/>
    <SelectList/>
  </ContentWrapper>
</template>
<script setup lang="ts">
  import { MultiSelectedList } from '@/widgets/multi-selected-list';
  import { SelectList } from '@/widgets/selected-list';
  import { ContentWrapper } from '@/shared/UI/content-wrapper';
</script>
