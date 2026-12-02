<template>
  <div class="w-full flex flex-col items-center pt-8 md:pt-12 pb-24 px-4">
    
    <h1 class="text-4xl md:text-5xl font-medium tracking-widest text-purple-400 mb-4 text-center">
      ROZVRH
    </h1>
    <p class="text-gray-400 font-light text-center mb-12 max-w-lg">
      Vyber si svou lekci a přijď si zatančit. Kliknutím na lekci zobrazíš více informací o kroužku a lektorovi.
    </p>

    <!-- FILTRY -->
    <div class="flex justify-center w-full max-w-3xl mb-12">
      <div class="flex flex-col sm:flex-row w-full border border-purple-500/40 rounded-full overflow-hidden bg-black/40">
        <button 
          v-for="tab in ['Všechny složky', 'Soutěžní', 'Nesoutěžní']" 
          :key="tab"
          @click="activeFilter = tab"
          class="flex-1 py-3 text-sm tracking-widest transition-all duration-300"
          :class="activeFilter === tab ? 'bg-purple-400 text-black font-medium shadow-[0_0_15px_rgba(168,85,247,0.6)]' : 'text-gray-300 font-light hover:bg-purple-900/30 hover:text-white'"
        >
          {{ tab }}
        </button>
      </div>
    </div>

    <!-- HLAVNÍ ROZVRH -->
    <div class="w-full max-w-[1400px] border border-gray-800 rounded-xl overflow-hidden bg-[#0a0510]/50 shadow-[0_0_30px_rgba(168,85,247,0.05)]">
      
      <div class="flex w-full">
        
        <!-- LEVÝ PANEL: Názvy dnů a sálů -->
        <div class="w-24 md:w-40 flex-shrink-0 border-r border-gray-800 bg-[#050008] z-20 shadow-[4px_0_15px_rgba(0,0,0,0.5)]">
          <!-- Prázdný roh -->
          <div class="h-10 border-b border-gray-800"></div>
          
          <div v-for="day in days" :key="day.id" class="flex border-b border-gray-800 last:border-b-0 h-40">
            <div class="w-10 md:w-12 flex items-center justify-center border-r border-gray-800">
              <span class="text-purple-400 font-medium md:text-xl tracking-widest -rotate-90 md:rotate-0">{{ day.short }}</span>
            </div>
            <div class="flex-1 flex flex-col">
              <div v-for="loc in locations" :key="loc" class="flex-1 flex items-center px-2 border-b border-gray-800 last:border-b-0">
                <span class="text-gray-500 text-[10px] md:text-xs font-light tracking-wider uppercase">{{ loc }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- PRAVÝ PANEL: Časová osa a lekce (Horizontálně rolovací) -->
        <div class="flex-1 overflow-x-auto custom-scrollbar relative">
          
          <div class="min-w-[800px] md:min-w-[1000px]">
            
            <!-- Hlavička s časy (Upravené pozicování textů a linek) -->
            <div class="h-10 border-b border-gray-800 relative text-gray-400 font-light tracking-widest">
              <div 
                v-for="tick in gridTicks" 
                :key="'header-' + tick.time" 
                class="absolute top-0 bottom-0 border-l pointer-events-none"
                :class="tick.isHour ? 'border-purple-500/50' : (tick.isHalf ? 'border-purple-500/20' : 'border-purple-500/5')"
                :style="{ left: `${tick.percent}%` }"
              >
                <!-- Text je nyní umístěn lehce vpravo od samotné linky (left-2) -->
                <span 
                  v-if="tick.label" 
                  class="absolute top-2 left-2 text-[10px] md:text-xs text-gray-400"
                  :class="tick.isHour ? 'font-medium text-gray-300' : ''"
                >
                  {{ tick.label }}
                </span>
              </div>
            </div>

            <!-- Mřížka s lekcemi pro jednotlivé dny -->
            <div v-for="day in days" :key="day.id" class="h-40 border-b border-gray-800 last:border-b-0 flex flex-col relative">
              
              <!-- Pozadí svislých linek prostupujících celým dnem -->
              <div class="absolute inset-0 pointer-events-none z-0">
                <div 
                  v-for="tick in gridTicks" 
                  :key="'grid-' + tick.time"
                  class="absolute top-0 bottom-0 border-l"
                  :class="tick.isHour ? 'border-purple-500/30' : (tick.isHalf ? 'border-purple-500/10' : 'border-purple-500/5')"
                  :style="{ left: `${tick.percent}%` }"
                ></div>
              </div>

              <!-- Jednotlivé sály (Řádky) -->
              <div v-for="loc in locations" :key="loc" class="flex-1 relative border-b border-gray-800 last:border-b-0 z-10">
                
                <button 
                  v-for="lesson in getLessons(day.short, loc)" 
                  :key="lesson.id"
                  @click="openLessonDetail(lesson)"
                  class="absolute top-2 bottom-2 rounded-md transition-all duration-300 hover:scale-[1.02] hover:z-20 group overflow-hidden border border-white/10 text-left px-3 py-1 flex flex-col justify-center"
                  :class="getLessonColor(lesson.type)"
                  :style="{
                    left: `${timeToPercent(lesson.start)}%`,
                    width: `${timeToPercent(lesson.end) - timeToPercent(lesson.start)}%`
                  }"
                >
                  <div class="absolute inset-0 bg-white opacity-0 group-hover:opacity-10 transition-opacity"></div>
                  <span class="text-white font-medium text-xs md:text-sm truncate w-full">{{ lesson.title }}</span>
                  <span class="text-white/70 text-[10px] md:text-xs font-light truncate w-full mt-0.5">
                    {{ lesson.age }} | {{ lesson.instructor }}
                  </span>
                </button>

              </div>
            </div>

          </div>
        </div>

      </div>
    </div>

    <!-- MODÁLNÍ OKNO PRO DETAIL LEKCE -->
    <div v-if="selectedLesson" class="fixed inset-0 z-[100] flex items-center justify-center p-4">
      <div class="absolute inset-0 bg-black/80 backdrop-blur-sm" @click="selectedLesson = null"></div>
      
      <div class="relative bg-[#0a0510] border border-purple-500/30 rounded-2xl p-8 max-w-md w-full shadow-[0_0_50px_rgba(168,85,247,0.2)]">
        <button @click="selectedLesson = null" class="absolute top-4 right-4 text-gray-400 hover:text-white transition-colors">
          <Icon name="mdi:close" size="24" />
        </button>
        
        <div class="inline-block px-3 py-1 bg-purple-900/40 text-purple-300 text-xs rounded-full mb-4 border border-purple-500/30">
          {{ selectedLesson.type }}
        </div>
        
        <h2 class="text-2xl text-white font-light mb-2">{{ selectedLesson.title }}</h2>
        <p class="text-purple-400 font-medium text-sm mb-6">{{ selectedLesson.age }} | Lektor: {{ selectedLesson.instructor }}</p>
        
        <div class="space-y-3 text-sm text-gray-300 font-light mb-8">
          <div class="flex items-center"><Icon name="mdi:clock-outline" class="mr-3 text-gray-500" size="18"/> {{ selectedLesson.day }} {{ selectedLesson.start }} - {{ selectedLesson.end }}</div>
          <div class="flex items-center"><Icon name="mdi:map-marker-outline" class="mr-3 text-gray-500" size="18"/> {{ selectedLesson.location }}</div>
        </div>
        
        <p class="text-gray-400 text-sm leading-relaxed mb-8">Zde bude podrobnější text kroužku, cena a další detaily dodané klientem.</p>
        
        <a href="#" class="block w-full text-center py-3 bg-purple-600 hover:bg-purple-500 text-white rounded-lg transition-colors font-medium tracking-wide">
          PŘIHLÁŠKA DDM PRAHA 4
        </a>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const activeFilter = ref('Všechny složky')
