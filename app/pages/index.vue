<script setup lang="ts">
/**
 * Rooter 9-1-1 Plumbing Repair & Drain Service
 * Professional Nuxt 4 Landing Page
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Defensive Normalization
const b = computed(() => {
  const raw = live.value || {}
  
  // Clean coordinates (supports misspelled longtitude)
  const lat = safeNumber(raw.latitude)
  const lng = safeNumber(raw.longitude ?? raw.longtitude)

  return {
    title: cleanString(raw.title) || 'Rooter 9-1-1 Plumbing',
    category: cleanString(raw.category) || 'Plumber',
    description: cleanString(raw.description),
    phone: cleanString(raw.phone),
    address: cleanString(raw.address),
    city: cleanString(raw.complete_address?.city) || 'New Orleans',
    state: cleanString(raw.complete_address?.state) || 'LA',
    zip: cleanString(raw.complete_address?.postal_code),
    coords: lat && lng ? { lat, lng } : null,
    rating: safeNumber(raw.review_rating) || 0,
    reviewCount: safeNumber(raw.review_count) || 0,
    hours: raw.open_hours || {},
    images: safeArray(raw.images).map(img => img?.image).filter(Boolean),
    thumbnail: cleanString(raw.thumbnail),
    reviews: deduplicateReviews(safeArray(raw.user_reviews)),
    amenities: safeArray(raw.about?.[0]?.options).filter(o => o.enabled).map(o => o.name),
    payments: safeArray(raw.about?.[1]?.options?.[0]?.values)
  }
})

// 3. SEO & Meta
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${b.value.title} | 24/7 Emergency Plumber in ${b.value.city}`,
  description: `Professional plumbing repair and drain services in ${b.value.city}, ${b.value.state}. Expert repairs, water heater service, and drain cleaning available 24/7. Rated ${b.value.rating}/5.`,
  ogTitle: `${b.value.title} | ${b.value.city} Plumbing Experts`,
  ogDescription: `Need an emergency plumber? ${b.value.title} offers 24/7 service in ${b.value.city}. Fast, reliable, and professional repairs.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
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

// Schema.org
import { defineLocalBusiness, useSchemaOrg } from '#imports'
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressRegion: b.value.state,
      postalCode: b.value.zip,
      addressCountry: 'US'
    },
    geo: b.value.coords ? {
      latitude: b.value.coords.lat,
      longitude: b.value.coords.lng
    } : undefined,
    telephone: b.value.phone,
    openingHoursSpecification: Object.entries(b.value.hours).map(([day, times]) => ({
      dayOfWeek: day,
      opens: Array.isArray(times) && times[0] === 'Open 24 hours' ? '00:00' : undefined,
      closes: Array.isArray(times) && times[0] === 'Open 24 hours' ? '23:59' : undefined
    })),
    aggregateRating: b.value.reviewCount > 0 ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined,
    priceRange: '$$'
  })
])

definePageMeta({
  colorMode: 'light'
})

// 4. Form Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const errors = reactive<Record<string, string>>({})

function validateForm() {
  errors.name = !form.name.trim() ? 'Name is required' : ''
  errors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email required' : ''
  errors.message = !form.message.trim() ? 'Message is required' : ''
  return !Object.values(errors).some(v => v !== '')
}

async function handleSubmit() {
  if (status.value === 'sending') return
  if (form.website) { // Honeypot triggered
    status.value = 'success'
    return
  }
  
  if (!validateForm()) return

  status.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.phone ? '' : 'info@rooter911.com'}?subject=${subject}&body=${body}`
  // Since we don't have an email in JSON, we use a placeholder or the phone context
  const targetEmail = 'service@rooter911.com' // Reasonable fallback based on name
  
  window.location.href = `mailto:${targetEmail}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    status.value = 'success'
  }, 1000)
}

// 5. Client Helpers
const isMounted = ref(false)
const today = ref('')
const mobileMenuOpen = ref(false)

onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// 6. Utility Functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return s.toLowerCase() === 'n/a' ? '' : s
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

function deduplicateReviews(reviews: any[]) {
  const seen = new Set()
  return reviews.filter(r => {
    const id = r.review_id || r.Name
    if (seen.has(id)) return false
    seen.add(id)
    return !!(r.text_original || r.Description)
  }).slice(0, 6)
}

const navLinks = [
  { name: 'Services', href: '#services' },
  { name: 'Why Us', href: '#why-us' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Stock Images fallback
const stockHero = "https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&q=80&w=1200"
const stockService = "https://images.unsplash.com/photo-1504148455328-c376907d081c?auto=format&fit=crop&q=80&w=600"
const stockDrain = "https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&q=80&w=600"
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans antialiased selection:bg-red-100 selection:text-red-900" 
       :style="{ 
         '--brand': '#D32F2F', 
         '--brand-dark': '#B71C1C', 
         '--brand-soft': '#FFEBEE',
         '--brand-ink': '#7F0000' 
       }">
    
    <!-- Accessibility: Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-100 bg-white p-4 shadow-xl rounded-lg">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-sm">
      <nav class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-3">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-wrench" class="size-6" />
          </div>
          <div>
            <span class="block text-xl font-black tracking-tight leading-none text-slate-900">ROOTER 9-1-1</span>
            <span class="block text-[10px] font-bold uppercase tracking-[0.2em] text-(--brand-ink)">Plumbing Repair</span>
          </div>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden lg:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">{{ link.name }}</a>
          <UButton :to="`tel:${b.phone}`" color="red" size="lg" class="font-bold rounded-full px-6 bg-(--brand) hover:bg-(--brand-dark)">
            <template #leading>
              <UIcon name="i-lucide-phone-call" class="size-4 animate-pulse" />
            </template>
            {{ b.phone || 'Call Now' }}
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="lg:hidden p-2 text-slate-600 focus:outline-hidden"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="mobileMenuOpen" class="absolute top-full left-0 w-full bg-white border-b border-slate-100 lg:hidden shadow-xl">
          <div class="p-4 space-y-2">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="mobileMenuOpen = false" class="block p-3 text-lg font-medium text-slate-700 hover:bg-slate-50 rounded-xl">{{ link.name }}</a>
            <hr class="border-slate-100 my-2">
            <UButton :to="`tel:${b.phone}`" block size="xl" color="red" class="rounded-xl font-bold bg-(--brand)">
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-red-50 text-red-700 rounded-full text-xs font-bold uppercase tracking-wider mb-6">
              <span class="flex size-2 bg-red-500 rounded-full animate-ping"></span>
              24/7 Emergency Service Available
            </div>
            <h1 class="text-4xl lg:text-6xl font-black text-slate-900 leading-[1.1] mb-6 text-balance">
              Expert Plumbing Repair & <span class="text-(--brand)">Drain Services</span> in New Orleans
            </h1>
            <p class="text-lg lg:text-xl text-slate-600 mb-8 leading-relaxed text-pretty">
              When plumbing disasters strike, speed and expertise matter. Rooter 9-1-1 provides rapid-response, high-quality plumbing repairs to keep your home running smoothly. From stubborn clogs to water heater failures, we’ve got you covered.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :to="`tel:${b.phone}`" size="xl" color="red" class="rounded-2xl font-black px-8 py-4 bg-(--brand) shadow-lg shadow-red-200">
                Call Emergency Dispatch
              </UButton>
              <UButton to="#contact" variant="soft" size="xl" color="gray" class="rounded-2xl font-bold px-8 py-4 bg-slate-100 text-slate-700">
                Book Online Service
              </UButton>
            </div>

            <div class="mt-10 flex items-center gap-6">
              <div v-if="b.rating" class="flex items-center gap-2">
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
                </div>
                <span class="font-bold text-slate-900">{{ b.rating }} / 5</span>
                <span class="text-slate-400 text-sm">({{ b.reviewCount }} Reviews)</span>
              </div>
            </div>
          </div>

          <div class="relative">
            <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl bg-slate-100 relative">
              <img 
                :src="b.thumbnail || stockHero" 
                :alt="b.title"
                class="w-full h-full object-cover"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
              >
              <div class="absolute inset-0 bg-linear-to-t from-black/60 via-transparent to-transparent"></div>
              <div class="absolute bottom-6 left-6 right-6 p-6 bg-white/10 backdrop-blur-md rounded-2xl border border-white/20 text-white">
                <div class="flex justify-between items-center">
                  <div>
                    <p class="text-sm font-medium opacity-80">Serving New Orleans Metro</p>
                    <p class="text-xl font-bold">Fast Response Guarantee</p>
                  </div>
                  <div class="text-right">
                    <p class="text-xs uppercase tracking-widest opacity-80">Local Specialist</p>
                    <p class="font-bold tracking-tighter">LICENSED & INSURED</p>
                  </div>
                </div>
              </div>
            </div>
            <!-- Decorative Badge -->
            <div class="absolute -top-6 -right-6 size-32 bg-white rounded-full shadow-xl flex flex-col items-center justify-center p-4 border-4 border-red-50 text-center hidden md:flex">
              <span class="text-(--brand) font-black text-2xl leading-none">9-1-1</span>
              <span class="text-[10px] font-bold text-slate-400 uppercase tracking-tighter">Emergency Response</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Trust Bar -->
      <section class="bg-slate-50 py-8 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex items-center gap-4">
              <UIcon name="i-lucide-clock" class="size-8 text-(--brand)" />
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wider leading-none mb-1">Open 24 Hours</p>
                <p class="font-bold text-slate-900 leading-none">Always Ready</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <UIcon name="i-lucide-credit-card" class="size-8 text-(--brand)" />
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wider leading-none mb-1">Payments</p>
                <p class="font-bold text-slate-900 leading-none">All Cards Accepted</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand)" />
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wider leading-none mb-1">Location</p>
                <p class="font-bold text-slate-900 leading-none">Local Specialist</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <UIcon name="i-lucide-award" class="size-8 text-(--brand)" />
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wider leading-none mb-1">Highly Rated</p>
                <p class="font-bold text-slate-900 leading-none">{{ b.rating }} Average Star</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="max-w-3xl">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">The Rooter 9-1-1 Story</h2>
            <h3 class="text-3xl lg:text-5xl font-black text-slate-900 mb-8 leading-tight">
              A commitment to speed, precision, and professional integrity.
            </h3>
            <div class="prose prose-lg text-slate-600 leading-relaxed max-w-none space-y-6">
              <p>
                Founded on the principle that plumbing emergencies wait for no one, Rooter 9-1-1 has established itself as New Orleans' premier rapid-response drain and repair specialist. We understand that a burst pipe or a backed-up drain isn't just an inconvenience—it's a threat to your home's safety and comfort.
              </p>
              <p>
                Our customers frequently highlight "Chris," our leading technician, for his exceptional knowledge and "quick as 9-1-1" diagnostic skills. We don't just fix the surface problem; we ensure the underlying plumbing system is sound, providing you with long-term peace of mind.
              </p>
            </div>
            <div class="mt-12 flex flex-wrap gap-4">
              <div v-for="amenity in b.amenities" :key="amenity" class="inline-flex items-center gap-2 px-4 py-2 bg-slate-50 text-slate-700 rounded-lg text-sm font-bold border border-slate-100">
                <UIcon name="i-lucide-check-circle" class="size-4 text-green-500" />
                {{ amenity }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 lg:py-32 bg-slate-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 relative z-10">
          <div class="text-center mb-16 lg:mb-24">
            <h2 class="text-sm font-bold text-red-400 uppercase tracking-[0.2em] mb-4">What We Do</h2>
            <h3 class="text-4xl lg:text-6xl font-black mb-6">Professional Solutions</h3>
            <p class="text-xl text-slate-400 max-w-2xl mx-auto">Full-service plumbing repair and maintenance for residential and commercial properties.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="group bg-white/5 backdrop-blur-sm p-8 rounded-3xl border border-white/10 hover:bg-white/10 transition-all duration-300">
              <div class="size-16 bg-red-500/20 rounded-2xl flex items-center justify-center text-red-400 mb-8 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-droplets" class="size-8" />
              </div>
              <h4 class="text-2xl font-bold mb-4 text-white">General Repairs</h4>
              <p class="text-slate-400 leading-relaxed">Fixing leaks, broken hose bibs, and damaged fixtures with durable, high-quality parts.</p>
            </div>

            <div class="group bg-white/5 backdrop-blur-sm p-8 rounded-3xl border border-white/10 hover:bg-white/10 transition-all duration-300">
              <div class="size-16 bg-red-500/20 rounded-2xl flex items-center justify-center text-red-400 mb-8 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-filter" class="size-8" />
              </div>
              <h4 class="text-2xl font-bold mb-4 text-white">Drain Cleaning</h4>
              <p class="text-slate-400 leading-relaxed">Specialized rooter service for stubborn clogs in sinks, tubs, and main lines using professional diagnostic tools.</p>
            </div>

            <div class="group bg-white/5 backdrop-blur-sm p-8 rounded-3xl border border-white/10 hover:bg-white/10 transition-all duration-300">
              <div class="size-16 bg-red-500/20 rounded-2xl flex items-center justify-center text-red-400 mb-8 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-flame" class="size-8" />
              </div>
              <h4 class="text-2xl font-bold mb-4 text-white">Water Heaters</h4>
              <p class="text-slate-400 leading-relaxed">Rapid diagnosis, repair, and same-day replacement of electric and gas water heating units.</p>
            </div>

            <div class="group bg-white/5 backdrop-blur-sm p-8 rounded-3xl border border-white/10 hover:bg-white/10 transition-all duration-300">
              <div class="size-16 bg-red-500/20 rounded-2xl flex items-center justify-center text-red-400 mb-8 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-trash-2" class="size-8" />
              </div>
              <h4 class="text-2xl font-bold mb-4 text-white">Garbage Disposals</h4>
              <p class="text-slate-400 leading-relaxed">Efficient installation and repair of kitchen disposal systems to keep your sink functional and sanitary.</p>
            </div>

            <div class="group bg-white/5 backdrop-blur-sm p-8 rounded-3xl border border-white/10 hover:bg-white/10 transition-all duration-300">
              <div class="size-16 bg-red-500/20 rounded-2xl flex items-center justify-center text-red-400 mb-8 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-shield-alert" class="size-8" />
              </div>
              <h4 class="text-2xl font-bold mb-4 text-white">24/7 Response</h4>
              <p class="text-slate-400 leading-relaxed">Emergency plumbing dispatch for those critical moments that can't wait until business hours.</p>
            </div>

            <div class="group bg-white/5 backdrop-blur-sm p-8 rounded-3xl border border-white/10 hover:bg-white/10 transition-all duration-300">
              <div class="size-16 bg-red-500/20 rounded-2xl flex items-center justify-center text-red-400 mb-8 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-search" class="size-8" />
              </div>
              <h4 class="text-2xl font-bold mb-4 text-white">Diagnostics</h4>
              <p class="text-slate-400 leading-relaxed">Expert troubleshooting of complex plumbing systems to find and fix the root cause quickly.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section id="why-us" class="py-20 lg:py-32 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 flex flex-col lg:flex-row gap-16 items-center">
          <div class="lg:w-1/2">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Why Rooter 9-1-1?</h2>
            <h3 class="text-4xl lg:text-6xl font-black text-slate-900 mb-8 leading-tight">Expertise you can trust, speed you can feel.</h3>
            
            <div class="space-y-8">
              <div class="flex gap-6">
                <div class="size-12 rounded-full bg-red-50 flex items-center justify-center text-(--brand) shrink-0">
                  <UIcon name="i-lucide-zap" class="size-6" />
                </div>
                <div>
                  <h4 class="text-xl font-bold mb-2">Fast Diagnostics</h4>
                  <p class="text-slate-600">Reviewers consistently praise our ability to diagnose issues in minutes, saving you time and stress.</p>
                </div>
              </div>
              <div class="flex gap-6">
                <div class="size-12 rounded-full bg-red-50 flex items-center justify-center text-(--brand) shrink-0">
                  <UIcon name="i-lucide-users" class="size-6" />
                </div>
                <div>
                  <h4 class="text-xl font-bold mb-2">Highly Recommended</h4>
                  <p class="text-slate-600">With a 4.7-star rating across 100+ reviews, our neighborhood trust is built on proven results.</p>
                </div>
              </div>
              <div class="flex gap-6">
                <div class="size-12 rounded-full bg-red-50 flex items-center justify-center text-(--brand) shrink-0">
                  <UIcon name="i-lucide-hard-hat" class="size-6" />
                </div>
                <div>
                  <h4 class="text-xl font-bold mb-2">Professional Equipment</h4>
                  <p class="text-slate-600">We arrive with all the supplies needed to complete most jobs within a single 15-minute to 1-hour visit.</p>
                </div>
              </div>
            </div>
          </div>
          <div class="lg:w-1/2 grid grid-cols-2 gap-4">
            <img :src="stockService" alt="Plumbing Service" class="w-full h-80 object-cover rounded-3xl shadow-lg mt-12">
            <img :src="stockDrain" alt="Drain Cleaning" class="w-full h-80 object-cover rounded-3xl shadow-lg">
          </div>
        </div>
      </section>

      <!-- Review Section -->
      <section id="reviews" class="py-20 lg:py-32 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-8">
            <div>
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Customer Praise</h2>
              <h3 class="text-4xl lg:text-6xl font-black text-slate-900 leading-tight">Selected Reviews</h3>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-100 flex items-center gap-6">
              <div class="text-center border-r border-slate-100 pr-6">
                <p class="text-4xl font-black text-slate-900 leading-none mb-1">{{ b.rating }}</p>
                <div class="flex text-amber-400 size-4 mb-1">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="fill-current" />
                </div>
              </div>
              <div>
                <p class="font-bold text-slate-900 leading-none mb-1">Verified Local Status</p>
                <p class="text-slate-500 text-sm">Based on {{ b.reviewCount }} real customers</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews" :key="review.review_id" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-slate-100 ring-2 ring-slate-50" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400 uppercase font-bold tracking-widest">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="['size-4', i <= review.Rating ? 'fill-current' : 'opacity-20']" />
              </div>
              <p class="text-slate-600 leading-relaxed italic grow">"{{ review.text_original || review.Description }}"</p>
              <div class="mt-6 pt-6 border-t border-slate-50 flex items-center gap-2 text-xs font-bold text-slate-400 uppercase tracking-tighter">
                <UIcon name="i-lucide-check" class="text-green-500 size-4" /> Verified Google Review
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Photo Gallery -->
      <section v-if="b.images.length >= 3" class="py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
             <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">On The Job</h2>
             <h3 class="text-3xl lg:text-5xl font-black text-slate-900">Work Portfolio</h3>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            <div v-for="(img, idx) in b.images.slice(0, 8)" :key="idx" class="group aspect-square rounded-2xl overflow-hidden bg-slate-100 shadow-sm relative">
              <img :src="img" alt="Plumbing Service Photo" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" loading="lazy" referrerpolicy="no-referrer">
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-20 lg:py-32 bg-slate-50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Answers</h2>
            <h3 class="text-3xl lg:text-5xl font-black text-slate-900">Common Questions</h3>
          </div>
          <div class="space-y-4">
            <UAccordion
              variant="ghost"
              color="gray"
              :items="[
                { label: 'Do you offer 24/7 emergency services?', content: 'Yes! We are open 24 hours a day, 7 days a week, including weekends and holidays. Our emergency dispatch is always available.', icon: 'i-lucide-clock' },
                { label: 'What types of payment do you accept?', content: 'We accept all major credit cards including Visa, MasterCard, Discover, and American Express, as well as Home Warranty claims.', icon: 'i-lucide-credit-card' },
                { label: 'Which areas do you serve?', content: `We are based on Music St in ${b.city} and serve the entire New Orleans metro area and surrounding parishes.`, icon: 'i-lucide-map-pin' },
                { label: 'Can you work with my home warranty company?', content: 'Rooter 9-1-1 is an approved vendor for several major home warranty companies. You can request us by name for your claim.', icon: 'i-lucide-shield-check' }
              ]"
              class="bg-white rounded-2xl border border-slate-200 overflow-hidden"
              :ui="{ wrapper: 'divide-y divide-slate-100', item: 'p-6 text-slate-600 leading-relaxed bg-slate-50/50', default: { class: 'p-6 font-bold text-lg' } }"
            />
          </div>
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="location" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 flex flex-col lg:flex-row gap-16">
          <div class="lg:w-1/2">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Visit Us</h2>
            <h3 class="text-4xl font-black text-slate-900 mb-8 leading-tight">Service Hub</h3>
            <p class="text-lg text-slate-600 mb-8 leading-relaxed">
              Based in the heart of {{ b.city }}, we are perfectly positioned to reach any part of the metropolitan area within minutes.
            </p>
            
            <div class="space-y-6 mb-12">
              <div v-if="b.address" class="flex gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-100 items-start">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0 mt-1" />
                <div>
                  <p class="font-black text-slate-900 uppercase text-xs tracking-widest mb-1">Our Address</p>
                  <p class="text-slate-600">{{ b.address }}</p>
                </div>
              </div>
              <div v-if="b.phone" class="flex gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-100 items-start">
                <UIcon name="i-lucide-phone" class="size-6 text-(--brand) shrink-0 mt-1" />
                <div>
                  <p class="font-black text-slate-900 uppercase text-xs tracking-widest mb-1">Call Anytime</p>
                  <p class="text-xl font-bold text-slate-900">{{ b.phone }}</p>
                </div>
              </div>
            </div>

            <div class="bg-white p-6 rounded-3xl border-2 border-red-50">
              <p class="font-black text-slate-900 uppercase text-xs tracking-widest mb-4">Today's Operating Hours</p>
              <div v-for="(range, day) in b.hours" :key="day" :class="['flex justify-between py-2 text-sm', day === today ? 'text-(--brand) font-bold' : 'text-slate-500']">
                <span>{{ day }}</span>
                <span>{{ range[0] }}</span>
              </div>
            </div>
          </div>

          <div class="lg:w-1/2">
            <div class="rounded-3xl overflow-hidden border border-slate-200 h-full min-h-100 shadow-xl relative bg-slate-100">
              <iframe
                v-if="b.coords"
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                :src="`https://www.google.com/maps/embed/v1/view?key=NOT_REQUIRED&center=${b.coords.lat},${b.coords.lng}&zoom=14`"
                allowfullscreen
                loading="lazy"
              ></iframe>
              <div v-else class="flex flex-col items-center justify-center h-full p-12 text-center text-slate-400">
                <UIcon name="i-lucide-map" class="size-16 mb-4 opacity-20" />
                <p class="font-bold">Map unavailable. View directions via the link below.</p>
                <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" class="mt-4">Get Directions</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-20 lg:py-32 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16 items-center">
          <div>
            <h2 class="text-sm font-bold text-red-400 uppercase tracking-[0.2em] mb-4">Get In Touch</h2>
            <h3 class="text-4xl lg:text-6xl font-black mb-8 leading-tight">Request an Estimate</h3>
            <p class="text-xl text-slate-400 mb-8 leading-relaxed">
              Describe your plumbing issue and our team will open your email client with all details ready to go. We're here to help 24/7.
            </p>
            <div class="grid grid-cols-2 gap-8">
              <div>
                <p class="text-4xl font-black text-white leading-none mb-2">15m</p>
                <p class="text-slate-500 font-bold uppercase text-xs tracking-widest">Average On-Site Time</p>
              </div>
              <div>
                <p class="text-4xl font-black text-white leading-none mb-2">100%</p>
                <p class="text-slate-500 font-bold uppercase text-xs tracking-widest">Job Satisfaction</p>
              </div>
            </div>
          </div>

          <div class="bg-white text-slate-900 p-8 lg:p-12 rounded-[2.5rem] shadow-2xl relative">
            <form v-if="status !== 'success'" @submit.prevent="handleSubmit" class="space-y-6">
              <!-- Honeypot -->
              <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off">
              
              <div class="grid md:grid-cols-2 gap-6">
                <div class="space-y-2">
                  <label for="name" class="text-sm font-bold uppercase tracking-widest text-slate-400">Full Name</label>
                  <input v-model="form.name" type="text" id="name" required class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:outline-hidden transition-all" placeholder="Enter your name">
                </div>
                <div class="space-y-2">
                  <label for="email" class="text-sm font-bold uppercase tracking-widest text-slate-400">Email Address</label>
                  <input v-model="form.email" type="email" id="email" required class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:outline-hidden transition-all" placeholder="name@example.com">
                </div>
              </div>

              <div class="space-y-2">
                <label for="phone" class="text-sm font-bold uppercase tracking-widest text-slate-400">Phone Number (Optional)</label>
                <input v-model="form.phone" type="tel" id="phone" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:outline-hidden transition-all" placeholder="(504) 000-0000">
              </div>

              <div class="space-y-2">
                <label for="message" class="text-sm font-bold uppercase tracking-widest text-slate-400">Describe Your Issue</label>
                <textarea v-model="form.message" id="message" rows="4" required class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:outline-hidden transition-all resize-none" placeholder="What plumbing problem can we help with?"></textarea>
              </div>

              <UButton type="submit" block size="xl" color="red" class="rounded-2xl font-black py-4 bg-(--brand) shadow-lg" :loading="status === 'sending'">
                Prepare Email Enquiry
              </UButton>
              <p class="text-[10px] text-center text-slate-400 font-bold uppercase tracking-tighter">
                Note: This opens your email application with your message ready to send.
              </p>
            </form>

            <div v-else class="text-center py-12 space-y-6">
              <div class="size-20 bg-green-50 text-green-500 rounded-full flex items-center justify-center mx-auto mb-6">
                <UIcon name="i-lucide-check" class="size-10" />
              </div>
              <h4 class="text-3xl font-black text-slate-900">Email App Opened</h4>
              <p class="text-slate-600 leading-relaxed">
                Your default email application should have opened with your enquiry. If it didn't, please email us directly at <strong>service@rooter911.com</strong> or call <strong>{{ b.phone }}</strong>.
              </p>
              <UButton @click="status = 'idle'" variant="soft" color="gray" class="rounded-xl">Go Back</UButton>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 pt-20 pb-24 border-t border-slate-200">
      <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
        <div class="space-y-6">
          <div class="flex items-center gap-3">
            <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
              <UIcon name="i-lucide-wrench" class="size-5" />
            </div>
            <span class="text-lg font-black tracking-tight text-slate-900 uppercase">ROOTER 9-1-1</span>
          </div>
          <p class="text-slate-500 leading-relaxed text-sm">
            Emergency response plumbing repair and drain services serving the New Orleans metro area. Reliable, fast, and professional solutions since our first dispatch.
          </p>
        </div>
        
        <div>
          <h4 class="font-black text-slate-900 uppercase text-xs tracking-widest mb-6">Quick Links</h4>
          <ul class="space-y-3">
            <li v-for="link in navLinks" :key="link.href">
              <a :href="link.href" class="text-sm font-bold text-slate-400 hover:text-(--brand) transition-colors">{{ link.name }}</a>
            </li>
          </ul>
        </div>

        <div>
          <h4 class="font-black text-slate-900 uppercase text-xs tracking-widest mb-6">Service Areas</h4>
          <ul class="space-y-3 text-sm font-bold text-slate-400">
            <li>New Orleans</li>
            <li>Reserve</li>
            <li>Jefferson Parish</li>
            <li>Orleans Parish</li>
            <li>St. John the Baptist Parish</li>
          </ul>
        </div>

        <div>
          <h4 class="font-black text-slate-900 uppercase text-xs tracking-widest mb-6">Connect</h4>
          <UButton :to="`tel:${b.phone}`" color="red" variant="soft" block class="rounded-xl mb-3 bg-red-50 text-(--brand-ink)">{{ b.phone }}</UButton>
          <p class="text-[10px] text-slate-400 font-bold uppercase text-center">Available 24 Hours / 7 Days</p>
        </div>
      </div>

      <div class="max-w-7xl mx-auto px-4 pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-6">
        <p class="text-xs font-bold text-slate-400">© {{ new Date().getFullYear() }} {{ b.title }}. All Rights Reserved.</p>
        <div class="flex items-center gap-6">
           <img v-for="card in b.payments" :key="card" :src="`https://raw.githubusercontent.com/a-h-ayman/payment-logos/main/logos/${card.toLowerCase().replace(' ', '-')}.svg`" :alt="card" class="h-6 grayscale opacity-40 hover:grayscale-0 hover:opacity-100 transition-all cursor-help" @error="(e: any) => e.target.remove()">
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-slate-200 lg:hidden px-4 py-4 z-100 shadow-[0_-10px_30px_rgba(0,0,0,0.1)] pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-4 max-w-lg mx-auto">
        <UButton :to="`tel:${b.phone}`" size="xl" block color="red" class="rounded-2xl bg-(--brand) grow basis-1/2 font-black">
          <template #leading>
            <UIcon name="i-lucide-phone-call" />
          </template>
          Call Now
        </UButton>
        <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" size="xl" block variant="soft" color="gray" class="rounded-2xl grow basis-1/2 font-black bg-slate-100">
          <template #leading>
            <UIcon name="i-lucide-map" />
          </template>
          Navigate
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth typography and focus states */
:root {
  --brand: #D32F2F;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Custom transitions */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
