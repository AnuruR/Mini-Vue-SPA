<script setup lang="ts">
import { ref } from 'vue';
import { inject } from 'vue';

const theme = inject<any>('themes');
</script>
<template>
          <button
            :class="theme.button" class="mt-4 w-full text-white font-medium py-2 px-4 rounded transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
            Available Categories
          </button>

</template>