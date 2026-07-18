<template>
  <div class="bg-black w-screen h-screen flex flex-col justify-center relative">
    <!-- Botón Volver -->
    <NuxtLink
      to="/"
      class="absolute top-6 left-6 z-10 bg-zinc-900/80 hover:bg-zinc-800 text-white px-4 py-2 rounded-md font-semibold flex items-center gap-2 transition border border-zinc-700"
    >
      ← Volver al Catálogo
    </NuxtLink>

    <div v-if="currentMovie" class="w-full h-full">
      <video
        controls
        autoplay
        class="w-full h-full object-contain"
        :src="currentMovie.videoUrl"
      >
        Tu navegador no soporta la reproducción de este video de forma nativa.
      </video>
    </div>

    <div v-else class="text-center text-white">
      <p class="text-xl">Película no encontrada.</p>
      <NuxtLink to="/" class="text-red-500 underline mt-2 block"
        >Regresar</NuxtLink
      >
    </div>
  </div>
</template>

<script setup>
import { movies } from '~/data/movies'

const route = useRoute()
const currentMovie = computed(() => movies.find(m => m.id === route.params.id))
</script>
