<script setup lang="ts">
/**
 * Business: S B White PC
 * Archetype: Professional Services (CPA)
 * Location: Salt Lake City, UT
 */

definePageMeta({
  colorMode: 'light',
})

const business = {
  title: "S B White PC",
  category: "Certified public accountant",
  categories: ["Certified public accountant"],
  address: "2195 W 5400 S #200, Salt Lake City, UT 84129",
  complete_address: {
    street: "2195 W 5400 S #200",
    city: "Salt Lake City",
    state: "Utah",
    postal_code: "84129",
    country: "US"
  },
  phone: "(801) 963-4036",
  latitude: 40.6527919,
  longitude: -111.9481088,
  review_rating: 5,
  review_count: 6,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 6 },
  timezone: "America/Denver",
  thumbnail: "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=5-JfFKcgamL_YVGMDd6IKg&cb_client=search.gws-prod.grass&w=1200&h=600&yaw=47.13254&pitch=0&thumbfov=100",
  open_hours: {
    "Monday": ["9 AM–5 PM"],
    "Tuesday": ["9 AM–5 PM"],
    "Wednesday": ["9 AM–5 PM"],
    "Thursday": ["9 AM–5 PM"],
    "Friday": ["9 AM–12 PM"],
    "Saturday": ["Closed"],
    "Sunday": ["Closed"]
  },
  about_accessibility: [
    "Wheelchair accessible entrance",
    "Wheelchair accessible parking lot",
    "Wheelchair accessible restroom"
  ],
  user_reviews: [
    {
      Name: "Gary Barker",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWbAxAoNY4iD2dIexl6NwXmi7dXG6qhFdIvjIc-bPUVLRHuGXg=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "The Steve White CPA firm is led by Steve himself. He's a hands-on professional that meets with clients personally. He's professional, stays up-to-date professionally & his active lifestyle includes being a Triathalon competitor. Those are attributes that led me as a financial professional prior to my retirement as an investment adviser & financial planner to recommend Steve.",
      published_at: "2019-09-24T23:30:45.497767Z"
    },
    {
      Name: "GMstought",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLnqwAp90AcGqkmdmbv3BdCSjEwY2TQBame4wpiqxbr7kHoig=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Stephen took 10 min out of his busy day (2 days before tax day) to give me some advice on returns that had been rejected and how I should handle it. Good dude, I would come back with actual business for sure.",
      published_at: "2020-07-13T19:45:05.40585Z"
    },
    {
      Name: "Kenneth Young",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjU6dc9g8REFHOeSVwLGd0HcniWFYtUE5oJrnABQMlQBHrufbC_h=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Steve has been our accountant for many years. He has always provided excellent service.",
      published_at: "2020-03-05T16:32:09.483499Z"
    },
    {
      Name: "Daniel Sabo",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXrKR5mRqTYQdxkF1SG4d0f3SaJz3UHCRGdVnORS3MiS1ua2fUk=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "The accounting was straight forward, professional, and affordable, although this review is a couple of years late. I appreciate the service.",
      published_at: "2021-03-05T12:06:49.41174Z"
    }
  ]
}

// Brand Colors (Indigo-based for Trust and Professionalism)
const brandStyles = {
  '--brand': '#4f46e5',
  '--brand-dark': '#4338ca',
  '--brand-soft': '#f5f3ff',
  '--brand-ink': '#312e81',
}

// Computed Data
const phoneLink = computed(() => `tel:+1${business.phone.replace(/\D/g, '')}`)
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`)
const mapIframeUrl = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`)

const currentDay = ref<string | null>(null)
onMounted(() => {
  try {
    currentDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  } catch (e) {
    currentDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// SEO
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | Certified Public Accountant in Salt Lake City`,
  description: `Professional, hands-on accounting services led by Stephen White. Serving Salt Lake City with straightforward tax and financial solutions. 5.0 rated on Google.`,
  ogTitle: `${business.title} | CPA in Salt Lake City, Utah`,
  ogDescription: `Professional, hands-on accounting services led by Stephen White. 5.0 rated CPA firm in Salt Lake City.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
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
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.state,
      postalCode: business.complete_address.postal_code,
      addressCountry: 'US',
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
])

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Hours', href: '#hours' },
  { name: 'Contact', href: '#contact' },
]

