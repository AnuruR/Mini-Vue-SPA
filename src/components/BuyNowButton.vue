<script setup lang="ts">
import { ref, inject, type Ref } from 'vue';

const props = defineProps({
  product: {
    type: Object,
    required: true
  }
});

const theme = inject<any>('themes');
const buyNow = inject<(product: any) => void>('buyNow');

</script>
<template>
  <button @click="buyNow?.(product)" :class="theme.button"
    class="mt-4 w-full text-white font-medium py-2 px-4 rounded transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
    Buy Now
  </button>
</template>