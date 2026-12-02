<template>
  <div class="w-full flex flex-col items-center justify-center pt-12 md:pt-20 pb-24 px-4 min-h-[60vh]">
    
    <!-- Dekorativní prvek pro soutěž (Trofej s fialovou aurou) -->
    <div class="relative flex justify-center items-center mb-12">
      <!-- Glow pozadí -->
      <div class="absolute w-64 h-64 md:w-96 md:h-96 bg-purple-600/20 blur-[100px] rounded-full pointer-events-none"></div>
      
      <div class="relative flex flex-col items-center transition-transform duration-700 hover:scale-105">
        <Icon 
          name="mdi:trophy-outline" 
          class="text-purple-400 drop-shadow-[0_0_25px_rgba(168,85,247,0.6)] text-[120px] md:text-[160px]" 
        />
      </div>
    </div>

    <!-- Sjednocený hlavní nadpis, kde slovo COMPETITION svítí -->
    <h1 class="text-4xl md:text-5xl lg:text-6xl font-light tracking-[0.2em] md:tracking-[0.3em] text-white mb-8 text-center uppercase">
      A.DANCE <span class="text-purple-400 font-medium drop-shadow-[0_0_15px_rgba(168,85,247,0.5)]">COMPETITION</span>
    </h1>

    <!-- Textový zástupce (Placeholder) -->
    <div class="max-w-2xl text-center flex flex-col space-y-6">
      <p class="text-gray-200 font-light leading-relaxed text-lg md:text-xl">
        Vlastní taneční soutěž pod taktovkou A.DANCE Company.
      </p>
      
      <p class="text-gray-400 font-light text-sm md:text-base leading-relaxed">
        Obsah, pravidla, harmonogram a detailní informace pro nadcházející ročník pro vás momentálně připravujeme. Sledujte náš web a sociální sítě.
      </p>
    </div>

    <!-- Tlačítko pro návrat na kontakt v případě dotazů -->
    <NuxtLink 
      to="/kontakt" 
      class="mt-16 px-8 py-3 border border-purple-500/40 text-gray-300 font-light tracking-widest text-sm hover:bg-purple-900/30 hover:text-white hover:border-purple-400 transition-all duration-300 flex items-center group"
    >
      MÁM DOTAZ K SOUTĚŽI
      <Icon name="mdi:arrow-right-thin" size="24" class="ml-3 group-hover:translate-x-1 transition-transform duration-300" />
    </NuxtLink>

  </div>
</template>

<script lang="ts" setup>
// Sem se později vloží případná logika pro soutěž (např. odpočítávání, formuláře atd.)
</script>

<style scoped>
/* Jemné zobrazení celé stránky */
.w-full {
  animation: fadeIn 1s ease-out forwards;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(15px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>