const formatDate = (isoString: string) => {
  const d = new Date(isoString)
  return d.toLocaleDateString('en-US', { month: 'long', year: 'numeric' })
}

const showImage = ref(true)
const onImageError = () => { showImage.value = false }
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh font-sans text-gray-900 bg-white selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16">
          <div class="flex items-center">
            <a href="#home" class="text-xl font-serif font-bold text-(--brand-ink) tracking-tight">
              {{ business.title }}
            </a>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center space-x-8">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-gray-600 hover:text-(--brand) transition-colors">
              {{ link.name }}
            </a>
            <a :href="phoneLink" class="inline-flex items-center px-4 py-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg transition-all shadow-sm">
              <UIcon name="i-lucide-phone" class="mr-2 size-4" />
              Call Now
            </a>
          </nav>

          <!-- Mobile Menu Button -->
          <div class="md:hidden">
            <UButton
              color="neutral"
              variant="ghost"
              :aria-expanded="isMenuOpen"
              aria-controls="mobile-menu"
              @click="toggleMenu"
              aria-label="Toggle menu"
            >
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </UButton>
          </div>
        </div>
      </div>

      <!-- Mobile Menu Overlay -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-gray-100">
          <nav class="px-4 pt-2 pb-6 space-y-1">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu" class="block px-3 py-4 text-base font-medium text-gray-700 hover:bg-gray-50 rounded-md">
              {{ link.name }}
            </a>
            <div class="pt-4">
              <a :href="phoneLink" class="flex items-center justify-center w-full px-4 py-3 text-base font-bold text-white bg-(--brand) rounded-lg shadow-sm">
                <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                Call {{ business.phone }}
              </a>
            </div>
          </nav>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="home" class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="relative z-10 text-center lg:text-left">
              <UBadge variant="soft" color="neutral" class="mb-4 bg-(--brand-soft) text-(--brand-ink) border-none px-3 py-1">
                {{ business.category }}
              </UBadge>
              <h1 class="text-4xl md:text-5xl lg:text-6xl font-serif font-bold text-gray-900 leading-tight tracking-tight">
                Personalized Accounting for <span class="text-(--brand)">Salt Lake City</span>
              </h1>
              <p class="mt-6 text-lg md:text-xl text-gray-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed text-pretty">
                Professional tax and financial solutions led by Stephen White. We provide hands-on, personal attention to ensure your financial success.
              </p>
              
              <div class="mt-10 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <a :href="phoneLink" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 text-lg font-bold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-all shadow-lg hover:shadow-xl hover:-translate-y-0.5 active:translate-y-0">
                  Call Now
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 text-lg font-bold text-gray-700 bg-white border-2 border-gray-200 hover:border-gray-300 rounded-xl transition-all">
                  <UIcon name="i-lucide-map-pin" class="mr-2 size-5" />
                  Get Directions
                </a>
              </div>

              <div class="mt-8 flex items-center justify-center lg:justify-start space-x-4">
                <div class="flex items-center">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 text-amber-400 fill-amber-400" />
                </div>
                <span class="text-sm font-semibold text-gray-900">5.0 Star Rating</span>
                <span class="text-gray-300">|</span>
                <span class="text-sm text-gray-500">{{ business.review_count }} Reviews on Google</span>
              </div>
            </div>

            <div class="relative lg:block">
              <div v-if="showImage" class="relative rounded-2xl overflow-hidden shadow-2xl aspect-4/3 lg:aspect-square">
                <img
                  :src="business.thumbnail"
                  :alt="business.title"
                  class="object-cover w-full h-full"
                  width="600"
                  height="600"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  decoding="async"
                  @error="onImageError"
                />
                <div class="absolute inset-0 ring-1 ring-inset ring-black/10 rounded-2xl"></div>
              </div>
              <div v-else class="bg-(--brand-soft) rounded-2xl aspect-square flex items-center justify-center p-12">
                <div class="text-center">
                  <UIcon name="i-lucide-building-2" class="size-16 text-(--brand-ink) opacity-20 mb-4 mx-auto" />
                  <p class="text-(--brand-ink) font-serif italic font-medium">Serving the Salt Lake community for years.</p>
                </div>
              </div>
              <!-- Decorative elements -->
              <div class="absolute -bottom-6 -right-6 size-32 bg-amber-100 rounded-full blur-3xl opacity-50 -z-10"></div>
              <div class="absolute -top-6 -left-6 size-48 bg-indigo-100 rounded-full blur-3xl opacity-50 -z-10"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <div class="bg-gray-50 border-y border-gray-100 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-1">Status</p>
              <p class="text-sm font-semibold text-gray-900">{{ business.category }}</p>
            </div>
            <div class="text-center">
              <p class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-1">Rating</p>
              <p class="text-sm font-semibold text-gray-900">5.0 / 5.0 Google Reviews</p>
            </div>
            <div class="text-center">
              <p class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-1">Location</p>
              <p class="text-sm font-semibold text-gray-900">Salt Lake City, UT</p>
            </div>
            <div class="text-center">
              <p class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-1">Accessibility</p>
              <p class="text-sm font-semibold text-gray-900">Wheelchair Accessible</p>
            </div>
          </div>
        </div>
      </div>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <h2 class="text-3xl md:text-4xl font-serif font-bold text-gray-900 mb-8">Professional Excellence & Personal Service</h2>
            <div class="prose prose-lg text-gray-600 leading-relaxed">
              <p class="mb-6">
                S B White PC is a premier accounting firm in Salt Lake City, led by Stephen White. As a hands-on professional, Steve meets with every client personally, ensuring that your financial needs are handled with the utmost integrity and up-to-date expertise.
              </p>
              <p class="mb-8">
                Whether you are seeking tax advice, return assistance, or long-term financial planning, our firm is committed to providing straightforward, professional, and affordable accounting services. We pride ourselves on being accessible and responsive to our clients' needs.
              </p>
            </div>
            
            <div class="mt-12 bg-(--brand-soft) p-8 rounded-2xl border border-indigo-100/50">
              <h3 class="text-lg font-bold text-(--brand-ink) mb-6 flex items-center">
                <UIcon name="i-lucide-check-circle" class="mr-2 size-5" />
                Firm Attributes
              </h3>
              <ul class="grid sm:grid-cols-2 gap-4">
                <li v-for="opt in business.about_accessibility" :key="opt" class="flex items-start text-sm text-gray-700">
                  <UIcon name="i-lucide-check" class="mr-2 size-4 text-(--brand) shrink-0 mt-0.5" />
                  {{ opt }}
                </li>
                <li class="flex items-start text-sm text-gray-700">
                  <UIcon name="i-lucide-check" class="mr-2 size-4 text-(--brand) shrink-0 mt-0.5" />
                  Certified Public Accountant
                </li>
                <li class="flex items-start text-sm text-gray-700">
                  <UIcon name="i-lucide-check" class="mr-2 size-4 text-(--brand) shrink-0 mt-0.5" />
                  Personal Client Consultations
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-serif font-bold text-gray-900">Why Clients Trust S B White PC</h2>
          </div>
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
              <div class="size-12 bg-indigo-50 text-(--brand) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-user" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-4">Hands-on Leadership</h3>
              <p class="text-gray-600 leading-relaxed text-sm">
                Steve White personally meets with clients, providing a level of attention and professional insight that only a dedicated firm leader can offer.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
              <div class="size-12 bg-indigo-50 text-(--brand) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-badge-dollar-sign" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-4">Affordable & Clear</h3>
              <p class="text-gray-600 leading-relaxed text-sm">
                Clients describe our accounting services as straightforward and affordable, removing the complexity from your financial management.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
              <div class="size-12 bg-indigo-50 text-(--brand) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-history" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-4">Proven Service</h3>
              <p class="text-gray-600 leading-relaxed text-sm">
                With long-standing client relationships spanning many years, we have built a reputation for consistent, excellent service in the Salt Lake Valley.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-8">
            <div>
              <h2 class="text-3xl md:text-4xl font-serif font-bold text-gray-900">Client Feedback</h2>
              <p class="mt-4 text-gray-600">Exceptional service verified by our clients.</p>
            </div>
            <div class="flex items-center bg-gray-50 px-6 py-4 rounded-2xl border border-gray-100">
              <div class="text-center mr-8 pr-8 border-r border-gray-200">
                <span class="block text-3xl font-bold text-gray-900">{{ business.review_rating.toFixed(1) }}</span>
                <span class="text-xs font-bold text-gray-400 uppercase">Average Rating</span>
              </div>
              <div>
                <div class="flex items-center mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
                </div>
                <p class="text-sm font-medium text-gray-600">Based on {{ business.review_count }} Reviews</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in business.user_reviews" :key="review.published_at" class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm flex flex-col h-full">
              <div class="flex items-center mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="mr-4 ring-2 ring-gray-50" />
                <div>
                  <p class="font-bold text-gray-900">{{ review.Name }}</p>
                  <p class="text-xs text-gray-400">{{ formatDate(review.published_at) }}</p>
                </div>
                <div class="ml-auto flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 text-amber-400 fill-amber-400" />
                </div>
              </div>
              <blockquote class="text-gray-600 leading-relaxed whitespace-pre-line italic grow">
                "{{ review.Description }}"
              </blockquote>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-sm font-bold text-(--brand) hover:text-(--brand-dark) group">
              View all reviews on Google
              <UIcon name="i-lucide-arrow-right" class="ml-2 size-4 transition-transform group-hover:translate-x-1" />
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl font-serif font-bold text-gray-900 mb-6">Office Hours</h2>
              <p class="text-gray-600 mb-8 leading-relaxed">
                We are available for consultations during the week. Feel free to call to schedule your personal meeting with Steve.
              </p>
              <div class="space-y-3">
                <div 
                  v-for="(ranges, day) in business.open_hours" 
                  :key="day" 
                  class="flex justify-between items-center py-3 border-b border-gray-200"
                  :class="{ 'text-(--brand) font-bold': currentDay === day }"
                >
                  <span class="text-sm font-medium">{{ day }}</span>
                  <div class="text-right">
                    <span v-for="range in ranges" :key="range" class="text-sm" :class="range === 'Closed' ? 'text-gray-400' : 'text-gray-900'">
                      {{ range }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
            <div class="bg-white p-8 rounded-3xl shadow-lg border border-gray-100">
              <div class="text-center">
                <UIcon name="i-lucide-clock" class="size-12 text-(--brand) mb-4 mx-auto" />
                <h3 class="text-xl font-bold text-gray-900 mb-2">Schedule a Meeting</h3>
                <p class="text-gray-600 text-sm mb-6">Personal consultations are available by appointment.</p>
                <a :href="phoneLink" class="inline-flex items-center px-8 py-3 text-sm font-bold text-white bg-(--brand) rounded-xl shadow-sm hover:shadow-md transition-all">
                  Call {{ business.phone }}
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Map -->
      <section class="py-20 md:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-start">
            <div>
              <h2 class="text-3xl font-serif font-bold text-gray-900 mb-8">Visit Our Office</h2>
              <div class="space-y-8">
                <div class="flex items-start">
                  <div class="size-10 bg-indigo-50 text-(--brand) rounded-lg flex items-center justify-center shrink-0 mr-4">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="font-bold text-gray-900 mb-1">Address</p>
                    <p class="text-gray-600 leading-relaxed">
                      {{ business.complete_address.street }}<br />
                      {{ business.complete_address.city }}, {{ business.complete_address.state }} {{ business.complete_address.postal_code }}
                    </p>
                    <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-4 inline-flex items-center text-sm font-bold text-(--brand) hover:underline">
                      Get Google Maps Directions
                    </a>
                  </div>
                </div>
                <div class="flex items-start">
                  <div class="size-10 bg-indigo-50 text-(--brand) rounded-lg flex items-center justify-center shrink-0 mr-4">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="font-bold text-gray-900 mb-1">Phone</p>
                    <p class="text-gray-600">{{ business.phone }}</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="relative w-full aspect-video lg:aspect-square rounded-2xl overflow-hidden shadow-inner bg-gray-100 border border-gray-200">
              <iframe
                :src="mapIframeUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :title="`Map showing ${business.title}`"
                class="absolute inset-0"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact CTA Section -->
      <section id="contact" class="py-20 md:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand-ink) rounded-3xl p-8 md:p-16 text-center text-white relative overflow-hidden">
            <!-- Decorative circle -->
            <div class="absolute -top-24 -right-24 size-64 bg-white/5 rounded-full blur-3xl"></div>
            <div class="absolute -bottom-24 -left-24 size-64 bg-indigo-400/10 rounded-full blur-3xl"></div>
            
            <div class="relative z-10 max-w-2xl mx-auto">
              <h2 class="text-3xl md:text-5xl font-serif font-bold mb-6">Ready to discuss your finances?</h2>
              <p class="text-indigo-100 text-lg mb-10 text-pretty">
                Contact S B White PC today to schedule your personal consultation and experience professional, hands-on accounting service.
              </p>
              <div class="flex flex-col sm:flex-row justify-center gap-4">
                <a :href="phoneLink" class="px-8 py-4 bg-white text-(--brand-ink) text-lg font-bold rounded-xl hover:bg-indigo-50 transition-all shadow-lg">
                  Call {{ business.phone }}
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="px-8 py-4 bg-transparent border-2 border-white/30 text-white text-lg font-bold rounded-xl hover:bg-white/10 transition-all">
                  Visit Our Office
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-gray-100 py-16 md:py-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12">
          <div class="col-span-2">
            <a href="#home" class="text-2xl font-serif font-bold text-(--brand-ink)">{{ business.title }}</a>
            <p class="mt-4 text-gray-500 max-w-sm leading-relaxed">
              Certified Public Accountant firm in Salt Lake City, Utah. Professional, hands-on, and affordable financial services led by Stephen White.
            </p>
          </div>
          <div>
            <h4 class="text-sm font-bold text-gray-900 uppercase tracking-widest mb-6">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-sm text-gray-500 hover:text-(--brand) transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-sm font-bold text-gray-900 uppercase tracking-widest mb-6">Contact</h4>
            <ul class="space-y-4">
              <li class="flex items-start">
                <UIcon name="i-lucide-map-pin" class="size-4 text-gray-400 mr-2 mt-0.5 shrink-0" />
                <span class="text-sm text-gray-500">{{ business.complete_address.street }}, {{ business.complete_address.city }}, {{ business.complete_address.state }}</span>
              </li>
              <li class="flex items-center">
                <UIcon name="i-lucide-phone" class="size-4 text-gray-400 mr-2 shrink-0" />
                <a :href="phoneLink" class="text-sm text-gray-500 hover:text-(--brand)">{{ business.phone }}</a>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="mt-16 pt-8 border-t border-gray-100 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-xs text-gray-400">
            &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
          </p>
          <div class="flex items-center space-x-6">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-xs text-gray-400 hover:text-gray-600 transition-colors">
              View on Google Maps
            </a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Custom Serif and Sans stacks for refined typography */
:root {
  --font-serif: "Playfair Display", Georgia, serif;
  --font-sans: "Inter", system-ui, -apple-system, sans-serif;
}

body {
  font-family: var(--font-sans);
}

h1, h2, h3, .font-serif {
  font-family: var(--font-serif);
}

/* Scroll margin for sticky header */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Accessible focus ring style */
:focus-visible {
  outline: none;
  ring: 2px solid var(--brand);
  ring-offset: 2px;
}
</style>
</script>
