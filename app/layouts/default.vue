<template>
  <div class="min-h-screen bg-[#050008] text-gray-200 font-sans flex flex-col items-center">
    
    <div class="fixed inset-0 pointer-events-none flex justify-center z-0">
      <div class="w-full max-w-6xl h-full shadow-[0_0_150px_rgba(168,85,247,0.15)] border-x border-purple-900/20"></div>
    </div>

    <!-- Nová hlavička vložená zde nahoře -->
    <Navbar class="z-50" />

    <div class="relative w-full max-w-6xl flex-grow flex flex-col z-10 px-6 md:px-12">
      
      <main class="flex-grow py-12 mt-8">
        <slot />
      </main>

      <!-- Nahrazeno novou komponentou Footer -->
      <Footer />
      
    </div>
  </div>
</template>

<style>
body {
  background-color: #050008;
}
</style>