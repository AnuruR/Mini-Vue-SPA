# 🛒 Mini-Vue-SPA

Data-Driven Single Page Application using **Vue 3**, **pnpm**, **TypeScript**, and **Tailwind CSS**.

---

## 🛠️ Step 1: Initialize the Project

Open your VS Code terminal and follow these instructions:

1. Move into your target folder:
   `cd OrderIt`

2. Start the Vue project setup:
   `pnpm create vue@latest`

**When the prompts appear, answer them like this:**
* **Project Name:** `OrderIt`
* **Package Name:** `orderit`
* **Prettier/Lint:** Select your preferences
* **Vite Version:** Select `vite 8.0(beta)` or `vite 3.4`
* **Skip template vue.app?:** Choose **No**

---

## 🎨 Step 2: Install Tailwind CSS

Next, you need to install Tailwind CSS. Type this command into your console and hit enter:

`pnpm add -D tailwindcss @tailwindcss/vite`

---

## ⚙️ Step 3: Configure Your Files

### 1. Edit `vite.config.ts`
Open your `vite.config.ts` file. You need to import Tailwind and add it to your plugins. 

Make sure your file looks exactly like this:

```typescript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    vue(),
    tailwindcss(),
  ],
})
```
## Step 4: Start

in src folder -> component folder
copy the
AddToCartButton.vue file AND BuyNowButton.vue file

Replace App.vue file with the given App.vue file

in #main.css file clear all of it and simply copy this line
@import "tailwindcss";

pnpm run dev

using local host you can see the webpage.
