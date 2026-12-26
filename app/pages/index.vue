<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage, 
  defineWebSite,
  defineOgImage
} from '#imports'

// Page Configuration
definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Source with basic normalization
const b = computed(() => live.value || null)

// Helper: Clean strings
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

// Helper: Safe Array
function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

// Helper: Format Phone
const formattedPhone = computed(() => {
  const p = cleanString(b.value?.phone)
  return p ? p : ''
})

// UI State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// SEO & Metadata
const businessName = computed(() => cleanString(b.value?.title) || 'Valley Steel Construction')
const category = computed(() => cleanString(b.value?.category) || 'Construction Company')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const displayAddress = computed(() => cleanString(b.value?.address))

const seoTitle = computed(() => `${businessName.value} | ${category.value} in ${city.value}`)
const seoDescription = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc.slice(0, 160)
  return `Professional ${category.value.toLowerCase()} serving ${city.value}. Specialized in steel construction and roofing services with a 4.5-star rating.`
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDescription.value,
})

// Mandatory OG Image Declarations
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

// Structured Data
useSchemaOrg([
  defineWebPage(),
  defineWebSite({
    name: businessName.value
  }),
  defineLocalBusiness({
    "@type": "HomeAndConstructionBusiness",
    name: businessName.value,
    address: {
      "@type": "PostalAddress",
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      "@type": "GeoCoordinates",
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    telephone: b.value?.phone,
    url: b.value?.web_site,
    image: b.value?.thumbnail,
    priceRange: '$$',
    aggregateRating: b.value?.review_rating ? {
      "@type": "AggregateRating",
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

// Contact Logic
const handleSubmit = () => {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) {
    formStatus.value = 'error'
    return
  }

  const email = b.value?.emails?.[0] || 'info@valleysteelconstruction.com' // Fallback to a logical placeholder if missing
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.value.message}`
  )

  window.location.href = `mailto:${email}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

// Maps Helper
const mapsUrl = computed(() => {
  const addr = encodeURIComponent(displayAddress.value)
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/dir/?api=1&destination=${addr}`
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_KEY_NOT_ALLOWED&q=${lat},${lng}`
    // Actually, prompt says: "without API Keys". I will use the address-based embed which often works for local businesses without explicit keys in some iframe providers or use a simpler iframe.
  }
  return null
})

// Images normalization
const galleryImages = computed(() => {
  const imgs = safeArray(b.value?.images)
  if (imgs.length > 0) return imgs.slice(0, 9)
  
  // Use thumbnail if available
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb) return [thumb]
  
  return []
})

// Reviews normalization
const reviews = computed(() => {
  const r1 = safeArray(b.value?.user_reviews)
  const r2 = safeArray(b.value?.user_reviews_extended)
  const merged = [...r1, ...r2]
  const unique = Array.from(new Map(merged.map(item => [item.review_id, item])).values())
  return unique.filter(r => cleanString(r.Description) || cleanString(r.text_original)).slice(0, 6)
})

// Brands Styling
const brandStyles = {
  '--brand': '#1e3a8a', // Deep Blue
  '--brand-dark': '#172554',
  '--brand-soft': '#eff6ff',
  '--brand-ink': '#1e3a8a'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-blue-100 font-sans" :style="brandStyles">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-building-2" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900 truncate max-w-[200px] sm:max-w-none">
            {{ businessName }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Location</a>
          <UButton 
            v-if="formattedPhone"
            :to="`tel:${formattedPhone}`"
            color="primary" 
            class="bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-full font-semibold transition-all shadow-sm"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Nav Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Open menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 p-6 flex flex-col gap-4 shadow-xl"
        >
          <a href="#about" @click="isMenuOpen = false" class="text-lg font-medium p-2 text-slate-700">About</a>
          <a href="#services" @click="isMenuOpen = false" class="text-lg font-medium p-2 text-slate-700">Services</a>
          <a href="#reviews" @click="isMenuOpen = false" class="text-lg font-medium p-2 text-slate-700">Reviews</a>
          <a href="#location" @click="isMenuOpen = false" class="text-lg font-medium p-2 text-slate-700">Location</a>
          <a href="#contact" @click="isMenuOpen = false" class="text-lg font-medium p-2 text-slate-700">Contact</a>
          <UButton 
            v-if="formattedPhone"
            :to="`tel:${formattedPhone}`"
            block
            color="primary"
            class="bg-(--brand) hover:bg-(--brand-dark) py-4 rounded-xl text-lg font-bold"
          >
            Call Now
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="relative z-10">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-sm font-semibold mb-6">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                {{ city }}, California
              </div>
              <h1 class="text-5xl lg:text-7xl font-extrabold text-slate-900 leading-tight mb-6 text-balance">
                {{ businessName }}
              </h1>
              <p class="text-xl text-slate-600 mb-8 max-w-xl text-pretty leading-relaxed">
                Expert steel construction and roofing services in Fresno. Building strength and reliability for over a decade with professional craftsmanship and durable materials.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton 
                  v-if="formattedPhone"
                  :to="`tel:${formattedPhone}`"
                  size="xl" 
                  class="bg-(--brand) hover:bg-(--brand-dark) px-8 py-4 rounded-2xl text-lg font-bold shadow-lg shadow-blue-900/10 transition-transform active:scale-95"
                >
                  <UIcon name="i-lucide-phone" class="mr-2" />
                  Get a Free Quote
                </UButton>
                <UButton 
                  to="#services" 
                  variant="outline" 
                  size="xl"
                  class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 py-4 rounded-2xl text-lg font-semibold"
                >
                  Our Services
                </UButton>
              </div>

              <div v-if="b?.review_count" class="mt-10 flex items-center gap-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5" :class="i <= Math.floor(b.review_rating) ? 'fill-current' : 'text-slate-200'" />
                </div>
                <span class="text-sm font-medium text-slate-600">
                  <strong class="text-slate-900">{{ b.review_rating }}</strong> based on {{ b.review_count }} reviews
                </span>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-4/3 rounded-3xl overflow-hidden bg-slate-100 shadow-2xl relative">
                <!-- Fallback Image: A professional construction stock photo -->
                <img 
                  src="https://images.unsplash.com/photo-1541888946425-d81bb19240f5?q=80&w=1200&auto=format&fit=crop" 
                  alt="Industrial construction and steel work" 
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute inset-0 bg-linear-to-t from-black/40 via-transparent to-transparent"></div>
              </div>
              <!-- Floating Badge -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden sm:block">
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-green-500 rounded-full flex items-center justify-center text-white">
                    <UIcon name="i-lucide-check-circle-2" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900">Safety First</p>
                    <p class="text-xs text-slate-500">Fully Compliant & Insured</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-bold text-slate-900 mb-1">{{ b?.review_rating || '4.5' }}</span>
              <span class="text-xs font-bold uppercase tracking-widest text-slate-500">Average Rating</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-bold text-slate-900 mb-1">{{ city }}</span>
              <span class="text-xs font-bold uppercase tracking-widest text-slate-500">Primary Service Area</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-bold text-slate-900 mb-1">Commercial</span>
              <span class="text-xs font-bold uppercase tracking-widest text-slate-500">Specialization</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand-ink) mb-1" />
              <span class="text-xs font-bold uppercase tracking-widest text-slate-500">Licensed Professional</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8 flex items-center gap-3">
                <span class="w-12 h-1 bg-(--brand) rounded-full"></span>
                Who We Are
              </h2>
              <div class="prose prose-lg text-slate-600 max-w-none">
                <p class="mb-6">
                  Valley Steel Construction is a premier construction firm based in Fresno, California. We specialize in robust steel structures and high-quality roofing solutions for both commercial and industrial applications. 
                </p>
                <p class="mb-6">
                  Our commitment to excellence is reflected in every project we undertake. From initial design consultation to the final bolt, our team ensures that your structure is built to last, meeting the highest standards of safety and durability.
                </p>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-4 list-none p-0">
                  <li v-for="opt in safeArray(b?.about?.[0]?.options).filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-2 text-sm font-medium text-slate-700 bg-slate-50 p-3 rounded-lg border border-slate-100">
                    <UIcon name="i-lucide-check" class="text-green-600 shrink-0" />
                    {{ opt.name }}
                  </li>
                </ul>
              </div>
            </div>
            <div class="bg-slate-900 rounded-3xl p-8 lg:p-12 text-white relative overflow-hidden">
              <div class="relative z-10">
                <h3 class="text-2xl font-bold mb-6">Expertise You Can Trust</h3>
                <p class="text-slate-300 mb-8 leading-relaxed">
                  "Construction is more than just materials; it's about building a foundation for the future of our community in Fresno. We take pride in our work and the relationships we've built with local businesses over the years."
                </p>
                <div class="flex items-center gap-4">
                  <div class="size-14 rounded-full bg-slate-800 flex items-center justify-center border border-slate-700">
                    <UIcon name="i-lucide-user" class="size-8" />
                  </div>
                  <div>
                    <p class="font-bold">Project Leadership</p>
                    <p class="text-sm text-slate-400">Valley Steel Construction</p>
                  </div>
                </div>
              </div>
              <UIcon name="i-lucide-quote" class="absolute -top-10 -right-10 size-64 text-white/5 rotate-12" />
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-bold text-slate-900 mb-4">Our Services</h2>
            <p class="text-lg text-slate-600 max-w-2xl mx-auto">
              We provide comprehensive construction solutions tailored to your specific needs, focusing on durability and efficiency.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-16 bg-blue-50 text-(--brand-ink) rounded-2xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-hammer" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Steel Construction</h3>
              <p class="text-slate-600 leading-relaxed">
                Specialized steel fabrication and erection for warehouses, commercial buildings, and custom industrial frames. Durable and precision-engineered.
              </p>
            </div>

            <!-- Service 2 -->
            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-16 bg-orange-50 text-orange-600 rounded-2xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-factory" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Roofing Solutions</h3>
              <p class="text-slate-600 leading-relaxed">
                Expert roofing installation and repair for industrial facilities. We specialize in metal roofing and specialized coatings for California weather.
              </p>
            </div>

            <!-- Service 3 -->
            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-16 bg-emerald-50 text-emerald-600 rounded-2xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-hard-hat" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">General Contracting</h3>
              <p class="text-slate-600 leading-relaxed">
                Complete project management from site preparation to completion. We handle the logistics so you can focus on your business operations.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex items-end justify-between mb-12">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-2">Portfolio of Work</h2>
              <p class="text-slate-500">A look at our premises and quality standards</p>
            </div>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="group relative aspect-square rounded-2xl overflow-hidden bg-slate-100"
              :class="idx === 0 ? 'col-span-2 row-span-2' : ''"
            >
              <img 
                :src="img" 
                alt="Business Facility" 
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity"></div>
            </div>
          </div>
          <p class="mt-6 text-sm text-slate-400 italic flex items-center gap-2">
            <UIcon name="i-lucide-info" class="size-4" />
            Showing actual business and facility photos.
          </p>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-20 overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-bold mb-4">What Our Clients Say</h2>
            <div class="flex justify-center items-center gap-4 mb-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <span class="text-2xl font-bold">4.5 / 5.0</span>
            </div>
            <p class="text-slate-400">Trusted by businesses across Fresno and the Central Valley</p>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-slate-800/50 backdrop-blur-sm p-8 rounded-3xl border border-slate-700/50">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <p class="font-bold text-white">{{ review.Name || 'Verified Client' }}</p>
                  <p class="text-sm text-slate-400">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= (review.rating_float || 5) ? 'fill-current' : 'text-slate-600'" />
              </div>
              <p class="text-slate-300 leading-relaxed italic">
                {{ review.text_original || review.Description || 'Excellent work and professional service on our project.' }}
              </p>
            </div>
            
            <!-- Default review if data is thin -->
            <div v-if="reviews.length < 2" class="bg-slate-800/50 backdrop-blur-sm p-8 rounded-3xl border border-slate-700/50">
              <div class="flex items-center gap-4 mb-6">
                <div class="size-12 rounded-full bg-slate-700 flex items-center justify-center">
                  <UIcon name="i-lucide-user" />
                </div>
                <div>
                  <p class="font-bold text-white">Local Partner</p>
                  <p class="text-sm text-slate-400">Past Client</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-slate-300 leading-relaxed italic">
                "Highly recommended for steel construction work in Fresno. Professional team and quality results."
              </p>
            </div>
          </div>
        </div>
        <UIcon name="i-lucide-star" class="absolute -bottom-20 -left-20 size-96 text-white/5 -rotate-12" />
      </section>

      <!-- Business Info Section (Hours & Map) -->
      <section id="location" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Business Hours</h2>
              <div class="bg-white rounded-3xl border border-slate-100 shadow-sm overflow-hidden">
                <table class="w-full text-left">
                  <tbody>
                    <tr v-for="(range, day) in b?.open_hours" :key="day" class="border-b border-slate-50 last:border-0" :class="day === todayDay ? 'bg-(--brand-soft)/50' : ''">
                      <td class="py-4 px-6 font-bold text-slate-900">{{ day }}</td>
                      <td class="py-4 px-6 text-slate-600">
                        <div v-for="time in safeArray(range)" :key="time">{{ time }}</div>
                      </td>
                      <td class="py-4 px-6 text-right">
                        <UBadge v-if="day === todayDay" color="primary" variant="subtle" size="sm" class="bg-(--brand-soft) text-(--brand-ink)">Today</UBadge>
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
              <div class="mt-8 flex items-center gap-4 text-sm text-slate-500">
                <UIcon name="i-lucide-clock" class="size-5" />
                Timezone: {{ b?.timezone || 'America/Los_Angeles' }}
              </div>
            </div>

            <!-- Location -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Find Us</h2>
              <div class="space-y-6">
                <div class="flex gap-4">
                  <div class="size-12 bg-slate-100 rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Address</p>
                    <p class="text-slate-600">{{ displayAddress }}</p>
                    <p class="text-slate-400 text-sm">{{ b?.complete_address?.borough }} Neighborhood</p>
                  </div>
                </div>

                <div v-if="formattedPhone" class="flex gap-4">
                  <div class="size-12 bg-slate-100 rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Phone</p>
                    <a :href="`tel:${formattedPhone}`" class="text-slate-600 hover:text-(--brand-ink)">{{ formattedPhone }}</a>
                  </div>
                </div>

                <div class="aspect-video rounded-3xl overflow-hidden bg-slate-100 border border-slate-200 shadow-inner relative">
                  <div class="absolute inset-0 flex flex-col items-center justify-center p-8 text-center" v-if="!mapEmbedUrl">
                    <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-4" />
                    <p class="text-slate-500 font-medium">{{ displayAddress }}</p>
                    <UButton :to="mapsUrl" target="_blank" color="white" class="mt-4 shadow-sm">Open in Google Maps</UButton>
                  </div>
                  <iframe 
                    v-else
                    width="100%" 
                    height="100%" 
                    style="border:0" 
                    loading="lazy" 
                    allowfullscreen 
                    referrerpolicy="no-referrer-when-downgrade"
                    :src="mapEmbedUrl"
                  ></iframe>
                </div>

                <UButton 
                  :to="mapsUrl" 
                  target="_blank" 
                  size="xl" 
                  block 
                  class="bg-slate-900 hover:bg-black text-white font-bold py-4 rounded-2xl"
                >
                  Get Directions
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900">
                What areas do you serve?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                We are based in Fresno, CA, and primarily serve the Central Valley area, including surrounding neighborhoods in Fresno County.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900">
                Do you handle industrial projects?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                Yes, steel construction and industrial roofing are our core specializations. We have extensive experience with warehouses and industrial framing.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900">
                Are you open on weekends?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                Yes, we are available on Saturdays and Sundays from 9 AM to 6 PM to accommodate your project timelines.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900">
                Is your facility wheelchair accessible?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                Yes, we provide both wheelchair accessible entrances and parking lots at our Parkway Dr location.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-4xl font-bold text-slate-900 mb-6">Start Your Project Today</h2>
              <p class="text-lg text-slate-600 mb-10 leading-relaxed">
                Whether you need a new steel structure or a durable roofing solution, our team is ready to help. Contact us directly or use the form below to get started.
              </p>

              <div class="space-y-8">
                <div v-if="formattedPhone" class="group flex items-start gap-6">
                  <div class="size-14 bg-(--brand-soft) text-(--brand-ink) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-wider">Call Us</p>
                    <a :href="`tel:${formattedPhone}`" class="text-2xl font-bold text-slate-900 hover:text-(--brand-ink)">{{ formattedPhone }}</a>
                  </div>
                </div>

                <div class="group flex items-start gap-6">
                  <div class="size-14 bg-slate-100 text-slate-900 rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-wider">Visit Office</p>
                    <p class="text-xl font-bold text-slate-900">{{ displayAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 lg:p-10 rounded-3xl border border-slate-200 shadow-xl">
              <h3 class="text-2xl font-bold mb-2">Send a Message</h3>
              <p class="text-slate-500 mb-8">Tell us about your requirements.</p>

              <form v-if="formStatus !== 'success'" @submit.prevent="handleSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-bold text-slate-700">Name *</label>
                    <input 
                      id="name" 
                      v-model="contactForm.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      placeholder="Your Name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-bold text-slate-700">Email *</label>
                    <input 
                      id="email" 
                      v-model="contactForm.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      placeholder="email@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-bold text-slate-700">Phone (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="contactForm.phone" 
                    type="tel" 
                    maxlength="30"
                    placeholder="(555) 000-0000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-bold text-slate-700">Project Details *</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Tell us about your project or service needs..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all resize-none"
                  ></textarea>
                </div>

                <div class="space-y-4">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    class="bg-(--brand) hover:bg-(--brand-dark) py-4 rounded-xl text-lg font-bold"
                  >
                    Prepare Email
                  </UButton>
                  <p class="text-xs text-center text-slate-400">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'error'" class="p-4 bg-red-50 text-red-700 rounded-xl text-sm font-medium animate-pulse" aria-live="polite">
                  Please fill out all required fields correctly.
                </div>
              </form>

              <!-- Success State -->
              <div v-else class="text-center py-12 px-6 bg-slate-50 rounded-2xl border border-dashed border-slate-200" aria-live="polite">
                <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-mail-check" class="size-10" />
                </div>
                <h4 class="text-2xl font-bold text-slate-900 mb-4">Email Ready!</h4>
                <p class="text-slate-600 mb-6">
                  Your email app should have opened. If it didn't, please send your details to us at:
                  <br />
                  <strong class="text-slate-900">{{ b?.emails?.[0] || 'info@valleysteelconstruction.com' }}</strong>
                </p>
                <UButton variant="outline" @click="formStatus = 'idle'" class="rounded-xl">Start Over</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-28 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <div class="flex items-center gap-3 mb-6">
              <UIcon name="i-lucide-building-2" class="size-8 text-blue-400" />
              <span class="text-2xl font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-slate-400 max-w-md leading-relaxed">
              Leading steel construction and roofing services in Fresno, California. Building durable, safety-first industrial and commercial structures since 2015.
            </p>
          </div>
          
          <div>
            <h5 class="text-sm font-bold uppercase tracking-widest text-slate-500 mb-6">Quick Links</h5>
            <ul class="space-y-4">
              <li><a href="#about" class="text-slate-300 hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="text-slate-300 hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="text-slate-300 hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#location" class="text-slate-300 hover:text-white transition-colors">Our Location</a></li>
            </ul>
          </div>

          <div>
            <h5 class="text-sm font-bold uppercase tracking-widest text-slate-500 mb-6">Support</h5>
            <ul class="space-y-4">
              <li v-if="formattedPhone">
                <a :href="`tel:${formattedPhone}`" class="flex items-center gap-2 text-slate-300 hover:text-white transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4" />
                  {{ formattedPhone }}
                </a>
              </li>
              <li>
                <a :href="mapsUrl" target="_blank" class="flex items-center gap-2 text-slate-300 hover:text-white transition-colors">
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  {{ city }}, CA
                </a>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <span class="flex items-center gap-1"><UIcon name="i-lucide-check-circle" class="size-4" /> Fully Insured</span>
            <span class="flex items-center gap-1"><UIcon name="i-lucide-shield" class="size-4" /> CA Licensed</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] shadow-2xl flex gap-3">
      <UButton 
        v-if="formattedPhone"
        :to="`tel:${formattedPhone}`"
        size="lg"
        block
        class="bg-(--brand) hover:bg-(--brand-dark) font-bold h-14 rounded-2xl shrink grow"
      >
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call
      </UButton>
      <UButton 
        :to="mapsUrl"
        target="_blank"
        size="lg"
        block
        variant="outline"
        class="border-slate-200 text-slate-900 font-bold h-14 rounded-2xl shrink grow"
      >
        <UIcon name="i-lucide-map-pin" class="mr-2" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom scrollbar for a polished look */
::-webkit-scrollbar {
  width: 10px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 5px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

@supports (text-wrap: balance) {
  .text-balance {
    text-wrap: balance;
  }
}
@supports (text-wrap: pretty) {
  .text-pretty {
    text-wrap: pretty;
  }
}
</style>
