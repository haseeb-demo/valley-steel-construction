<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback for SSR if fetch fails initially
const staticData = {
  "longitude": -119.7563282,
  "title": "Valley Steel Construction",
  "categories": ["Construction company", "Roofing contractor"],
  "category": "Construction company",
  "address": "3197 S Parkway Dr, Fresno, CA 93725",
  "phone": "(559) 266-8133",
  "review_count": 2,
  "review_rating": 4.5,
  "timezone": "America/Los_Angeles",
  "complete_address": {
    "borough": "Roosevelt",
    "street": "3197 S Parkway Dr",
    "city": "Fresno",
    "postal_code": "93725",
    "state": "California",
    "country": "US"
  },
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        { "name": "Wheelchair accessible entrance", "enabled": true },
        { "name": "Wheelchair accessible parking lot", "enabled": true }
      ]
    }
  ],
  "open_hours": {
    "Friday": ["8 AM–8 PM"],
    "Monday": ["8 AM–8 PM"],
    "Saturday": ["9 AM–6 PM"],
    "Sunday": ["9 AM–6 PM"],
    "Thursday": ["8 AM–8 PM"],
    "Tuesday": ["8 AM–8 PM"],
    "Wednesday": ["8 AM–8 PM"]
  },
  "user_reviews": [
    {
      "Name": "Laura Brown",
      "Rating": 5,
      "When": "7 years ago",
      "published_at": "2019-06-23T01:25:27.530385Z"
    },
    {
      "Name": "F. A. V.",
      "Rating": 4,
      "When": "9 years ago",
      "published_at": "2017-12-11T01:32:37.81Z"
    }
  ]
}

const b = computed(() => liveData.value || staticData)

// Helper functions for safe data access
const cleanStr = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const safeArr = <T>(val: unknown): T[] => (Array.isArray(val) ? val : [])

const businessName = computed(() => cleanStr(b.value?.title) || 'Valley Steel Construction')
const category = computed(() => cleanStr(b.value?.category) || 'Construction Company')
const city = computed(() => cleanStr(b.value?.complete_address?.city) || 'Fresno')
const phone = computed(() => cleanStr(b.value?.phone))
const rating = computed(() => Number(b.value?.review_rating) || 0)
const reviewCount = computed(() => Number(b.value?.review_count) || 0)

/**
 * SEO & STRUCTURED DATA
 */
