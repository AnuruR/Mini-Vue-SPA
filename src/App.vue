<script setup lang="ts">
import { ref, computed, onMounted, provide } from "vue";
import AddToCartButton from "./components/AddToCartButton.vue";
import BuyNowButton from "./components/BuyNowButton.vue";
import CategoryButton from "./components/CategoryButton.vue";
import CartButton from "./components/CartButton.vue";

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

const availableCategories = computed(() => {
  return [... new Set(productoo.value.map(pro => pro.category))];
});

const filteredProducts = computed(() => {
  return productoo.value.filter((filteredThisProduct) => {
    const MatchTerm = filteredThisProduct.title.toLowerCase().includes(UserSearchedTerm.value.toLowerCase());
    const MatchCategory = UserSelectedCategory.value == "" || UserSelectedCategory.value == filteredThisProduct.category
    return MatchTerm && MatchCategory;
  });
});

provide("selectedCategory", UserSelectedCategory);
provide("categories", availableCategories);
provide("searchTerm", UserSearchedTerm);


//*********************************
const AddToCartCount = computed(() => {
  return cartElements.value.length;
});
const AddToCart = (addProduct: Producteee) => {
  cartElements.value.push(addProduct)
}
const deleteFromCart = (index: number) => {
  cartElements.value.splice(index, 1);
}
provide("AddToCart", AddToCart);
provide("AddToCartCount", AddToCartCount);
provide("deleteFromCart", deleteFromCart);
//*********************************

const cartElements = ref<Producteee[]>([]);

//*********************************
const cartToggleState = ref(false);
const toggleCart = () => {
  cartToggleState.value = !cartToggleState.value;
};
provide("cartToggleState", cartToggleState);
provide("toggleCart", toggleCart);
//*********************************
const totalPrice = computed(() => {
  return cartElements.value.reduce((sum, item) => sum + item.price, 0);
});
//*********************************
const clickedCard = ref<Producteee | null>(null);
const cardClicked = ref(false);
const isCardClicked = (productToDisplay: Producteee | null = null) => {
  clickedCard.value = productToDisplay;
  cardClicked.value = !cardClicked.value;
}

//*********************************
const buyNowClicked = ref(false);
const buyNow = (productToBuy: Producteee) => {
  buyNowClicked.value = true;
  AddToCart(productToBuy);

  cardClicked.value = false;
  cartToggleState.value = false;
}
provide("buyNowClicked", buyNowClicked);
provide("buyNow", buyNow);

//*********************************
const checkoutMsg = ref("");
const checkout = () => {
  buyNowClicked.value = false;
  cartElements.value = [];
  checkoutMsg.value = "Thank you for your purchase!";
  alert(checkoutMsg.value);
}
//*********************************


const theme = computed(() => {
  if (isDark.value) {
    // DARK MODE COLORS
    return {
      page: "bg-gray-700 text-white",
      card: "bg-emerald-800 border-emerald-700 hover:shadow-white-900 text-white",
      imageBg: "bg-emerald-100",
      textMuted: "text-white",
      button: "bg-emerald-700 hover:bg-emerald-600 text-white",
      input: "bg-gray-600 text-white placeholder-gray-300 border-gray-500 focus:ring-emerald-400",
    };
  } else {
    // LIGHT MODE COLORS
    return {
      page: "bg-white text-emerald-900",
      card: "bg-white border-emerald-200 hover:shadow-lg text-emerald-900",
      imageBg: "bg-emerald-100",
      textMuted: "text-black",
      button: "bg-emerald-600 hover:bg-emerald-700 text-white",
      input: "bg-white text-emerald-900 placeholder-gray-400 border-emerald-300 focus:ring-emerald-500",
    };
  }
});

provide('themes', theme);

