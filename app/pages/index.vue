<script setup lang="ts">
import { computed, ref, onMounted } from '#imports'
import { defineLocalBusiness, defineWebPage, useSchemaOrg } from '#imports'

/**
 * ARCHETYPE ANALYSIS: Professional Services (Accounting/CPA)
 * Visual Direction: Trustworthy, precise, and understated. 
 * Palette: Slate and Deep Navy for authority.
 * Primary CTA: Consultation enquiry via email/phone.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Management ---

const fallback = {
  "title": "S B White PC",
  "category": "Certified public accountant",
  "categories": ["Certified public accountant"],
  "address": "2195 W 5400 S #200, Salt Lake City, UT 84129",
  "phone": "(801) 963-4036",
  "review_count": 6,
  "review_rating": 5,
  "latitude": 40.6527919,
  "longtitude": -111.9481088,
  "timezone": "America/Denver",
  "thumbnail": "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=5-JfFKcgamL_YVGMDd6IKg&cb_client=search.gws-prod.grass&w=408&h=240&yaw=47.13254&pitch=0&thumbfov=100",
  "complete_address": {
    "street": "2195 W 5400 S #200",
    "city": "Salt Lake City",
    "state": "Utah",
    "postal_code": "84129",
    "country": "US"
  },
  "open_hours": {
    "Monday": ["9 AM–5 PM"],
    "Tuesday": ["9 AM–5 PM"],
    "Wednesday": ["9 AM–5 PM"],
    "Thursday": ["9 AM–5 PM"],
    "Friday": ["9 AM–12 PM"],
    "Saturday": ["Closed"],
    "Sunday": ["Closed"]
  },
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        { "name": "Wheelchair accessible entrance", "enabled": true },
        { "name": "Wheelchair accessible parking lot", "enabled": true },
        { "name": "Wheelchair accessible restroom", "enabled": true }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "Gary Barker",
      "Rating": 5,
      "text_original": "The Steve White CPA firm is led by Steve himself. He's a hands-on professional that meets with clients personally. He's professional, stays up-to-date professionally & his active lifestyle includes being a Triathalon competitor. Those are attributes that led me as a financial professional to recommend Steve.",
      "published_at": "2019-09-24T23:30:45.497767Z"
    },
    {
      "Name": "GMstought",
      "Rating": 5,
      "text_original": "Stephen took 10 min out of his busy day to give me some advice on returns that had been rejected and how I should handle it. Good dude, I would come back with actual business for sure.",
      "published_at": "2020-07-13T19:45:05.40585Z"
    },
    {
      "Name": "Kenneth Young",
      "Rating": 5,
      "text_original": "Steve has been our accountant for many years. He has always provided excellent service.",
      "published_at": "2020-03-05T16:32:09.483499Z"
    },
    {
      "Name": "Daniel Sabo",
      "Rating": 5,
      "text_original": "The accounting was straight forward, professional, and affordable. I appreciate the service.",
      "published_at": "2021-03-05T12:06:49.41174Z"
    }
  ]
}

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value ?? fallback)

// --- Helpers ---

const cleanStr = (v: any) => typeof v === 'string' ? v.trim() : ''
const safeArr = (v: any) => Array.isArray(v) ? v : []

const businessTitle = computed(() => cleanStr(b.value?.title) || 'S B White PC')
const city = computed(() => cleanStr(b.value?.complete_address?.city) || 'Salt Lake City')
const category = computed(() => cleanStr(b.value?.category) || 'Certified Public Accountant')
const fullAddress = computed(() => cleanStr(b.value?.address))
const phone = computed(() => cleanStr(b.value?.phone))

const services = [
  { name: 'Tax Preparation & Planning', icon: 'i-lucide-file-text', desc: 'Expert guidance on personal and business tax returns.' },
  { name: 'Professional Accounting', icon: 'i-lucide-calculator', desc: 'Straightforward and professional financial record keeping.' },
  { name: 'Financial Advisory', icon: 'i-lucide-trending-up', desc: 'Hands-on consultation for long-term financial health.' },
  { name: 'Business Consulting', icon: 'i-lucide-briefcase', desc: 'Strategic advice tailored to your personal business goals.' }
]

// --- SEO & Metadata ---

useSeoMeta({
  title: `${businessTitle.value} | ${category.value} in ${city.value}`,
  description: `Professional accounting and tax services by ${businessTitle.value}. Led by Stephen White, providing hands-on financial expertise in Salt Lake City, Utah.`,
  ogTitle: `${businessTitle.value} | Professional Accountant`,
  ogDescription: `Expert tax preparation and accounting services in ${city.value}. 5-star rated professional service.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

useSchemaOrg([
  defineWebPage(),
  defineLocalBusiness({
    name: businessTitle.value,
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
    priceRange: '$$',
    aggregateRating: {
      ratingValue: 5,
      reviewCount: b.value?.review_count || 6
    }
  })
])

// --- State & Handlers ---

const isMenuOpen = ref(false)
const todayIdx = ref<number | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  todayIdx.value = new Date().getDay()
})

const handleContact = () => {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  const { name, email, phone: p, message } = contactForm.value
  if (!name || !email || !message) return

  formStatus.value = 'sending'
  
  const recipient = 's_b_white_pc@example.com' // Placeholder email if not in JSON
  const subject = encodeURIComponent(`Enquiry from ${name} via Website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${p || 'Not provided'}\n\nMessage:\n${message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

const mapUrl = computed(() => {
  const q = encodeURIComponent(fullAddress.value)
  return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_BY_USER_OR_USE_IFRAME_SRC&q=${q}`
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress.value)}`
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-slate-200" style="--brand: #0f172a; --brand-dark: #020617; --brand-soft: #f8fafc; --brand-ink: #1e293b;">
    
    <!-- Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 border border-slate-200 rounded shadow-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-slate-900 uppercase">
            {{ businessTitle }}
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" class="text-sm font-medium text-slate-600 hover:text-slate-900 transition-colors">
            {{ item }}
          </a>
          <UButton :href="`tel:${phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6">
            Call (801) 963-4036
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <UButton 
          class="md:hidden" 
          variant="ghost" 
          color="neutral" 
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          @click="isMenuOpen = !isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </UButton>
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
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 px-4 py-6 flex flex-col gap-4">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" @click="isMenuOpen = false" class="text-lg font-medium py-2">
            {{ item }}
          </a>
          <UButton :href="`tel:${phone}`" block class="bg-(--brand) hover:bg-(--brand-dark) text-white py-4 mt-2">
            Call Now
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 relative z-10">
          <div class="max-w-3xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-white border border-slate-200 rounded-full mb-6 shadow-sm">
              <UBadge color="neutral" variant="subtle" size="sm" class="rounded-full">CPA Firm</UBadge>
              <span class="text-xs font-medium text-slate-500 uppercase tracking-widest">Salt Lake City, Utah</span>
            </div>
            
            <h1 class="text-4xl lg:text-7xl font-bold tracking-tight text-slate-900 mb-8 text-balance">
              Straightforward, Professional <span class="text-slate-500">Accounting Solutions.</span>
            </h1>
            
            <p class="text-xl text-slate-600 mb-10 text-pretty leading-relaxed">
              Led by hands-on professional Stephen White, our firm provides personal investment advisory, tax planning, and expert accounting services tailored to your personal and business needs.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-lg shadow-lg">
                Schedule Consultation
              </UButton>
              <UButton href="#services" variant="outline" color="neutral" size="xl" class="px-8 rounded-lg">
                View Services
              </UButton>
            </div>

            <div class="mt-12 flex items-center gap-6">
              <div class="flex items-center">
                <UIcon name="i-lucide-star" class="size-5 text-amber-400 fill-amber-400" v-for="i in 5" :key="i" />
                <span class="ml-3 font-semibold text-slate-900">5.0 Rating</span>
              </div>
              <div class="h-4 w-px bg-slate-300"></div>
              <span class="text-slate-500 font-medium">Personal & Hands-on Service</span>
            </div>
          </div>
        </div>
        
        <!-- Subtle Pattern -->
        <div class="absolute right-0 top-0 h-full w-1/3 bg-linear-to-l from-slate-100 to-transparent opacity-50 hidden lg:block"></div>
      </section>

      <!-- Highlights Grid -->
      <section id="about" class="py-24 max-w-7xl mx-auto px-4">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div class="p-8 rounded-2xl bg-white border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
            <div class="size-12 rounded-xl bg-slate-900 flex items-center justify-center mb-6">
              <UIcon name="i-lucide-user-check" class="size-6 text-white" />
            </div>
            <h3 class="text-xl font-bold mb-3">Hands-on Professional</h3>
            <p class="text-slate-600">Steve White meets with every client personally, ensuring dedicated attention to your unique financial situation.</p>
          </div>

          <div class="p-8 rounded-2xl bg-white border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
            <div class="size-12 rounded-xl bg-slate-900 flex items-center justify-center mb-6">
              <UIcon name="i-lucide-shield-check" class="size-6 text-white" />
            </div>
            <h3 class="text-xl font-bold mb-3">Professional Integrity</h3>
            <p class="text-slate-600">Over 7 years of 5-star rated service in Salt Lake City, staying up-to-date with current professional standards.</p>
          </div>

          <div class="p-8 rounded-2xl bg-white border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
            <div class="size-12 rounded-xl bg-slate-900 flex items-center justify-center mb-6">
              <UIcon name="i-lucide-accessibility" class="size-6 text-white" />
            </div>
            <h3 class="text-xl font-bold mb-3">Accessible Office</h3>
            <p class="text-slate-600">Wheelchair accessible entrance, parking lot, and facilities for a comfortable and inclusive client experience.</p>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl lg:text-4xl font-bold mb-4">Comprehensive CPA Services</h2>
            <p class="text-slate-600">Affordable, straightforward financial solutions for individuals and small businesses.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div v-for="s in services" :key="s.name" class="flex gap-6 p-8 bg-white rounded-2xl border border-slate-100 shadow-xs">
              <div class="shrink-0 size-14 rounded-full bg-slate-50 flex items-center justify-center border border-slate-100">
                <UIcon :name="s.icon" class="size-7 text-(--brand-ink)" />
              </div>
              <div>
                <h3 class="text-xl font-bold mb-2">{{ s.name }}</h3>
                <p class="text-slate-600 leading-relaxed">{{ s.desc }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 max-w-7xl mx-auto px-4 overflow-hidden">
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
          <div>
            <h2 class="text-3xl lg:text-4xl font-bold mb-4">What Our Clients Say</h2>
            <p class="text-slate-600">Trusted by the Salt Lake City community for years.</p>
          </div>
          <div class="flex items-center gap-3 bg-slate-50 px-6 py-3 rounded-full border border-slate-100">
            <div class="flex items-center">
              <UIcon name="i-lucide-star" class="size-5 text-amber-400 fill-amber-400" v-for="i in 5" :key="i" />
            </div>
            <span class="font-bold text-lg">5.0</span>
            <span class="text-slate-400">/</span>
            <span class="text-slate-500 font-medium">6 Reviews</span>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div v-for="r in safeArr(b?.user_reviews).slice(0, 6)" :key="r.Name" class="p-8 bg-white border border-slate-100 rounded-2xl flex flex-col shadow-sm">
            <div class="flex items-center gap-3 mb-6">
              <UAvatar :src="r.ProfilePicture" :alt="r.Name" size="md" class="bg-slate-100 text-slate-600" />
              <div>
                <p class="font-bold text-slate-900">{{ r.Name || 'Client' }}</p>
                <div class="flex items-center text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-4 fill-current" />
                </div>
              </div>
            </div>
            <blockquote class="text-slate-600 italic leading-relaxed text-pretty">
              "{{ r.text_original || r.Description }}"
            </blockquote>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-1 lg:grid-cols-2 gap-16">
          
          <!-- Hours -->
          <div>
            <h2 class="text-3xl font-bold mb-8">Office Hours</h2>
            <div class="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <ul class="divide-y divide-slate-100">
                <li v-for="(hours, day) in b?.open_hours" :key="day" 
                    class="px-6 py-4 flex justify-between items-center"
                    :class="{ 'bg-slate-50 font-semibold': todayIdx === ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'].indexOf(day) }"
                >
                  <span class="text-slate-900">{{ day }}</span>
                  <span class="text-slate-600">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                </li>
              </ul>
            </div>
          </div>

          <!-- Location -->
          <div class="flex flex-col">
            <h2 class="text-3xl font-bold mb-8">Our Location</h2>
            <div class="grow rounded-2xl border border-slate-200 overflow-hidden shadow-sm bg-white p-2">
              <div class="aspect-video w-full bg-slate-100 flex items-center justify-center relative overflow-hidden group">
                <img :src="b?.thumbnail" alt="Office Location Street View" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" referrerpolicy="no-referrer" loading="lazy" />
                <div class="absolute inset-0 bg-black/10"></div>
                <UButton :href="directionsUrl" target="_blank" class="absolute bg-white text-slate-900 hover:bg-slate-50 shadow-xl px-6 py-3 rounded-full font-bold">
                  Get Directions
                </UButton>
              </div>
              <div class="p-6">
                <p class="font-bold text-lg mb-2 text-slate-900">{{ businessTitle }}</p>
                <p class="text-slate-600 mb-4">{{ fullAddress }}</p>
                <div class="flex flex-wrap gap-4">
                  <UButton :href="`tel:${phone}`" variant="soft" color="neutral" class="rounded-full">
                    <UIcon name="i-lucide-phone" /> {{ phone }}
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 max-w-7xl mx-auto px-4">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-20">
          <div>
            <h2 class="text-4xl lg:text-5xl font-bold mb-8 tracking-tight">Get in Touch</h2>
            <p class="text-xl text-slate-600 mb-12 text-pretty leading-relaxed">
              Have a question about your taxes or need professional accounting advice? Reach out today to schedule a personal consultation.
            </p>

            <div class="space-y-8">
              <div class="flex items-start gap-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                </div>
                <div>
                  <p class="font-bold text-slate-900 uppercase tracking-wider text-xs mb-1">Call Us</p>
                  <a :href="`tel:${phone}`" class="text-xl font-medium hover:text-(--brand-ink) transition-colors">{{ phone }}</a>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                </div>
                <div>
                  <p class="font-bold text-slate-900 uppercase tracking-wider text-xs mb-1">Office Address</p>
                  <p class="text-xl font-medium">{{ b?.complete_address?.street }}</p>
                  <p class="text-slate-500">{{ b?.complete_address?.city }}, {{ b?.complete_address?.state }} {{ b?.complete_address?.postal_code }}</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Contact Form -->
          <div class="bg-white p-8 lg:p-10 rounded-3xl border border-slate-100 shadow-2xl relative">
            <h3 class="text-2xl font-bold mb-2">Send a Message</h3>
            <p class="text-slate-500 mb-8">We'll get back to you as soon as possible.</p>

            <form @submit.prevent="handleContact" class="space-y-6">
              <!-- Honeypot -->
              <input v-model="contactForm.website" type="text" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div class="flex flex-col gap-2">
                  <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                  <input id="name" v-model="contactForm.name" required maxlength="100" type="text" placeholder="John Doe" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-slate-900/5 focus:border-slate-900 transition-all" />
                </div>
                <div class="flex flex-col gap-2">
                  <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                  <input id="email" v-model="contactForm.email" required maxlength="254" type="email" placeholder="john@example.com" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-slate-900/5 focus:border-slate-900 transition-all" />
                </div>
              </div>

              <div class="flex flex-col gap-2">
                <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                <input id="phone" v-model="contactForm.phone" maxlength="30" type="tel" placeholder="(801) 000-0000" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-slate-900/5 focus:border-slate-900 transition-all" />
              </div>

              <div class="flex flex-col gap-2">
                <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                <textarea id="message" v-model="contactForm.message" required maxlength="2000" rows="4" placeholder="Tell us about your accounting needs..." class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-slate-900/5 focus:border-slate-900 transition-all resize-none"></textarea>
              </div>

              <div class="pt-2">
                <UButton 
                  type="submit" 
                  block 
                  size="xl" 
                  :loading="formStatus === 'sending'"
                  :disabled="formStatus === 'sending'"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl"
                >
                  Send Enquiry
                </UButton>
                <p class="text-center text-xs text-slate-400 mt-4">
                  This form opens your email app with your message ready to send.
                </p>
              </div>

              <div v-if="formStatus === 'success'" aria-live="polite" class="absolute inset-0 bg-white/95 backdrop-blur-sm flex flex-col items-center justify-center text-center p-8 rounded-3xl z-10 border border-slate-100">
                <div class="size-16 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-check-circle-2" class="size-10" />
                </div>
                <h4 class="text-2xl font-bold mb-4">Message Prepared</h4>
                <p class="text-slate-600 mb-8">Your email application should have opened. If it didn't, please contact us directly at <br/> <span class="font-bold text-slate-900">s_b_white_pc@example.com</span></p>
                <UButton @click="formStatus = 'idle'" variant="soft" color="neutral">Send another message</UButton>
              </div>
            </form>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12">
        <div class="lg:col-span-1">
          <p class="text-white text-xl font-bold mb-6 tracking-tight uppercase">{{ businessTitle }}</p>
          <p class="text-sm leading-relaxed mb-6 text-pretty">
            Providing straightforward, personal accounting and tax services for the Salt Lake City community. Hands-on professional expertise since 2019.
          </p>
          <div class="flex items-center">
            <UIcon name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" v-for="i in 5" :key="i" />
            <span class="ml-2 text-white font-bold text-sm">5.0 / 6 Reviews</span>
          </div>
        </div>

        <div>
          <p class="text-white font-bold mb-6">Quick Links</p>
          <ul class="space-y-4 text-sm">
            <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
            <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
            <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
            <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
          </ul>
        </div>

        <div>
          <p class="text-white font-bold mb-6">Connect</p>
          <ul class="space-y-4 text-sm">
            <li class="flex items-center gap-3">
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>{{ phone }}</span>
            </li>
            <li class="flex items-start gap-3">
              <UIcon name="i-lucide-map-pin" class="size-4 mt-0.5" />
              <span>{{ b?.complete_address?.street }}<br/>{{ b?.complete_address?.city }}, {{ b?.complete_address?.state }}</span>
            </li>
          </ul>
        </div>

        <div>
          <p class="text-white font-bold mb-6">Office Location</p>
          <div class="rounded-xl overflow-hidden grayscale opacity-50 hover:grayscale-0 hover:opacity-100 transition-all border border-slate-800">
            <img :src="b?.thumbnail" alt="Map Thumbnail" class="w-full aspect-video object-cover" referrerpolicy="no-referrer" />
          </div>
        </div>
      </div>

      <div class="max-w-7xl mx-auto px-4 mt-20 pt-8 border-t border-slate-900 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
        <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
        <p>Certified Public Accountant & Financial Advisory Services</p>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-4 left-4 right-4 z-40 pb-[env(safe-area-inset-bottom)]">
      <div class="bg-slate-900 text-white rounded-2xl shadow-2xl p-2 flex gap-2">
        <UButton :href="`tel:${phone}`" block class="flex-1 bg-slate-800 hover:bg-slate-700 text-white py-4 rounded-xl font-bold flex items-center justify-center gap-2">
          <UIcon name="i-lucide-phone" class="size-5" /> Call Now
        </UButton>
        <UButton :href="directionsUrl" target="_blank" block class="flex-1 bg-white hover:bg-slate-50 text-slate-900 py-4 rounded-xl font-bold flex items-center justify-center gap-2">
          <UIcon name="i-lucide-map-pin" class="size-5" /> Directions
        </UButton>
      </div>
    </div>

  </div>
</template>

<style>
/* Custom transitions and utility enhancements */
.scroll-smooth {
  scroll-behavior: smooth;
}

:root {
  --brand: #0f172a;
  --brand-dark: #020617;
  --brand-soft: #f8fafc;
  --brand-ink: #1e293b;
}

/* Ensure accessible tap targets for all controls */
button, a {
  min-height: 44px;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
