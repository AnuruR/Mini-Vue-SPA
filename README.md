# Mini-Vue-SPA
Data-Driven Single Page Application using VUE 3, pnpm TypeScript, and Tailwind CSS.

In VS Code terminal, do as follow.

cd OrderIt

pnpm vue@latest

Give Project Name: OrderIt
Package Name: orderit
Select any like prettier,lint
Select vite 8.0(beta), vite 3.4

Give No to "Skip template vue.app?"

Again in the console type,
pnpm add -D tailwindcss @tailwindcss/vite



in the file "vite.config.ts" you should add the below line. (usually 3rd line)
import tailwindcss from '@tailwindcss/vite'
it looks like this now:
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import tailwindcss from '@tailwindcss/vite'

AND inside that file plugins: it should look like this
export default defineConfig({
  plugins: [
    vue(),
    tailwindcss(),
  ],
})

Then,
in src folder -> component folder
copy the
AddToCartButton.vue file AND BuyNowButton.vue file

Replace App.vue file with the given App.vue file

in #main.css file clear all of it and simply copy this line
@import "tailwindcss";

pnpm run dev

using local host you can see the webpage.
