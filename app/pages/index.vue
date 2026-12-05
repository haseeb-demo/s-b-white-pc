<script setup lang="ts">
/**
 * S B White PC - Landing Page
 * Professional Accounting & CPA Services in Salt Lake City
 */

definePageMeta({
  colorMode: 'light'
})

// --- 1. Business Data Logic ---

const fallback = {
  title: "S B White PC",
  category: "Certified public accountant",
  categories: ["Certified public accountant"],
  address: "2195 W 5400 S #200, Salt Lake City, UT 84129",
  phone: "(801) 963-4036",
  review_count: 6,
  review_rating: 5,
  latitude: 40.6527919,
  longitude: -111.9481088,
  thumbnail: "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=5-JfFKcgamL_YVGMDd6IKg&cb_client=search.gws-prod.grass&w=408&h=240&yaw=47.13254&pitch=0&thumbfov=100",
  timezone: "America/Denver",
  complete_address: {
    street: "2195 W 5400 S #200",
    city: "Salt Lake City",
    state: "Utah",
    postal_code: "84129",
    country: "US"
  },
  open_hours: {
    "Monday": ["9 AM–5 PM"],
    "Tuesday": ["9 AM–5 PM"],
    "Wednesday": ["9 AM–5 PM"],
    "Thursday": ["9 AM–5 PM"],
    "Friday": ["9 AM–12 PM"],
    "Saturday": ["Closed"],
    "Sunday": ["Closed"]
  },
  user_reviews: [
    {
      "Name": "Gary Barker",
      "Rating": 5,
      "text_original": "The Steve White CPA firm is led by Steve himself. He's a hands-on professional that meets with clients personally. He's professional, stays up-to-date professionally & his active lifestyle includes being a Triathalon competitor.",
      "published_at": "2019-09-24T23:30:45.497767Z",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWbAxAoNY4iD2dIexl6NwXmi7dXG6qhFdIvjIc-bPUVLRHuGXg=s120-c-rp-mo-ba12-br100"
    },
    {
      "Name": "GMstought",
      "Rating": 5,
      "text_original": "Stephen took 10 min out of his busy day to give me some advice on returns that had been rejected and how I should handle it. Good dude, I would come back with actual business for sure.",
      "published_at": "2020-07-13T19:45:05.40585Z",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLnqwAp90AcGqkmdmbv3BdCSjEwY2TQBame4wpiqxbr7kHoig=s120-c-rp-mo-ba12-br100"
    },
    {
      "Name": "Daniel Sabo",
      "Rating": 5,
      "text_original": "The accounting was straight forward, professional, and affordable. I appreciate the service.",
      "published_at": "2021-03-05T12:06:49.41174Z",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXrKR5mRqTYQdxkF1SG4d0f3SaJz3UHCRGdVnORS3MiS1ua2fUk=s120-c-rp-mo-ba12-br100"
    }
  ],
  about: [
    {
      "name": "Accessibility",
      "options": [
        { "name": "Wheelchair accessible entrance", "enabled": true },
        { "name": "Wheelchair accessible parking lot", "enabled": true },
        { "name": "Wheelchair accessible restroom", "enabled": true }
      ]
    }
  ],
  emails: null
}

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value ?? fallback)

// --- 2. SEO & Metadata ---

const siteTitle = computed(() => `${b.value?.title || 'S B White PC'} | CPA in ${b.value?.complete_address?.city || 'Salt Lake City'}`)
const siteDescription = computed(() => `S B White PC provides professional, hands-on accounting and CPA services in ${b.value?.complete_address?.city || 'Salt Lake City'}. Focused on personal service and affordable, straightforward solutions.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: siteTitle,
  description: siteDescription,
  ogTitle: siteTitle,
  ogDescription: siteDescription,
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

useSchemaOrg([
  defineAccountingService({
    name: b.value?.title,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude
    },
    telephone: b.value?.phone,
    openingHours: [
      'Mo-Th 09:00-17:00',
      'Fr 09:00-12:00'
    ]
  })
])

// --- 3. Utilities & State ---

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

function cleanString(val: any): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const phoneClean = computed(() => b.value?.phone?.replace(/\D/g, '') || '')
const mapsUrl = computed(() => {
  const addr = b.value?.address
  if (!addr) return null
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}`
})