const fetchproduct = async () => {
  try {
    const response = await fetch("https://dummyjson.com/products?limit=50");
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

    <div class="relative py-10 px-4 md:px-10">
      <h1 class="text-4xl md:text-5xl font-extrabold text-center tracking-tight">
        OrderIt
      </h1>

      <div class="fixed top-10 right-6 md:right-10 flex items-center font-bold text-xl z-50" :class="theme.textMuted">
        <button v-if="buyNowClicked" @click="buyNowClicked = false"
          class="text-sm font-bold tracking-widest hover:text-emerald-500 uppercase transition-colors"
          :class="theme.textMuted">
          HOME
        </button>

        <div v-if="!buyNowClicked">
          <CartButton />
        </div>
      </div>



    </div>
    <div v-if="!buyNowClicked">
      <div class="flex justify-center mb-8 gap-6 *:flex-wrap px-4 md:px-10">
        <button @click="toggleTheme" :class="theme.button"
          class="font-medium py-2 px-4 rounded transition-all duration-200">
          {{ isDark ? 'Switch to Light' : 'Switch to Dark' }}
        </button>

        <input v-model="UserSearchedTerm" type="text" placeholder="Search products..." :class="theme.input"
          class="flex-1 border rounded px-4 py-2 text-sm focus:outline-none focus:ring-2 transition-colors duration-200" />
        <CategoryButton />
        <span class="self-center text-sm font-medium opacity-70 whitespace-nowrap">
          {{ filteredProducts.length }} result{{ filteredProducts.length !== 1 ? "s" : "" }}
        </span>

      </div>

      <div class="max-w-7xl mx-auto px-4 py-8">
        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">

          <div v-for="product in filteredProducts" :key="product.id" @click="isCardClicked(product)" :class="theme.card"
            class="rounded-lg shadow-md border flex flex-col transition-all duration-300
          hover:scale-105 hover:z-10 cursor-pointer">

            <img :src="product.thumbnail" :alt="product.title" :class="theme.imageBg"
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
              <div @click.stop class="flex flex-col gap-2">
                <AddToCartButton :product="product" />
                <BuyNowButton :product="product" />
              </div>

            </div>
          </div>

        </div>
      </div>
    </div>

    <div v-if="buyNowClicked" class="p-4">
      <div class="p-4">
        <button @click="toggleTheme" :class="theme.button"
          class="font-medium py-2 px-4 rounded transition-all duration-200">
          {{ isDark ? 'Switch to Light' : 'Switch to Dark' }}
        </button>
      </div>
      <div class="p-4">
        <h2 class="text-3xl font-bold">Checking-Out</h2>
      </div>
      <div class="max-w-7xl mx-auto px-4 py-8 flex flex-col md:flex-row gap-10">
        <div class="w-full md:w-3/5">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">

            <div v-for="product in cartElements" :key="product.id" :class="theme.card"
              class="rounded-lg shadow-md border flex flex-col p-5">

              <img :src="product.thumbnail" :alt="product.title" :class="theme.imageBg"
                class="w-full h-48 object-cover object-center rounded" />

              <div class="flex flex-col grow mt-4">
                <h1 class="text-lg font-semibold line-clamp-1" :title="product.title">{{ product.title }}</h1>
                <p :class="theme.textMuted" class="mt-2 text-sm line-clamp-2 grow">{{ product.description }}</p>
                <div class="mt-4 text-xl font-bold mb-4">${{ product.price }}</div>

              </div>
            </div>

          </div>
        </div>

        <div class="w-full md:w-2/5">
          <div :class="theme.card" class="p-5 shadow-lg border-4 rounded-sm flex flex-col gap-5">

            <h2 class="text-2xl font-black text-center tracking-wide uppercase">
              Cart Details
            </h2>

            <div :class="theme.page" class="p-4 min-h-75 flex flex-col gap-3 rounded-sm border border-emerald-500/20">
              <div v-for="(item, index) in cartElements" :key="index"
                class="flex justify-between items-start font-medium text-sm">
                <span class="pr-4 leading-tight">{{ item.title }}</span>
                <span class="font-bold whitespace-nowrap">${{ item.price }}</span>
              </div>
            </div>

            <div class="flex gap-3 h-14">
              <div :class="theme.page"
                class="border border-emerald-500/20 font-black text-xl sm:text-2xl flex items-center justify-center w-1/3 rounded-sm uppercase tracking-wider">
                Total
              </div>
              <div :class="theme.page"
                class="border border-emerald-500/20 font-black text-xl sm:text-2xl flex items-center justify-end px-4 w-2/3 rounded-sm">
                ${{ totalPrice.toFixed(2) }}
              </div>
            </div>

            <button :class="theme.button" @click="checkout"
              class="w-full py-4 font-bold text-xl uppercase tracking-widest transition-colors rounded-sm shadow-md mt-2">
              Checkout
            </button>

          </div>
        </div>
      </div>
    </div>
    <div :class="[
      cartToggleState ? 'translate-x-0' : 'translate-x-full',
      theme.page
    ]"
      class="fixed top-0 right-0 h-full w-80 sm:w-96 shadow-2xl z-50 transform transition-transform duration-300 ease-in-out flex flex-col border-l border-emerald-500/20 p-6 overflow-y-auto">
      <div class="flex justify-between items-center pb-4 mb-4 border-b border-emerald-500/20">
        <h2 class="text-xl font-bold">Your Cart</h2>
        <button @click="toggleCart"
          class="text-3xl font-bold leading-none hover:text-red-500 transition-colors focus:outline-none">
          &times;
        </button>
      </div>
      <div v-if="cartElements.length === 0">
        <p> Your Cart is empty</p>
      </div>
      <div v-else>
        <p class="font-bold text-lg">Your Cart has {{ AddToCartCount }} items </p>
        <div v-for="(item, index) in cartElements" :key="index"
          class="group flex justify-between items-center p-3 mb-2 rounded-lg transition-colors duration-200 hover:bg-emerald-500/10">
          <p class="pr-2">{{ item.title }} - ${{ item.price }}</p>
          <button @click="deleteFromCart(index)"
            class="opacity-0 group-hover:opacity-100 text-red-500 border border-red-500 rounded-full w-6 h-6 flex items-center justify-center text-lg leading-none focus:outline-none transition-all duration-200 hover:bg-red-500 hover:text-white shrink-0">
            &minus;
          </button>
        </div>
        <div class="mt-4 pt-4 border-t border-emerald-500/20">
          <p class="font-bold text-lg mt-4">Total: {{ totalPrice.toFixed(2) }}</p>
          <button @click="buyNowClicked = true, cartToggleState = false, cardClicked = false" :class="theme.button"
            class="mt-4 w-full text-white font-medium py-2 px-4 rounded transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
            Checkout
          </button>
        </div>
      </div>
    </div>

    <div v-if="cardClicked" @click="isCardClicked(null)"
      class="fixed inset-0 bg-black/60 backdrop-blur-sm z-40 flex items-center justify-center p-4 transition-all duration-300">

      <div @click.stop :class="theme.page"
        class="relative w-full max-w-xl rounded-2xl shadow-2xl border border-emerald-500/20 p-6 sm:p-6 max-h-[90vh] overflow-y-auto transform transition-all flex flex-col">
        <button @click="isCardClicked(null)"
          class="absolute top-4 right-4 text-emerald-600 bg-white border-2 border-emerald-600 rounded-full w-8 h-8 flex items-center justify-center text-xl font-bold leading-none shadow-sm transition-all duration-200 hover:bg-emerald-600 hover:text-white focus:outline-none shrink-0 z-10">
          &times;
        </button>

        <div v-if="clickedCard" class="flex flex-col mt-0">

          <img :src="clickedCard.thumbnail" :alt="clickedCard.title" :class="theme.imageBg"
            class="w-full h-64 object-contain rounded-xl mb-1 shadow-sm p-2" />

          <div class="flex flex-col grow">
            <h1 class="text-2xl font-bold mb-2 leading-tight pr-8">
              {{ clickedCard.title }}
            </h1>

            <span
              class="inline-block bg-emerald-100 text-emerald-800 text-xs font-bold px-3 py-1 rounded-full w-max mb-2 capitalize">
              {{ clickedCard.category }}
            </span>

            <p :class="theme.textMuted" class="text-base leading-relaxed mb-2 opacity-90">
              {{ clickedCard.description }}
            </p>

            <div class="mt-auto pt-2 border-t border-emerald-500/20">
              <div class="text-3xl font-extrabold mb-0 text-emerald-600 dark:text-emerald-400">
                ${{ clickedCard.price }}
              </div>

              <div @click.stop class="flex flex-col sm:flex-row gap-3">
                <div class="flex-1">
                  <AddToCartButton :product="clickedCard" />
                </div>
                <div class="flex-1">
                  <BuyNowButton :product="clickedCard" />
                </div>
              </div>
            </div>

          </div>
        </div>
      </div>
    </div>

  </div>
</template>