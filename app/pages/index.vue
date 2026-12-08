<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { useFetch, useSeoMeta, useHead, useSchemaOrg, defineWebPage, defineWebSite, defineLocalBusiness } from '#imports'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const staticData = {
  "longitude": 67.1249424,
  "input_id": "27cb061f-77e0-4bf2-a14a-b2e3f23b76ae",
  "link": "https://www.google.com/maps/place/Dental+Implant+Clinic/data=!4m7!3m6!1s0x3eb33bf7a7c8db35:0xdcc752664d74c442!8m2!3d24.8221639!4d67.1249424!16s%2Fg%2F11rpdcrlvv!19sChIJNdvIp_c7sz4RQsR0TWZSx9w?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "15908774808049206338",
  "title": "Dental Implant Clinic",
  "categories": ["Dental clinic"],
  "category": "Dental clinic",
  "address": "B-7, Area 36-C, Korangi-5, near Adnan Medical Store, Nasir Colony Sector 32 E Korangi, Karachi, 74900, Pakistan",
  "open_hours": {
    "Friday": ["11 AM–11 PM"],
    "Monday": ["11 AM–11 PM"],
    "Saturday": ["11 AM–11 PM"],
    "Sunday": ["11 AM–5 PM"],
    "Thursday": ["11 AM–11 PM"],
    "Tuesday": ["11 AM–11 PM"],
    "Wednesday": ["11 AM–11 PM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 333 2181153",
  "plus_code": "R4CF+VX Korangi, Karachi, Pakistan",
  "review_count": 0,
  "review_rating": 0,
  "reviews_per_rating": { "1": 0, "2": 0, "3": 0, "4": 0, "5": 0 },
  "latitude": 24.8221639,
  "longtitude": 67.1249424,
  "status": "",
  "description": "Professional dental care and modern dental implant services located in Korangi, Karachi.",
  "reviews_link": "",
  "thumbnail": "",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33bf7a7c8db35:0xdcc752664d74c442",
  "street_view_url": "",
  "place_id": "ChIJNdvIp_c7sz4RQsR0TWZSx9w",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": { "link": "", "source": "" },
  "owner": { "id": "", "name": "Dental Implant Clinic (Owner)", "link": "" },
  "complete_address": {
    "borough": "Nasir Colony Sector 32 E Korangi",
    "street": "B-7, Area 36-C, Korangi-5, near Adnan Medical Store",
    "city": "Karachi",
    "postal_code": "74900",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => (rawData.value && typeof rawData.value === 'object' ? rawData.value : staticData))

const title = computed(() => String(b.value?.title || 'Dental Implant Clinic'))
const category = computed(() => String(b.value?.category || 'Dental clinic'))
const city = computed(() => String(b.value?.complete_address?.city || 'Karachi'))
const phone = computed(() => String(b.value?.phone || '+92 333 2181153'))
const address = computed(() => String(b.value?.address || 'B-7, Area 36-C, Korangi-5, Karachi'))
const description = computed(() => String(b.value?.description || 'Professional dental care and specialized dental treatments in Karachi.'))

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: description.value,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value}`,
  twitterDescription: description.value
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineWebPage({
    name: title.value
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    name: title.value,
    image: String(b.value?.thumbnail || ''),
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: String(b.value?.complete_address?.street || address.value),
      addressLocality: city.value,
      postalCode: String(b.value?.complete_address?.postal_code || '74900'),
      addressCountry: String(b.value?.complete_address?.country || 'PK')
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: Number(b.value?.latitude || 24.8221639),
      longitude: Number(b.value?.longitude || b.value?.longtitude || 67.1249424)
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '11:00',
        closes: '23:00'
      }
    ]
  })
])

const mobileMenuOpen = ref(false)
const currentDay = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = String(b.value?.timezone || 'Asia/Karachi')
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDay.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDay.value = days[new Date().getDay()]
  }
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  if (formWebsite.value) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const phoneVal = formPhone.value.trim()
  const msg = formMessage.value.trim()

  if (!name || !email || !msg) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill out all required fields.'
    return
  }

  if (email.length > 254 || !email.includes('@')) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMsg.value = ''

  const recipient = String(b.value?.emails?.[0] || 'info@dentalimplantclinic.example')
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${msg}`
  )

  setTimeout(() => {
    formStatus.value = 'success'
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  }, 300)
}

