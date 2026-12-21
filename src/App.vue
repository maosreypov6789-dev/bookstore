<!-- <script setup>
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
  <HelloWorld />
</template> -->



<script setup>
import { ref, computed } from 'vue'

import Header from './components/Header.vue'
import Hero from './components/Hero.vue'
import BookCard from './components/BookCard.vue'
import BookDetails from './components/BookDetails.vue'
import ShoppingCart from './components/ShoppingCart.vue'


import { books } from './data/books.js'

// Search and category
const searchQuery = ref('')
const selectedCategory = ref('All')

// Modal and cart visibility
const selectedBook = ref(null)
const showCart = ref(false)

// Shopping cart data
const cartItems = ref([])

// Get all categories
const categories = computed(() => {
  return ['All', ...new Set(books.map(book => book.category))]
})

// Search and filter books together
const filteredBooks = computed(() => {
  return books.filter(book => {
    const search = searchQuery.value.toLowerCase().trim()

    const matchesSearch =
      book.title.toLowerCase().includes(search) ||
      book.author.toLowerCase().includes(search)

    const matchesCategory =
      selectedCategory.value === 'All' ||
      book.category === selectedCategory.value

    return matchesSearch && matchesCategory
  })
})

// Open book details
const viewDetails = (book) => {
  selectedBook.value = book
}

// Close book details
const closeDetails = () => {
  selectedBook.value = null
}

// Add book to cart
const addToCart = (book) => {
  const existingBook = cartItems.value.find(
    item => item.id === book.id
  )

  if (existingBook) {
    existingBook.quantity++
  } else {
    cartItems.value.push({
      ...book,
      quantity: 1
    })
  }
}

// Increase quantity
const increaseQuantity = (id) => {
  const item = cartItems.value.find(item => item.id === id)

  if (item) {
    item.quantity++
  }
}

// Decrease quantity
const decreaseQuantity = (id) => {
  const item = cartItems.value.find(item => item.id === id)

  if (item && item.quantity > 1) {
    item.quantity--
  } else {
    removeFromCart(id)
  }
}

// Remove book from cart
const removeFromCart = (id) => {
  cartItems.value = cartItems.value.filter(
    item => item.id !== id
  )
}

// Calculate total quantity
const totalItems = computed(() => {
  return cartItems.value.reduce(
    (total, item) => total + item.quantity,
    0
  )
})

// Calculate total price
const totalPrice = computed(() => {
  return cartItems.value.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  )
})
</script>

<template>
  <div class="min-h-screen">

    <!-- Header -->
    <Header
      :cart-count="totalItems"
      @toggle-cart="showCart = true"
    />

    <!-- Hero -->
    <Hero />

    <!-- Book Listing -->
    <main id="books" class="max-w-7xl mx-auto px-5 py-16">

      <div class="text-center mb-10">
        <p class="text-amber-800 font-semibold uppercase tracking-widest text-sm">
          Our Collection
        </p>

        <h2 class="text-3xl md:text-4xl font-bold mt-3">
          Explore Our Books
        </h2>

        <p class="text-stone-500 mt-3">
          Find your next favorite book from our collection.
        </p>
      </div>

      <!-- Search and Category Filter -->
      <div class="flex flex-col md:flex-row gap-4 justify-between mb-10">

        <!-- Search -->
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Search by title or author..."
          class="w-full md:max-w-md border border-stone-300 rounded-xl px-5 py-3 outline-none focus:ring-2 focus:ring-amber-700"
        />

        <!-- Category -->
        <select
          v-model="selectedCategory"
          class="w-full md:w-56 border border-stone-300 rounded-xl px-5 py-3 outline-none focus:ring-2 focus:ring-amber-700 bg-white"
        >
          <option
            v-for="category in categories"
            :key="category"
            :value="category"
          >
            {{ category === 'All' ? 'All Categories' : category }}
          </option>
        </select>

      </div>

      <!-- Result Count -->
      <div class="flex justify-between items-center mb-6">
        <p class="text-stone-500">
          Showing {{ filteredBooks.length }} books
        </p>

        <button
          v-if="searchQuery || selectedCategory !== 'All'"
          @click="searchQuery = ''; selectedCategory = 'All'"
          class="text-amber-800 text-sm font-semibold hover:underline"
        >
          Clear Filters
        </button>
      </div>

      <!-- Books Grid -->
      <div
        v-if="filteredBooks.length > 0"
        class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6"
      >
        <BookCard
          v-for="book in filteredBooks"
          :key="book.id"
          :book="book"
          @view-details="viewDetails"
          @add-to-cart="addToCart"
        />
      </div>

      <!-- No Results -->
      <div v-else class="text-center py-20">
        <p class="text-5xl mb-4">📚</p>

        <h3 class="text-xl font-bold">
          No books found
        </h3>

        <p class="text-stone-500 mt-2">
          Try another search or select a different category.
        </p>
      </div>

    </main>

    <!-- About Section -->
    <section id="about" class="bg-[#eee5d8] py-16 px-5 text-center">
      <h2 class="text-3xl font-bold mb-4">About BookSpace</h2>

      <p class="max-w-2xl mx-auto text-stone-600 leading-relaxed">
        BookSpace is your online destination for discovering wonderful
        books. We believe every book opens the door to a new world
        of knowledge, creativity, and inspiration.
      </p>
    </section>

    <!-- Footer -->
    <footer class="bg-stone-900 text-white py-8 text-center">
      <h2 class="text-2xl font-bold text-amber-400">
        BookSpace.
      </h2>

      <p class="text-stone-400 mt-3 text-sm">
        Discover. Read. Inspire.
      </p>

      <p class="text-stone-500 text-xs mt-5">
        © 2026 BookSpace. All rights reserved.
      </p>
    </footer>

    <!-- Book Details Modal -->
    <BookDetails
      :book="selectedBook"
      @close="closeDetails"
      @add-to-cart="addToCart"
    />

    <!-- Shopping Cart -->
    <ShoppingCart
      v-if="showCart"
      :cart-items="cartItems"
      :total-items="totalItems"
      :total-price="totalPrice"
      @close="showCart = false"
      @increase="increaseQuantity"
      @decrease="decreaseQuantity"
      @remove="removeFromCart"
    />

  </div>
</template>