const selectedLesson = ref(null)

const days = [
  { id: 1, short: 'PO' }, { id: 2, short: 'ÚT' }, { id: 3, short: 'ST' }, 
  { id: 4, short: 'ČT' }, { id: 5, short: 'PÁ' }
]
const locations = ['AMfora', 'HC4 - pavilon C']

const START_TIME = 15 * 60 // 15:00
const END_TIME = 20 * 60 + 30 // 20:30
const TOTAL_MINUTES = END_TIME - START_TIME

// Dynamické generování mřížky každých 15 minut
const gridTicks = []
for (let m = START_TIME; m <= END_TIME; m += 15) {
  const isHour = m % 60 === 0
  const isHalf = m % 60 === 30
  
  let label = null
  if (isHour || isHalf) {
    const h = Math.floor(m / 60)
    const mins = m % 60 === 0 ? '00' : '30'
    label = `${h}:${mins}`
  }

  gridTicks.push({
    time: m,
    percent: ((m - START_TIME) / TOTAL_MINUTES) * 100,
    isHour,
    isHalf,
    label
  })
}

const timeToPercent = (timeStr) => {
  const [h, m] = timeStr.split(':').map(Number)
  const minutes = h * 60 + m
  return ((minutes - START_TIME) / TOTAL_MINUTES) * 100
}

