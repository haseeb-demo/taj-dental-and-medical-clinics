<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  if (!rawData.value || typeof rawData.value !== 'object') return null
  return rawData.value as Record<string, any>
})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Taj Dental and Medical Clinics')
const category = computed(() => cleanString(b.value?.category) || 'Medical Clinic')
const addressStr = computed(() => cleanString(b.value?.address) || 'Rohail shopping center, Street Number 21, Azam Basti, Karachi, Pakistan')
const phoneStr = computed(() => cleanString(b.value?.phone) || '+92 334 2911355')
const reviewCount = computed(() => Number(b.value?.review_count) || 2)
const reviewRating = computed(() => Number(b.value?.review_rating) || 5)
const thumbnail = computed(() => cleanString(b.value?.thumbnail) || '')
const images = computed(() => safeArray(b.value?.images))
const reviews = computed(() => safeArray(b.value?.user_reviews))
const openHours = computed(() => (b.value?.open_hours && typeof b.value.open_hours === 'object' ? b.value.open_hours : {}))

const metaTitle = computed(() => `${businessTitle.value} | ${category.value} in Karachi`)
const metaDesc = computed(() => `Professional medical and dental care services at ${businessTitle.value} located in Azam Basti, Karachi. Rated ${reviewRating.value}/5 stars. Contact us today.`)

