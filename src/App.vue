<template>
  <div class="min-h-screen bg-gray-100 flex flex-col items-center p-6">
    <!-- Header -->
    <h1 class="text-4xl font-bold text-blue-600 mb-4">
      📚 Book Finder
    </h1>
    <p class="text-gray-600 mb-6">
      Search and explore books easily
    </p>

    <!-- Search Section -->
    <div class="w-full max-w-xl flex gap-2 mb-8">
      <input
        v-model="query"
        type="text"
        placeholder="Enter book title..."
        class="flex-1 p-3 rounded-xl border border-gray-300 focus:ring-2 focus:ring-blue-400 outline-none"
      />
      <button
        @click="searchBooks"
        class="px-6 py-3 bg-blue-500 text-white font-semibold rounded-xl hover:bg-blue-600 transition"
      >
        Search
      </button>
    </div>

    <!-- Loading Spinner -->
    <div v-if="loading" class="flex items-center justify-center py-10">
      <div class="animate-spin rounded-full h-10 w-10 border-t-4 border-blue-500 border-solid"></div>
    </div>

    <!-- No Results -->
    <div v-else-if="books.length === 0 && searched" class="text-gray-600 text-lg">
      ❌ No results found for "<span class="font-semibold">{{ query }}</span>"
    </div>

    <!-- Results Grid -->
    <div
      v-else
      class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6 w-full max-w-6xl"
    >
      <div
        v-for="book in books"
        :key="book.key"
        class="bg-white p-4 rounded-xl shadow hover:shadow-lg transition flex flex-col items-center"
      >
        <!-- Book Cover -->
        <img
          v-if="book.cover_i"
          :src="`https://covers.openlibrary.org/b/id/${book.cover_i}-M.jpg`"
          alt="Book Cover"
          class="h-40 w-auto rounded mb-3 object-cover"
        />
        <div class="text-center">
          <h2 class="font-semibold text-lg text-gray-800 mb-1 line-clamp-2">
            {{ book.title }}
          </h2>
          <p class="text-gray-600 text-sm">
            {{ book.author_name?.join(', ') || "Unknown Author" }}
          </p>
          <p class="text-gray-500 text-xs mt-1">
            📅 {{ book.first_publish_year || "Year unknown" }}
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue"

const query = ref("")
const books = ref([])
const loading = ref(false)
const searched = ref(false)

const searchBooks = async () => {
  if (!query.value.trim()) return
  loading.value = true
  searched.value = true
  books.value = []

  try {
    // fetch with strict title search
    const res = await fetch(`https://openlibrary.org/search.json?title=${encodeURIComponent(query.value)}`)
    const data = await res.json()

    // filter: only titles that include the search text
    const filtered = data.docs.filter(book =>
      book.title?.toLowerCase().includes(query.value.toLowerCase())
    )

    // keep only top 10
    books.value = filtered.slice(0, 10)
  } catch (err) {
    console.error("Error fetching books:", err)
  } finally {
    loading.value = false
  }
}
</script>

<style>
/* For truncating long book titles */
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>

