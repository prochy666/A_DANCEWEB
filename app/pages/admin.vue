<template>
  <div class="admin-page">
    <div class="admin-container">

      <!-- Horní hlavička plátna -->
      <div style="position: relative; min-height: 5.5rem;" class="admin-header">
        <h1 class="admin-title">
          ADMINISTRACE
        </h1>

        <div
          v-if="isAuthenticated"
          style="position: absolute; top: 0; right: 0; display: flex; flex-direction: column; align-items: flex-end; gap: 0.5rem; z-index: 20;"
        >
          <span
            v-if="savedNotice"
            class="admin-save-notice"
          >
            Uloženo (náhled)
          </span>
          <button
            type="button"
            @click="triggerSaveNotice"
            style="width: 11.5rem;"
            class="admin-btn-primary justify-center"
          >
            ULOŽIT ZMĚNY
          </button>
          <button
            type="button"
            @click="isAuthenticated = false"
            style="width: 11.5rem;"
            class="admin-btn-secondary justify-center"
          >
            <Icon name="mdi:logout" size="16" style="margin-right: 0.375rem;" />
            <span>Odhlásit</span>
          </button>
        </div>
      </div>

      <!-- Přihlášení / Zámek -->
      <div v-if="!isAuthenticated" class="admin-login-box">
        <Icon name="mdi:lock-outline" size="34" class="text-purple-600 mb-4" />
        <p class="admin-login-subtitle">
          Přístup správce
        </p>
        <input
          v-model="pinInput"
          type="password"
          placeholder="Zadejte PIN"
          @keyup.enter="isAuthenticated = true"
          class="admin-control text-center tracking-[0.3em] mb-6"
        />
        <button @click="isAuthenticated = true" class="admin-btn-primary w-full justify-center">
          VSTOUPIT
        </button>
      </div>

      <!-- Admin rozhraní -->
      <div v-else class="space-y-12">

        <!-- Horní lišta: Záložky -->
        <div class="admin-tabs-bar">
          <div class="flex flex-wrap justify-center lg:justify-start items-center">
            <button
              v-for="tab in tabs"
              :key="tab.id"
              @click="activeTab = tab.id"
              style="margin-right: 0.625rem;"
              class="admin-tab-btn"
              :class="activeTab === tab.id ? 'admin-tab-btn--active' : 'admin-tab-btn--idle'"
            >
              {{ tab.label }}
            </button>
          </div>
        </div>

        <!-- 1. AKCE -->
        <section v-if="activeTab === 'events'" class="space-y-6">
          <div class="admin-section-header">
            <h2 class="admin-heading">AKCE</h2>
            <button @click="addEvent" class="admin-btn-add">+ Přidat akci</button>
          </div>

          <div class="space-y-3">
            <div
              v-for="(ev, idx) in form.events"
              :key="ev.id"
              :ref="(el) => setRowRef('event', ev.id, el)"
              style="margin-bottom: 0.625rem;"
              class="admin-accordion last:mb-0"
              :class="openEventId === ev.id ? 'admin-accordion--open' : 'admin-accordion--closed'"
            >
              <button
                type="button"
                @click="toggleAccordion('event', ev.id)"
                class="admin-accordion-trigger"
              >
                <div class="admin-row-summary">
                  <span style="margin-right: 1.25rem;" class="admin-badge my-1 shrink-0">
                    {{ ev.date || 'Bez data' }}
                  </span>
                  <span style="margin-right: 1.25rem;" class="font-normal text-gray-900 my-1">
                    {{ ev.title || 'Nová akce' }}
                  </span>
                  <span class="text-gray-600 my-1 shrink-0">
                    {{ ev.location || 'Místo neuvedeno' }}
                  </span>
                </div>

                <div class="admin-accordion-meta">
                  <span style="margin-right: 0.5rem;" class="hidden sm:inline">
                    {{ openEventId === ev.id ? 'Sbalit' : 'Upravit' }}
                  </span>
                  <Icon
                    name="mdi:chevron-down"
                    size="20"
                    class="text-purple-600 transition-transform duration-300"
                    :class="openEventId === ev.id ? 'rotate-180' : ''"
                  />
                </div>
              </button>

              <div v-if="openEventId === ev.id" class="admin-accordion-content">
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                  <div class="admin-field-card">
                    <label class="admin-field-label">Název akce</label>
                    <input v-model="ev.title" type="text" class="admin-control" />
                  </div>
                  <div class="admin-field-card">
                    <label class="admin-field-label">Datum</label>
                    <input v-model="ev.date" type="date" class="admin-control" />
                  </div>
                  <div class="admin-field-card">
                    <label class="admin-field-label">Místo konání</label>
                    <input v-model="ev.location" type="text" class="admin-control" />
                  </div>
                </div>

                <div class="admin-field-card">
                  <label class="admin-field-label">Popis</label>
                  <textarea v-model="ev.description" rows="3" class="admin-control"></textarea>
                </div>

                <div class="flex justify-end pt-2">
                  <button @click="removeEvent(idx, ev.id)" class="admin-btn-danger">Odstranit akci</button>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- 2. ROZVRH / LEKCE -->
        <section v-if="activeTab === 'schedule'" class="space-y-8">
          <div class="admin-section-header">
            <h2 class="admin-heading">ROZVRH / LEKCE</h2>
          </div>

          <!-- Přehled vložených lekcí podle dnů -->
          <div
            style="border-radius: 1.5rem;"
            class="admin-schedule-overview"
          >
            <div class="flex flex-wrap items-center">
              <button
                type="button"
                @click="scheduleDayFilter = 'ALL'"
                style="margin-right: 0.625rem;"
                class="admin-filter-pill"
                :class="scheduleDayFilter === 'ALL' ? 'admin-filter-pill--active' : 'admin-filter-pill--idle'"
              >
                Vše ({{ form.schedule.length }})
              </button>
              <button
                v-for="d in days"
                :key="d"
                type="button"
                @click="scheduleDayFilter = d"
                style="margin-right: 0.625rem;"
                class="admin-filter-pill"
                :class="scheduleDayFilter === d ? 'admin-filter-pill--active' : 'admin-filter-pill--idle'"
              >
                {{ d }} ({{ lessonsForDay(d).length }})
              </button>
            </div>

            <div v-if="filteredOverviewLessons.length" class="space-y-2">
              <button
                v-for="item in filteredOverviewLessons"
                :key="item.id"
                type="button"
                @click="openAndFocus('lesson', item.id)"
                style="margin-bottom: 0.5rem; border-radius: 1.25rem;"
                class="admin-schedule-row last:mb-0"
              >
                <div class="flex flex-wrap items-center min-w-0 my-1">
                  <span style="margin-right: 1.25rem;" class="admin-badge shrink-0">
                    {{ item.day }}
                  </span>
                  <span style="margin-right: 1.25rem;" class="tabular-nums text-gray-700 shrink-0">
                    {{ item.start || '??:??' }} – {{ item.end || '??:??' }}
                  </span>
                  <span class="text-gray-900">
                    {{ item.title || '(bez názvu)' }}
                  </span>
                </div>

                <div class="flex flex-wrap items-center text-gray-600 my-1">
                  <span style="margin-right: 1.25rem;" class="text-purple-800 shrink-0">
                    {{ item.location }}
                  </span>
                  <span v-if="item.instructor" style="margin-right: 1.25rem;" class="shrink-0">
                    {{ item.instructor }}
                  </span>
                  <span class="text-gray-500 shrink-0">
                    {{ item.type }}
                  </span>
                </div>
              </button>
            </div>

            <p v-else class="admin-empty-state">
              Pro vybraný filtr zatím nejsou vložené žádné lekce.
            </p>
          </div>

          <!-- Tlačítko pro přidání lekce: pod přehledem rozvrhu, nad výpisem jednotlivých lekcí -->
          <div class="flex justify-start" style="padding-top: 1rem; padding-bottom: 1rem;">
            <button type="button" @click="addLesson" class="admin-btn-add">+ Přidat lekci</button>
          </div>

          <!-- Rozklikávací lišty jednotlivých lekcí -->
          <div class="space-y-3">
            <div
              v-for="(item, idx) in form.schedule"
              :key="item.id"
              :ref="(el) => setRowRef('lesson', item.id, el)"
              style="margin-bottom: 0.625rem;"
              class="admin-accordion last:mb-0"
              :class="openLessonId === item.id ? 'admin-accordion--open' : 'admin-accordion--closed'"
            >
              <button
                type="button"
                @click="toggleAccordion('lesson', item.id)"
                class="admin-accordion-trigger"
              >
                <div class="admin-row-summary">
                  <span style="margin-right: 1.25rem;" class="admin-badge my-1 shrink-0">
                    {{ item.day }}
                  </span>
                  <span style="margin-right: 1.25rem;" class="tabular-nums text-gray-700 my-1 shrink-0">
                    {{ item.start || '??:??' }} – {{ item.end || '??:??' }}
                  </span>
                  <span style="margin-right: 1.25rem;" class="text-gray-900 my-1">
                    {{ item.title || 'Nová lekce' }}
                  </span>
                  <span style="margin-right: 1.25rem;" class="text-purple-700 my-1 shrink-0">
                    {{ item.location }}
                  </span>
                  <span v-if="item.instructor" class="text-gray-600 my-1 shrink-0">
                    {{ item.instructor }}
                  </span>
                </div>

                <div class="admin-accordion-meta">
                  <span style="margin-right: 0.5rem;" class="hidden sm:inline">
                    {{ openLessonId === item.id ? 'Sbalit' : 'Upravit' }}
                  </span>
                  <Icon
                    name="mdi:chevron-down"
                    size="20"
                    class="text-purple-600 transition-transform duration-300"
                    :class="openLessonId === item.id ? 'rotate-180' : ''"
                  />
                </div>
              </button>

              <div v-if="openLessonId === item.id" class="admin-accordion-content">
                <!-- Řádek 1: Den, Místo, Od, Do vedle sebe -->
                <div class="admin-lesson-row">
                  <div class="admin-field-card admin-lesson-col">
                    <label class="admin-field-label">Den</label>
                    <select v-model="item.day" class="admin-control">
                      <option v-for="d in days" :key="d" :value="d">{{ d }}</option>
                    </select>
                  </div>
                  <div class="admin-field-card admin-lesson-col">
                    <label class="admin-field-label">Místo</label>
                    <select v-model="item.location" class="admin-control">
                      <option v-for="loc in allowedLocations" :key="loc" :value="loc">{{ loc }}</option>
                    </select>
                  </div>
                  <div class="admin-field-card admin-lesson-col">
                    <label class="admin-field-label">Od</label>
                    <input v-model="item.start" type="time" class="admin-control" />
                  </div>
                  <div class="admin-field-card admin-lesson-col">
                    <label class="admin-field-label">Do</label>
                    <input v-model="item.end" type="time" class="admin-control" />
                  </div>
                </div>

                <!-- Řádek 2: Název kroužku, Věk, Lektor, Složka vedle sebe -->
                <div class="admin-lesson-row">
                  <div class="admin-field-card admin-lesson-col">
                    <label class="admin-field-label">Název kroužku</label>
                    <input v-model="item.title" type="text" class="admin-control" />
                  </div>
                  <div class="admin-field-card admin-lesson-col">
                    <label class="admin-field-label">Věk</label>
                    <input v-model="item.age" type="text" class="admin-control" />
                  </div>
                  <div class="admin-field-card admin-lesson-col">
                    <label class="admin-field-label">Lektor</label>
                    <input v-model="item.instructor" type="text" class="admin-control" />
                  </div>
                  <div class="admin-field-card admin-lesson-col">
                    <label class="admin-field-label">Složka</label>
                    <select v-model="item.type" class="admin-control">
                      <option value="Soutěžní">Soutěžní</option>
                      <option value="Nesoutěžní">Nesoutěžní</option>
                    </select>
                  </div>
                </div>

                <div class="flex justify-end pt-2">
                  <button @click="removeLesson(idx, item.id)" class="admin-btn-danger">Odstranit lekci</button>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- 3. LEKTOŘI -->
        <section v-if="activeTab === 'instructors'" class="space-y-6">
          <div class="admin-section-header">
            <h2 class="admin-heading">LEKTOŘI</h2>
            <button @click="addInstructor" class="admin-btn-add">+ Přidat lektora</button>
          </div>

          <div class="space-y-3">
            <div
              v-for="(inst, idx) in form.instructors"
              :key="inst.id"
              :ref="(el) => setRowRef('instructor', inst.id, el)"
              style="margin-bottom: 0.625rem;"
              class="admin-accordion last:mb-0"
              :class="openInstructorId === inst.id ? 'admin-accordion--open' : 'admin-accordion--closed'"
            >
              <button
                type="button"
                @click="toggleAccordion('instructor', inst.id)"
                class="admin-accordion-trigger"
              >
                <div class="admin-row-summary">
                  <div style="margin-right: 1.25rem;" class="admin-avatar-sm my-1 shrink-0">
                    <img
                      v-if="inst.imagePreview"
                      :src="inst.imagePreview"
                      :alt="inst.name || 'Lektor'"
                      class="w-full h-full object-cover"
                    />
                    <Icon v-else name="mdi:account-outline" size="20" class="text-purple-600" />
                  </div>
                  <span style="margin-right: 1.25rem;" class="text-gray-900 my-1">
                    {{ inst.name || 'Nový lektor' }}
                  </span>
                  <span v-if="inst.nickname" class="admin-badge my-1 shrink-0">
                    {{ inst.nickname }}
                  </span>
                </div>

                <div class="admin-accordion-meta">
                  <span style="margin-right: 0.5rem;" class="hidden sm:inline">
                    {{ openInstructorId === inst.id ? 'Sbalit' : 'Upravit' }}
                  </span>
                  <Icon
                    name="mdi:chevron-down"
                    size="20"
                    class="text-purple-600 transition-transform duration-300"
                    :class="openInstructorId === inst.id ? 'rotate-180' : ''"
                  />
                </div>
              </button>

              <div v-if="openInstructorId === inst.id" class="admin-accordion-content">
                <div class="grid grid-cols-1 md:grid-cols-[auto_1fr_1fr] gap-6 items-start">
                  <div class="admin-field-card flex flex-col items-center gap-3">
                    <div class="admin-avatar-lg">
                      <img
                        v-if="inst.imagePreview"
                        :src="inst.imagePreview"
                        :alt="inst.name || 'Lektor'"
                        class="w-full h-full object-cover"
                      />
                      <Icon v-else name="mdi:account-outline" size="36" class="text-purple-500" />
                    </div>

                    <label class="admin-upload-btn">
                      Nahrát fotku
                      <input
                        type="file"
                        accept="image/*"
                        class="hidden"
                        @change="(e) => handlePhotoUpload(e, inst)"
                      />
                    </label>
                    <span v-if="inst.fileName" class="text-xs font-normal text-gray-500 max-w-[150px] truncate">
                      {{ inst.fileName }}
                    </span>
                  </div>

                  <div class="space-y-5">
                    <div class="admin-field-card">
                      <label class="admin-field-label">Jméno</label>
                      <input v-model="inst.name" type="text" class="admin-control" />
                    </div>
                    <div class="admin-field-card">
                      <label class="admin-field-label">Přezdívka</label>
                      <input v-model="inst.nickname" type="text" class="admin-control" />
                    </div>
                  </div>

                  <div class="admin-field-card">
                    <label class="admin-field-label">Představení</label>
                    <textarea v-model="inst.bio" rows="6" class="admin-control"></textarea>
                  </div>
                </div>

                <div class="flex justify-end pt-2">
                  <button @click="removeInstructor(idx, inst)" class="admin-btn-danger">Odstranit lektora</button>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- 4. KONTAKTY -->
        <section v-if="activeTab === 'contact'" class="space-y-6">
          <h2 class="admin-heading">KONTAKTY</h2>

          <div class="admin-panel space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div class="admin-field-card">
                <label class="admin-field-label">E-mail</label>
                <input v-model="form.contact.email" type="email" class="admin-control" />
              </div>
              <div class="admin-field-card">
                <label class="admin-field-label">Telefon</label>
                <input v-model="form.contact.phone" type="text" class="admin-control" />
              </div>
            </div>

            <div class="admin-field-card">
              <label class="admin-field-label">Zkušební lekce</label>
              <textarea v-model="form.contact.trialInfo" rows="3" class="admin-control"></textarea>
            </div>

            <div class="pt-5 border-t border-gray-200 space-y-5">
              <p class="admin-sub-heading">Místa tréninků</p>
              <div
                v-for="(loc, idx) in form.contact.locations"
                :key="idx"
                style="margin-bottom: 0.625rem;"
                class="admin-location-card last:mb-0"
              >
                <div class="admin-field-card">
                  <label class="admin-field-label">Název místa</label>
                  <input v-model="loc.title" type="text" class="admin-control" />
                </div>
                <div class="admin-field-card">
                  <label class="admin-field-label">Adresa</label>
                  <input v-model="loc.address" type="text" class="admin-control" />
                </div>
                <div class="admin-field-card">
                  <label class="admin-field-label">Odkaz na mapu</label>
                  <input v-model="loc.mapUrl" type="text" class="admin-control" />
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- 5. SOCIÁLNÍ SÍTĚ -->
        <section v-if="activeTab === 'socials'" class="space-y-6">
          <h2 class="admin-heading">SOCIÁLNÍ SÍTĚ</h2>

          <div class="admin-panel grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="admin-field-card">
              <label class="admin-field-label">Instagram</label>
              <input v-model="form.socials.instagram" type="url" class="admin-control" />
            </div>
            <div class="admin-field-card">
              <label class="admin-field-label">Facebook</label>
              <input v-model="form.socials.facebook" type="url" class="admin-control" />
            </div>
          </div>
        </section>

      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, nextTick, onBeforeUnmount } from 'vue'

