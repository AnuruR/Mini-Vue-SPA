<script setup lang="ts">
import { openBlock, ref } from 'vue';
import { inject } from 'vue';

const theme = inject<any>('themes');
const AddToCartCount = inject<number>('AddToCartCount');
const toggleCart = inject<() => void>('toggleCart');

</script>
<template>
    <button @click="toggleCart" :class="theme.button"
        class="flex items-center gap-2 font-bold text-lg py-2 px-4 rounded-lg shadow hover:scale-105 transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:ring-offset-2">
        <img src="./Cart Dark Theme.svg" alt="Cart" class="w-8 h-8 object-contain" />
        <span class="ml-1">{{ AddToCartCount }}</span>
    </button>
</template>