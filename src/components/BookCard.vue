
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
  <div class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-lg transition">

    <!-- Book Image -->
    <div class="bg-stone-100 h-64 overflow-hidden">
      <img
        :src="book.image"
        :alt="book.title"
        class="w-full h-full object-cover hover:scale-105 transition duration-300"
      />
    </div>

    <!-- Book Information -->
    <div class="p-5">
      <span class="text-xs font-semibold text-amber-800 bg-amber-50 px-3 py-1 rounded-full">
        {{ book.category }}
      </span>

      <h3 class="text-lg font-bold text-stone-900 mt-4 mb-1">
        {{ book.title }}
      </h3>

      <p class="text-sm text-stone-500">
        By {{ book.author }}
      </p>

      <div class="flex items-center justify-between mt-5">
        <span class="text-xl font-bold text-amber-800">
          ${{ book.price.toFixed(2) }}
        </span>
      </div>

      <!-- Buttons -->
      <div class="grid grid-cols-2 gap-2 mt-5">
        <button
          @click="$emit('view-details', book)"
          class="border border-amber-800 text-amber-800 py-2 rounded-lg text-sm font-semibold hover:bg-amber-50"
        >
          Details
        </button>

        <button
          @click="$emit('add-to-cart', book)"
          class="bg-amber-800 text-white py-2 rounded-lg text-sm font-semibold hover:bg-amber-900"
        >
          Add to Cart
        </button>
      </div>
    </div>

  </div>
</template>