const isAuthenticated = ref(true)
const pinInput = ref('')
const activeTab = ref('events')
const savedNotice = ref(false)
const scheduleDayFilter = ref('ALL')

const openEventId = ref(null)
const openLessonId = ref(null)
const openInstructorId = ref(null)

const rowRefs = ref({
  event: {},
  lesson: {},
  instructor: {}
})

const setRowRef = (type, id, el) => {
  if (el) {
    rowRefs.value[type][id] = el
  } else {
    delete rowRefs.value[type][id]
  }
}

const scrollToTopOfRow = async (type, id) => {
  await nextTick()
  const el = rowRefs.value[type]?.[id]
  if (el) {
    el.scrollIntoView({ behavior: 'smooth', block: 'nearest' })
  }
}

const toggleAccordion = async (type, id) => {
  if (type === 'event') {
    const nextId = openEventId.value === id ? null : id
    openEventId.value = nextId
    if (nextId !== null) await scrollToTopOfRow('event', nextId)
  } else if (type === 'lesson') {
    const nextId = openLessonId.value === id ? null : id
    openLessonId.value = nextId
    if (nextId !== null) await scrollToTopOfRow('lesson', nextId)
  } else if (type === 'instructor') {
    const nextId = openInstructorId.value === id ? null : id
    openInstructorId.value = nextId
    if (nextId !== null) await scrollToTopOfRow('instructor', nextId)
  }
}

