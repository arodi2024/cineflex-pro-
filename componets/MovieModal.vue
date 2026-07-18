<template>
  <div
    v-if="movie"
    class="fixed inset-0 z-50 flex items-center justify-center bg-black/80 backdrop-blur-sm p-4 overflow-y-auto"
  >
    <div
      class="bg-zinc-950 border border-zinc-800 rounded-xl max-w-3xl w-full overflow-hidden relative shadow-2xl"
    >
      <!-- Botón Cerrar -->
      <button
        @click="$emit('close')"
        class="absolute top-4 right-4 bg-black/60 hover:bg-red-600 text-white p-2 rounded-full transition z-10"
      >
        ✕
      </button>

      <!-- Banner Superior -->
      <div class="relative h-64 md:h-80">
        <img
          :src="movie.coverUrl"
          :alt="movie.title"
          class="w-full h-full object-cover opacity-60"
        />
        <div
          class="absolute inset-0 bg-gradient-to-t from-zinc-950 to-transparent"
        ></div>
        <div class="absolute bottom-6 left-6 right-6">
          <h2 class="text-3xl md:text-4xl font-extrabold text-white mb-2">
            {{ movie.title }}
          </h2>
          <div class="flex flex-wrap gap-3">
            <NuxtLink
              :to="`/watch/${movie.id}`"
              class="bg-white hover:bg-zinc-200 text-black px-6 py-2.5 rounded-md font-bold flex items-center gap-2 transition"
            >
              ▶ Reproducir Película
            </NuxtLink>
            <a
              :href="movie.trailerUrl"
              target="_blank"
              class="bg-zinc-800/80 hover:bg-zinc-700 text-white px-6 py-2.5 rounded-md font-semibold flex items-center gap-2 transition"
            >
              🎬 Ver Trailer en YouTube
            </a>
          </div>
        </div>
      </div>

      <!-- Información Adicional -->
      <div class="p-6 md:p-8 grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="md:col-span-2 space-y-4">
          <p class="text-zinc-300 text-base md:text-lg leading-relaxed">
            {{ movie.synopsis }}
          </p>
          <div
            v-if="movie.awards"
            class="bg-red-950/40 border border-red-900/50 p-3 rounded-lg flex items-center gap-3"
          >
            <span class="text-xl">🏆</span>
            <p class="text-sm text-red-300 font-medium">{{ movie.awards }}</p>
          </div>
        </div>

        <div
          class="space-y-3 border-t md:border-t-0 md:border-l border-zinc-800 pt-4 md:pt-0 md:pl-6"
        >
          <div>
            <h4
              class="text-xs font-bold uppercase tracking-wider text-zinc-500 mb-1"
            >
              Elenco Principal
            </h4>
            <p class="text-sm text-zinc-300">{{ movie.cast.join(', ') }}</p>
          </div>
          <div>
            <h4
              class="text-xs font-bold uppercase tracking-wider text-zinc-500 mb-1"
            >
              Categoría
            </h4>
            <span
              class="inline-block bg-zinc-800 text-zinc-300 text-xs px-2.5 py-1 rounded-full capitalize font-medium"
            >
              {{ movie.category }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({ movie: Object })
defineEmits(['close'])
</script>
