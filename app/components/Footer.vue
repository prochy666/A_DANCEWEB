<template>
  <footer class="w-full mt-auto pt-16 pb-8 border-t border-purple-900/30">
    <div class="max-w-7xl mx-auto px-4">
      
      <!-- Tři hlavní sloupce -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8 md:gap-0">
        
        <!-- 1. Sloupec: Logo -->
        <div class="flex flex-col items-center justify-center md:border-r border-purple-900/30 pb-8 md:pb-0">
          <div class="flex flex-col items-center">
            <!-- Dočasná ikona místo loga se stabilním glow -->
            <Icon name="mdi:triangle-outline" size="80" class="text-purple-400 drop-shadow-[0_0_12px_rgba(168,85,247,0.8)]" />
            <span class="text-purple-400 font-light tracking-[0.2em] text-sm mt-2">DANCE COMPANY</span>
          </div>
        </div>

        <!-- 2. Sloupec: O nás -->
        <div class="md:px-10 lg:px-16 flex flex-col pb-8 md:pb-0">
          <h3 class="text-white tracking-[0.15em] uppercase mb-6 text-sm font-light">A Dance COMPANY</h3>
          <p class="text-gray-400 text-sm leading-relaxed mb-6 font-light">
            A Dance Company je pražská taneční skupina působící od roku 2010 pod DDM Praha 4. Zaměřujeme se především na street dance, contemporary a další moderní taneční styly.
          </p>
          <div class="flex space-x-5">
            <!-- Sociální sítě -->
            <a href="https://www.instagram.com/a.dancecompany/" target="_blank" class="inline-flex text-purple-400 hover:text-white drop-shadow-[0_0_12px_rgba(168,85,247,0.8)] transition-colors duration-300">
              <Icon name="mdi:instagram" size="24" />
            </a>
            <a href="https://www.facebook.com/adancecompanycz/" target="_blank" class="inline-flex text-purple-400 hover:text-white drop-shadow-[0_0_12px_rgba(168,85,247,0.8)] transition-colors duration-300">
              <Icon name="mdi:facebook" size="24" />
            </a>
          </div>
        </div>

        <!-- 3. Sloupec: Kontakt -->
        <div class="md:px-10 md:border-l border-purple-900/30 flex flex-col">
          <h3 class="text-white tracking-[0.15em] uppercase mb-6 text-sm font-light">KONTAKT</h3>
          <ul class="space-y-5 text-sm text-gray-400 font-light">
            <li class="flex items-start">
              <Icon name="mdi:email-outline" size="20" class="text-purple-400 mr-4 flex-shrink-0" />
              <a href="mailto:vasendova@hc4.cz" class="hover:text-white transition-colors">vasendova@hc4.cz</a>
            </li>
            <li class="flex items-start">
              <Icon name="mdi:phone-outline" size="20" class="text-purple-400 mr-4 flex-shrink-0" />
              <a href="tel:+420604342281" class="hover:text-white transition-colors">+420 604 342 281</a>
            </li>
            <li class="flex items-start">
              <Icon name="mdi:map-marker-outline" size="20" class="text-purple-400 mr-4 mt-0.5 flex-shrink-0" />
              <div>
                <a href="https://maps.google.com/?q=DDM+Praha+4,+Hobby+centrum+4" target="_blank" class="hover:text-white transition-colors block">
                  DDM Hobby centrum
                </a>
                <span class="text-xs text-gray-500">Bartákova 1200/4, 140 00 Praha 4</span>
              </div>
            </li>
            <li class="flex items-start">
              <Icon name="mdi:map-marker-outline" size="20" class="text-purple-400 mr-4 mt-0.5 flex-shrink-0" />
              <div>
                <a href="https://maps.google.com/?q=Amfora+Praha" target="_blank" class="hover:text-white transition-colors block">
                  Klub Amfora
                </a>
                <span class="text-xs text-gray-500">Pujmanové 874/9, 140 00 Praha 4</span>
              </div>
            </li>
          </ul>
        </div>

      </div>

      <!-- Spodní lišta -->
      <div class="border-t border-purple-900/30 mt-12 pt-6 flex flex-col md:flex-row justify-between items-center text-xs text-gray-500 font-light tracking-wide">
        <p class="mb-4 md:mb-0">© 2026 A Dance COMPANY</p>
        <div class="flex space-x-4">
          <span>Pod DDM Praha 4</span>
    
        </div>
      </div>

    </div>
  </footer>
</template>