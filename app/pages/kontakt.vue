<template>
  <div class="w-full flex flex-col items-center pt-8 md:pt-12 pb-24 px-4">
    
    <!-- Sjednocený hlavní nadpis -->
    <h1 class="text-4xl md:text-5xl font-medium tracking-widest text-purple-400 mb-16 text-center">
      KONTAKT
    </h1>

    <div class="w-full max-w-5xl grid grid-cols-1 lg:grid-cols-2 gap-16 lg:gap-24">
      
      <!-- LEVÝ SLOUPEC: Přímé kontakty (vycentrované a zvětšené o ~20 %) -->
      <div class="flex items-center justify-center">
        <div class="flex flex-col space-y-10">
          
          <div class="flex items-center group">
            <div class="w-[68px] h-[68px] bg-black/50 border border-purple-500/20 flex items-center justify-center mr-7 flex-shrink-0 group-hover:border-purple-500/50 transition-colors">
              <Icon name="mdi:email-outline" size="32" class="text-purple-400" />
            </div>
            <div>
              <p class="text-gray-500 text-sm tracking-widest mb-1 uppercase">E-mail</p>
              <a :href="`mailto:${contactEmail}`" class="text-xl md:text-2xl text-gray-200 font-light hover:text-purple-400 transition-colors">
                {{ contactEmail }}
              </a>
            </div>
          </div>

          <div class="flex items-center group">
            <div class="w-[68px] h-[68px] bg-black/50 border border-purple-500/20 flex items-center justify-center mr-7 flex-shrink-0 group-hover:border-purple-500/50 transition-colors">
              <Icon name="mdi:phone-outline" size="32" class="text-purple-400" />
            </div>
            <div>
              <p class="text-gray-500 text-sm tracking-widest mb-1 uppercase">Telefon</p>
              <a :href="`tel:${contactPhone.replace(/\s+/g, '')}`" class="text-xl md:text-2xl text-gray-200 font-light hover:text-purple-400 transition-colors">
                {{ contactPhone }}
              </a>
            </div>
          </div>
          
        </div>
      </div>

      <!-- PRAVÝ SLOUPEC: Místa tréninků -->
      <div class="flex flex-col">
        <h2 class="text-2xl font-light tracking-[0.2em] text-white mb-8 flex items-center">
          <span class="w-8 h-px bg-purple-500/50 mr-4"></span>
          MÍSTA TRÉNINKŮ
        </h2>
        
        <div class="flex flex-col space-y-6">
          <LocationCard 
            v-for="(loc, index) in locations" 
            :key="index" 
            :location="loc" 
          />
        </div>
      </div>

    </div>

    <!-- SPODNÍ BLOK NA CELOU ŠÍŘKU: Zkušební lekce -->
    <div class="w-full max-w-5xl mt-16">
      <div class="bg-purple-900/10 border border-purple-500/30 p-6 md:p-8 relative overflow-hidden">
        <div class="absolute left-0 top-0 bottom-0 w-1 bg-purple-500"></div>
        <div class="flex items-center mb-4">
          <Icon name="mdi:information-outline" size="24" class="text-purple-400 mr-3" />
          <h2 class="text-xl text-white font-light tracking-widest">ZKUŠEBNÍ LEKCE</h2>
        </div>
        <p class="text-gray-300 font-light leading-relaxed">
          První zkušební lekce je <span class="text-purple-300 font-medium">zdarma</span>. Je však potřeba se na ni předem domluvit prostřednictvím e-mailu nebo telefonu.
        </p>
      </div>
    </div>

  </div>
</template>

<script setup>
// Tyto údaje mohou klienti do budoucna velmi jednoduše změnit.
const contactEmail = 'vasendova@hc4.cz'
const contactPhone = '+420 604 342 281'

// Pole sály. Přidání dalšího sálu znamená jen zkopírovat jeden blok.
const locations = [
  {
    title: 'DDM Praha 4 / Hobby centrum 4',
    address: 'Bartákova 1200/4, 140 00 Praha 4-Krč',
    mapUrl: 'https://maps.google.com/?q=DDM+Praha+4,+Hobby+centrum+4'
  },
  {
    title: 'Amfora',
    address: 'Pujmanové 874/9, 140 00 Praha 4',
    mapUrl: 'https://maps.google.com/?q=Klub+Amfora,+Praha+4'
  }
]
</script>