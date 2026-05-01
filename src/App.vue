<script setup lang="ts">
import { ref, computed, onMounted, provide } from "vue";
import AddToCartButton from "./components/AddToCartButton.vue";
import BuyNowButton from "./components/BuyNowButton.vue";




interface Producteee {
  id: number;
  title: string;
  description: string;
  price: number;
  thumbnail: string;
  category: string;
}

const errmsg = ref("");
const productoo = ref<Producteee[]>([]);

const isDark = ref(false);
const toggleTheme = () => isDark.value = !isDark.value;

const UserSearchedTerm = ref("");
const UserSelectedCategory = ref("");

const FilterProducts = computed(() => {
  const MatchingTerm = {Boolean}
  // Using .includes() allows for "partial matches,"
})


const theme = computed(() => {
  if (isDark.value) {
    // DARK MODE COLORS
    return {
      page: "bg-gray-700 text-white",
      card: "bg-emerald-800 border-emerald-700 hover:shadow-white-900 text-white",
      imageBg: "bg-emerald-100",
      textMuted: "text-white",
      button: "bg-emerald-700 hover:bg-emerald-600 text-white"
    };
  } else {
    // LIGHT MODE COLORS
    return {
      page: "bg-white text-emerald-900",
      card: "bg-white border-emerald-200 hover:shadow-lg text-emerald-900",
      imageBg: "bg-emerald-100",
      textMuted: "text-black",
      button: "bg-emerald-600 hover:bg-emerald-700 text-white"
    };
  }
});

provide('themes', theme);

const fetchproduct = async () => {
  try {
    const response = await fetch("https://dummyjson.com/products?limit=8");
    const data = await response.json();
    productoo.value = data.products;
  } catch (error) {
    console.error("Failed to fetch data");
    errmsg.value = "OH OH. ERROR!";
  }
};

onMounted(() => {
  fetchproduct();
});
</script>

<template>
  <div :class="theme.page" class="min-h-screen transition-all duration-300">
    
    <h1 class="text-4xl md:text-5xl font-extrabold text-center my-10 tracking-tight">
      OrderIt
    </h1>

    <div class="flex justify-center mb-8">
      <button @click="toggleTheme" :class="theme.button" class="font-medium py-2 px-4 rounded transition-all duration-200">
        {{ isDark ? 'Switch to Light' : 'Switch to Dark' }}
      </button>
    </div>

    <div class="max-w-7xl mx-auto px-4 py-8">
      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">

        <div v-for="product in productoo" :key="product.id"
          :class="theme.card"
          class="rounded-lg shadow-md border flex flex-col transition-all duration-300
          hover:scale-105 hover:z-10 cursor-pointer">
          
          <img :src="product.thumbnail" :alt="product.title"
               :class="theme.imageBg"
               class="w-full h-48 object-cover object-center" />

          <div class="p-5 flex flex-col grow">
            <h1 class="text-lg font-semibold line-clamp-1" :title="product.title">
              {{ product.title }}
            </h1>

            <p :class="theme.textMuted" class="mt-2 text-sm line-clamp-2 grow">
              {{ product.description }}
            </p>

            <div class="mt-4 text-xl font-bold mb-4">
              ${{ product.price }}
            </div>

            <AddToCartButton/>
            <BuyNowButton :theme="theme" />

          </div>
        </div>

      </div>
    </div>
  </div>
</template>