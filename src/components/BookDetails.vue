
<script setup>
defineProps({
  book: {
    type: Object,
    default: null
  }
})

defineEmits(['close', 'add-to-cart'])
</script>

<template>
  <div
    v-if="book"
    class="fixed inset-0 z-50 bg-black/60 flex items-center justify-center p-4"
    @click.self="$emit('close')"
  >
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto relative p-6">

      <!-- Close Button -->
      <button
        @click="$emit('close')"
        class="absolute top-4 right-4 text-2xl text-stone-500 hover:text-red-500"
      >
        &times;
      </button>

      <div class="grid md:grid-cols-2 gap-6 mt-6">

        <img
          :src="book.image"
          :alt="book.title"
          class="w-full h-72 object-cover rounded-xl"
        />

        <div>
          <span class="text-sm text-amber-800 font-semibold">
            {{ book.category }}
          </span>

          <h2 class="text-2xl font-bold mt-3">
            {{ book.title }}
          </h2>

          <p class="text-stone-500 mt-2">
            By {{ book.author }}
          </p>

          <p class="text-2xl font-bold text-amber-800 mt-5">
            ${{ book.price.toFixed(2) }}
          </p>

          <h3 class="font-bold mt-6 mb-2">Description</h3>

          <p class="text-stone-600 leading-relaxed">
            {{ book.description }}
          </p>

          <button
            @click="$emit('add-to-cart', book)"
            class="w-full bg-amber-800 text-white py-3 rounded-lg mt-6 hover:bg-amber-900"
          >
            Add to Cart
          </button>

        </div>
      </div>
    </div>
  </div>
</template>
