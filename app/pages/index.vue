<template>
  <div class="w-full flex flex-col items-center pt-8 md:pt-12 pb-16">
    
    <!-- SEKCE 1: O NÁS (Sjednocený nadpis) -->
    <h1 class="text-4xl md:text-5xl font-medium tracking-widest text-purple-400 mb-12 text-center">
      O NÁS
    </h1>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-16 md:gap-12 lg:gap-24 max-w-5xl w-full items-center px-4">
      <!-- Levá část: Texty -->
      <div class="flex flex-col space-y-6 text-gray-300 font-light leading-relaxed text-base md:text-lg text-center md:text-left">
        <p>
          Dne 1. května 2010 vznikla <span class="text-purple-400 font-normal">A.DANCE Company</span>.
        </p>
        <p>
          Dnes se zaměřujeme především na street dance, ale prostor u nás dostávají také contemporary a další moderní taneční styly.
        </p>
        <p>
          Vytváříme prostředí pro začátečníky i pokročilé tanečníky. Důležitá je pro nás radost z tance, kreativita, společné zážitky a možnost neustále se posouvat.
        </p>
        <p class="text-purple-300/60 text-sm tracking-[0.1em] mt-4 uppercase">
          A.DANCE Company působí pod DDM Praha 4.
        </p>
      </div>

      <!-- Pravá část: Logo -->
      <div class="flex justify-center items-center relative">
        <div class="absolute w-64 h-64 md:w-80 md:h-80 bg-purple-600/10 blur-[100px] rounded-full pointer-events-none"></div>
        <div class="relative flex flex-col items-center transition-transform duration-700 hover:scale-105">
          <Icon name="mdi:triangle-outline" class="text-purple-400 drop-shadow-[0_0_25px_rgba(168,85,247,0.5)] text-[160px] md:text-[220px]" />
          <span class="text-purple-400 font-light tracking-[0.25em] text-sm md:text-base mt-2 drop-shadow-[0_0_15px_rgba(168,85,247,0.8)]">
            DANCE COMPANY
          </span>
        </div>
      </div>
    </div>

    <!-- PŘEDĚL (jemná linka) -->
    <div class="w-full max-w-lg h-px bg-gradient-to-r from-transparent via-purple-900/50 to-transparent my-24"></div>

    <!-- SEKCE 2: NADCHÁZEJÍCÍ AKCE -->
    <div class="w-full max-w-5xl flex flex-col items-center px-4">
      <h2 class="text-2xl md:text-3xl font-light tracking-[0.2em] text-white mb-12 text-center">
        PŘIPRAVOVANÉ AKCE
      </h2>

      <!-- Grid pro dvě akce vedle sebe (na mobilu pod sebou) -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8 w-full">
        <EventCard 
          v-for="(event, index) in featuredEvents" 
          :key="index" 
          :event="event" 
          :isPast="false" 
        />
      </div>

      <!-- Tlačítko odkazující na podstránku všech akcí -->
      <NuxtLink to="/akce" class="mt-16 px-8 py-3 border border-purple-500/40 text-gray-300 font-light tracking-widest text-sm hover:bg-purple-900/30 hover:text-white hover:border-purple-400 transition-all duration-300 flex items-center group">
        VŠECHNY AKCE
        <Icon name="mdi:arrow-right-thin" size="24" class="ml-3 group-hover:translate-x-1 transition-transform duration-300" />
      </NuxtLink>
    </div>

  </div>
</template>

<script lang="ts" setup>
  const featuredEvents = [
    {
      title: 'Podzimní taneční soustředění',
      date: '15. LISTOPADU 2026',
      description: 'Víkend plný tance, nových choreografií a teambuildingu. Určeno pro soutěžní složky a vybrané pokročilé tanečníky.',
      location: 'DDM PRAHA 4'
    },
    {
      title: 'Vánoční besídka A.DANCE',
      date: '12. PROSINCE 2026',
      description: 'Tradiční vánoční vystoupení všech složek pro rodiče a přátele. Přijďte s námi oslavit konec roku a užít si skvělou atmosféru.',
      location: 'KLUB AMFORA'
    }
  ]
</script>

<style scoped>
/* Jemná úvodní animace stránky */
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