const services = [
  { title: 'Tax Planning & Preparation', desc: 'Expert guidance for individual and business tax returns, ensuring compliance and maximizing benefits.', icon: 'i-lucide-calculator' },
  { title: 'Personalized Consultations', desc: 'Hands-on meetings with clients to discuss financial goals and straightforward accounting solutions.', icon: 'i-lucide-users' },
  { title: 'CPA Advisory', desc: 'Professional advice on rejected returns and complex accounting issues from an experienced CPA.', icon: 'i-lucide-file-text' },
  { title: 'Retirement & Investment Strategy', desc: 'Insights from a professional with deep experience in retirement and financial planning advisory.', icon: 'i-lucide-trending-up' }
]

const reviews = computed(() => {
  const revs = b.value?.user_reviews || []
  return revs.filter(r => r.text_original || r.Description).slice(0, 6)
})

const accessibilityOptions = computed(() => {
  const group = b.value?.about?.find(g => g.id === 'accessibility' || g.name === 'Accessibility')
  return group?.options?.filter(o => o.enabled) || []
})

// --- 4. Template ---
</template>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-blue-100 font-sans" style="--brand: #1e3a8a; --brand-dark: #172554; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold text-(--brand-ink) tracking-tight">
          {{ b?.title || 'S B White PC' }}
        </a>

        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton v-if="b?.phone" :to="`tel:${phoneClean}`" color="blue" size="sm" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 rounded-full">
            Call Now
          </UButton>
        </nav>

        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full px-4 py-6 shadow-xl">
          <div class="flex flex-col gap-4">
            <a @click="isMenuOpen = false" href="#about" class="text-lg font-medium py-2">About</a>
            <a @click="isMenuOpen = false" href="#services" class="text-lg font-medium py-2">Services</a>
            <a @click="isMenuOpen = false" href="#reviews" class="text-lg font-medium py-2">Reviews</a>
            <a @click="isMenuOpen = false" href="#contact" class="text-lg font-medium py-2">Contact</a>
            <UButton v-if="b?.phone" :to="`tel:${phoneClean}`" block color="blue" class="bg-(--brand) text-white mt-2 py-3 rounded-xl">
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section id="hero" class="relative bg-slate-50 py-16 md:py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 relative z-10">
          <div class="grid md:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl">
              <UBadge v-if="b?.category" color="blue" variant="soft" size="lg" class="mb-6 bg-blue-100 text-blue-700 font-semibold px-4 py-1.5 rounded-full uppercase tracking-wider text-xs">
                {{ b.category }}
              </UBadge>
              <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1] mb-6">
                {{ b?.title || 'Professional Accounting Services' }}
              </h1>
              <p class="text-lg md:text-xl text-slate-600 text-pretty mb-10 leading-relaxed">
                Expert CPA services in {{ b?.complete_address?.city || 'Salt Lake City' }}. We provide straightforward, professional, and affordable accounting solutions tailored personally to you.
              </p>
              
              <div class="flex flex-wrap gap-4">
                <UButton v-if="b?.phone" :to="`tel:${phoneClean}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl shadow-lg transition-transform hover:-translate-y-0.5">
                  Get in Touch
                </UButton>
                <UButton v-if="mapsUrl" :to="mapsUrl" target="_blank" size="xl" variant="outline" class="border-slate-200 text-slate-700 hover:bg-white px-8 py-4 rounded-xl shadow-sm transition-transform hover:-translate-y-0.5">
                  Get Directions
                </UButton>
              </div>

              <div v-if="b?.review_rating" class="mt-10 flex items-center gap-3">
                <div class="flex gap-0.5">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <span class="font-semibold text-slate-900">{{ b.review_rating }}.0 Rating</span>
                <span class="text-slate-400">|</span>
                <span class="text-slate-600">{{ b.review_count || 0 }} Verified Reviews</span>
              </div>
            </div>

            <div class="relative hidden md:block">
              <div class="aspect-square bg-white rounded-3xl shadow-2xl overflow-hidden border-8 border-white">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="b?.title" 
                  class="w-full h-full object-cover" 
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full bg-linear-to-br from-blue-500 to-indigo-700 flex items-center justify-center">
                  <UIcon name="i-lucide-building-2" class="size-32 text-white/20" />
                </div>
              </div>
              <!-- Decorative elements -->
              <div class="absolute -bottom-6 -right-6 size-32 bg-blue-100 rounded-full blur-3xl opacity-60"></div>
              <div class="absolute -top-6 -left-6 size-48 bg-indigo-100 rounded-full blur-3xl opacity-60"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 border-y border-slate-100 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <div class="text-sm text-slate-500 mb-1 font-medium">Experience</div>
              <div class="text-lg font-bold text-slate-900">Decades of CPA Expertise</div>
            </div>
            <div class="text-center md:text-left border-l border-slate-100 pl-8">
              <div class="text-sm text-slate-500 mb-1 font-medium">Service</div>
              <div class="text-lg font-bold text-slate-900">Hands-on Personal Support</div>
            </div>
            <div class="text-center md:text-left border-l border-slate-100 pl-8">
              <div class="text-sm text-slate-500 mb-1 font-medium">Location</div>
              <div class="text-lg font-bold text-slate-900">{{ b?.complete_address?.city || 'Salt Lake City' }}, UT</div>
            </div>
            <div class="text-center md:text-left border-l border-slate-100 pl-8">
              <div class="text-sm text-slate-500 mb-1 font-medium">Focus</div>
              <div class="text-lg font-bold text-slate-900">Affordable & Straightforward</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 scroll-mt-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Expert Accounting with a Personal Touch</h2>
              <div class="space-y-4 text-lg text-slate-600 leading-relaxed">
                <p>
                  At S B White PC, we believe that professional accounting should be accessible and straightforward. Led by Steve White, our firm is built on decades of experience and a commitment to personal, hands-on service.
                </p>
                <p>
                  Unlike larger firms, we take the time to meet with every client personally, staying up-to-date with the latest professional standards to ensure your financial needs are met with precision and care. Whether you're an individual or a small business, we provide the expert guidance you need to navigate tax complexities with confidence.
                </p>
              </div>

              <div v-if="accessibilityOptions.length > 0" class="mt-10">
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-4">Our Facility</h3>
                <div class="flex flex-wrap gap-3">
                  <div v-for="opt in accessibilityOptions" :key="opt.name" class="flex items-center gap-2 bg-slate-50 border border-slate-100 px-4 py-2 rounded-lg text-sm text-slate-700">
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600" />
                    {{ opt.name }}
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-slate-900 rounded-3xl p-10 text-white relative overflow-hidden">
              <UIcon name="i-lucide-quote" class="absolute -top-4 -left-4 size-24 text-white/5" />
              <div class="relative z-10">
                <p class="text-xl italic font-medium leading-relaxed mb-8">
                  "Steve is a hands-on professional that meets with clients personally. He's professional, stays up-to-date professionally... those are attributes that led me to recommend Steve."
                </p>
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-blue-600 rounded-full flex items-center justify-center font-bold text-lg">G</div>
                  <div>
                    <div class="font-bold">Gary Barker</div>
                    <div class="text-blue-300 text-sm">Financial Professional</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-slate-50 scroll-mt-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Comprehensive CPA Services</h2>
            <p class="text-lg text-slate-600">We offer a range of specialized accounting services designed to provide clarity and financial peace of mind.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-all group">
              <div class="size-12 bg-blue-50 text-blue-600 rounded-xl flex items-center justify-center mb-6 group-hover:bg-blue-600 group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div class="mt-16 bg-white rounded-3xl p-8 md:p-12 border border-slate-100 flex flex-col md:flex-row items-center justify-between gap-8">
            <div class="max-w-xl">
              <h3 class="text-2xl font-bold mb-2">Need advice on a specific issue?</h3>
              <p class="text-slate-600">Many of our clients come to us for specialized advice on rejected returns or complex financial planning. We're here to help.</p>
            </div>
            <UButton v-if="b?.phone" :to="`tel:${phoneClean}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl shadow-lg shrink-0">
              Speak with a CPA
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-white scroll-mt-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Trusted by the Community</h2>
              <p class="text-lg text-slate-600">With a perfect 5.0 rating, we take pride in the long-term relationships we've built with our clients in Salt Lake City.</p>
            </div>
            <div class="bg-slate-50 px-6 py-4 rounded-2xl border border-slate-100 flex items-center gap-4">
              <div class="text-4xl font-black text-slate-900">5.0</div>
              <div>
                <div class="flex gap-0.5 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                </div>
                <div class="text-xs font-bold text-slate-500 uppercase tracking-tighter">Verified Google Rating</div>
              </div>
            </div>
          </div>

          <div v-if="reviews.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in reviews" :key="review.Name" class="p-8 rounded-3xl bg-slate-50 border border-slate-100 flex flex-col h-full">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="border border-white" />
                <div>
                  <div class="font-bold text-slate-900 leading-tight">{{ review.Name }}</div>
                  <div class="flex gap-0.5">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-amber-400 text-amber-400" />
                  </div>
                </div>
              </div>
              <blockquote class="text-slate-700 leading-relaxed italic grow">
                "{{ review.text_original || review.Description }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-12">
            <!-- Hours -->
            <div class="bg-white p-8 md:p-12 rounded-3xl border border-slate-100 shadow-sm">
              <h2 class="text-2xl font-bold text-slate-900 mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
                Office Hours
              </h2>
              <div class="space-y-4">
                <div 
                  v-for="(hours, day) in b?.open_hours" 
                  :key="day"
                  class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0"
                  :class="{ 'bg-blue-50/50 -mx-4 px-4 rounded-lg font-bold text-(--brand-ink)': todayDay === day }"
                >
                  <span class="text-slate-600" :class="{ 'text-slate-900': todayDay === day }">{{ day }}</span>
                  <span class="text-slate-900">
                    {{ Array.isArray(hours) ? hours[0] : (hours || 'Closed') }}
                    <UBadge v-if="todayDay === day" size="xs" variant="soft" color="blue" class="ml-2 uppercase text-[10px]">Today</UBadge>
                  </span>
                </div>
              </div>
              <p class="mt-8 text-sm text-slate-500 italic">
                Office hours in America/Denver timezone.
              </p>
            </div>

            <!-- Contact/Location -->
            <div id="contact" class="flex flex-col gap-6">
              <div class="bg-(--brand) p-8 md:p-12 rounded-3xl text-white relative overflow-hidden">
                <UIcon name="i-lucide-map-pin" class="absolute -bottom-4 -right-4 size-32 text-white/10" />
                <h2 class="text-2xl font-bold mb-8">Visit Our Office</h2>
                <div class="space-y-6">
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-map-pin" class="size-6 shrink-0 text-blue-200" />
                    <div class="text-lg leading-snug">
                      {{ b?.address || '2195 W 5400 S #200, Salt Lake City, UT 84129' }}
                    </div>
                  </div>
                  <div v-if="b?.phone" class="flex gap-4">
                    <UIcon name="i-lucide-phone" class="size-6 shrink-0 text-blue-200" />
                    <div class="text-lg">
                      {{ b.phone }}
                    </div>
                  </div>
                </div>
                <div class="mt-10 flex flex-wrap gap-4">
                  <UButton v-if="b?.phone" :to="`tel:${phoneClean}`" size="lg" class="bg-white text-(--brand-ink) hover:bg-slate-100 font-bold px-8 rounded-xl shadow-lg">
                    Call Now
                  </UButton>
                  <UButton v-if="mapsUrl" :to="mapsUrl" target="_blank" size="lg" class="bg-blue-800 text-white hover:bg-blue-900 border border-blue-700 px-8 rounded-xl">
                    Get Directions
                  </UButton>
                </div>
              </div>

              <!-- Map Embed -->
              <div class="bg-slate-200 rounded-3xl h-[300px] overflow-hidden border border-slate-100 grayscale hover:grayscale-0 transition-all">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_ACTUAL_KEY&q=${b.latitude},${b.longitude}`"
                ></iframe>
                <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center p-12 text-center">
                  <div>
                    <UIcon name="i-lucide-map" class="size-12 text-slate-300 mx-auto mb-4" />
                    <p class="text-slate-500 font-medium">{{ b?.address }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-6">
            <details class="group bg-slate-50 p-6 rounded-2xl border border-slate-100">
              <summary class="list-none flex items-center justify-between cursor-pointer font-bold text-lg text-slate-900">
                What areas do you serve?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                We are based in Salt Lake City, Utah, but we provide professional CPA and accounting services to clients across the region.
              </div>
            </details>

            <details class="group bg-slate-50 p-6 rounded-2xl border border-slate-100">
              <summary class="list-none flex items-center justify-between cursor-pointer font-bold text-lg text-slate-900">
                Do I need to book an appointment?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                Yes, as Steve White meets with clients personally to ensure high-quality, hands-on service, we recommend calling ahead to schedule a consultation.
              </div>
            </details>

            <details class="group bg-slate-50 p-6 rounded-2xl border border-slate-100">
              <summary class="list-none flex items-center justify-between cursor-pointer font-bold text-lg text-slate-900">
                What information should I bring?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                Typically, you should bring your most recent tax returns, income statements, and any relevant financial documents related to your enquiry. We'll provide a specific list when you book.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12 border-b border-slate-800 pb-12">
          <div class="col-span-2 lg:col-span-1">
            <div class="text-white text-xl font-bold mb-6 tracking-tight">{{ b?.title || 'S B White PC' }}</div>
            <p class="text-sm leading-relaxed mb-6">
              Providing professional, affordable, and straightforward accounting and CPA services in Salt Lake City.
            </p>
            <div v-if="b?.phone" class="text-white font-bold text-lg">{{ b.phone }}</div>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Location</h4>
            <address class="not-italic text-sm space-y-4">
              <p>{{ b?.complete_address?.street || '2195 W 5400 S #200' }}</p>
              <p>{{ b?.complete_address?.city || 'Salt Lake City' }}, {{ b?.complete_address?.state || 'UT' }} {{ b?.complete_address?.postal_code || '84129' }}</p>
              <a v-if="mapsUrl" :href="mapsUrl" target="_blank" class="inline-flex items-center gap-2 text-blue-400 hover:text-blue-300">
                <UIcon name="i-lucide-external-link" class="size-4" />
                Open in Maps
              </a>
            </address>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Tax Season Hours</h4>
            <p class="text-sm leading-relaxed">
              Mon–Thu: 9 AM – 5 PM<br>
              Fri: 9 AM – 12 PM<br>
              Sat–Sun: Closed
            </p>
            <div class="mt-6 flex items-center gap-2">
              <div class="size-2 rounded-full bg-blue-500 animate-pulse"></div>
              <span class="text-xs uppercase tracking-widest font-bold">Local CPA Office</span>
            </div>
          </div>
        </div>

        <div class="flex flex-col md:flex-row justify-between items-center gap-6 text-xs font-medium uppercase tracking-wider">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'S B White PC' }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span class="text-slate-600">Professional CPA in Utah</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 px-4 pb-[calc(1rem+env(safe-area-inset-bottom))] pointer-events-none">
      <div class="max-w-md mx-auto flex gap-3 pointer-events-auto">
        <UButton v-if="b?.phone" :to="`tel:${phoneClean}`" block size="xl" class="bg-(--brand) text-white font-bold shadow-2xl grow rounded-2xl py-4">
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call Firm
        </UButton>
        <UButton v-if="mapsUrl" :to="mapsUrl" target="_blank" size="xl" class="bg-white text-slate-900 border border-slate-200 shadow-2xl px-5 rounded-2xl py-4">
          <UIcon name="i-lucide-map-pin" />
        </UButton>
      </div>
    </div>

    <!-- Hidden Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 bg-(--brand) text-white px-4 py-2 rounded-lg z-[100]">
      Skip to content
    </a>

  </div>
</template>

<style>
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}
</style>