const openAndFocus = async (type, id) => {
  if (type === 'lesson') {
    openLessonId.value = id
    await scrollToTopOfRow('lesson', id)
  }
}

const tabs = [
  { id: 'events', label: 'Akce' },
  { id: 'schedule', label: 'Rozvrh' },
  { id: 'instructors', label: 'Lektoři' },
  { id: 'contact', label: 'Kontakty' },
  { id: 'socials', label: 'Sociální sítě' }
]

const days = ['PO', 'ÚT', 'ST', 'ČT']
const allowedLocations = ['Amfora', 'DDM Hobby centrum']
const dayOrder = { PO: 1, ÚT: 2, ST: 3, ČT: 4 }

const form = ref({
  events: [
    {
      id: 1,
      title: 'Vánoční besídka A.DANCE',
      date: '2026-12-12',
      location: 'Amfora',
      description: 'Tradiční vánoční vystoupení všech složek.'
    },
    {
      id: 2,
      title: 'Jarní taneční soutěž',
      date: '2027-03-20',
      location: 'DDM Hobby centrum',
      description: 'Soutěžní vystoupení vybraných složek.'
    }
  ],
  schedule: [
    {
      id: 1,
      day: 'PO',
      location: 'Amfora',
      start: '15:45',
      end: '16:45',
      title: 'Moderní tanec a základy baletu',
      age: '7–12 let',
      instructor: 'Kačka',
      type: 'Nesoutěžní'
    }
  ],
  instructors: [
    {
      id: 1,
      name: 'Kateřina Nováková',
      nickname: 'Kačka',
      bio: 'Tanci se věnuji od malička. Hlavním stylem je street dance a hip hop.',
      imagePreview: '',
      fileName: ''
    }
  ],
  contact: {
    email: 'vasendova@hc4.cz',
    phone: '+420 604 342 281',
    trialInfo: 'První zkušební lekce je zdarma. Je však potřeba se na ni předem domluvit prostřednictvím e-mailu nebo telefonu.',
    locations: [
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
  },
  socials: {
    instagram: 'https://www.instagram.com/',
    facebook: 'https://www.facebook.com/'
  }
})

const lessonsForDay = (day) =>
  form.value.schedule.filter((item) => item.day === day)

const filteredOverviewLessons = computed(() => {
  const list = scheduleDayFilter.value === 'ALL'
    ? [...form.value.schedule]
    : form.value.schedule.filter((item) => item.day === scheduleDayFilter.value)

  return list.sort((a, b) => {
    const dayDiff = (dayOrder[a.day] || 99) - (dayOrder[b.day] || 99)
    if (dayDiff !== 0) return dayDiff
    return (a.start || '').localeCompare(b.start || '')
  })
})

const handlePhotoUpload = (event, instructor) => {
  const file = event.target.files?.[0]
  if (!file) return
  if (instructor.imagePreview) {
    URL.revokeObjectURL(instructor.imagePreview)
  }
  instructor.imagePreview = URL.createObjectURL(file)
  instructor.fileName = file.name
}

onBeforeUnmount(() => {
  form.value.instructors.forEach((inst) => {
    if (inst.imagePreview) URL.revokeObjectURL(inst.imagePreview)
  })
})

const addEvent = async () => {
  const newItem = {
    id: Date.now(),
    title: '',
    date: '',
    location: 'Amfora',
    description: ''
  }
  form.value.events.unshift(newItem)
  openEventId.value = newItem.id
  await scrollToTopOfRow('event', newItem.id)
}

const removeEvent = (idx, id) => {
  form.value.events.splice(idx, 1)
  if (openEventId.value === id) openEventId.value = null
}

const addLesson = async () => {
  const newItem = {
    id: Date.now(),
    day: 'PO',
    location: 'Amfora',
    start: '16:00',
    end: '17:00',
    title: '',
    age: '',
    instructor: '',
    type: 'Nesoutěžní'
  }
  form.value.schedule.unshift(newItem)
  openLessonId.value = newItem.id
  await scrollToTopOfRow('lesson', newItem.id)
}

const removeLesson = (idx, id) => {
  form.value.schedule.splice(idx, 1)
  if (openLessonId.value === id) openLessonId.value = null
}

const addInstructor = async () => {
  const newItem = {
    id: Date.now(),
    name: '',
    nickname: '',
    bio: '',
    imagePreview: '',
    fileName: ''
  }
  form.value.instructors.unshift(newItem)
  openInstructorId.value = newItem.id
  await scrollToTopOfRow('instructor', newItem.id)
}

const removeInstructor = (idx, inst) => {
  if (inst.imagePreview) URL.revokeObjectURL(inst.imagePreview)
  form.value.instructors.splice(idx, 1)
  if (openInstructorId.value === inst.id) openInstructorId.value = null
}

const triggerSaveNotice = () => {
  savedNotice.value = true
  setTimeout(() => {
    savedNotice.value = false
  }, 2200)
}
</script>

<style scoped>
/* Stránka a hlavní kontejner */
.admin-page {
  @apply min-h-screen w-full bg-white text-gray-900 font-sans font-light;
}

.admin-container {
  @apply w-full max-w-6xl mx-auto pt-8 md:pt-12 pb-28 px-4 sm:px-6;
}

.admin-header {
  @apply mb-12 flex items-center justify-center;
}

.admin-title {
  @apply text-4xl md:text-5xl font-medium tracking-widest text-purple-600 text-center;
}

.admin-heading {
  @apply text-xl font-light tracking-[0.2em] text-gray-900 uppercase;
}

.admin-sub-heading {
  @apply text-xs uppercase tracking-[0.2em] text-purple-600 font-medium;
}

.admin-section-header {
  @apply flex flex-wrap justify-between items-center gap-4;
}

/* Přihlášení */
.admin-login-box {
  @apply max-w-sm mx-auto mt-12 rounded-3xl border border-purple-200 bg-white p-8 flex flex-col items-center shadow-sm;
}

.admin-login-subtitle {
  @apply text-xs uppercase tracking-[0.2em] text-gray-500 mb-6 text-center;
}

.admin-save-notice {
  @apply text-[11px] tracking-widest uppercase text-purple-600 font-medium;
}

/* Lišta záložek */
.admin-tabs-bar {
  @apply flex justify-center lg:justify-start items-center py-2;
}

.admin-tab-btn {
  @apply px-5 py-2.5 my-1 rounded-full text-xs tracking-widest uppercase transition-all duration-300 cursor-pointer;
}

.admin-tab-btn--active {
  @apply bg-purple-600 text-white font-medium shadow-sm;
}

.admin-tab-btn--idle {
  @apply bg-gray-100 text-gray-700 hover:bg-purple-50 hover:text-purple-700;
}

/* Akordeon položky */
.admin-accordion {
  @apply rounded-3xl border bg-white shadow-sm transition-colors duration-200 scroll-mt-24 md:scroll-mt-28;
}

.admin-accordion--open {
  @apply border-purple-400 ring-2 ring-purple-100;
}

.admin-accordion--closed {
  @apply border-gray-200;
}

.admin-accordion-trigger {
  @apply w-full flex items-center justify-between px-6 py-4 text-left cursor-pointer hover:bg-purple-50/50 transition-colors rounded-3xl;
}

.admin-accordion-content {
  @apply p-6 md:p-8 border-t border-gray-100 space-y-6;
}

.admin-accordion-meta {
  @apply flex items-center shrink-0 ml-4 text-sm font-normal text-purple-700;
}

.admin-row-summary {
  @apply flex flex-wrap items-center min-w-0 text-sm font-normal text-gray-800;
}

/* Panely a pole */
.admin-panel {
  @apply rounded-3xl border border-gray-200 bg-white p-6 md:p-8 shadow-sm transition-colors duration-300 hover:border-purple-300;
}

.admin-field-card {
  @apply rounded-2xl border border-purple-100 bg-purple-50/35 p-4;
}

.admin-field-label {
  @apply block text-xs uppercase tracking-widest text-purple-800 font-normal mb-2;
}

.admin-control {
  @apply w-full rounded-2xl bg-white border border-purple-200 px-4 py-3 text-sm text-gray-900 font-normal focus:outline-none focus:border-purple-600 focus:ring-2 focus:ring-purple-200 transition-all;
}

.admin-location-card {
  @apply grid grid-cols-1 md:grid-cols-3 gap-6 rounded-2xl border border-purple-100 bg-purple-50/30 p-5;
}

/* Přehled rozvrhu */
.admin-schedule-overview {
  @apply rounded-3xl border border-purple-200 bg-purple-50/60 p-6 shadow-sm space-y-5;
}

.admin-filter-pill {
  @apply px-4 py-1.5 my-1 rounded-full text-xs tracking-widest uppercase transition-colors cursor-pointer;
}

.admin-filter-pill--active {
  @apply bg-purple-600 text-white font-medium;
}

.admin-filter-pill--idle {
  @apply bg-white text-gray-700 hover:bg-purple-100 hover:text-purple-800;
}

.admin-schedule-row {
  @apply w-full py-4 px-5 rounded-2xl border border-purple-200/80 bg-white/90 hover:bg-white hover:border-purple-300 flex flex-wrap items-center justify-between text-left text-sm font-normal text-gray-800 transition-colors cursor-pointer;
}

.admin-empty-state {
  @apply text-sm text-gray-500 py-4 text-center;
}

/* Štítky a avatary */
.admin-badge {
  @apply px-3.5 py-1 rounded-full bg-purple-100 text-purple-800;
}

.admin-avatar-sm {
  @apply w-10 h-10 rounded-full overflow-hidden border border-purple-300 bg-purple-50 flex items-center justify-center;
}

.admin-avatar-lg {
  @apply w-24 h-24 rounded-full overflow-hidden border-2 border-purple-300 bg-white flex items-center justify-center;
}

/* Tlačítka */
.admin-btn-primary {
  @apply px-6 py-2.5 rounded-full border border-purple-600 bg-purple-600 text-white text-xs tracking-widest uppercase hover:bg-purple-700 transition-all duration-300 flex items-center cursor-pointer;
}

.admin-btn-secondary {
  @apply px-4 py-2.5 rounded-full border border-purple-200 bg-purple-50/70 text-purple-800 hover:bg-purple-100 hover:border-purple-300 text-xs tracking-widest uppercase transition-colors flex items-center cursor-pointer;
}

.admin-btn-add {
  @apply px-4 py-2 rounded-full border border-purple-300 bg-purple-50 text-xs tracking-widest uppercase text-purple-800 hover:bg-purple-100 transition-colors cursor-pointer;
}

.admin-upload-btn {
  @apply px-4 py-1.5 rounded-full border border-purple-300 bg-white text-xs tracking-wider text-purple-800 hover:bg-purple-100 transition-colors cursor-pointer;
}

.admin-btn-danger {
  @apply px-4 py-2 rounded-full border border-red-300 bg-red-600 text-white text-xs font-medium tracking-widest uppercase hover:bg-red-700 transition-colors cursor-pointer;
}

.admin-lesson-row {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin-bottom: 1rem;
}

.admin-lesson-col {
  flex: 1 1 200px;
  min-width: 180px;
}
</style>