useSeoMeta({
  title: metaTitle.value,
  description: metaDesc.value,
  ogTitle: metaTitle.value,
  ogDescription: metaDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle.value,
  twitterDescription: metaDesc.value
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineWebPage({
    name: metaTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    name: businessTitle.value,
    image: thumbnail.value || undefined,
    telephone: phoneStr.value,
    address: {
      streetAddress: 'Rohail shopping center, Street Number 21, Azam Basti',
      addressLocality: 'Karachi',
      addressCountry: 'PK'
    },
    geo: {
      latitude: 24.8446022,
      longitude: 67.0720407
    },
    priceRange: '$$',
    openingHoursSpecification: [
      {
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '11:00',
        closes: '23:00'
      }
    ],
    aggregateRating: {
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  })
])

const mobileMenuOpen = ref(false)
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleContactSubmit() {
  formError.value = ''
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }
  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name) {
    formError.value = 'Please enter your name.'
    return
  }
  if (!email || !email.includes('@')) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (!message) {
    formError.value = 'Please enter your message.'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone) || 'N/A'}\n\nMessage:\n${message}`)
  const recipient = 'clinic@example.com' // Fallback or direct mailto if no email in data

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const todayName = ref('')
const currentDayHours = ref('11 AM–11 PM')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayName.value = days[d.getDay()]
  if (openHours.value && openHours.value[todayName.value]) {
    const hrs = openHours.value[todayName.value]
    if (Array.isArray(hrs) && hrs[0]) {
      currentDayHours.value = hrs[0]
    }
  }
})
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-teal-500 selection:text-white" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdf4; --brand-ink: #115e59;">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-bold text-lg sm:text-xl tracking-tight text-zinc-900 flex items-center gap-2">
          <span class="size-9 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center">
            <UIcon name="i-lucide-stethoscope" class="size-5" />
          </span>
          <span class="truncate max-w-xs sm:max-w-md">{{ businessTitle }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#highlights" class="hover:text-zinc-900 transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-zinc-900 transition-colors">Location</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${phoneStr}`" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-900 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phoneStr }}</span>
          </a>
          <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2 rounded-xl transition-all shadow-xs">
            Book Appointment
          </UButton>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-zinc-100 px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Services</a>
        <a href="#highlights" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Highlights</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Location</a>
        <a href="#contact" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-2 flex flex-col gap-3">
          <a :href="`tel:${phoneStr}`" class="flex items-center gap-2 text-base font-semibold text-zinc-900">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            <span>{{ phoneStr }}</span>
          </a>
          <UButton to="#contact" color="neutral" variant="solid" block class="bg-(--brand) text-white font-medium py-3 rounded-xl">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-gradient-to-b from-zinc-50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-semibold">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Trusted {{ category }} in Karachi</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-zinc-900 text-balance">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl text-pretty">
                Providing quality medical and dental care services for patients in Azam Basti and surrounding areas of Karachi. Dedicated to your health and wellness.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6 py-3.5 rounded-xl shadow-sm text-base">
                  Book an Appointment
                </UButton>
                <UButton to="#services" color="neutral" variant="outline" class="border-zinc-300 text-zinc-800 hover:bg-zinc-50 font-semibold px-6 py-3.5 rounded-xl text-base">
                  View Services
                </UButton>
              </div>

              <div class="flex items-center gap-6 pt-4 border-t border-zinc-200/80 text-sm text-zinc-600">
                <div class="flex items-center gap-1.5">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="font-bold text-zinc-900">{{ reviewRating }}.0</span>
                  <span class="text-zinc-500">({{ reviewCount }} reviews)</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>Azam Basti, Karachi</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden shadow-xl border border-zinc-200 bg-zinc-100 aspect-4/3">
                <img 
                  v-if="thumbnail" 
                  :src="thumbnail" 
                  :alt="businessTitle" 
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-zinc-400 bg-zinc-50">
                  <UIcon name="i-lucide-hospital" class="size-16 mb-2 text-(--brand)" />
                  <span class="text-sm font-medium text-zinc-600">{{ businessTitle }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="highlights" class="py-12 bg-white border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand)">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wider text-zinc-500">Rating</p>
                <p class="text-xl font-bold text-zinc-900 mt-0.5">{{ reviewRating }} / 5.0</p>
                <p class="text-xs text-zinc-500 mt-1">Based on {{ reviewCount }} verified reviews</p>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand)">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wider text-zinc-500">Today's Hours</p>
                <p class="text-xl font-bold text-zinc-900 mt-0.5">{{ currentDayHours }}</p>
                <p class="text-xs text-zinc-500 mt-1">Open 7 days a week</p>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand)">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wider text-zinc-500">Location</p>
                <p class="text-xl font-bold text-zinc-900 mt-0.5">Karachi</p>
                <p class="text-xs text-zinc-500 mt-1">Azam Basti</p>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand)">
                <UIcon name="i-lucide-phone-call" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wider text-zinc-500">Contact</p>
                <p class="text-lg font-bold text-zinc-900 mt-0.5 truncate max-w-[160px]">{{ phoneStr }}</p>
                <p class="text-xs text-zinc-500 mt-1">Direct support line</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Dedicated Medical & Dental Healthcare in Karachi
              </h2>
              <p class="text-zinc-600 text-lg leading-relaxed">
                Taj Dental and Medical Clinics provides reliable healthcare services to the community of Azam Basti and surrounding areas in Karachi, Pakistan. Our practice focuses on patient well-being, offering professional medical and dental treatments in a caring and accessible environment.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium">Comprehensive dental and medical consultations</span>
                </div>
                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium">Convenient daily schedule from 11 AM to 11 PM</span>
                </div>
                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium">Accessible location at Rohail Shopping Center, Azam Basti</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="rounded-2xl overflow-hidden shadow-md aspect-4/3 bg-zinc-100">
                  <img v-if="images?.[0]?.image" :src="images[0].image" alt="Clinic view" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                  <div v-else class="w-full h-full flex items-center justify-center bg-zinc-100 text-zinc-400">
                    <UIcon name="i-lucide-image" class="size-8" />
                  </div>
                </div>
                <div class="p-6 rounded-2xl bg-(--brand-soft) text-(--brand-ink) space-y-2">
                  <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand)" />
                  <h3 class="font-bold text-lg text-zinc-900">Patient-Centric Care</h3>
                  <p class="text-sm text-zinc-600">Committed to maintaining high standards of clinical care and patient comfort.</p>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="p-6 rounded-2xl bg-zinc-900 text-white space-y-2">
                  <UIcon name="i-lucide-clock" class="size-8 text-teal-400" />
                  <h3 class="font-bold text-lg text-white">Extended Hours</h3>
                  <p class="text-sm text-zinc-300">Open late daily until 11 PM to fit your busy schedule.</p>
                </div>
                <div class="rounded-2xl overflow-hidden shadow-md aspect-4/3 bg-zinc-100">
                  <img v-if="images?.[1]?.image" :src="images[1].image" alt="Clinic interior" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                  <div v-else class="w-full h-full flex items-center justify-center bg-zinc-100 text-zinc-400">
                    <UIcon name="i-lucide-image" class="size-8" />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Our Medical & Dental Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Professional Healthcare Solutions
            </h2>
            <p class="text-zinc-600 text-lg">
              We offer comprehensive dental and general medical services designed to meet your family's healthcare needs.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Dental Care Services</h3>
              <p class="text-zinc-600 leading-relaxed">
                Complete dental consultations and treatments to maintain your oral health, prevent dental issues, and ensure a bright, healthy smile.
              </p>
              <ul class="space-y-2 text-sm text-zinc-600 pt-2">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand)" />
                  <span>Routine checkups and diagnostics</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand)" />
                  <span>Preventative care and cleaning</span>
                </li>
              </ul>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Medical Clinic Consultation</h3>
              <p class="text-zinc-600 leading-relaxed">
                General medical consultations, health checkups, and professional diagnoses for acute and routine health conditions.
              </p>
              <ul class="space-y-2 text-sm text-zinc-600 pt-2">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand)" />
                  <span>General practitioner consultations</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand)" />
                  <span>Health assessments and advice</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="images.length > 0" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Clinic Gallery
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Inside Our Facility
            </h2>
            <p class="text-zinc-600 text-lg">
              Take a look at our clean and welcoming medical and dental clinic in Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-2 gap-6 max-w-4xl mx-auto">
            <div v-for="(img, idx) in images" :key="idx" class="rounded-2xl overflow-hidden shadow-md aspect-16/9 bg-zinc-100 border border-zinc-200">
              <img :src="img.image" :alt="img.title || 'Clinic photo'" class="w-full h-full object-cover hover:scale-105 transition-transform duration-300" loading="lazy" referrerpolicy="no-referrer" />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Why Patients Choose Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Commitment to Excellence
            </h2>
            <p class="text-zinc-600 text-lg">
              Patients consistently highlight our accessible location, convenient operating hours, and dedicated service.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Convenient Daily Hours</h3>
              <p class="text-zinc-600 leading-relaxed">
                Open every day of the week from 11:00 AM to 11:00 PM, making it easy to schedule your visit around your daily routine.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Accessible Location</h3>
              <p class="text-zinc-600 leading-relaxed">
                Centrally located at Rohail Shopping Center in Azam Basti, Karachi, ensuring easy access for local residents.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Highly Rated</h3>
              <p class="text-zinc-600 leading-relaxed">
                Proudly maintaining a 5.0-star rating based on patient reviews highlighting our consistent care and service.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-500" />
              </div>
              <span class="font-bold text-xl text-zinc-900">{{ reviewRating }}.0 / 5.0</span>
              <span class="text-zinc-500">({{ reviewCount }} total reviews)</span>
            </div>
          </div>

          <div v-if="reviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div v-for="(rev, idx) in reviews" :key="idx" class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200/80 flex flex-col justify-between space-y-4">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name || 'Reviewer'" class="size-10 rounded-full object-cover" referrerpolicy="no-referrer" />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center">
                      {{ (rev.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-zinc-900">{{ rev.Name || 'Anonymous Patient' }}</h3>
                      <p class="text-xs text-zinc-500">{{ rev.When || 'Verified patient' }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                </div>
                <p class="text-zinc-700 italic">
                  "{{ rev.Description || rev.text_original || 'Patient provided a 5-star rating with no additional written review.' }}"
                </p>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-zinc-500">
            <p>Rated 5.0 stars by our patients on Google Maps.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Operating Schedule
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Opening Hours
              </h2>
              <p class="text-zinc-600 text-lg">
                We are open 7 days a week to accommodate your healthcare needs whenever you require assistance.
              </p>
              <div class="flex items-center gap-3 pt-2">
                <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3 rounded-xl">
                  Schedule Visit
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-2xl border border-zinc-200/80 shadow-xs overflow-hidden divide-y divide-zinc-100">
                <div v-for="(hours, day) in openHours" :key="day" class="px-6 py-4 flex items-center justify-between" :class="{ 'bg-(--brand-soft)/40 font-semibold': day === todayName }">
                  <span class="text-zinc-900 flex items-center gap-2">
                    <span v-if="day === todayName" class="size-2 rounded-full bg-(--brand)"></span>
                    {{ day }}
                    <span v-if="day === todayName" class="text-xs text-(--brand) font-bold px-2 py-0.5 rounded-full bg-(--brand-soft) ml-2">Today</span>
                  </span>
                  <span class="text-zinc-600">{{ Array.isArray(hours) ? hours.join(', ') : hours }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Our Location
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Visit Our Clinic
            </h2>
            <p class="text-zinc-600 text-lg">
              {{ addressStr }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-zinc-50 p-8 rounded-2xl border border-zinc-200/80">
              <div class="space-y-4">
                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-zinc-900">Address</h3>
                    <p class="text-sm text-zinc-600 mt-1">{{ addressStr }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-zinc-900">Phone Number</h3>
                    <a :href="`tel:${phoneStr}`" class="text-sm text-(--brand) hover:underline mt-1 block">{{ phoneStr }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-zinc-900">Hours</h3>
                    <p class="text-sm text-zinc-600 mt-1">Monday – Sunday: 11:00 AM – 11:00 PM</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  href="https://www.google.com/maps/place/Taj+Dental+and+Medical+clinics/data=!4m7!3m6!1s0x3eb33f91db9d0681:0x9df350c23a1c28ea!8m2!3d24.8446022!4d67.0720407!16s%2Fg%2F11h7v01dmk!19sChIJgQad25E_sz4R6igcOsJQ850?authuser=0&hl=en" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 px-4 rounded-xl transition-all shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[400px] rounded-2xl overflow-hidden border border-zinc-200 shadow-sm">
              <iframe 
                src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3620.2526279930777!2d67.0720407!3d24.8446022!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3eb33f91db9d0681%3A0x9df350c23a1c28ea!2sTaj%20Dental%20and%20Medical%20clinics!5e0!3m2!1sen!2s!4v1700000000000!5m2!1sen!2s" 
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Taj Dental and Medical Clinics Location Map"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Contact Us Today
            </h2>
            <p class="text-zinc-600 text-lg">
              Have questions or want to schedule an appointment? Reach out to us directly or send a message using the form below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Contact Information</h3>
                
                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-semibold uppercase tracking-wider text-zinc-500">Phone</p>
                      <a :href="`tel:${phoneStr}`" class="text-zinc-900 font-semibold hover:text-(--brand) transition-colors mt-0.5 block">{{ phoneStr }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-semibold uppercase tracking-wider text-zinc-500">Address</p>
                      <p class="text-zinc-900 font-medium mt-0.5">{{ addressStr }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                      <UIcon name="i-lucide-clock" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-semibold uppercase tracking-wider text-zinc-500">Working Hours</p>
                      <p class="text-zinc-900 font-medium mt-0.5">Mon – Sun: 11:00 AM – 11:00 PM</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-zinc-200/80 shadow-xs">
              <h3 class="text-xl font-bold text-zinc-900 mb-6">Send Us a Message</h3>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div v-if="formError" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" role="alert">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-(--brand-soft) text-(--brand-ink) text-sm font-medium" aria-live="polite">
                  Your email app should have opened with your message ready. If it did not, contact us directly at <a :href="`tel:${phoneStr}`" class="underline font-bold">{{ phoneStr }}</a>.
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-zinc-700">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-name"
                      type="text" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="John Doe" 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-zinc-900 placeholder:text-zinc-400"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-zinc-700">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-email"
                      type="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="john@example.com" 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-zinc-900 placeholder:text-zinc-400"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-zinc-700">Phone Number (Optional)</label>
                  <input 
                    id="contact-phone"
                    type="tel" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..." 
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-zinc-900 placeholder:text-zinc-400"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-zinc-700">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="contact-message"
                    v-model="contactForm.message" 
                    required 
                    maxlength="2000"
                    rows="4" 
                    placeholder="How can we help you?" 
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-zinc-900 placeholder:text-zinc-400"
                  ></textarea>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-hp">Website</label>
                  <input id="website-hp" type="text" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3.5 px-6 rounded-xl transition-all shadow-xs cursor-pointer min-h-[44px]"
                  >
                    Send Message via Email App
                  </button>
                  <p class="text-xs text-zinc-500 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-300 pt-16 pb-12 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8">
          <div class="md:col-span-6 space-y-4">
            <div class="flex items-center gap-2 text-white font-bold text-xl">
              <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-4" />
              </span>
              <span>{{ businessTitle }}</span>
            </div>
            <p class="text-zinc-400 max-w-sm text-sm">
              Professional medical and dental clinic serving Karachi with quality healthcare services.
            </p>
          </div>

          <div class="md:col-span-3 space-y-3">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-3">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2 text-sm text-zinc-400">
              <li>{{ addressStr }}</li>
              <li><a :href="`tel:${phoneStr}`" class="text-white hover:underline">{{ phoneStr }}</a></li>
              <li>Open Daily: 11 AM – 11 PM</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p class="mt-2 sm:mt-0">Medical & Dental Clinic in Karachi, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a 
        :href="`tel:${phoneStr}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 bg-zinc-100 hover:bg-zinc-200 text-zinc-900 font-semibold py-3 px-4 rounded-xl text-sm transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <UButton 
        to="#contact" 
        color="neutral" 
        variant="solid" 
        class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 px-4 rounded-xl text-sm justify-center shadow-xs"
      >
        Book Visit
      </UButton>
    </div>
  </div>
</template>
