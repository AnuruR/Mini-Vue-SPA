<script setup lang="ts">
import { ref, inject, type Ref } from 'vue';

const theme = inject<any>('themes');
const categories = inject<string[]>("categories", []);
const selectedCategory = inject("selectedCategory");
</script>
<template>
  <select v-model="selectedCategory" placeholder="Select a category"
    class="bg-gray-100 hover:bg-gray-200 text-black font-medium py-2 px-4 rounded transition-all duration-200">
    <option value="">All Categories</option>
    <option v-for="cat in categories" :key="cat" :value="cat">
      {{ cat.charAt(0).toUpperCase() + cat.slice(1) }}
    </option>
  </select>

</template>