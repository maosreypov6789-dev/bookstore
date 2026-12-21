
<script setup>
defineProps({
  cartItems: {
    type: Array,
    default: () => []
  },
  totalItems: {
    type: Number,
    default: 0
  },
  totalPrice: {
    type: Number,
    default: 0
  }
})

defineEmits(['close', 'increase', 'decrease', 'remove'])
</script>

<template>
  <div
    class="fixed inset-0 z-50 bg-black/50 flex justify-end"
    @click.self="$emit('close')"
  >
    <div class="bg-white w-full max-w-md h-full overflow-y-auto p-6 shadow-xl">

      <!-- Header -->
      <div class="flex items-center justify-between mb-8">
        <h2 class="text-2xl font-bold">Shopping Cart</h2>

        <button
          @click="$emit('close')"
          class="text-2xl text-stone-500 hover:text-red-500"
        >
          &times;
        </button>
      </div>

      <p class="text-stone-500 mb-6">
        {{ totalItems }} books in your cart
      </p>

      <!-- Empty Cart -->
      <div v-if="cartItems.length === 0" class="text-center py-16">
        <p class="text-5xl mb-4">🛒</p>
        <h3 class="font-bold text-xl">Your cart is empty</h3>
        <p class="text-stone-500 mt-2">Add some books to get started!</p>
      </div>

      <!-- Cart Items -->
      <div v-else class="space-y-5">

        <div
          v-for="item in cartItems"
          :key="item.id"
          class="flex gap-4 border-b border-stone-200 pb-5"
        >
          <img
            :src="item.image"
            :alt="item.title"
            class="w-20 h-24 object-cover rounded-lg"
          />

          <div class="flex-1">
            <h3 class="font-bold">{{ item.title }}</h3>

            <p class="text-amber-800 font-semibold mt-1">
              ${{ item.price.toFixed(2) }}
            </p>

            <!-- Quantity Controls -->
            <div class="flex items-center gap-3 mt-3">
              <button
                @click="$emit('decrease', item.id)"
                class="w-7 h-7 rounded bg-stone-100 hover:bg-stone-200"
              >
                -
              </button>

              <span class="font-semibold">{{ item.quantity }}</span>

              <button
                @click="$emit('increase', item.id)"
                class="w-7 h-7 rounded bg-stone-100 hover:bg-stone-200"
              >
                +
              </button>

              <button
                @click="$emit('remove', item.id)"
                class="ml-auto text-red-500 text-sm hover:text-red-700"
              >
                Remove
              </button>
            </div>
          </div>
        </div>

      </div>

      <!-- Total -->
      <div class="border-t border-stone-200 mt-8 pt-6">
        <div class="flex justify-between font-bold text-xl">
          <span>Total</span>
          <span class="text-amber-800">
            ${{ totalPrice.toFixed(2) }}
          </span>
        </div>

        <p class="text-xs text-stone-400 mt-2">
          This is a frontend demonstration. No payment is processed.
        </p>
      </div>

    </div>
  </div>
</template>
