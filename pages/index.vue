<template>
  <div
    class="bg-zinc-950 min-h-screen pb-20 font-sans selection:bg-red-600 selection:text-white"
  >
    <!-- Header/Hero -->
    <div
      class="relative h-[55vh] md:h-[70vh] flex items-center justify-center bg-gradient-to-b from-zinc-900 via-zinc-950 to-zinc-950"
    >
      <div class="text-center z-10 px-4">
        <h1
          class="text-5xl md:text-7xl font-black text-transparent bg-clip-text bg-gradient-to-r from-red-600 to-amber-500 mb-4 tracking-tight"
        >
          CINEFLEX PRO
        </h1>
        <p class="text-zinc-400 text-lg md:text-xl max-w-xl mx-auto font-light">
          Tu cinemateca local definitiva. Sin anuncios, sin suscripciones.
          Calidad pura.
        </p>
      </div>
    </div>

    <!-- Filas por Categorías -->
    <div class="-mt-12 relative z-10 space-y-4">
      <MovieRow
        title="Terror"
        :movies="filterCategory('terror')"
        @select-movie="openDetails"
      />
      <MovieRow
        title="Acción y Sagas"
        :movies="filterCategory('accion')"
        @select-movie="openDetails"
      />
      <MovieRow
        title="Familiar"
        :movies="filterCategory('familiar')"
        @select-movie="openDetails"
      />
      <MovieRow
        title="Romance"
        :movies="filterCategory('romance')"
        @select-movie="openDetails"
      />
    </div>

    <!-- Componente Detalle Modal -->
    <MovieModal :movie="selectedMovie" @close="selectedMovie = null" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { movies } from '~/data/movies'

const selectedMovie = ref(null)

const filterCategory = category => {
  return movies.filter(m => m.category === category)
}

const openDetails = movie => {
  selectedMovie.value = movie
}
</script>
