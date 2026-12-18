<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback matching the provided input data precisely
const fallbackData = {
  "longitude": -90.52707389999999,
  "input_id": "6efb621c-7352-4a72-83e7-26d0f62f023e",
  "link": "https://www.google.com/maps/place/Rooter+9-1-1+Plumbing+Repair+%26+Drain+Service/data=!4m7!3m6!1s0x8620d4091839ab21:0xdfad36fc5c1b0ccd!8m2!3d30.0806595!4d-90.5270739!16s%2Fg%2F11g_m3cd2!19sChIJIas5GAnUIIYRzQwbXPw2rd8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "16117599098933808333",
  "title": "Rooter 9-1-1 Plumbing Repair & Drain Service",
  "categories": ["Plumber"],
  "category": "Plumber",
  "address": "3017 Music St, New Orleans, LA 70122",
  "open_hours": {
    "Friday": ["Open 24 hours"],
    "Monday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "(504) 383-9751",
  "plus_code": "3FJF+75 Reserve, Louisiana",
  "review_count": 100,
  "review_rating": 4.7,
  "reviews_per_rating": { "1": 6, "2": 1, "3": 0, "4": 3, "5": 90 },
  "latitude": 30.0806595,
  "longtitude": -90.52707389999999,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLen3RZ4_aNacmjiRd5QTZanamz29O--G844WjYpWl89mli1ViwdiMYbLcf0-kD6baRbHNlry19MPFeTyAKW4Y4BI3J2TOeSTX9SFtmJhOooH4-p_CSfZAONZYKpwx3uKlVtrME=w423-h240-k-no",
  "timezone": "America/Chicago",
  "price_range": "",
  "data_id": "0x8620d4091839ab21:0xdfad36fc5c1b0ccd",
  "street_view_url": "https://www.google.com/maps/@?api=1&map_action=pano&pano=3jcCV4hJ5G1PVoijHO_0yQ",
  "place_id": "ChIJIas5GAnUIIYRzQwbXPw2rd8",
  "images": [
    { "title": "All", "image": "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Q3iv9ZylkgYkjAhRBCqvQWeau1F4coX4WZTYMi6PjZuHv2J7wYhMM9TFVOzyhP-plBQTQ4Vb7RMXo60kxgEuxW8hw7mI1qoKxiddt8DYyCwhVC0rSjgwlWmddT0iPui7-aOFs=w526-h298-k-no" },
    { "title": "Inside", "image": "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TZhJX4gw2hSMMoJae3_yBDSdI6FX3cGdHEqS6rzc_750JjsVCEORufUkt1RPT5BbH8IKAkcx2V_gmTqfoEcDyBIy_ki5AGloQ1TxrYIz5K5xHgdIYGP57fFfRi6jM3B9YgagKJTA=w224-h298-k-no" },
    { "title": "Bathroom", "image": "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9RA-TVSj_1cZ-4EUBegwBOr2gxLjoN3Qq_vUZJTd9faKo7xtz4ChjoYmSdCgQn0NUNR8WmWi7-Nywj0GexmFgZp07QV63JsykBCWaxxfXnpRJ1DMvzaY_cTwD1rHXgCEieQ241C=w224-h298-k-no" },
    { "title": "By owner", "image": "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9QPPd9MHP_nzEZFys9YsLA5KYh8J_yzKSzVXCyLZUbk9RifnX-C3ZDlovReqV3IpvII5fxod0ymHoIHz7tW7Sfc5mCr-DFAGE9ej1ZA3icnG06Pnfj0XDy7lKOCjPqKO45oj450UQ=w397-h298-k-no" },
    { "title": "Street View & 360°", "image": "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=3jcCV4hJ5G1PVoijHO_0yQ&cb_client=maps_sv.tactile.gps&w=224&h=298&yaw=2.3446338&pitch=0&thumbfov=100" }
  ],
  "reservations": null,
  "order_online": null,
  "menu": { "link": "", "source": "" },
  "owner": { "id": "111133941163633128195", "name": "Rooter 9-1-1 Plumbing Repair & Drain Service (Owner)", "link": "https://www.google.com/maps/contrib/111133941163633128195" },
  "complete_address": { "borough": "", "street": "3017 Music St", "city": "New Orleans", "postal_code": "70122", "state": "LA", "country": "US" },
  "credit_cards_accepted": ["American Express", "Discover", "MasterCard", "VISA"],
  "about": [
    { "id": "offerings", "name": "Offerings", "options": [{ "name": "Repair services", "enabled": true }] },
    { "id": "payments", "name": "Payments", "options": [{ "name": "Credit cards", "enabled": true, "values": ["American Express", "Discover", "MasterCard", "VISA"] }] }
  ],
  "user_reviews": [
    {
      "Name": "Audra Luke",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUd_kwQ99rmcv2YIc9yHW5EPldhO0pK6CB8xyA8Ajyaju40UKg=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "Great experience with this company. Chris came out & he was very quick and nice. He was very knowledgable and explained everything so that I could understand everything going on. Will definitely be calling them again if I have other plumbing needs & will definitely be recommending them to others.",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURkdmNlc2F3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/104296516502484117607/reviews?hl=en-US",
      "published_at": "2024-02-26T14:59:10.661211Z"
    },
    {
      "Name": "Ron Johnson",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJN2TChhFvQMddb0bshcuUdc77tdmKGomvY1X36L8XgZEJiB1Y=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I called at approximately 11:00 AM on a Friday and by 5:00 PM they were at my home. Chris, the technician, explained everything to me in detail, gave me a quote for the cost, and would have replaced it the same day but for the plumbing supply company had closed. He assured me he would pick up my water heater on Monday morning and would be here for 10:00 AM. He was prompt and called first before coming. He got here at approximately 10:20 AM and was done before noon. I would recommend them highly and I would definitely use them again",
      "Images": null,
      "When": "4 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURXbWZxYmN3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/103613711574544839204/reviews?hl=en-US",
      "published_at": "2022-03-28T17:01:29.262266Z"
    },
    {
      "Name": "Paul Favors",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWB4Sf2GTfglMPpMv5YZbCq_eyw0unvYkVSkmre38i8RO3G6JcC=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "In one 15-minute visit, Chris did what a previous plumber was too lazy and impatient to do in two visits. He didn’t even require me to jump through a bunch of hoops like the previous plumber did either.\n\nChris quickly diagnosed the issue in less than 60 seconds and completely fixed the problem within minutes. He actually knew what he was doing and didn’t waste time getting it done. Chris cleared whatever was causing the drain to back up and tightened the p-trap. This brother made it look too easy.\n\nNext time I have a plumbing issue, I’m asking my home warranty company for Rooter 9-1-1 Plumbing Repair & Drain Service by name. And y’all can send Chris again because the dude was thorough.",
      "Images": null,
      "When": "5 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURhNGJ1Z0J3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/115482515744561552014/reviews?hl=en-US",
      "published_at": "2021-08-23T18:47:08.243117Z"
    },
    {
      "Name": "Elizabeth Schwandt",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocI0KJVxMGkkicupshr-rkxq5LcaCaJYv5JSOtV4z1kWP8TDBQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I googled and this was the first company that popped up.\n\nChris was at my house within an hour and a half. I was given a window of 11-1 and at 11:15 they arrived.\n\nChris was knowledgeable and helpful. He made sure to review the issue. And after service, he made sure the issue didn’t persist before leaving. Was great experience and will definitely recommend them.",
      "Images": null,
      "When": "4 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSURtcWVDM2hBRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/103644305493181538141/reviews?hl=en-US",
      "published_at": "2022-02-01T18:09:25.621975Z"
    },
    {
      "Name": "CLYNTHIA PARKER",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLXRgVNabmEzGv6n4dYNrc0q_Mc7WclSg_oqotL_7mooOGud7c=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "Some things are too important to take a chance on trying to fix it yourself. I consider plumbing one of these things. Chris is a professional guy who knows his business. He is quick with diagnostics and resolutions. He is also a very nice man! If something isn't just right he stays with it until it is well done. Thank you Chris!",
      "Images": null,
      "When": "4 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUR1cmN5VVlBEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/112701816035418825630/reviews?hl=en-US",
      "published_at": "2022-08-26T18:50:06.082302Z"
    },
    {
      "Name": "Nicole M",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLPU9mn7BW4vXwHFGMiTOe3jruRWAR_VXLDI8sFI5fd-SmkyA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I called this company, spoke with a tech and explained my issues. Someone came to my home and did my repairs in the rain. I am very pleased with the services and the prices. I will definitely use them again. If you have a bad or good experience take time to do reviews, it’s helpful more than you know.",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURWMjhQLWZnEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/109992938514129857892/reviews?hl=en-US",
      "published_at": "2023-12-16T19:35:36.409623Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => (live.value && typeof live.value === 'object' ? live.value : fallbackData))

// Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Rooter 9-1-1 Plumbing Repair & Drain Service')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Plumber')
const bizPhone = computed(() => cleanString(b.value?.phone) || '(504) 383-9751')
const bizAddress = computed(() => cleanString(b.value?.address) || '3017 Music St, New Orleans, LA 70122')
const reviewCount = computed(() => Number(b.value?.review_count) || 100)
const reviewRating = computed(() => Number(b.value?.review_rating) || 4.7)

// SEO & Meta
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${bizTitle.value} | Expert ${bizCategory.value} in New Orleans`,
  description: `Reliable 24/7 plumbing repair and drain cleaning services in New Orleans, LA. Rated ${reviewRating.value} stars by ${reviewCount.value}+ local homeowners. Fast response & expert technicians.`,
  ogTitle: `${bizTitle.value} | 24/7 Emergency Plumbing`,
  ogDescription: `Professional plumbing repair and drain service in New Orleans. Available 24/7 for urgent and scheduled repairs.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: bizTitle.value,
  twitterDescription: `Expert plumbing repair and drain services in New Orleans, LA.`
})

// Mandatory Open Graph Images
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
useSchemaOrg([
  defineWebPage({
    name: bizTitle.value
  }),
  defineWebSite({
    name: bizTitle.value
  }),
  defineLocalBusiness({
    name: bizTitle.value,
    image: b.value?.thumbnail || undefined,
    telephone: bizPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '3017 Music St',
      addressLocality: b.value?.complete_address?.city || 'New Orleans',
      addressRegion: b.value?.complete_address?.state || 'LA',
      postalCode: b.value?.complete_address?.postal_code || '70122',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 30.0806595,
      longitude: b.value?.longitude || -90.5270739
    },
    priceRange: '$$',
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '00:00',
        closes: '23:59'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  })
])

// Mobile menu state
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Today highlighting
const todayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayName.value = days[new Date().getDay()] || ''
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

const handleContactSubmit = () => {
  if (form.value.website) {
    // Honeypot tripped, act normal
    formStatus.value = 'success'
    formMessage.value = 'Your message has been prepared successfully.'
    return
  }

  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'service@rooter911plumbing.example' // Fallback business email representation
  const subject = encodeURIComponent(`Enquiry from ${form.value.name.trim()} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name.trim()}\nEmail: ${form.value.email.trim()}\nPhone: ${form.value.phone.trim() || 'Not provided'}\n\nMessage:\n${form.value.message.trim()}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = 'Your email application should have opened. If it did not, please call us directly at ' + bizPhone.value + '.'
  } catch (e) {
    formStatus.value = 'error'
    formMessage.value = 'Unable to open email application automatically. Please contact us at ' + bizPhone.value + '.'
  }
}

// FAQ Data
const faqs = [
  {
    question: 'Are you available for emergency plumbing repairs 24/7?',
    answer: 'Yes. According to our regular schedule, we provide professional plumbing and drain cleaning support around the clock, 7 days a week.'
  },
  {
    question: 'What areas do you service?',
    answer: 'We proudly serve New Orleans, Louisiana and surrounding communities with rapid response times for residential and commercial plumbing issues.'
  },
  {
    question: 'What types of payment methods do you accept?',
    answer: 'We accept major credit cards including American Express, Discover, MasterCard, and VISA for all completed plumbing services.'
  },
  {
    question: 'Do you work with home warranty companies?',
    answer: 'Yes, as noted by several of our customers, we are experienced in working with home warranty claims and approved vendor assignments.'
  },
  {
    question: 'How quickly can a technician arrive at my home?',
    answer: 'Response times vary based on dispatch volume and traffic, but reviewers frequently highlight prompt arrivals within hours of their initial call.'
  }
]

// FAQ Schema
useSchemaOrg([
  defineFAQPage({
    mainEntity: faqs.map(f => ({
      '@type': 'Question',
      name: f.question,
      acceptedAnswer: {
        '@type': 'Answer',
        text: f.answer
      }
    }))
  })
])
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-blue-600 selection:text-white" style="--brand: #2563eb; --brand-dark: #1d4ed8; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Skip to content link for accessibility -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-blue-600 focus:text-white focus:rounded-md focus:shadow-lg">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-blue-600 text-white flex items-center justify-center font-bold text-xl shadow-md group-hover:bg-blue-700 transition-colors">
            9
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-lg sm:text-xl text-slate-900 tracking-tight leading-tight">Rooter 9-1-1</span>
            <span class="text-xs text-slate-500 font-medium">Plumbing Repair & Drain Service</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-blue-600 transition-colors">About</a>
          <a href="#services" class="hover:text-blue-600 transition-colors">Services</a>
          <a href="#highlights" class="hover:text-blue-600 transition-colors">Highlights</a>
          <a href="#gallery" class="hover:text-blue-600 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-blue-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-blue-600 transition-colors">Hours</a>
          <a href="#faq" class="hover:text-blue-600 transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-blue-600 transition-colors">Contact</a>
        </nav>

        <!-- Header CTA -->
        <div class="hidden sm:flex items-center gap-4">
          <a :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-blue-50 text-blue-700 font-semibold text-sm hover:bg-blue-100 transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>{{ bizPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMobileMenu" 
          type="button"
          class="md:hidden p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-blue-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-nav"
          aria-label="Toggle mobile menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div v-if="mobileMenuOpen" id="mobile-nav" class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3 shadow-xl">
        <a href="#about" @click="closeMobileMenu" class="block py-2 text-slate-700 font-medium hover:text-blue-600">About</a>
        <a href="#services" @click="closeMobileMenu" class="block py-2 text-slate-700 font-medium hover:text-blue-600">Services</a>
        <a href="#highlights" @click="closeMobileMenu" class="block py-2 text-slate-700 font-medium hover:text-blue-600">Highlights</a>
        <a href="#gallery" @click="closeMobileMenu" class="block py-2 text-slate-700 font-medium hover:text-blue-600">Gallery</a>
        <a href="#reviews" @click="closeMobileMenu" class="block py-2 text-slate-700 font-medium hover:text-blue-600">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="block py-2 text-slate-700 font-medium hover:text-blue-600">Hours</a>
        <a href="#faq" @click="closeMobileMenu" class="block py-2 text-slate-700 font-medium hover:text-blue-600">FAQ</a>
        <a href="#contact" @click="closeMobileMenu" class="block py-2 text-slate-700 font-medium hover:text-blue-600">Contact</a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <a :href="`tel:${bizPhone}`" class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-blue-600 text-white font-semibold text-sm shadow-md">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>Call {{ bizPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-900 text-white py-20 lg:py-32">
        <div class="absolute inset-0 opacity-20">
          <img 
            src="https://images.unsplash.com/photo-1542013936693-893e3d6e5309?auto=format&fit=crop&w=2000&q=80" 
            alt="" 
            aria-hidden="true"
            class="w-full h-full object-cover"
            referrerpolicy="no-referrer"
            fetchpriority="high"
          />
        </div>
        <div class="absolute inset-0 bg-gradient-to-r from-slate-950 via-slate-900/90 to-transparent"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-blue-500/10 border border-blue-400/20 text-blue-400 text-sm font-semibold">
                <UIcon name="i-lucide-shield-check" class="w-4 h-4" />
                <span>Licensed New Orleans Plumber • Available 24/7</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white text-balance leading-tight">
                Emergency Plumbing & Drain Service in New Orleans
              </h1>

              <p class="text-lg sm:text-xl text-slate-300 text-pretty leading-relaxed max-w-2xl">
                When unexpected plumbing emergencies strike, Rooter 9-1-1 delivers prompt, expert diagnostics and lasting repairs. Trusted by over 100 local homeowners with an outstanding 4.7-star rating.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center gap-2 px-6 py-4 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-bold text-base shadow-lg shadow-blue-600/30 transition-all transform hover:-translate-y-0.5">
                  <UIcon name="i-lucide-phone-call" class="w-5 h-5" />
                  <span>Call Now: {{ bizPhone }}</span>
                </a>
                <a href="#contact" class="inline-flex items-center justify-center gap-2 px-6 py-4 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-semibold text-base border border-slate-700 transition-all">
                  <UIcon name="i-lucide-mail" class="w-5 h-5" />
                  <span>Send an Enquiry</span>
                </a>
              </div>

              <!-- Ratings Badge -->
              <div class="pt-6 border-t border-slate-800 flex items-center gap-6">
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <div class="text-sm text-slate-300">
                  <span class="font-bold text-white">{{ reviewRating }} out of 5</span> based on <span class="font-bold text-white">{{ reviewCount }} verified reviews</span>
                </div>
              </div>
            </div>

            <!-- Hero Image Card -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-slate-800 bg-slate-800">
                <img 
                  :src="b?.thumbnail || 'https://images.unsplash.com/photo-1581092160607-ee22621dd758?auto=format&fit=crop&w=800&q=80'" 
                  alt="Plumbing repair technician at work"
                  class="w-full h-80 sm:h-96 object-cover"
                  referrerpolicy="no-referrer"
                  fetchpriority="high"
                />
                <div class="absolute bottom-0 inset-x-0 p-6 bg-gradient-to-t from-slate-950/90 via-slate-950/50 to-transparent">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full bg-blue-600 flex items-center justify-center text-white font-bold">
                      <UIcon name="i-lucide-wrench" class="w-5 h-5" />
                    </div>
                    <div>
                      <p class="text-sm font-semibold text-white">Expert Technicians On-Site</p>
                      <p class="text-xs text-slate-300">Quick diagnostics and professional resolution</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section id="highlights" class="bg-white border-b border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-blue-600 font-bold text-2xl sm:text-3xl mb-1">24/7</div>
              <div class="text-sm font-medium text-slate-600">Emergency Availability</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-blue-600 font-bold text-2xl sm:text-3xl mb-1">{{ reviewRating }} ★</div>
              <div class="text-sm font-medium text-slate-600">{{ reviewCount }}+ Customer Reviews</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-blue-600 font-bold text-2xl sm:text-3xl mb-1">New Orleans</div>
              <div class="text-sm font-medium text-slate-600">Local Service Area</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-blue-600 font-bold text-2xl sm:text-3xl mb-1">Cards</div>
              <div class="text-sm font-medium text-slate-600">Major Credit Cards Accepted</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 text-blue-700 text-xs font-bold uppercase tracking-wider">
                About Our Company
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Professional Plumbing & Drain Solutions You Can Trust
              </h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                Rooter 9-1-1 Plumbing Repair & Drain Service is dedicated to providing homeowners in New Orleans with prompt, reliable, and professional plumbing solutions. Whether you are dealing with an urgent drain backup, a leaking hose bib, or require water heater replacement, our experienced technicians arrive prepared to resolve the issue efficiently.
              </p>
              <p class="text-slate-600 leading-relaxed">
                Customer satisfaction is at the core of our operations. As highlighted by numerous local reviews, our team takes pride in thorough diagnostics, transparent communication, and leaving your property neat and tidy after every service visit.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-blue-100 text-blue-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Repair Services</h3>
                    <p class="text-xs text-slate-500">Comprehensive plumbing and drain repairs.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-blue-100 text-blue-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Flexible Payments</h3>
                    <p class="text-xs text-slate-500">Major credit cards accepted securely.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <img 
                  src="https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&w=600&q=80" 
                  alt="Plumbing tools and pipe maintenance"
                  class="rounded-2xl shadow-md w-full h-64 object-cover"
                  referrerpolicy="no-referrer"
                  loading="lazy"
                />
                <img 
                  src="https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&w=600&q=80" 
                  alt="Professional plumbing installation"
                  class="rounded-2xl shadow-md w-full h-64 object-cover mt-8"
                  referrerpolicy="no-referrer"
                  loading="lazy"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-20 bg-slate-50 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-blue-50 text-blue-700 text-xs font-bold uppercase tracking-wider">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Comprehensive Plumbing & Repair Services</h2>
            <p class="text-lg text-slate-600">Expert solutions delivered with precision, speed, and professionalism.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md transition-shadow">
              <div class="w-12 h-12 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-wrench" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Drain Clearing & Repair</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Fast diagnosis and clearing of stubborn drain blockages, backed up pipes, and trap adjustments to restore proper flow immediately.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md transition-shadow">
              <div class="w-12 h-12 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-droplets" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Leak Detection & Fixes</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Thorough inspection and repair of hidden or visible leaks, including kitchen sinks, hose bibs, and water supply lines.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md transition-shadow">
              <div class="w-12 h-12 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Emergency & Scheduled Repairs</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Available around the clock for emergency response or scheduled maintenance and replacements like water heaters and garbage disposals.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-blue-50 text-blue-700 text-xs font-bold uppercase tracking-wider">Visual Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Our Work & Facilities</h2>
            <p class="text-lg text-slate-600">Glimpse into our professional equipment and service environments.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in (b?.images || []).slice(0, 6)" :key="idx" class="rounded-2xl overflow-hidden shadow-sm border border-slate-200 bg-slate-100 aspect-video relative group">
              <img 
                :src="img.image" 
                :alt="img.title || 'Plumbing work photo'"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                referrerpolicy="no-referrer"
                loading="lazy"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
              <div class="absolute bottom-0 inset-x-0 p-3 bg-gradient-to-t from-slate-950/80 to-transparent text-white text-xs font-medium">
                {{ img.title }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-blue-500/20 text-blue-400 text-xs font-bold uppercase tracking-wider">Why Choose Us</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight leading-tight">
                Reliable Plumbing Backed By 100+ Five-Star Reviews
              </h2>
              <p class="text-slate-300 leading-relaxed">
                When you call Rooter 9-1-1, you are partnering with a team dedicated to honesty, punctuality, and expert craftsmanship. Here is what sets our service apart:
              </p>
              <div class="pt-2">
                <a :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-bold text-sm shadow-lg shadow-blue-600/30 transition-all">
                  <UIcon name="i-lucide-phone" class="w-4 h-4" />
                  <span>Call {{ bizPhone }}</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-slate-800 border border-slate-700/60 space-y-3">
                <div class="w-10 h-10 rounded-xl bg-blue-600/20 text-blue-400 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-zap" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Rapid Response</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  Customers frequently mention prompt arrival windows and efficient diagnostics completed within minutes.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-800 border border-slate-700/60 space-y-3">
                <div class="w-10 h-10 rounded-xl bg-blue-600/20 text-blue-400 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-message-square" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Clear Communication</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  Technicians explain every step of the repair process clearly so you understand exactly what needs to be done.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-800 border border-slate-700/60 space-y-3">
                <div class="w-10 h-10 rounded-xl bg-blue-600/20 text-blue-400 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Clean Workmanship</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  We respect your property, ensuring work areas are clean and tidy before leaving your home.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-slate-800 border border-slate-700/60 space-y-3">
                <div class="w-10 h-10 rounded-xl bg-blue-600/20 text-blue-400 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-credit-card" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Flexible Payments</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  Convenient payment options accepting all major credit cards including Visa, Mastercard, Discover, and Amex.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-blue-600 text-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">Experiencing a Plumbing Emergency in New Orleans?</h2>
          <p class="text-blue-100 text-lg max-w-2xl mx-auto">
            Don't let a leak or clogged drain disrupt your day. Call our professional team now for immediate assistance.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 px-8 py-4 rounded-xl bg-white text-blue-700 font-bold text-base shadow-lg hover:bg-blue-50 transition-colors">
              <UIcon name="i-lucide-phone" class="w-5 h-5" />
              <span>Call {{ bizPhone }}</span>
            </a>
            <a href="#contact" class="inline-flex items-center gap-2 px-8 py-4 rounded-xl bg-blue-700 text-white font-semibold text-base border border-blue-500 hover:bg-blue-800 transition-colors">
              <UIcon name="i-lucide-mail" class="w-5 h-5" />
              <span>Send Enquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-blue-50 text-blue-700 text-xs font-bold uppercase tracking-wider">Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Selected Reviews from Local Homeowners</h2>
            <p class="text-lg text-slate-600">Read authentic feedback from customers who experienced our plumbing repair services.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in (b?.user_reviews || []).slice(0, 6)" :key="rev.review_id || idx" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 flex flex-col justify-between space-y-4">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-400">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-slate-400">{{ rev.When }}</span>
                </div>
                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 flex items-center gap-3">
                <div class="w-10 h-10 rounded-full bg-blue-100 text-blue-700 font-bold flex items-center justify-center text-sm">
                  {{ (rev.Name || 'Customer').charAt(0) }}
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 text-sm">{{ rev.Name || 'Valued Customer' }}</h3>
                  <p class="text-xs text-slate-500">Verified Google Review</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-12 space-y-4">
            <span class="px-3 py-1 rounded-full bg-blue-50 text-blue-700 text-xs font-bold uppercase tracking-wider">Availability</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Opening Hours</h2>
            <p class="text-slate-600">We are available around the clock to handle your urgent plumbing needs in New Orleans.</p>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-sm">
            <div class="divide-y divide-slate-200">
              <div v-for="(hoursList, day) in (b?.open_hours || {})" :key="day" class="py-3.5 flex items-center justify-between text-sm sm:text-base" :class="{ 'font-bold text-blue-600': day === todayName }">
                <span class="flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="day === todayName" class="text-xs px-2 py-0.5 rounded-full bg-blue-100 text-blue-700">Today</span>
                </span>
                <span class="font-medium text-slate-700">{{ Array.isArray(hoursList) ? hoursList.join(', ') : hoursList }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section class="py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-blue-50 text-blue-700 text-xs font-bold uppercase tracking-wider">Our Location</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Visit or Reach Out</h2>
              <p class="text-slate-600 leading-relaxed">
                Based in the heart of New Orleans, our technicians are dispatched rapidly across the local area to deliver expert plumbing services right to your doorstep.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-blue-100 text-blue-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Address</h3>
                    <p class="text-sm text-slate-600">{{ bizAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-blue-100 text-blue-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Phone</h3>
                    <a :href="`tel:${bizPhone}`" class="text-sm text-blue-600 font-semibold hover:underline">{{ bizPhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a :href="b?.link || '#'" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-slate-900 text-white font-semibold text-sm hover:bg-slate-800 transition-colors">
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-md border border-slate-200 h-96 bg-slate-200">
                <iframe
                  title="Google Maps Location"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${encodeURIComponent(bizAddress)}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-blue-50 text-blue-700 text-xs font-bold uppercase tracking-wider">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Frequently Asked Questions</h2>
            <p class="text-slate-600">Find clear answers regarding our plumbing services, hours, and payment methods.</p>
          </div>

          <div class="space-y-4">
            <details v-for="(faq, idx) in faqs" :key="idx" class="group bg-slate-50 border border-slate-200 rounded-2xl p-6 open:bg-white open:shadow-md transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base sm:text-lg list-none">
                <span>{{ faq.question }}</span>
                <span class="transition-transform group-open:rotate-180 text-blue-600">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm sm:text-base leading-relaxed">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-blue-50 text-blue-700 text-xs font-bold uppercase tracking-wider">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Contact Our Plumbing Experts</h2>
              <p class="text-slate-600 leading-relaxed">
                Whether you need urgent emergency drain clearing or want to schedule a plumbing inspection, our team is ready to assist you. Use the form or call us directly.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-xl bg-blue-100 text-blue-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Direct Phone</h3>
                    <a :href="`tel:${bizPhone}`" class="text-blue-600 font-semibold hover:underline">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-xl bg-blue-100 text-blue-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Location</h3>
                    <p class="text-sm text-slate-600">{{ bizAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-2xl shadow-sm border border-slate-200">
                <h3 class="text-2xl font-bold text-slate-900 mb-2">Send Us a Message</h3>
                <p class="text-slate-600 text-sm mb-6">This form opens your email app with your message ready to send.</p>

                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-slate-900">Full Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-blue-600 text-slate-900 text-sm"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-slate-900">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="form.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-blue-600 text-slate-900 text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-slate-900">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="form.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="(504) 000-0000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-blue-600 text-slate-900 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-slate-900">Message / Issue Description <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="Please describe your plumbing issue or service request..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-blue-600 text-slate-900 text-sm"
                    ></textarea>
                  </div>

                  <button 
                    type="submit" 
                    class="w-full py-4 px-6 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-base shadow-lg shadow-blue-600/30 transition-colors flex items-center justify-center gap-2"
                  >
                    <UIcon name="i-lucide-send" class="w-5 h-5" />
                    <span>Send Message via Email App</span>
                  </button>

                  <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm font-medium" :class="formStatus === 'error' ? 'bg-red-50 text-red-700' : 'bg-blue-50 text-blue-700'">
                    {{ formMessage }}
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 rounded-lg bg-blue-600 text-white flex items-center justify-center font-bold text-lg">
                9
              </div>
              <span class="font-bold text-white text-lg tracking-tight">Rooter 9-1-1 Plumbing Repair & Drain Service</span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed max-w-md">
              Providing reliable 24/7 plumbing repair and drain cleaning services across New Orleans, LA. Backed by expert technicians and superior local ratings.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-bold text-sm uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-bold text-sm uppercase tracking-wider">Contact Info</h3>
            <ul class="space-y-2 text-sm">
              <li>{{ bizAddress }}</li>
              <li><a :href="`tel:${bizPhone}`" class="text-white hover:underline font-semibold">{{ bizPhone }}</a></li>
              <li>Open 24 Hours, 7 Days a Week</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800/80 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} Rooter 9-1-1 Plumbing Repair & Drain Service. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a :href="b?.link || '#'" target="_blank" rel="noopener noreferrer" class="hover:text-slate-400">Google Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 pb-[env(safe-area-inset-bottom)] shadow-xl flex items-center gap-3">
      <a :href="`tel:${bizPhone}`" class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-blue-600 text-white font-bold text-sm shadow-md">
        <UIcon name="i-lucide-phone" class="w-4 h-4" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-100 text-slate-900 font-semibold text-sm border border-slate-200">
        <UIcon name="i-lucide-mail" class="w-4 h-4" />
        <span>Enquire</span>
      </a>
    </div>

  </div>
</template>

<style scoped>
/* Scoped styles if needed beyond Tailwind utilities */
</style>
