<template>
  <div 
    class="flex flex-col border p-8 transition-all duration-500 relative overflow-hidden group h-full"
    :class="[
      isPast 
        ? 'border-gray-800 bg-black/20 hover:border-purple-900/30' 
        : 'border-purple-500/20 bg-black/40 hover:border-purple-500/50'
    ]"
  >
    <!-- Glow efekt na hover (pro budoucí akce výraznější) -->
    <div 
      class="absolute inset-0 bg-gradient-to-br transition-opacity duration-500 pointer-events-none opacity-0 group-hover:opacity-100"
      :class="isPast ? 'from-gray-900/20 to-transparent' : 'from-purple-900/10 to-transparent'"
    ></div>
    
    <!-- Datum -->
    <p 
      class="font-medium mb-3 tracking-widest text-xs md:text-sm"
      :class="isPast ? 'text-gray-500' : 'text-purple-400'"
    >
      {{ event.date }}
    </p>
    
    <!-- Název akce -->
    <h3 
      class="text-xl font-light mb-4"
      :class="isPast ? 'text-gray-400' : 'text-white'"
    >
      {{ event.title }}
    </h3>
    
    <!-- Popis -->
    <p 
      class="font-light text-sm leading-relaxed mb-8 flex-grow"
      :class="isPast ? 'text-gray-600' : 'text-gray-400'"
    >
      {{ event.description }}
    </p>
    
    <!-- Místo konání -->
    <div class="flex items-center text-xs tracking-wider" :class="isPast ? 'text-gray-600' : 'text-gray-500'">
      <Icon 
        name="mdi:map-marker-outline" 
        size="16" 
        class="mr-2" 
        :class="isPast ? 'text-gray-700' : 'text-purple-500/70'" 
      />
      <span class="uppercase">{{ event.location }}</span>
    </div>
  </div>
</template>

<script setup>
defineProps({
  event: {
    type: Object,
    required: true,
    // Očekávaný formát: { title: String, date: String, description: String, location: String }
  },
  isPast: {
    type: Boolean,
    default: false
  }
})
</script>