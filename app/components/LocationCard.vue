<template>
  <a 
    :href="location.mapUrl" 
    target="_blank" 
    rel="noopener noreferrer" 
    class="flex flex-col border border-purple-500/20 bg-black/40 p-6 hover:border-purple-500/50 transition-all duration-300 relative overflow-hidden group"
  >
    <!-- Jemný glow efekt při najetí myší -->
    <div class="absolute inset-0 bg-gradient-to-br from-purple-900/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 pointer-events-none"></div>
    
    <div class="flex items-start">
      <Icon name="mdi:map-marker-outline" size="28" class="text-purple-400 mr-5 flex-shrink-0 group-hover:text-purple-300 transition-colors" />
      
      <div>
        <h3 class="text-white font-medium md:text-lg tracking-wider mb-2">{{ location.title }}</h3>
        <p class="text-gray-400 font-light text-sm leading-relaxed">{{ location.address }}</p>
        
        <div class="mt-4 text-purple-500/70 text-xs tracking-widest uppercase flex items-center group-hover:text-purple-400 transition-colors">
          Otevřít v mapách
          <Icon name="mdi:arrow-top-right" size="14" class="ml-1.5" />
        </div>
      </div>
    </div>
  </a>
</template>

<script setup>
defineProps({
  location: {
    type: Object,
    required: true
  }
})
</script>