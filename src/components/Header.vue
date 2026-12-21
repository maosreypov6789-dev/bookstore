
<script setup>
defineProps({
  cartCount: {
    type: Number,
    default: 0
  }
})

defineEmits(['toggle-cart'])
</script>

<template>
  <header class="bg-white border-b border-stone-200 sticky top-0 z-40">
    <div class="max-w-7xl mx-auto px-5 py-4 flex items-center justify-between">

      <!-- Logo -->
      <a href="#" class="text-2xl font-bold text-amber-800">
        BookSpace<span class="text-amber-500">.</span>
      </a>

      <!-- Navigation -->
      <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
        <a href="#" class="hover:text-amber-700">Home</a>
        <a href="#books" class="hover:text-amber-700">Books</a>
        <a href="#about" class="hover:text-amber-700">About</a>
      </nav>

      <!-- Cart -->
      <button
        @click="$emit('toggle-cart')"
        class="relative bg-amber-800 text-white px-5 py-2.5 rounded-full hover:bg-amber-900"
      >
        Shopping Cart

        <span class="ml-2 bg-white text-amber-800 rounded-full px-2 py-0.5 text-xs font-bold">
          {{ cartCount }}
        </span>
      </button>

    </div>
  </header>
</template>
