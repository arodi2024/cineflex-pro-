<template>
  <nav
    class="fixed top-0 w-full z-40 bg-gradient-to-b from-black to-transparent p-4 md:px-12 flex items-center justify-between transition-all duration-300"
  >
    <div class="flex items-center gap-8">
      <!-- Logo -->
      <NuxtLink
        to="/"
        class="text-red-600 font-black text-2xl md:text-3xl tracking-tighter"
      >
        CINEFLEX PRO
      </NuxtLink>

      <!-- Menú de Navegación -->
      <div
        class="hidden md:flex items-center gap-6 text-sm font-medium text-zinc-300"
      >
        <NuxtLink to="/" class="hover:text-white transition">Inicio</NuxtLink>
        <a href="#row-Terror" class="hover:text-white transition">Terror</a>
        <a href="#row-Acción y Sagas" class="hover:text-white transition"
          >Acción</a
        >
        <a href="#row-Familiar" class="hover:text-white transition">Familiar</a>
        <a href="#row-Romance" class="hover:text-white transition">Romance</a>
      </div>
    </div>

    <!-- Perfil de Usuario simulado -->
    <div class="flex items-center gap-4">
      <div
        class="w-8 h-8 rounded bg-red-600 flex items-center justify-center text-white font-bold text-sm shadow"
      >
        U
      </div>
    </div>
  </nav>
</template>