const brandStyles = {
  '--brand': '#0284c7',
  '--brand-dark': '#0369a1',
  '--brand-soft': '#e0f2fe',
  '--brand-ink': '#0369a1'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-sky-100 selection:text-sky-900" :style="brandStyles">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) font-bold text-xl transition-transform group-hover:scale-105">
            D
          </div>
          <div>
            <span class="block font-semibold text-lg tracking-tight text-zinc-900 leading-tight">
              {{ title }}
            </span>
            <span class="block text-xs text-zinc-500 font-medium">
              {{ category }} • {{ city }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand-ink) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a 
            :href="phone ? `tel:${phone}` : '#contact'"
            class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-all shadow-sm shadow-sky-500/20"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            {{ phone || 'Contact Us' }}
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-sky-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block px-3 py-2 rounded-lg text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-lg text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#hours"
          class="block px-3 py-2 rounded-lg text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#location"
          class="block px-3 py-2 rounded-lg text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a
          href="#faq"
          class="block px-3 py-2 rounded-lg text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="mobileMenuOpen = false"
        >
          FAQ
        </a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-lg text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-2">
          <a
            :href="phone ? `tel:${phone}` : '#contact'"
            class="w-full flex items-center justify-center px-4 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm shadow-sm"
            @click="mobileMenuOpen = false"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            {{ phone || 'Contact Us' }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 lg:pt-24 lg:pb-32 overflow-hidden bg-gradient-to-b from-sky-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                Professional {{ category }}
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ title }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                {{ description }}
              </p>
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a
                  href="#contact"
                  class="w-full sm:w-auto inline-flex items-center justify-center px-6.5 py-3.5 rounded-xl bg-(--brand) text-white font-semibold shadow-lg shadow-sky-500/25 hover:bg-(--brand-dark) transition-all text-base"
                >
                  Book Appointment
                  <UIcon name="i-lucide-arrow-right" class="size-4 ml-2" />
                </a>
                <a
                  v-if="phone"
                  :href="`tel:${phone}`"
                  class="w-full sm:w-auto inline-flex items-center justify-center px-6.5 py-3.5 rounded-xl border border-zinc-200 bg-white text-zinc-800 font-semibold hover:bg-zinc-50 transition-all text-base"
                >
                  <UIcon name="i-lucide-phone-call" class="size-4 mr-2 text-zinc-500" />
                  Call {{ phone }}
                </a>
              </div>
              <div class="pt-6 border-t border-zinc-200/60 flex flex-wrap items-center justify-center lg:justify-start gap-6 text-sm text-zinc-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink)" />
                  <span>{{ city }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand-ink)" />
                  <span>Open Daily 11:00 AM onwards</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-r from-sky-400 to-cyan-400 rounded-3xl opacity-10 blur-2xl"></div>
                <div class="relative rounded-3xl bg-white p-8 border border-zinc-200 shadow-xl space-y-6">
                  <div class="flex items-center justify-between">
                    <span class="text-xs font-bold uppercase tracking-wider text-zinc-400">Quick Overview</span>
                    <UBadge variant="subtle" color="primary" class="font-medium">Active Practice</UBadge>
                  </div>
                  <div class="space-y-4">
                    <div class="flex items-start gap-4">
                      <div class="p-2.5 rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                        <UIcon name="i-lucide-stethoscope" class="size-6" />
                      </div>
                      <div>
                        <h2 class="font-semibold text-zinc-900">Specialized Care</h2>
                        <p class="text-sm text-zinc-500 mt-0.5">Dedicated dental implant and clinical procedures.</p>
                      </div>
                    </div>
                    <div class="flex items-start gap-4">
                      <div class="p-2.5 rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                        <UIcon name="i-lucide-map-pin" class="size-6" />
                      </div>
                      <div>
                        <h2 class="font-semibold text-zinc-900">Convenient Location</h2>
                        <p class="text-sm text-zinc-500 mt-0.5">{{ address }}</p>
                      </div>
                    </div>
                    <div class="flex items-start gap-4">
                      <div class="p-2.5 rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                        <UIcon name="i-lucide-phone" class="size-6" />
                      </div>
                      <div>
                        <h2 class="font-semibold text-zinc-900">Direct Contact</h2>
                        <p class="text-sm text-zinc-500 mt-0.5">{{ phone }}</p>
                      </div>
                    </div>
                  </div>
                  <div class="pt-4 border-t border-zinc-100 text-center">
                    <a href="#hours" class="text-xs font-semibold text-(--brand-ink) hover:underline inline-flex items-center gap-1">
                      View complete weekly schedule
                      <UIcon name="i-lucide-chevron-right" class="size-3" />
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-100 bg-zinc-50/55 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4">
              <div class="text-sm font-medium text-zinc-500">Primary Specialization</div>
              <div class="mt-1 font-semibold text-zinc-900">{{ category }}</div>
            </div>
            <div class="p-4">
              <div class="text-sm font-medium text-zinc-500">City Region</div>
              <div class="mt-1 font-semibold text-zinc-900">{{ city }}</div>
            </div>
            <div class="p-4">
              <div class="text-sm font-medium text-zinc-500">Availability</div>
              <div class="mt-1 font-semibold text-zinc-900">Monday – Sunday</div>
            </div>
            <div class="p-4">
              <div class="text-sm font-medium text-zinc-500">Direct Line</div>
              <div class="mt-1 font-semibold text-zinc-900">{{ phone }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-zinc-100 text-zinc-700 text-xs font-semibold tracking-wide uppercase">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to expert dental care and oral health in {{ city }}.
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                {{ description }} We focus on delivering dependable treatments, patient comfort, and reliable clinical services tailored to your needs.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-zinc-700 font-medium">Professional clinical environment</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-zinc-700 font-medium">Convenient daily operational hours</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-zinc-700 font-medium">Direct phone consultation and bookings</span>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="rounded-3xl bg-zinc-100 p-8 sm:p-12 border border-zinc-200/80 space-y-6">
                <div class="flex items-center gap-3 text-(--brand-ink)">
                  <UIcon name="i-lucide-award" class="size-8" />
                  <h3 class="text-xl font-bold text-zinc-900">Patient-Centered Practice</h3>
                </div>
                <p class="text-zinc-600 leading-relaxed">
                  Located conveniently in {{ b?.complete_address?.borough || city }}, our practice is structured around providing accessible care when you need it most. Get in touch directly to schedule an appointment or consultation.
                </p>
                <div class="pt-4 border-t border-zinc-200/60 flex items-center justify-between">
                  <div>
                    <span class="block text-xs font-semibold text-zinc-400 uppercase">Phone Inquiries</span>
                    <span class="font-semibold text-zinc-900">{{ phone }}</span>
                  </div>
                  <a
                    :href="phone ? `tel:${phone}` : '#contact'"
                    class="px-4 py-2 rounded-xl bg-(--brand) text-white text-sm font-medium hover:bg-(--brand-dark) transition-colors"
                  >
                    Call Now
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50/55 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Our Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Specialized Dental & Clinical Offerings
            </h2>
            <p class="text-zinc-600">
              Professional dental implant and clinical procedures tailored to ensure optimal oral health.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="rounded-2xl bg-white p-8 border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Dental Implants</h3>
              <p class="text-zinc-600 leading-relaxed text-sm">
                Advanced restorative procedures designed to replace missing teeth securely and naturally.
              </p>
            </div>

            <div class="rounded-2xl bg-white p-8 border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">General Dentistry</h3>
              <p class="text-zinc-600 leading-relaxed text-sm">
                Routine check-ups, cleanings, and preventive care to maintain long-term dental hygiene.
              </p>
            </div>

            <div class="rounded-2xl bg-white p-8 border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Consultation & Care</h3>
              <p class="text-zinc-600 leading-relaxed text-sm">
                Expert clinical consultations and customized treatment plans for your individual needs.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-zinc-100 text-zinc-700 text-xs font-semibold tracking-wide uppercase">
                Schedule
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Opening Hours
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                We are open throughout the week to accommodate your schedule. Visit us or call ahead to verify availability.
              </p>
              <div class="flex items-center gap-3 text-sm text-zinc-500">
                <UIcon name="i-lucide-globe" class="size-4 text-(--brand-ink)" />
                <span>Timezone: {{ b?.timezone || 'Asia/Karachi' }}</span>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl bg-zinc-50 border border-zinc-200/80 p-6 sm:p-8 space-y-4">
                <div v-if="b?.open_hours && typeof b.open_hours === 'object'" class="divide-y divide-zinc-200/60">
                  <div
                    v-for="(hoursList, dayName) in b.open_hours"
                    :key="String(dayName)"
                    class="py-3.5 flex items-center justify-between text-sm sm:text-base"
                    :class="{ 'font-semibold text-(--brand-ink)': currentDay === String(dayName) }"
                  >
                    <div class="flex items-center gap-2">
                      <span>{{ String(dayName) }}</span>
                      <UBadge v-if="currentDay === String(dayName)" variant="subtle" size="sm" color="primary">Today</UBadge>
                    </div>
                    <span class="text-zinc-600 font-medium">
                      {{ Array.isArray(hoursList) ? hoursList.join(', ') : String(hoursList) }}
                    </span>
                  </div>
                </div>
                <div v-else class="text-zinc-500 text-sm py-4 text-center">
                  Hours information is currently unavailable. Please call us directly.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-zinc-50/55 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Location & Directions
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Visit Our Clinic
            </h2>
            <p class="text-zinc-600">
              {{ address }}
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-3xl border border-zinc-200 shadow-xs">
              <h3 class="text-xl font-bold text-zinc-900">Clinic Information</h3>
              <div class="space-y-4 text-sm text-zinc-600">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <span>{{ address }}</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0" />
                  <a :href="phone ? `tel:${phone}` : '#contact'" class="hover:underline font-medium text-zinc-900">
                    {{ phone }}
                  </a>
                </div>
                <div v-if="b?.plus_code" class="flex items-center gap-3">
                  <UIcon name="i-lucide-navigation" class="size-5 text-(--brand-ink) shrink-0" />
                  <span>Plus Code: {{ b.plus_code }}</span>
                </div>
              </div>
              <div class="pt-4 border-t border-zinc-100 flex gap-4">
                <a
                  v-if="b?.latitude && b?.longitude"
                  :href="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex-1 inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-map" class="size-4 mr-2" />
                  Open Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[400px] rounded-3xl overflow-hidden border border-zinc-200 shadow-xs bg-zinc-100">
              <iframe
                v-if="b?.latitude && b?.longitude"
                loading="lazy"
                class="w-full h-full border-0"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-zinc-400 text-sm">
                Map coordinates not available.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-zinc-100 text-zinc-700 text-xs font-semibold tracking-wide uppercase">
              FAQ
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-zinc-600">
              Find answers regarding our clinic hours, location, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group rounded-2xl bg-zinc-50 border border-zinc-200/80 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-zinc-900 select-none">
                What are your operating hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-400" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We are open Monday through Saturday from 11:00 AM to 11:00 PM, and on Sundays from 11:00 AM to 5:00 PM.
              </p>
            </details>

            <details class="group rounded-2xl bg-zinc-50 border border-zinc-200/80 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-zinc-900 select-none">
                Where is the clinic located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-400" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                Our clinic is located at {{ address }}. You can easily find us using our maps link or contact us directly for directions.
              </p>
            </details>

            <details class="group rounded-2xl bg-zinc-50 border border-zinc-200/80 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-zinc-900 select-none">
                How can I book an appointment?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-400" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                You can reach us directly by phone at {{ phone }} or by filling out the contact form below to send an enquiry straight to our team.
              </p>
            </details>

            <details class="group rounded-2xl bg-zinc-50 border border-zinc-200/80 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-zinc-900 select-none">
                What services do you provide?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-zinc-400" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We specialize in dental implants, clinical dental procedures, consultations, and comprehensive oral healthcare services.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-zinc-50/55 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Contact Our Practice
            </h2>
            <p class="text-zinc-600">
              Reach out to us by phone or send a direct message using the form below.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-3xl border border-zinc-200 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Clinic Contact Details</h3>
                <div class="space-y-4 text-sm text-zinc-600">
                  <div class="flex items-start gap-3">
                    <div class="p-2 rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-zinc-900">Address</span>
                      <span class="text-zinc-500">{{ address }}</span>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <div class="p-2 rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-zinc-900">Phone</span>
                      <a :href="phone ? `tel:${phone}` : '#contact'" class="text-(--brand-ink) hover:underline font-medium">
                        {{ phone }}
                      </a>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <div class="p-2 rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-zinc-900">Hours</span>
                      <span class="text-zinc-500">Mon - Sat: 11 AM - 11 PM<br>Sun: 11 AM - 5 PM</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200 shadow-xs">
                <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-zinc-700">
                        Your Name <span class="text-red-500">*</span>
                      </label>
                      <input
                        type="text"
                        id="name"
                        v-model="formName"
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-sky-500 text-sm bg-zinc-50/50"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-zinc-700">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        type="email"
                        id="email"
                        v-model="formEmail"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-sky-500 text-sm bg-zinc-50/50"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone-input" class="block text-sm font-semibold text-zinc-700">
                      Phone Number (Optional)
                    </label>
                    <input
                      type="tel"
                      id="phone-input"
                      v-model="formPhone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 333 1234567"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-sky-500 text-sm bg-zinc-50/50"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-zinc-700">
                      Message <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="message"
                      v-model="formMessage"
                      required
                      maxlength="2000"
                      rows="4"
                      placeholder="Please let us know how we can help you..."
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-sky-500 text-sm bg-zinc-50/50"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-3 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                    {{ formErrorMsg }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-sky-50 text-sky-800 text-sm font-medium space-y-1" aria-live="polite">
                    <p class="font-semibold">Your email application should have opened with your message.</p>
                    <p class="text-xs text-sky-700">If it did not open automatically, please contact us directly at <span class="font-semibold">info@dentalimplantclinic.example</span> or call <span class="font-semibold">{{ phone }}</span>.</p>
                  </div>

                  <div class="space-y-3">
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full h-12 inline-flex items-center justify-center px-6 rounded-xl bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-all text-base shadow-md shadow-sky-500/20 disabled:opacity-50"
                    >
                      <span v-if="formStatus === 'sending'">Preparing Email...</span>
                      <span v-else>Send Message via Email App</span>
                    </button>
                    <p class="text-xs text-zinc-400 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-lg">
                D
              </div>
              <span class="text-white font-semibold text-lg">{{ title }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm">
              {{ description }}
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Contact Info</h4>
            <ul class="space-y-2 text-sm text-zinc-400">
              <li>{{ address }}</li>
              <li><a :href="phone ? `tel:${phone}` : '#contact'" class="hover:text-white">{{ phone }}</a></li>
              <li>Open Daily 11:00 AM</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <span>{{ category }}</span>
            <span>{{ city }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a
        v-if="phone"
        :href="`tel:${phone}`"
        class="flex-1 inline-flex items-center justify-center py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-sm"
      >
        <UIcon name="i-lucide-phone" class="size-4 mr-2" />
        Call {{ phone }}
      </a>
      <a
        href="#contact"
        class="flex-1 inline-flex items-center justify-center py-3 px-4 rounded-xl border border-zinc-200 bg-zinc-50 text-zinc-800 font-semibold text-sm"
      >
        <UIcon name="i-lucide-mail" class="size-4 mr-2 text-zinc-500" />
        Enquire
      </a>
    </div>
  </div>
</template>
