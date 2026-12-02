<template>
  <div class="w-full flex flex-col items-center">
    <h1 class="text-4xl md:text-5xl font-medium tracking-widest text-purple-400  mb-12">NAŠI LEKTOŘI</h1>
    
    <!-- Mřížka lektorů: 2 sloupce na PC, 1 sloupec na mobilu -->
    <div class="grid grid-cols-1 md:grid-cols-2 gap-8 md:gap-16 max-w-4xl w-full relative">
      
      <InstructorCard 
        v-for="(instructor, index) in instructors" 
        :key="instructor.id"
        :instructor="instructor"
        :align="index % 2 === 0 ? 'left' : 'right'" 
        :isActive="activeInstructorId === instructor.id"
        @toggle="toggleInstructor(instructor.id)"
      />

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Sledování, který lektor je aktuálně rozbalený (null = žádný)
const activeInstructorId = ref(null)

const toggleInstructor = (id) => {
  // Pokud klikneme na už otevřeného, zavře se. Jinak se otevře nový a překryje ostatní.
  activeInstructorId.value = activeInstructorId.value === id ? null : id
}

// Simulovaná data lektorů (dočasné fotky z fotobanky pro ukázku)
const instructors = ref([
  {
    id: 1,
    name: 'Marek Novák',
    nickname: 'Marek',
    image: 'https://images.unsplash.com/photo-1546427660-eb346c344ba5?q=80&w=400&auto=format&fit=crop',
    bio: 'Tanci se věnuji od malička. Mým hlavním stylem je street dance a hip hop. Snažím se dětem předat radost z pohybu a naučit je vnímat rytmus tělem.',
    groups: ['A.DANCE - Street dance', 'Street dance přípravka']
  },
  {
    id: 2,
    name: 'Barbora Dvořáková',
    nickname: 'Bára',
    image: 'https://images.unsplash.com/photo-1494790108377-be9c29b29330?q=80&w=400&auto=format&fit=crop',
    bio: 'Specializuji se na moderní tanec a contemporary. Miluji práci s tanečníky, tvorbu choreografií a předávání emocí skrz pohyb.',
    groups: ['Contemporary', 'Amfora dance pokročilí', 'Cardio dance']
  },
  {
    id: 3,
    name: 'Veronika Malá',
    nickname: 'Verča',
    image: 'https://images.unsplash.com/photo-1534528741775-53994a69daeb?q=80&w=400&auto=format&fit=crop',
    bio: 'Vedu především ty nejmenší a juniorské složky. Zakládám si na tom, aby tréninky byly zábavné, ale zároveň měly jasnou strukturu a posouvaly děti dál.',
    groups: ['Mix dance děti', 'Mix dance junior']
  },
  {
    id: 4,
    name: 'Dominika Císařová',
    nickname: 'Domča',
    image: 'https://images.unsplash.com/photo-1524504388940-b1c1722653e1?q=80&w=400&auto=format&fit=crop',
    bio: 'Mým domovem je Hip Hop a choreografická tvorba pro hlavní věkovou kategorii (HVK). Mimo jiné se starám o přípravku nových talentů.',
    groups: ['A.DANCE - HVK', 'Hip hop přípravka']
  }
])
</script>