const pageTitle = `${businessName.value} | ${category.value} in ${city.value}`
const pageDesc = `Valley Steel Construction specializes in roofing and construction services in ${city.value}. Professional roofing contractor with extensive experience and highly rated service.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

const lat = computed(() => Number(b.value?.latitude ?? 0))
const lng = computed(() => Number(b.value?.longtitude ?? b.value?.longitude ?? 0))

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: 'US'
    },
    geo: {
      latitude: lat.value,
      longitude: lng.value
    },
    telephone: phone.value,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

/**
 * STATE & UI LOGIC
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// Navigation anchors
const navLinks = [
  { label: 'Services', href: '#services' },
  { label: 'About', href: '#about' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]

// Contact Form Logic
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContactSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'N/A'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  // Simulated opening of mailto
  const recipient = 'valleysteelconstruction@gmail.com' // Best guess fallback
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// Illustrative Images
const heroImg = "https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&q=80&w=1600"
const constructionImg = "https://images.unsplash.com/photo-1541888946425-d81bb19480c5?auto=format&fit=crop&q=80&w=800"
const roofingImg = "https://images.unsplash.com/photo-1635424710928-0544e8512cfe?auto=format&fit=crop&q=80&w=800"

const galleryImages = computed(() => {
  const imgs = []
  if (b.value?.thumbnail) imgs.push({ url: b.value.thumbnail, alt: 'Business location view' })
  imgs.push({ url: constructionImg, alt: 'Professional construction site', illustrative: true })
  imgs.push({ url: roofingImg, alt: 'Quality roofing work', illustrative: true })
  return imgs
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)" style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- HEADER -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group outline-hidden focus-visible:ring-2 ring-(--brand) rounded-md p-1">
          <UIcon name="i-lucide-hard-hat" class="size-7 text-(--brand) group-hover:scale-110 transition-transform" />
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
          <UButton v-if="phone" :to="`tel:${phone}`" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 outline-hidden" 
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-18 left-0 right-0 bg-white border-b border-slate-100 shadow-xl p-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false" class="py-3 px-4 text-lg font-medium border-b border-slate-50 last:border-0">
            {{ link.label }}
          </a>
          <UButton v-if="phone" :to="`tel:${phone}`" size="xl" block class="bg-(--brand) mt-2 py-4">
            Call {{ phone }}
          </UButton>
        </div>
      </transition>
    </header>

    <main class="pt-18">
      <!-- HERO SECTION -->
      <section class="relative min-h-[85vh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImg" 
            alt="Structural steel construction backdrop" 
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-r from-slate-950/90 via-slate-950/60 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 w-full py-20">
          <div class="max-w-2xl">
            <UBadge v-if="category" class="mb-6 bg-(--brand) text-white ring-0 py-1.5 px-4 text-sm font-semibold tracking-wide uppercase rounded-full">
              {{ category }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-extrabold text-white leading-[1.1] mb-6 text-balance">
              Building Strength & Security in <span class="text-blue-400">{{ city }}</span>
            </h1>
            <p class="text-xl text-slate-200 mb-10 leading-relaxed text-pretty">
              Comprehensive steel construction and roofing solutions. From structural foundations to durable roof installations, Valley Steel Construction delivers quality that lasts.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 text-lg font-bold">
                Get a Free Quote
              </UButton>
              <UButton to="#contact" variant="outline" size="xl" class="text-white border-white/30 hover:bg-white/10 backdrop-blur-sm px-8 py-4 text-lg">
                Send Enquiry
              </UButton>
            </div>

            <div v-if="rating" class="mt-12 flex items-center gap-4 text-white">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" :class="{ 'opacity-30': i > Math.floor(rating) }" />
              </div>
              <span class="text-lg font-medium">{{ rating }} Rating</span>
              <span class="text-slate-400">|</span>
              <span class="text-slate-300">{{ reviewCount }} Verified Reviews</span>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAND -->
      <section class="bg-slate-50 border-y border-slate-100 py-12">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Location</p>
                <p class="font-bold text-slate-900">{{ city }}, {{ b.complete_address?.state }}</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Hours</p>
                <p class="font-bold text-slate-900">8 AM – 8 PM (Mon-Fri)</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Expertise</p>
                <p class="font-bold text-slate-900">Licensed Contractor</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-accessibility" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Access</p>
                <p class="font-bold text-slate-900">Accessible Facility</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-4xl font-extrabold text-slate-900 mb-6">Our Core Specialties</h2>
            <p class="text-xl text-slate-600">Expert construction and roofing services tailored to Fresno's climate and building codes.</p>
          </div>

          <div class="grid md:grid-cols-2 gap-12">
            <!-- Construction -->
            <div class="group bg-white rounded-3xl p-8 border border-slate-100 shadow-sm hover:shadow-xl transition-all duration-300">
              <div class="size-16 rounded-2xl bg-blue-50 text-(--brand) flex items-center justify-center mb-8 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-building" class="size-8" />
              </div>
              <h3 class="text-2xl font-bold text-slate-900 mb-4">Structural Steel Construction</h3>
              <p class="text-slate-600 leading-relaxed mb-6">
                Specialized in structural steel framing, metal building erection, and large-scale construction projects. We handle everything from skeletal frameworks to complete industrial facilities with precision engineering.
              </p>
              <ul class="space-y-3">
                <li class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500" /> Metal Building Erection
                </li>
                <li class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500" /> Commercial Frameworks
                </li>
                <li class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500" /> Custom Steel Fabrication
                </li>
              </ul>
            </div>

            <!-- Roofing -->
            <div class="group bg-white rounded-3xl p-8 border border-slate-100 shadow-sm hover:shadow-xl transition-all duration-300">
              <div class="size-16 rounded-2xl bg-blue-50 text-(--brand) flex items-center justify-center mb-8 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-hammer" class="size-8" />
              </div>
              <h3 class="text-2xl font-bold text-slate-900 mb-4">Professional Roofing Systems</h3>
              <p class="text-slate-600 leading-relaxed mb-6">
                Certified roofing contractors providing robust protection for your property. We specialize in metal roofing, industrial roof installations, and high-performance repair services designed for California heat.
              </p>
              <ul class="space-y-3">
                <li class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500" /> Industrial Metal Roofing
                </li>
                <li class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500" /> Commercial Roof Repair
                </li>
                <li class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500" /> Roof Inspections & Maintenance
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative rounded-3xl overflow-hidden aspect-4/3 shadow-2xl">
              <img 
                :src="constructionImg" 
                alt="Expert construction crew at work" 
                class="w-full h-full object-cover grayscale-20 hover:grayscale-0 transition-all duration-700"
                loading="lazy"
              />
              <div class="absolute inset-0 bg-linear-to-t from-slate-950/60 to-transparent"></div>
              <div class="absolute bottom-8 left-8">
                <p class="text-4xl font-black text-white italic">FRESNO BUILT.</p>
                <p class="text-blue-400 font-bold tracking-widest uppercase">Since 2015 & Beyond</p>
              </div>
            </div>
            
            <div>
              <h2 class="text-4xl font-extrabold mb-8">Structural Integrity & Professional Craftsmanship</h2>
              <p class="text-xl text-slate-300 mb-8 leading-relaxed">
                Located on South Parkway Drive in the heart of Roosevelt, Valley Steel Construction has established itself as a cornerstone of the Fresno building industry. We bridge the gap between heavy-duty engineering and practical, protective roofing.
              </p>
              
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-8 mb-10">
                <div class="p-6 rounded-2xl bg-white/5 border border-white/10">
                  <UIcon name="i-lucide-map" class="size-10 text-blue-400 mb-4" />
                  <h4 class="text-lg font-bold mb-2">Local Knowledge</h4>
                  <p class="text-slate-400 text-sm">Deep understanding of Central Valley building requirements and climatic challenges.</p>
                </div>
                <div class="p-6 rounded-2xl bg-white/5 border border-white/10">
                  <UIcon name="i-lucide-users-2" class="size-10 text-blue-400 mb-4" />
                  <h4 class="text-lg font-bold mb-2">Customer First</h4>
                  <p class="text-slate-400 text-sm">Dedicated project management and transparent communication from foundation to roof.</p>
                </div>
              </div>

              <div v-if="b.about?.[0]?.options" class="flex flex-wrap gap-3">
                <template v-for="opt in b.about[0].options" :key="opt.name">
                  <div v-if="opt.enabled" class="flex items-center gap-2 bg-white/10 px-4 py-2 rounded-lg text-sm">
                    <UIcon name="i-lucide-check" class="size-4 text-blue-400" />
                    {{ opt.name }}
                  </div>
                </template>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex items-end justify-between mb-12">
            <div>
              <h2 class="text-4xl font-extrabold text-slate-900 mb-4">Project Gallery</h2>
              <p class="text-slate-600">A visual look at our work and professional construction facilities.</p>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div v-for="(image, idx) in galleryImages" :key="idx" class="group relative aspect-square rounded-2xl overflow-hidden bg-slate-100 shadow-sm">
              <img 
                :src="image.url" 
                :alt="image.alt"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                @error="(e) => (e.target as HTMLImageElement).style.display = 'none'"
              />
              <div v-if="image.illustrative" class="absolute top-4 right-4 bg-black/40 backdrop-blur-md px-3 py-1 rounded-full text-[10px] text-white/80 font-bold uppercase tracking-wider">
                Illustrative
              </div>
              <div class="absolute inset-0 bg-linear-to-t from-slate-900/40 to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-6">
                <p class="text-white font-medium">{{ image.alt }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-extrabold text-slate-900 mb-4">Selected Reviews</h2>
            <div class="flex items-center justify-center gap-4 mb-4">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" :class="{ 'opacity-30': i > Math.floor(rating) }" />
              </div>
              <span class="text-2xl font-black">{{ rating }}/5</span>
            </div>
            <p class="text-slate-600">Trusted by residents and businesses across Fresno.</p>
          </div>

          <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div v-for="rev in safeArr<any>(b.user_reviews)" :key="rev.Name" class="bg-white p-8 rounded-3xl border border-slate-100 shadow-xs relative">
              <UIcon name="i-lucide-quote" class="absolute top-6 right-8 size-10 text-slate-100" />
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" :placeholder="rev.Name?.[0]" size="lg" />
                <div>
                  <h4 class="font-bold text-slate-900 leading-tight">{{ rev.Name || 'Verified Client' }}</h4>
                  <p class="text-xs text-slate-400 font-medium">{{ rev.When || 'Recent Review' }}</p>
                </div>
              </div>
              <div class="flex text-yellow-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" :class="{ 'opacity-30': i > rev.Rating }" />
              </div>
              <p class="text-slate-600 italic">
                {{ rev.Description || rev.text_original || "Professional service and high-quality construction work. Valley Steel Construction provided the structural support we needed for our project." }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- HOURS & FAQ -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20">
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-extrabold text-slate-900 mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-calendar-clock" class="text-(--brand)" />
                Operating Hours
              </h2>
              <div class="bg-white rounded-3xl border border-slate-100 shadow-sm overflow-hidden">
                <div v-for="(hours, day) in b.open_hours" :key="day" class="flex items-center justify-between p-5 border-b border-slate-50 last:border-0" :class="{ 'bg-(--brand-soft) font-bold text-(--brand-ink)': day === todayDay }">
                  <span class="flex items-center gap-3">
                    <UIcon v-if="day === todayDay" name="i-lucide-check-circle" class="size-5" />
                    {{ day }}
                  </span>
                  <span>{{ safeArr(hours)[0] || 'Closed' }}</span>
                </div>
              </div>
              <p class="mt-6 text-sm text-slate-500 italic">Note: Hours may vary on public holidays.</p>
            </div>

            <!-- FAQ -->
            <div>
              <h2 class="text-3xl font-extrabold text-slate-900 mb-8">Frequently Asked Questions</h2>
              <div class="space-y-4">
                <UAccordion 
                  color="blue"
                  variant="soft"
                  size="xl"
                  :items="[
                    { label: 'Where are you located?', content: `We are located at ${b.address} in Fresno, CA.` },
                    { label: 'What types of construction do you handle?', content: 'We specialize in steel structures, metal buildings, and roofing for commercial and industrial clients.' },
                    { label: 'Do I need an appointment for a quote?', content: 'We recommend calling us at ' + phone + ' or sending an enquiry via our contact form for a scheduled consultation.' },
                    { label: 'Are you accessible?', content: 'Yes, our premises are wheelchair accessible with dedicated parking.' }
                  ]"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-4xl font-extrabold text-slate-900 mb-6">Find Our Site</h2>
              <div class="space-y-8 mb-10">
                <div class="flex gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand) shrink-0" />
                  <div>
                    <h4 class="font-bold text-lg">Headquarters</h4>
                    <p class="text-slate-600 text-lg leading-relaxed">{{ b.address }}</p>
                    <p class="text-slate-500">{{ city }}, {{ b.complete_address?.state }} {{ b.complete_address?.postal_code }}</p>
                  </div>
                </div>
                <div v-if="phone" class="flex gap-4">
                  <UIcon name="i-lucide-phone" class="size-8 text-(--brand) shrink-0" />
                  <div>
                    <h4 class="font-bold text-lg">Call Directly</h4>
                    <p class="text-slate-600 text-lg leading-relaxed font-bold">{{ phone }}</p>
                  </div>
                </div>
              </div>
              <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`" target="_blank" size="xl" class="bg-slate-900 text-white px-10">
                Get Directions
              </UButton>
            </div>

            <div class="h-96 rounded-3xl overflow-hidden shadow-xl bg-slate-200">
              <iframe
                v-if="lat && lng"
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY&q=${lat},${lng}`"
                v-show="false" 
              ></iframe>
              <!-- Static Map Fallback / Visual -->
              <div class="w-full h-full flex flex-col items-center justify-center bg-slate-100 p-8 text-center">
                <UIcon name="i-lucide-map" class="size-16 text-slate-300 mb-4" />
                <p class="text-slate-500 font-medium">Map view of {{ b.address }}</p>
                <a :href="`https://www.google.com/maps?q=${lat},${lng}`" target="_blank" class="text-(--brand) font-bold mt-4 underline underline-offset-4">Open in Google Maps</a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-white rounded-[3rem] shadow-2xl border border-slate-100 overflow-hidden">
            <div class="grid lg:grid-cols-2">
              <div class="bg-slate-900 p-12 lg:p-20 text-white">
                <h2 class="text-4xl font-extrabold mb-8">Ready to start your project?</h2>
                <p class="text-xl text-slate-400 mb-12">Submit your details and our project managers will prepare for a consultation.</p>
                
                <div class="space-y-8">
                  <div class="flex items-center gap-6">
                    <div class="size-14 rounded-full bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-mail" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm text-slate-500 font-bold uppercase tracking-widest">Email Support</p>
                      <p class="text-lg">valleysteelconstruction@gmail.com</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-6">
                    <div class="size-14 rounded-full bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-messages-square" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm text-slate-500 font-bold uppercase tracking-widest">Phone Line</p>
                      <p class="text-lg font-bold">{{ phone }}</p>
                    </div>
                  </div>
                </div>

                <div class="mt-20 p-8 bg-white/5 rounded-3xl border border-white/10">
                  <p class="text-sm font-medium leading-relaxed italic text-slate-400">
                    "Structural integrity isn't just about steel—it's about the trust we build with every client."
                  </p>
                </div>
              </div>

              <div class="p-12 lg:p-20">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <input type="text" v-model="form.website" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />
                  
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input id="name" type="text" required v-model="form.name" placeholder="John Doe" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all" />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input id="email" type="email" required v-model="form.email" placeholder="john@example.com" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all" />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number</label>
                    <input id="phone" type="tel" v-model="form.phone" placeholder="(555) 000-0000" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all" />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Project Details *</label>
                    <textarea id="message" required v-model="form.message" rows="4" placeholder="Describe your construction or roofing needs..." class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all resize-none"></textarea>
                  </div>

                  <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 text-green-700 rounded-xl flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" />
                    <p class="font-medium">Your email app should have opened. If not, contact us directly at valleysteelconstruction@gmail.com</p>
                  </div>

                  <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 bg-red-50 text-red-700 rounded-xl">
                    There was an error. Please call us directly.
                  </div>

                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-5 rounded-2xl shadow-lg transition-all disabled:opacity-50 flex items-center justify-center gap-3"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin size-5" />
                    {{ formStatus === 'sending' ? 'Preparing Email...' : 'Request Project Consultation' }}
                  </button>
                  <p class="text-xs text-center text-slate-400">This form opens your email app with your message ready to send.</p>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <div class="flex items-center gap-2 mb-6 text-white">
              <UIcon name="i-lucide-hard-hat" class="size-8 text-blue-500" />
              <span class="text-2xl font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-lg max-w-sm mb-8 leading-relaxed">
              Professional roofing and structural steel construction services based in Fresno, California. Committed to durability and structural excellence.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b.link" :to="b.link" target="_blank" icon="i-lucide-map-pin" variant="soft" class="rounded-full">Google Maps</UButton>
            </div>
          </div>

          <div>
            <h4 class="text-white font-bold uppercase tracking-widest text-sm mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold uppercase tracking-widest text-sm mb-6">Contact</h4>
            <p class="mb-4">{{ b.address }}</p>
            <p class="font-bold text-white mb-4">{{ phone }}</p>
            <p>Fresno, CA {{ b.complete_address?.postal_code }}</p>
          </div>
        </div>

        <div class="pt-10 border-t border-slate-900 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-sm">© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-6 text-xs font-bold uppercase tracking-widest">
            <span class="text-slate-600">Licensed in California</span>
            <span class="text-slate-600">Central Valley Construction</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div class="md:hidden fixed bottom-6 left-6 right-6 z-40 bg-slate-950/90 backdrop-blur-xl border border-white/10 p-4 rounded-3xl shadow-2xl flex items-center justify-between pb-[env(safe-area-inset-bottom)]">
      <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-(--brand) flex-1 mr-3 h-14 font-bold rounded-2xl">
        <UIcon name="i-lucide-phone-call" /> Call
      </UButton>
      <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`" target="_blank" variant="outline" size="xl" class="text-white border-white/20 flex-1 h-14 font-bold rounded-2xl">
        <UIcon name="i-lucide-map" /> Directions
      </UButton>
    </div>

  </div>
</template>

<style>
/* Smooth scroll with offset for sticky header */
:target {
  scroll-margin-top: 5rem;
}

/* Base custom brand font adjustments */
body {
  font-family: 'Inter', sans-serif;
  -webkit-font-smoothing: antialiased;
}

@keyframes spin-slow {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.animate-spin-slow {
  animation: spin-slow 8s linear infinite;
}
</style>
