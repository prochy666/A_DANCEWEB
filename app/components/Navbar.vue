<template>
  <nav class="sticky top-0 z-50 w-full bg-black/90 backdrop-blur-md border-b border-purple-900/30">
    <div class="flex items-center justify-between py-4 px-2 max-w-7xl mx-auto text-xs md:text-sm tracking-widest font-light">
      
      <!-- Levá část: Dočasná ikona loga (pouze statický prvek, bez odkazu a hoveru) -->
      <div class="flex-shrink-0 flex items-center text-purple-400 drop-shadow-[0_0_12px_rgba(168,85,247,0.8)]">
        <Icon name="mdi:triangle-outline" size="36" class="ml-2" />
      </div>

      <!-- Střední část: Navigace pro počítače -->
      <div class="hidden lg:flex items-center space-x-2 xl:space-x-4 text-gray-300 uppercase">
        <NuxtLink to="/" class="nav-link">O nás</NuxtLink>
        <NuxtLink to="/rozvrh" class="nav-link">Rozvrh</NuxtLink>
        <NuxtLink to="/lektori" class="nav-link">Lektoři</NuxtLink>
        <NuxtLink to="/akce" class="nav-link">Akce</NuxtLink>
        
        <!-- Zvýrazněná položka A Dance COMPETITION -->
        <NuxtLink to="/competition" class="nav-link-comp">A Dance competition</NuxtLink>
        
        <NuxtLink to="/kontakt" class="nav-link">Kontakt</NuxtLink>
      </div>

      <!-- Pravá část: Sociální sítě a Hamburger menu -->
      <div class="flex items-center space-x-6 mr-2">
        <div class="hidden md:flex items-center space-x-4">
          <!-- Ikony sociálních sítí se stabilním svícením -->
          <a href="https://www.instagram.com/a.dancecompany/" target="_blank" class="inline-flex text-purple-400 hover:text-white drop-shadow-[0_0_12px_rgba(168,85,247,0.8)] transition-colors duration-300">
            <Icon name="mdi:instagram" size="24" />
          </a>
          <a href="https://www.facebook.com/adancecompanycz/" target="_blank" class="inline-flex text-purple-400 hover:text-white drop-shadow-[0_0_12px_rgba(168,85,247,0.8)] transition-colors duration-300">
            <Icon name="mdi:facebook" size="24" />
          </a>
        </div>
        
        <!-- Hamburger menu -->
        <button @click="isMenuOpen = !isMenuOpen" class="lg:hidden inline-flex text-purple-400 hover:text-white focus:outline-none drop-shadow-[0_0_12px_rgba(168,85,247,0.8)] transition-colors duration-300">
          <Icon :name="isMenuOpen ? 'mdi:close' : 'mdi:menu'" size="32" />
        </button>
      </div>
    </div>

    <!-- Rozbalovací menu pro mobilní zařízení -->
    <Transition name="fade">
      <div v-if="isMenuOpen" class="lg:hidden absolute top-full left-0 w-full bg-[#050008] border-b border-purple-900/30 text-gray-300 px-6 py-6 flex flex-col space-y-6 shadow-2xl uppercase tracking-widest text-sm z-50">
        <NuxtLink to="/" @click="isMenuOpen = false" class="block hover:text-white">O nás</NuxtLink>
        <NuxtLink to="/rozvrh" @click="isMenuOpen = false" class="block hover:text-white">Rozvrh</NuxtLink>
        <NuxtLink to="/lektori" @click="isMenuOpen = false" class="block hover:text-white">Lektoři</NuxtLink>
        <NuxtLink to="/akce" @click="isMenuOpen = false" class="block hover:text-white">Akce</NuxtLink>
        <NuxtLink to="/competition" @click="isMenuOpen = false" class="block text-purple-400 font-semibold drop-shadow-[0_0_8px_rgba(168,85,247,0.8)]">A Dance competition</NuxtLink>
        <NuxtLink to="/kontakt" @click="isMenuOpen = false" class="block hover:text-white">Kontakt</NuxtLink>
      </div>
    </Transition>
  </nav>
</template>

<script setup>
import { ref } from 'vue'

const isMenuOpen = ref(false)
</script>

<style scoped>
/* Standardní odkazy */
.nav-link {
  @apply px-5 py-2.5 rounded-full transition-all duration-300 relative text-gray-300;
}

.nav-link:hover {
  @apply text-white bg-purple-900/20;
  box-shadow: 
    0 0 15px rgba(168, 85, 247, 0.4),
    inset 0 0 10px rgba(168, 85, 247, 0.3);
}

.nav-link.router-link-active {
  @apply text-white;
}

.nav-link.router-link-active::after {
  content: '';
  position: absolute;
  bottom: 4px;
  left: 20%;
  width: 60%;
  height: 2px;
  background-color: theme('colors.purple.500');
  box-shadow: 0 0 8px theme('colors.purple.500');
  border-radius: 2px;
}

/* Zvýrazněný odkaz pro Competition s jasně definovaným základním glow efektem rámečku */
.nav-link-comp {
  @apply px-5 py-2.5 rounded-full transition-all duration-300 relative  border-2 border-purple-400;
  box-shadow: 
    0 0 10px rgba(168, 85, 247, 0.6),
    inset 0 0 6px rgba(168, 85, 247, 0.3);
}

.nav-link-comp:hover {
  @apply text-white bg-purple-900/20 border-purple-300;
  box-shadow: 
    0 0 20px rgba(168, 85, 247, 0.9),
    inset 0 0 12px rgba(168, 85, 247, 0.5);
}

.nav-link-comp.router-link-active {
  @apply text-white border-purple-500;
}

.nav-link-comp.router-link-active::after {
  content: '';
  position: absolute;
  bottom: 4px;
  left: 20%;
  width: 60%;
  height: 2px;
  background-color: theme('colors.purple.500');
  box-shadow: 0 0 8px theme('colors.purple.500');
  border-radius: 2px;
}

/* Animace mobilního menu */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>