const allLessons = [
  {
    id: 1, day: 'PO', location: 'AMfora',
    start: '15:45', end: '16:45',
    title: 'Moderní tanec a základy baletu',
    age: '7–12 let', instructor: 'Kačka',
    type: 'Nesoutěžní'
  },
  {
    id: 2, day: 'PO', location: 'HC4 - pavilon C',
    start: '17:30', end: '19:00',
    title: 'I my to dokážeme',
    age: '40+', instructor: 'Bára',
    type: 'Nesoutěžní'
  },
  {
    id: 3, day: 'PO', location: 'HC4 - pavilon C',
    start: '19:00', end: '20:15',
    title: 'Urban style',
    age: '18–45 let', instructor: 'Bára',
    type: 'Nesoutěžní'
  },
  {
    id: 4, day: 'ÚT', location: 'AMfora',
    start: '16:15', end: '17:15',
    title: 'Street dance přípravka',
    age: '6–9 let', instructor: 'Kačka',
    type: 'Soutěžní'
  },
  {
    id: 5, day: 'ÚT', location: 'HC4 - pavilon C',
    start: '17:15', end: '18:45',
    title: 'Amfora dance pokročilí',
    age: '10–14 let', instructor: 'Bára',
    type: 'Soutěžní'
  },
  {
    id: 6, day: 'ST', location: 'AMfora',
    start: '16:00', end: '17:15',
    title: 'Hip hop přípravka',
    age: '7–11 let', instructor: 'Domča',
    type: 'Nesoutěžní'
  },
  {
    id: 7, day: 'ST', location: 'HC4 - pavilon C',
    start: '16:00', end: '17:30',
    title: 'A.DANCE – Street dance',
    age: 'Děti 8–10 let', instructor: 'Kačka',
    type: 'Soutěžní'
  },
  {
    id: 8, day: 'ST', location: 'HC4 - pavilon C',
    start: '17:30', end: '19:00',
    title: 'A.DANCE – Junioři',
    age: '11–14 let', instructor: 'Kačka',
    type: 'Soutěžní'
  }
]

const getLessons = (day, location) => {
  return allLessons.filter(lesson => {
    const matchesSpot = lesson.day === day && lesson.location === location
    const matchesFilter = activeFilter.value === 'Všechny složky' || lesson.type === activeFilter.value
    return matchesSpot && matchesFilter
  })
}

const getLessonColor = (type) => {
  if (type === 'Soutěžní') return 'bg-purple-900/80 shadow-[0_0_15px_rgba(88,28,135,0.4)] border-purple-500/30'
  return 'bg-[#c084fc]/90 shadow-[0_0_15px_rgba(192,132,252,0.4)] text-gray-900 border-white/20'
}

const openLessonDetail = (lesson) => {
  selectedLesson.value = lesson
}
</script>

<style scoped>
/* Třída .time-grid-bg pro mřížku z CSS pozadí byla zcela odstraněna */

.custom-scrollbar::-webkit-scrollbar {
  height: 8px;
}
.custom-scrollbar::-webkit-scrollbar-track {
  background: #050008;
  border-radius: 4px;
}
.custom-scrollbar::-webkit-scrollbar-thumb {
  background: rgba(168, 85, 247, 0.3);
  border-radius: 4px;
}
.custom-scrollbar::-webkit-scrollbar-thumb:hover {
  background: rgba(168, 85, 247, 0.5);
}
</style>