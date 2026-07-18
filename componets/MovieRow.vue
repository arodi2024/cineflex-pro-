<template>
  <div class="mb-10 px-4 md:px-12">
    <h2 class="text-2xl font-bold text-white mb-4 capitalize">{{ title }}</h2>

    <div class="relative group">
      <!-- Contenedor Scrollable -->
      <div
        :id="`row-${title}`"
        class="flex gap-4 overflow-x-auto scrollbar-hide scroll-smooth py-4"
      >
        <div
          v-for="movie in movies"
          :key="movie.id"
          @click="$emit('select-movie', movie)"
          class="min-w-[200px] md:min-w-[240px] transform transition duration-300 hover:scale-105 cursor-pointer bg-zinc-900 rounded-lg overflow-hidden shadow-lg border border-zinc-800"
        >
          <img
            :src="movie.coverUrl"
            :alt="movie.title"
            class="w-full h-36 object-cover"
          />
          <div class="p-3">
            <h3 class="text-sm font-semibold text-white truncate">
              {{ movie.title }}
            </h3>
            <p class="text-xs text-red-500 mt-1 font-medium">
              {{ movie.awards ? '🏆 ' + movie.awards : '' }}
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  movies: Array
})
defineEmits(['select-movie'])
</script>

<style scoped>
.scrollbar-hide::-webkit-scrollbar {
  display: none;
}
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
