<template>
  <div class="w-full flex flex-col items-center pt-4 md:pt-8 pb-24 px-4">
    
    <!-- Hlavní nadpis sekce -->
    <h1 class="text-4xl md:text-5xl font-medium tracking-widest text-purple-400 mb-16 text-center">
      AKCE
    </h1>

    <div class="w-full max-w-5xl flex flex-col space-y-24">
      
      <!-- BUDOUCÍ AKCE -->
      <section v-if="upcomingEvents.length > 0">
        <h2 class="text-xl md:text-2xl font-light tracking-[0.2em] text-white mb-10 flex items-center">
          <span class="w-12 h-px bg-purple-500/50 mr-6"></span>
          PŘIPRAVUJEME
        </h2>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <EventCard 
            v-for="(event, index) in upcomingEvents" 
            :key="'upcoming-' + index" 
            :event="event" 
            :isPast="false" 
          />
        </div>
      </section>

      <!-- PŘEDĚL mezi budoucími a proběhlými akcemi (pokud máme oboje) -->
      <div v-if="upcomingEvents.length > 0 && pastEvents.length > 0" class="w-full flex justify-center">
        <div class="w-32 h-px bg-purple-900/30"></div>
      </div>

      <!-- PROBĚHLÉ AKCE (Historie) -->
      <section v-if="pastEvents.length > 0">
        <h2 class="text-xl md:text-2xl font-light tracking-[0.2em] text-gray-500 mb-10 flex items-center">
          <span class="w-12 h-px bg-gray-800 mr-6"></span>
          PROBĚHLÉ AKCE
        </h2>
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          <EventCard 
            v-for="(event, index) in pastEvents" 
            :key="'past-' + index" 
            :event="event" 
            :isPast="true" 
          />
        </div>
      </section>

    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

// Simulovaná data (budou nahrazena reálnými daty od klienta)
const allEvents = [
  {
    title: 'Vánoční besídka A.DANCE',
    date: '12. PROSINCE 2026',
    description: 'Tradiční vánoční vystoupení všech složek pro rodiče a přátele. Přijďte s námi oslavit konec roku a užít si skvělou atmosféru.',
    location: 'Klub Amfora',
    isUpcoming: true
  },
  {
    title: 'Podzimní taneční soustředění',
    date: '15. - 17. LISTOPADU 2026',
    description: 'Víkend plný tance, nových choreografií a teambuildingu. Určeno pro soutěžní složky a vybrané pokročilé tanečníky.',
    location: 'DDM Praha 4',
    isUpcoming: true
  },
  {
    title: 'Závěrečná show 2026',
    date: '20. ČERVNA 2026',
    description: 'Největší vystoupení roku, kde se představí všechny naše složky s choreografiemi z celé sezóny.',
    location: 'Divadlo ABC',
    isUpcoming: false
  },
  {
    title: 'Jarní battle workshop',
    date: '5. DUBNA 2026',
    description: 'Workshop zaměřený na freestyle a battle techniky pod vedením hostujících lektorů.',
    location: 'Klub Amfora',
    isUpcoming: false
  }
]

// Rozdělení akcí na budoucí a proběhlé (v praxi se to dá řešit porovnáním reálných dat s aktuálním datem)
const upcomingEvents = computed(() => allEvents.filter(e => e.isUpcoming))
const pastEvents = computed(() => allEvents.filter(e => !e.isUpcoming))
</script>