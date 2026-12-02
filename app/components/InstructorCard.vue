<template>
  <!-- Zástupný kontejner pro grid na stránce -->
  <div class="relative w-[176px] h-[176px] md:w-[216px] md:h-[216px] lg:w-72 lg:h-72 mx-auto cursor-pointer" @click="$emit('toggle')">
    
    <!-- Animovaný rozbalovací kontejner -->
    <div 
      class="outer-frame absolute flex items-center bg-[#050008]/95 backdrop-blur-md border border-purple-500/40 shadow-[0_0_20px_rgba(168,85,247,0.15)] overflow-hidden"
      :class="[
        /* Tvar: Plynulý přechod z kruhu na zaoblenou kartu */
        isActive ? 'active rounded-[40px] md:rounded-[108px] lg:rounded-[144px]' : 'rounded-[88px] md:rounded-[108px] lg:rounded-[144px]',
        
        /* ROZMĚRY: Zde byla opravena chyba! 
           Na PC nyní držíme md:w-max i v zavřeném stavu. 
           Vnější obal tak přesně kopíruje vnitřní obsah, který se animuje plynule pomocí gridu (0fr -> 1fr). */
        isActive 
          ? 'z-50 py-5 md:py-0 w-[320px] sm:w-[350px] md:w-max' 
          : 'z-10 py-0 w-[176px] md:w-max',
        
        /* Na počítači fixní výšku zachováme, aby byla přesně stejně vysoká jako fotka */
        'md:h-[216px] lg:h-[288px]',
        
        /* POZICOVÁNÍ */
        'top-1/2 left-1/2 -translate-y-1/2 -translate-x-1/2',
        'md:top-0 md:translate-y-0',
        align === 'left' ? 'md:left-0 md:right-auto md:translate-x-0' : 'md:right-0 md:left-auto md:translate-x-0',
        
        /* SMĚROVÁNÍ */
        'flex-col',
        align === 'left' ? 'md:flex-row' : 'md:flex-row-reverse'
      ]"
    >
      
      <!-- Prostor pro fotku -->
      <div class="relative shrink-0 flex items-center justify-center mx-auto md:mx-0 w-[176px] h-[176px] md:w-[216px] md:h-[216px] lg:w-72 lg:h-72">
        <img 
          :src="instructor.image" 
          :alt="instructor.name"
          draggable="false"
          class="object-cover rounded-full border-2 border-purple-500/20 w-[92%] h-[92%] select-none pointer-events-none"
        />
        
        <!-- Malé neonové jméno pod fotkou -->
        <div 
          class="absolute left-1/2 -translate-x-1/2 bg-black/70 backdrop-blur-sm rounded-full border border-purple-500/40 whitespace-nowrap transition-all select-none pointer-events-none"
          :class="[
            isActive ? 'opacity-0 duration-200 delay-0' : 'opacity-100 duration-300 delay-[300ms]',
            'bottom-3 px-4 py-1 md:bottom-3 md:px-3 md:py-0.5 lg:bottom-6 lg:px-6 lg:py-1.5'
          ]"
        >
          <span class="text-purple-300 drop-shadow-[0_0_10px_rgba(168,85,247,0.9)] font-medium text-sm md:text-[11px] lg:text-base">
            {{ instructor.nickname || instructor.name }}
          </span>
        </div>
      </div>

      <!-- TEXTOVÉ INFORMACE -->
      <div 
        class="text-grid"
        :class="[
          isActive ? 'active' : '',
          align === 'left' ? 'align-left' : 'align-right'
        ]"
      >
        <!-- Z text-grid byly odebrány Tailwind třídy pro padding, řeší to nyní plynulá CSS animace níže -->
        <div class="overflow-hidden min-h-0 min-w-0 flex flex-col justify-center items-center md:items-start text-center h-full">
          
          <div class="pt-4 md:pt-0 px-6 md:px-0 w-full md:w-max max-w-[280px] sm:max-w-[320px] md:max-w-[360px] lg:max-w-[480px] select-none text-center">
            
            <h3 class="text-2xl md:text-xl lg:text-3xl font-light text-white mb-1 tracking-wider">{{ instructor.name }}</h3>
            <p class="text-purple-400 font-medium mb-3 drop-shadow-[0_0_8px_rgba(168,85,247,0.6)] text-base md:text-sm lg:text-base">{{ instructor.nickname }}</p>
            
            <p class="text-gray-300 font-light leading-relaxed mb-4 line-clamp-4 text-sm md:text-xs lg:text-base md:leading-snug lg:leading-relaxed select-text" :class="align === 'right' ? 'md:text-right' : 'md:text-left'">
              {{ instructor.bio }}
            </p>
            
            <div class="flex flex-wrap gap-2 justify-center w-full">
              <span 
                v-for="group in instructor.groups" 
                :key="group"
                class="text-xs md:text-[10px] lg:text-sm px-3 py-1.5 md:px-2 md:py-1 lg:px-3 lg:py-1.5 bg-purple-900/30 border border-purple-500/30 rounded-full text-purple-200 transition-colors pointer-events-none"
              >
                {{ group }}
              </span>
            </div>
            
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
defineProps({
  instructor: {
    type: Object,
    required: true
  },
  align: {
    type: String,
    default: 'left'
  },
  isActive: {
    type: Boolean,
    default: false
  }
})

defineEmits(['toggle'])
</script>

<style scoped>
.outer-frame {
  transition: width 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              padding 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              border-radius 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              background-color 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              z-index 0s linear 0.4s;
}

.outer-frame.active {
  transition: width 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              padding 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              border-radius 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              background-color 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              z-index 0s linear 0s;
}

.text-grid {
  display: grid;
  grid-template-rows: 0fr;
  grid-template-columns: 100%;
  opacity: 0;
  /* Přidán přechod paddingu, aby karta na PC sklouzla absolutně do nuly bez hrbolů */
  transition: grid-template-rows 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              grid-template-columns 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              padding 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              opacity 0.2s cubic-bezier(0.4, 0, 0.2, 1) 0s;
}

.text-grid.active {
  grid-template-rows: 1fr;
  opacity: 1;
  transition: grid-template-rows 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              grid-template-columns 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              padding 0.4s cubic-bezier(0.4, 0, 0.2, 1),
              opacity 0.3s cubic-bezier(0.4, 0, 0.2, 1) 0.1s;
}

@media (min-width: 768px) {
  .text-grid {
    grid-template-rows: 1fr;
    grid-template-columns: 0fr;
    /* V zavřeném stavu nesmí mít text žádný padding, jinak by kruh na PC nebyl přesný */
    padding-left: 0;
    padding-right: 0;
  }
  .text-grid.active {
    grid-template-rows: 1fr;
    grid-template-columns: 1fr;
  }
  
  /* Plynulé přidání dynamického paddingu podle orientace (nahrazuje původní Tailwind utility) */
  .text-grid.active.align-left {
    padding-left: 0.5rem; /* původně md:pl-2 */
    padding-right: 1rem;  /* původně md:pr-4 */
  }
  .text-grid.active.align-right {
    padding-left: 1rem;   /* původně md:pl-4 */
    padding-right: 0.5rem;/* původně md:pr-2 */
  }
}

@media (min-width: 1024px) {
  .text-grid.active.align-left {
    padding-right: 2.5rem; /* původně lg:pr-10 */
  }
  .text-grid.active.align-right {
    padding-left: 2.5rem; /* původně lg:pl-10 */
  }
}
</style>