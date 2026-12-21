
<script setup>
defineProps({
  book: {
    type: Object,
    required: true
  }
})

defineEmits(['view-details', 'add-to-cart'])
</script>

<template>
  <div class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-xl transition duration-300 w-full">

    <!-- Book Image -->
    <div class="bg-stone-100 h-48 sm:h-56 md:h-64 overflow-hidden">
      <img
        :src="book.image"
        :alt="book.title"
        class="w-full h-full object-cover hover:scale-105 transition duration-300"
      />
    </div>

    <!-- Book Information -->
    <div class="p-4 sm:p-5">

      <span class="inline-block text-xs font-semibold text-amber-800 bg-amber-50 px-3 py-1 rounded-full">
        {{ book.category }}
      </span>

      <h3 class="text-base sm:text-lg font-bold text-stone-900 mt-3 mb-1 line-clamp-2 min-h-12">
        {{ book.title }}
      </h3>

      <p class="text-sm text-stone-500 truncate">
        By {{ book.author }}
      </p>

      <!-- Price -->
      <div class="flex items-center justify-between mt-4">
        <span class="text-lg sm:text-xl font-bold text-amber-800">
          ${{ book.price.toFixed(2) }}
        </span>
      </div>

      <!-- Buttons -->
      <div class="grid grid-cols-2 gap-2 mt-4">
        <button
          @click="$emit('view-details', book)"
          class="border border-amber-800 text-amber-800 py-2 px-2 rounded-lg text-xs sm:text-sm font-semibold hover:bg-amber-50 transition"
        >
          Details
        </button>

        <button
          @click="$emit('add-to-cart', book)"
          class="bg-amber-800 text-white py-2 px-2 rounded-lg text-xs sm:text-sm font-semibold hover:bg-amber-900 transition"
        >
          Add to Cart
        </button>
      </div>

    </div>
  </div>
</template>
