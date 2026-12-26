<script setup lang="ts">
/**
 * Rooter 9-1-1 Plumbing Repair & Drain Service - Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

// 1. Data Fetching & Normalization
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => liveData.value)

// 2. SEO & Metadata
const businessName = computed(() => b.value?.title || 'Rooter 9-1-1 Plumbing Repair & Drain Service')
const city = computed(() => b.value?.complete_address?.city || 'New Orleans')
const category = computed(() => b.value?.category || 'Plumber')
const phone = computed(() => b.value?.phone || '')

useSeoMeta({
  title: `${businessName.value} | Expert ${category.value} in ${city.value}`,
  description: `Top-rated 24/7 emergency plumbing and drain services in ${city.value}. ${b.value?.review_count || 100}+ reviews with a ${b.value?.review_rating || 4.7} rating. Fast, professional repairs.`,
  ogTitle: `${businessName.value} | 24/7 Emergency Plumbing`,
  ogDescription: `Need a plumber fast? We offer 24/7 drain cleaning, leak repairs, and water heater service in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

definePageMeta({
  colorMode: 'light'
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

// 3. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    url: b.value?.web_site,
    image: b.value?.thumbnail,
    priceRange: b.value?.price_range || '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// 4. Reactive State & Helpers
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

// Close menu on ESC
if (import.meta.client) {
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeMenu()
  })
}

// Helper: Safe Navigation Array
const navLinks = [
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Helper: Clean String
const clean = (val: unknown) => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

// Helper: Contact Form Submission
const handleContact = () => {
  if (form.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'N/A'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'support@rooter911.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Map Helper
const googleMapsEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const addr = b.value?.address
  if (addr) {
    return `https://www.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return null
})

const googleMapsLink = computed(() => {
  const mid = b.value?.place_id
  if (mid) return `https://www.google.com/maps/place/?q=place_id:${mid}`
  const addr = b.value?.address
  return addr ? `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addr)}` : '#'
})

// Highlight extraction
const enabledAmenities = computed(() => {
  const options: string[] = []
  b.value?.about?.forEach(group => {
    group.options?.forEach(opt => {
      if (opt.enabled) options.push(opt.name)
    })
  })
  return options
})

// Review Processing
const processedReviews = computed(() => {
  const all = [...(b.value?.user_reviews || [])]
  // Deduplicate and filter
  const unique = Array.from(new Map(all.map(item => [item.review_id, item])).values())
  return unique.filter(r => r.Description || r.text_original).slice(0, 6)
})

// Service Icons Map
const serviceIcons: Record<string, string> = {
  'Drain cleaning': 'i-lucide-droplets',
  'Leak repair': 'i-lucide-wrench',
  'Water heaters': 'i-lucide-flame',
  'Emergency': 'i-lucide-alert-circle',
  'Residential': 'i-lucide-home',
  'Commercial': 'i-lucide-building'
}

const services = [
  { name: 'Emergency Plumbing', desc: 'Available 24/7 for urgent pipe bursts, backups, and leaks.' },
  { name: 'Drain Cleaning', desc: 'Professional rooter service to clear even the toughest blockages.' },
  { name: 'Leak Detection', desc: 'Advanced diagnostics to find and fix hidden plumbing issues fast.' },
  { name: 'Water Heaters', desc: 'Expert repair and replacement for traditional and tankless units.' },
  { name: 'Pipe Repair', desc: 'Durable solutions for copper, PEX, and PVC plumbing systems.' },
  { name: 'Fixture Install', desc: 'Professional installation of toilets, sinks, and faucets.' }
]

const faqs = [
  { q: 'Are you available for emergencies?', a: 'Yes, we provide 24/7 emergency plumbing services across the New Orleans area.' },
  { q: 'What payment methods do you accept?', a: `We accept ${b.value?.credit_cards_accepted?.join(', ') || 'all major credit cards'}.` },
  { q: 'How quickly can a technician arrive?', a: 'As an emergency-focused service, we prioritize quick dispatch. Many customers report arrival within 1-2 hours.' },
  { q: 'Do you offer quotes before starting work?', a: 'Yes, our technicians explain the issue in detail and provide a clear quote before any repairs begin.' }
]

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100 selection:text-blue-900"
       :style="{ 
         '--brand': '#0F52BA', 
         '--brand-dark': '#083D91', 
         '--brand-soft': '#F0F7FF', 
         '--brand-ink': '#0F52BA' 
       }">

    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <!-- Logo -->
          <div class="flex-shrink-0 flex items-center gap-2">
            <div class="bg-(--brand) p-2 rounded-lg">
              <UIcon name="i-lucide-wrench" class="size-6 text-white" />
            </div>
            <span class="text-xl font-bold tracking-tight text-slate-900">
              Rooter <span class="text-(--brand)">9-1-1</span>
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" 
               class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
              {{ link.name }}
            </a>
          </nav>

          <!-- Desktop CTA -->
          <div class="hidden md:flex items-center gap-4">
            <a v-if="phone" :href="`tel:${phone}`" class="text-sm font-semibold text-(--brand)">
              {{ phone }}
            </a>
            <UButton v-if="phone" :to="`tel:${phone}`" color="blue" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) rounded-full font-bold">
              Call 9-1-1 Now
            </UButton>
          </div>

          <!-- Mobile Menu Toggle -->
          <button @click="toggleMenu" type="button" class="md:hidden p-2 text-slate-600" 
                  :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
            <span class="sr-only">Open menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl overflow-hidden">
          <div class="px-4 pt-4 pb-6 space-y-2">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu"
               class="block px-4 py-3 text-base font-medium text-slate-900 bg-slate-50 rounded-xl">
              {{ link.name }}
            </a>
            <div class="pt-4 border-t border-slate-100">
              <UButton v-if="phone" :to="`tel:${phone}`" block color="blue" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) rounded-xl font-bold py-4">
                Call {{ phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-center">
            <div class="text-center lg:text-left space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-red-100 text-red-700 text-xs font-bold uppercase tracking-wider">
                <span class="relative flex h-2 w-2">
                  <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-red-400 opacity-75"></span>
                  <span class="relative inline-flex rounded-full h-2 w-2 bg-red-500"></span>
                </span>
                24/7 Emergency Service
              </div>
              
              <h1 class="text-4xl md:text-6xl font-black text-slate-900 leading-[1.1] text-balance">
                {{ businessName }}
              </h1>
              
              <p class="text-lg md:text-xl text-slate-600 max-w-xl mx-auto lg:mx-0 text-pretty">
                Reliable plumbing and drain repairs in <span class="font-bold text-slate-900">{{ city }}</span>. Fast diagnostics, professional technicians, and emergency response when you need it most.
              </p>

              <div class="flex flex-col sm:flex-row justify-center lg:justify-start gap-4">
                <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) rounded-full px-8 py-4 font-bold text-lg shadow-lg shadow-blue-200">
                  <UIcon name="i-lucide-phone" class="mr-2" />
                  Get Help Now
                </UButton>
                <UButton to="#contact" variant="outline" size="xl" class="rounded-full px-8 py-4 font-bold text-lg border-2 border-slate-200 hover:bg-slate-100 transition-colors">
                  Request a Quote
                </UButton>
              </div>

              <div class="flex items-center justify-center lg:justify-start gap-4 pt-4">
                <div class="flex -space-x-2">
                  <UAvatar v-for="r in processedReviews.slice(0, 3)" :key="r.review_id" :src="r.ProfilePicture" :alt="r.Name" size="sm" class="ring-2 ring-white" />
                </div>
                <div class="text-sm">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                    <span class="ml-2 font-bold text-slate-900">{{ b?.review_rating || '4.7' }}</span>
                  </div>
                  <p class="text-slate-500">{{ b?.review_count || '100+' }} Happy Customers</p>
                </div>
              </div>
            </div>

            <div class="mt-16 lg:mt-0 relative group">
              <div class="absolute -inset-4 bg-linear-to-tr from-(--brand) to-blue-400 rounded-3xl blur-2xl opacity-10 group-hover:opacity-20 transition duration-1000"></div>
              <div class="relative bg-white p-2 rounded-3xl shadow-2xl overflow-hidden aspect-video lg:aspect-square">
                <img v-if="b?.images?.[0]?.image" 
                     :src="b.images[0].image" 
                     :alt="businessName"
                     class="w-full h-full object-cover rounded-2xl"
                     fetchpriority="high"
                     loading="eager"
                     referrerpolicy="no-referrer"
                     decoding="async" />
                <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center">
                   <UIcon name="i-lucide-wrench" class="size-24 text-slate-300" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <section class="bg-white py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div class="space-y-1">
              <p class="text-3xl font-black text-slate-900">24/7</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Availability</p>
            </div>
            <div class="space-y-1">
              <p class="text-3xl font-black text-slate-900">{{ b?.review_count || '100' }}+</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-3xl font-black text-slate-900">4.7/5</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Rating</p>
            </div>
            <div class="space-y-1">
              <p class="text-3xl font-black text-slate-900">Local</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Ownership</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl md:text-5xl font-black text-slate-900 tracking-tight">Full-Service Plumbing</h2>
            <p class="text-lg text-slate-600 max-w-2xl mx-auto">From emergency rooter service to routine repairs, our experts handle every job with precision.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="service in services" :key="service.name" 
                 class="p-8 bg-white border border-slate-100 rounded-3xl shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300">
              <div class="size-14 rounded-2xl bg-(--brand-soft) flex items-center justify-center mb-6">
                <UIcon :name="serviceIcons[service.name] || 'i-lucide-check-circle'" class="size-8 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.name }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-24 items-center">
            <div class="relative order-2 lg:order-1">
               <div class="grid grid-cols-2 gap-4">
                  <div class="space-y-4 pt-12">
                    <img v-if="b?.images?.[1]?.image" :src="b.images[1].image" class="w-full h-64 object-cover rounded-2xl shadow-lg" loading="lazy" referrerpolicy="no-referrer" />
                    <img v-if="b?.images?.[2]?.image" :src="b.images[2].image" class="w-full h-48 object-cover rounded-2xl shadow-lg" loading="lazy" referrerpolicy="no-referrer" />
                  </div>
                  <div class="space-y-4">
                    <img v-if="b?.images?.[3]?.image" :src="b.images[3].image" class="w-full h-48 object-cover rounded-2xl shadow-lg" loading="lazy" referrerpolicy="no-referrer" />
                    <img v-if="b?.images?.[0]?.image" :src="b.images[0].image" class="w-full h-64 object-cover rounded-2xl shadow-lg" loading="lazy" referrerpolicy="no-referrer" />
                  </div>
               </div>
               <div class="absolute -bottom-6 -right-6 bg-white p-8 rounded-2xl shadow-xl border border-slate-100 hidden md:block">
                  <p class="text-4xl font-black text-(--brand)">24/7</p>
                  <p class="text-sm font-bold text-slate-500 uppercase">Emergency Support</p>
               </div>
            </div>

            <div class="space-y-8 order-1 lg:order-2 mt-16 lg:mt-0">
              <h2 class="text-3xl md:text-5xl font-black text-slate-900 tracking-tight leading-tight">Fast Diagnostics. Expert Repairs.</h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                When you call <span class="font-bold">Rooter 9-1-1</span>, you're getting specialized expertise tailored for New Orleans' unique plumbing challenges. Our technicians, frequently praised by name for being "fast and efficient," bring all the necessary supplies to complete most jobs within minutes of diagnosis.
              </p>
              
              <div class="space-y-4">
                <div v-for="item in ['Rapid 60-second diagnostic process', 'Fully stocked repair vehicles', 'Clear upfront pricing and quotes', 'Locally owned and community focused']" :key="item" class="flex items-start gap-3">
                  <div class="mt-1 bg-green-100 p-1 rounded-full">
                    <UIcon name="i-lucide-check" class="size-4 text-green-600" />
                  </div>
                  <p class="font-medium text-slate-700">{{ item }}</p>
                </div>
              </div>

              <div class="pt-6">
                <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) rounded-xl font-bold px-10">
                  Speak to an Expert
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-3xl md:text-5xl font-black text-slate-900 tracking-tight">Trusted by your neighbors</h2>
              <p class="text-lg text-slate-600">Selected reviews from our 100+ satisfied customers.</p>
            </div>
            <div class="flex items-center gap-4 p-6 bg-slate-50 rounded-2xl border border-slate-100">
               <div class="text-center">
                  <p class="text-3xl font-black text-slate-900">4.7</p>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
               </div>
               <div class="w-px h-12 bg-slate-200"></div>
               <p class="text-sm font-bold text-slate-500 leading-tight uppercase tracking-tighter">Verified Rating</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in processedReviews" :key="review.review_id" 
                 class="p-8 bg-slate-50 rounded-3xl border border-slate-100 flex flex-col h-full group">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="bg-slate-200" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400 font-medium">{{ review.published_at ? new Date(review.published_at).toLocaleDateString() : 'Recent Customer' }}</p>
                </div>
              </div>
              <div class="flex text-amber-500 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
              </div>
              <blockquote class="text-slate-600 italic leading-relaxed mb-6 flex-grow line-clamp-6 group-hover:line-clamp-none transition-all duration-300">
                "{{ review.Description || review.text_original }}"
              </blockquote>
              <div class="pt-4 border-t border-slate-200 mt-auto">
                 <span class="text-xs font-bold text-slate-400 uppercase tracking-widest">Source: {{ review.source || 'Google' }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl md:text-5xl font-black text-slate-900 tracking-tight">Questions?</h2>
            <p class="text-lg text-slate-600">Everything you need to know about our plumbing services.</p>
          </div>

          <UAccordion :items="faqs.map(f => ({ label: f.q, content: f.a }))" color="white" variant="ghost" size="xl"
                      class="bg-white border border-slate-100 rounded-3xl shadow-sm overflow-hidden"
                      :ui="{ 
                        item: { padding: 'px-8 pb-8 pt-0' },
                        header: { padding: 'p-8' },
                        trigger: { label: 'text-lg font-bold text-slate-900' }
                      }">
            <template #item="{ item }">
              <p class="text-slate-600 leading-relaxed px-8 pb-8">{{ item.content }}</p>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16">
            <!-- Hours -->
            <div class="bg-slate-900 text-white p-10 lg:p-16 rounded-3xl shadow-2xl relative overflow-hidden">
              <div class="absolute top-0 right-0 p-8 opacity-10">
                <UIcon name="i-lucide-clock" class="size-32" />
              </div>
              <h2 class="text-3xl font-black mb-10 relative">Operational Hours</h2>
              <div class="space-y-4 relative">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                     class="flex justify-between items-center py-3 border-b border-white/10"
                     :class="{ 'text-blue-400 font-bold': today === day }">
                  <span class="text-sm font-medium uppercase tracking-widest">{{ day }}</span>
                  <span class="text-sm">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                </div>
              </div>
              <div class="mt-12 p-6 bg-white/5 rounded-2xl border border-white/10">
                <p class="text-sm text-slate-400">Emergency dispatch is active 24/7. Call anytime for immediate assistance.</p>
              </div>
            </div>

            <!-- Map -->
            <div class="mt-12 lg:mt-0 space-y-10">
              <div class="space-y-4">
                <h2 class="text-3xl font-black text-slate-900 tracking-tight">Visit Us</h2>
                <p class="text-lg text-slate-600">Located in New Orleans, LA, serving the entire metro area with 24/7 dispatch.</p>
                <div class="flex items-start gap-4 p-6 bg-slate-50 rounded-2xl border border-slate-100">
                  <div class="bg-(--brand) p-3 rounded-xl">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-white" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">{{ b?.complete_address?.street }}</p>
                    <p class="text-slate-600">{{ b?.complete_address?.city }}, {{ b?.complete_address?.state }} {{ b?.complete_address?.postal_code }}</p>
                    <a :href="googleMapsLink" target="_blank" rel="noopener noreferrer" class="inline-block mt-2 text-sm font-bold text-(--brand) hover:underline">
                      Get Directions
                    </a>
                  </div>
                </div>
              </div>

              <div v-if="googleMapsEmbedUrl" class="w-full h-80 bg-slate-100 rounded-3xl overflow-hidden shadow-inner relative">
                <iframe
                  :src="googleMapsEmbedUrl"
                  class="w-full h-full border-0 grayscale-[0.2] contrast-[1.1]"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-24">
            <div class="space-y-10">
              <div class="space-y-4">
                <h2 class="text-3xl md:text-5xl font-black text-slate-900 tracking-tight leading-tight">Ready to fix your plumbing?</h2>
                <p class="text-lg text-slate-600">Send us a message or call directly for immediate emergency service.</p>
              </div>

              <div class="grid gap-6">
                <div v-if="phone" class="flex items-center gap-4 p-6 bg-white rounded-2xl border border-slate-100 shadow-sm">
                  <div class="bg-blue-100 p-3 rounded-xl">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Call Now</p>
                    <p class="text-xl font-black text-slate-900">{{ phone }}</p>
                  </div>
                </div>

                <div v-if="b?.emails?.[0]" class="flex items-center gap-4 p-6 bg-white rounded-2xl border border-slate-100 shadow-sm">
                  <div class="bg-blue-100 p-3 rounded-xl">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Email Us</p>
                    <p class="text-xl font-black text-slate-900">{{ b.emails[0] }}</p>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-6 bg-white rounded-2xl border border-slate-100 shadow-sm">
                  <div class="bg-blue-100 p-3 rounded-xl">
                    <UIcon name="i-lucide-credit-card" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Payment Methods</p>
                    <p class="text-sm font-bold text-slate-900">{{ b?.credit_cards_accepted?.join(', ') || 'Major Credit Cards' }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="mt-16 lg:mt-0">
              <div class="bg-white p-10 md:p-12 rounded-3xl shadow-2xl border border-slate-100">
                <form @submit.prevent="handleContact" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  </div>

                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input id="name" v-model="form.name" type="text" required maxlength="100" autocomplete="name"
                           class="w-full px-4 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                           placeholder="Enter your name" />
                  </div>

                  <div class="grid md:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                      <input id="email" v-model="form.email" type="email" required maxlength="254" autocomplete="email"
                             class="w-full px-4 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                             placeholder="you@example.com" />
                    </div>
                    <div class="space-y-2">
                      <label for="tel" class="text-sm font-bold text-slate-700">Phone Number</label>
                      <input id="tel" v-model="form.phone" type="tel" maxlength="30" autocomplete="tel"
                             class="w-full px-4 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                             placeholder="(504) 000-0000" />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                    <textarea id="message" v-model="form.message" required rows="4" maxlength="2000"
                              class="w-full px-4 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all resize-none"
                              placeholder="Describe your plumbing issue..."></textarea>
                  </div>

                  <div class="pt-4 space-y-4">
                    <UButton type="submit" block size="xl" 
                             :loading="formStatus === 'sending'"
                             :disabled="formStatus === 'success'"
                             class="bg-(--brand) hover:bg-(--brand-dark) rounded-xl font-bold py-5 text-lg">
                      {{ formStatus === 'success' ? 'Email App Opened' : 'Send Message' }}
                    </UButton>
                    <p class="text-xs text-center text-slate-500">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <Transition
                    enter-active-class="transition duration-300 ease-out"
                    enter-from-class="opacity-0 translate-y-2"
                    enter-to-class="opacity-100 translate-y-0"
                  >
                    <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-100 rounded-xl text-green-800 text-sm text-center" aria-live="polite">
                      Your email app should have opened. If it did not, contact us directly at {{ b?.emails?.[0] || phone }}.
                    </div>
                  </Transition>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 pt-24 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="bg-(--brand) p-1.5 rounded-lg">
                <UIcon name="i-lucide-wrench" class="size-5 text-white" />
              </div>
              <span class="text-lg font-bold tracking-tight text-slate-900">
                Rooter <span class="text-(--brand)">9-1-1</span>
              </span>
            </div>
            <p class="text-slate-600 leading-relaxed">
              New Orleans' premier 24/7 plumbing repair and drain service. Specialized rooter solutions for emergencies and routine maintenance.
            </p>
          </div>

          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-600 hover:text-(--brand) transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Contact</h4>
            <ul class="space-y-4 text-slate-600">
              <li class="flex gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-slate-400" />
                <span>{{ phone }}</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-slate-400" />
                <span>{{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</span>
              </li>
              <li v-if="b?.emails?.[0]" class="flex gap-3">
                <UIcon name="i-lucide-mail" class="size-5 text-slate-400" />
                <span class="break-all">{{ b.emails[0] }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Service Area</h4>
            <p class="text-slate-600 leading-relaxed mb-4">
              Providing 24/7 plumbing expertise to Reserve, New Orleans, and surrounding Louisiana parishes.
            </p>
            <div class="flex items-center gap-1 text-amber-500">
              <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="i in 5" :key="i" />
              <span class="ml-2 text-slate-900 font-bold">4.7 / 5</span>
            </div>
          </div>
        </div>

        <div class="pt-12 border-t border-slate-100 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-sm text-slate-500">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex gap-8">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-400 hover:text-slate-600">
              <span class="sr-only">View on Google Maps</span>
              <UIcon name="i-lucide-map" class="size-5" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-40 pb-[env(safe-area-inset-bottom)]">
      <div class="bg-slate-900/90 backdrop-blur-lg border border-white/10 p-3 rounded-2xl shadow-2xl flex gap-3">
        <UButton v-if="phone" :to="`tel:${phone}`" block size="xl" class="grow bg-(--brand) hover:bg-(--brand-dark) rounded-xl font-bold py-4">
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call 9-1-1
        </UButton>
        <UButton :to="googleMapsLink" size="xl" class="bg-white/10 hover:bg-white/20 text-white rounded-xl font-bold py-4 px-6 border border-white/5">
          <UIcon name="i-lucide-map" class="size-6" />
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0F52BA;
  --brand-dark: #083D91;
  --brand-soft: #F0F7FF;
  --brand-ink: #0F52BA;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fadeIn 0.6s ease-out forwards;
}

/* Custom Scrollbar for better UX */
::-webkit-scrollbar {
  width: 10px;
}

::-webkit-scrollbar-track {
  background: #f1f5f9;
}

::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 10px;
  border: 2px solid #f1f5f9;
}

::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}
</style>
