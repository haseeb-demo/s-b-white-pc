<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

interface AddressInfo {
  street?: string
  city?: string
  state?: string
  postal_code?: string
  country?: string
  borough?: string
}

interface OpenHours {
  Monday?: string[]
  Tuesday?: string[]
  Wednesday?: string[]
  Thursday?: string[]
  Friday?: string[]
  Saturday?: string[]
  Sunday?: string[]
  [key: string]: string[] | undefined
}

interface AboutOption {
  name: string
  enabled: boolean
}

interface AboutGroup {
  id?: string
  name: string
  options: AboutOption[]
}

interface ReviewItem {
  review_id?: string
  Name?: string
  ProfilePicture?: string
  Rating?: number
  rating_float?: number
  Description?: string
  text_original?: string
  text_translated?: string
  published_at?: string
  When?: string
  author_url?: string
}

interface BusinessData {
  title?: string
  category?: string
  categories?: string[]
  description?: string
  address?: string
  complete_address?: AddressInfo
  open_hours?: OpenHours
  phone?: string
  plus_code?: string
  review_count?: number
  review_rating?: number
  reviews_per_rating?: Record<string, number>
  latitude?: number
  longitude?: number
  longtitude?: number
  thumbnail?: string
  timezone?: string
  about?: AboutGroup[]
  user_reviews?: ReviewItem[]
  user_reviews_extended?: ReviewItem[] | null
  emails?: string[] | null
  web_site?: string
  link?: string
}

const fallback: BusinessData = {
  title: "S B White PC",
  category: "Certified public accountant",
  categories: [
    "Certified public accountant"
  ],
  description: "",
  address: "2195 W 5400 S #200, Salt Lake City, UT 84129",
  complete_address: {
    borough: "",
    street: "2195 W 5400 S #200",
    city: "Salt Lake City",
    postal_code: "84129",
    state: "Utah",
    country: "US"
  },
  open_hours: {
    Friday: [
      "9 AM–12 PM"
    ],
    Monday: [
      "9 AM–5 PM"
    ],
    Saturday: [
      "Closed"
    ],
    Sunday: [
      "Closed"
    ],
    Thursday: [
      "9 AM–5 PM"
    ],
    Tuesday: [
      "9 AM–5 PM"
    ],
    Wednesday: [
      "9 AM–5 PM"
    ]
  },
  phone: "(801) 963-4036",
  plus_code: "M332+4Q Salt Lake City, Utah",
  review_count: 6,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 6
  },
  latitude: 40.6527919,
  longitude: -111.9481088,
  longtitude: -111.9481088,
  thumbnail: "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=5-JfFKcgamL_YVGMDd6IKg&cb_client=search.gws-prod.grass&w=408&h=240&yaw=47.13254&pitch=0&thumbfov=100",
  timezone: "America/Denver",
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        {
          name: "Wheelchair accessible entrance",
          enabled: true
        },
        {
          name: "Wheelchair accessible parking lot",
          enabled: true
        },
        {
          name: "Wheelchair accessible restroom",
          enabled: true
        }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Gary Barker",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWbAxAoNY4iD2dIexl6NwXmi7dXG6qhFdIvjIc-bPUVLRHuGXg=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "The Steve White CPA firm is led by Steve himself. He's a hands-on professional that meets with clients personally. He's professional, stays up-to-date professionally  & his active lifestyle includes being a Triathalon competitor. Those are attributes that led me as a financial professional prior to my retirement as an investment adviser & financial planner to recommend Steve.",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUMwNXY2N1RREAE",
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/113624628829181995613/reviews?hl=en-US",
      published_at: "2019-09-24T23:30:45.497767Z"
    },
    {
      Name: "GMstought",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLnqwAp90AcGqkmdmbv3BdCSjEwY2TQBame4wpiqxbr7kHoig=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Stephen took 10 min out of his busy day (2 days before tax day) to give me some advice on returns that had been rejected and how I should handle it. Good dude, I would come back with actual business for sure.",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUM4czhYanNRRRAB",
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/117397561939542822909/reviews?hl=en-US",
      published_at: "2020-07-13T19:45:05.40585Z"
    },
    {
      Name: "Kenneth Young",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjU6dc9g8REFHOeSVwLGd0HcniWFYtUE5oJrnABQMlQBHrufbC_h=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Steve has been our accountant for many years. He has always provided excellent service.",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURzdnNQOFlnEAE",
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/117858866586347888844/reviews?hl=en-US",
      published_at: "2020-03-05T16:32:09.483499Z"
    },
    {
      Name: "Daniel Sabo",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXrKR5mRqTYQdxkF1SG4d0f3SaJz3UHCRGdVnORS3MiS1ua2fUk=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "The accounting was straight forward,  professional, and affordable, although this review is a couple of years late. I appreciate the service.",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUR5eHJyYW1RRRAB",
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/111309977059888779625/reviews?hl=en-US",
      published_at: "2021-03-05T12:06:49.41174Z"
    },
    {
      Name: "john gould",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjViapKEvDdSHmVzefMPPcFfYRff-MdZPh9Iie0NPXP_S_LfjgOX=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Called on 09/29/2025 and was told they have retired.",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT214VFlVcFZaRGx6TTFOU1FUVm1TVmMyVFZOcWVWRRAB",
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/104007439799546281395/reviews?hl=en-US",
      published_at: "2025-09-29T15:45:52.763348Z"
    }
  ],
  user_reviews_extended: null,
  emails: null,
  web_site: "",
  link: "https://www.google.com/maps/place/S+B+White+PC/data=!4m7!3m6!1s0x87528bf9a3a355f9:0x402f43564d3c2b39!8m2!3d40.6527919!4d-111.9481088!16s%2Fg%2F11clwpq17r!19sChIJ-VWjo_mLUocROSs8TVZDL0A?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1"
}

const { data: live } = await useFetch<BusinessData>('/api/info.json', {
  default: () => null
})

const b = computed<BusinessData>(() => live.value ?? fallback)

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'S B White PC')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Certified public accountant')
const cityState = computed(() => {
  const city = cleanString(b.value?.complete_address?.city)
  const state = cleanString(b.value?.complete_address?.state)
  if (city && state) return `${city}, ${state}`
  return city || state || 'Salt Lake City, Utah'
})

const fullAddress = computed(() => cleanString(b.value?.address))
const phoneNumber = computed(() => cleanString(b.value?.phone))
const phoneCleanHref = computed(() => {
  const raw = phoneNumber.value
  if (!raw) return ''
  const digits = raw.replace(/[^\d+]/g, '')
  return digits ? `tel:${digits}` : ''
})

const validLatitude = computed(() => safeNumber(b.value?.latitude))
const validLongitude = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const mapsDirectionUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link && /^https?:\/\//i.test(link)) return link
  if (validLatitude.value !== null && validLongitude.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${validLatitude.value},${validLongitude.value}`
  }
  if (fullAddress.value) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
  }
  return ''
})

const mapEmbedUrl = computed(() => {
  if (validLatitude.value !== null && validLongitude.value !== null) {
    return `https://maps.google.com/maps?q=${validLatitude.value},${validLongitude.value}&hl=en&z=15&output=embed`
  }
  if (fullAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&hl=en&z=15&output=embed`
  }
  return ''
})

const enabledAccessibilityOptions = computed(() => {
  const groups = Array.isArray(b.value?.about) ? b.value.about : []
  const accGroup = groups.find(g => cleanString(g?.id).toLowerCase() === 'accessibility' || cleanString(g?.name).toLowerCase() === 'accessibility')
  if (!accGroup || !Array.isArray(accGroup.options)) return []
  return accGroup.options
    .filter(opt => opt && opt.enabled === true && cleanString(opt.name))
    .map(opt => cleanString(opt.name))
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

interface DaySchedule {
  day: string
  hours: string
  isClosed: boolean
}

const weeklyHours = computed<DaySchedule[]>(() => {
  const hoursObj = b.value?.open_hours
  if (!hoursObj || typeof hoursObj !== 'object') return []
  return daysOrder.map(day => {
    const rawList = hoursObj[day]
    if (!Array.isArray(rawList) || rawList.length === 0) {
      return { day, hours: 'Not specified', isClosed: false }
    }
    const joined = rawList.map(h => cleanString(h)).filter(Boolean).join(', ')
    const isClosed = joined.toLowerCase().includes('closed')
    return {
      day,
      hours: joined || (isClosed ? 'Closed' : 'Not specified'),
      isClosed
    }
  })
})

const currentClientDay = ref<string | null>(null)
const expandedReviews = ref<Record<string, boolean>>({})
const mobileMenuOpen = ref(false)

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone)
    const options: Intl.DateTimeFormatOptions = { weekday: 'long' }
    if (tz) {
      options.timeZone = tz
    }
    currentClientDay.value = new Intl.DateTimeFormat('en-US', options).format(new Date())
  } catch {
    currentClientDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const allReviews = computed<ReviewItem[]>(() => {
  const r1 = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  const r2 = Array.isArray(b.value?.user_reviews_extended) ? b.value.user_reviews_extended : []
  const seen = new Set<string>()
  const merged: ReviewItem[] = []

  for (const r of [...r1, ...r2]) {
    if (!r) continue
    const text = cleanString(r.text_original || r.text_translated || r.Description)
    if (!text) continue
    const id = cleanString(r.review_id) || `${cleanString(r.Name)}-${text.slice(0, 20)}`
    if (seen.has(id)) continue
    seen.add(id)
    merged.push({
      ...r,
      review_id: id,
      Description: text
    })
  }

  return merged.slice(0, 6)
})

function formatReviewDate(dateStr?: string, whenFallback?: string): string {
  const cleanIso = cleanString(dateStr)
  if (cleanIso) {
    try {
      const d = new Date(cleanIso)
      if (!isNaN(d.getTime())) {
        return new Intl.DateTimeFormat('en-US', { year: 'numeric', month: 'short' }).format(d)
      }
    } catch {
      // fallback
    }
  }
  return cleanString(whenFallback) || 'Verified client'
}

const faqList = computed(() => {
  const list = [
    {
      q: `What accounting services does ${businessTitle.value} provide?`,
      a: `${businessTitle.value} operates as a licensed Certified Public Accountant firm in Salt Lake City, providing personalized public accounting, tax advice, and professional accounting services.`
    },
    {
      q: `Where is the office located?`,
      a: `The office is located at ${fullAddress.value || '2195 W 5400 S #200, Salt Lake City, UT 84129'}. Directions can be accessed through Google Maps.`
    },
    {
      q: `What are your regular office hours?`,
      a: `Regular hours are Monday through Thursday from 9:00 AM to 5:00 PM, and Friday from 9:00 AM to 12:00 PM. The office is closed on Saturday and Sunday.`
    },
    {
      q: `Is the office facility accessible?`,
      a: `Yes, the office features a wheelchair accessible entrance, wheelchair accessible parking lot, and a wheelchair accessible restroom.`
    },
    {
      q: `How can I get in touch with ${businessTitle.value}?`,
      a: `You can reach the office directly by phone at ${phoneNumber.value || '(801) 963-4036'} during standard business hours.`
    }
  ]
  return list
})

const metaTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${cityState.value}`)
const metaDescription = computed(() => {
  return `${businessTitle.value} is a certified public accountant firm in Salt Lake City, UT. Professional accounting, tax assistance, and personal client consultation. Phone: ${phoneNumber.value || '(801) 963-4036'}.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription
})

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

// Square WhatsApp image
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
    name: businessTitle.value,
    telephone: phoneNumber.value || undefined,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || undefined,
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Salt Lake City',
      addressRegion: cleanString(b.value?.complete_address?.state) || 'UT',
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '84129',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'US'
    },
    geo: (validLatitude.value !== null && validLongitude.value !== null) ? {
      latitude: validLatitude.value,
      longitude: validLongitude.value
    } : undefined,
    aggregateRating: {
      ratingValue: b.value?.review_rating ?? 5,
      reviewCount: b.value?.review_count ?? 6
    }
  }),
  defineQuestion({
    name: faqList.value[0].q,
    acceptedAnswer: faqList.value[0].a
  }),
  defineQuestion({
    name: faqList.value[1].q,
    acceptedAnswer: faqList.value[1].a
  }),
  defineQuestion({
    name: faqList.value[2].q,
    acceptedAnswer: faqList.value[2].a
  }),
  defineQuestion({
    name: faqList.value[3].q,
    acceptedAnswer: faqList.value[3].a
  }),
  defineQuestion({
    name: faqList.value[4].q,
    acceptedAnswer: faqList.value[4].a
  })
])

const currentYear = new Date().getFullYear()
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 antialiased selection:bg-slate-200"
    style="--brand: #1e3a5f; --brand-dark: #152943; --brand-soft: #f0f4f9; --brand-ink: #0f2238;"
  >
    <!-- Skip to main content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:text-slate-900 focus:shadow-md focus:ring-2 focus:ring-slate-900 focus:outline-hidden"
    >
      Skip to content
    </a>

    <!-- Top Sticky Header -->
    <header class="sticky top-0 z-40 border-b border-slate-200/80 bg-white/95 backdrop-blur-md">
      <div class="mx-auto flex h-20 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <a href="#hero" class="group flex flex-col focus:rounded-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-4">
          <span class="text-xl font-bold tracking-tight text-slate-900 transition-colors group-hover:text-slate-700 sm:text-2xl">
            {{ businessTitle }}
          </span>
          <span class="text-xs font-medium tracking-wide uppercase text-slate-500">
            {{ businessCategory }}
          </span>
        </a>

        <!-- Desktop Navigation -->
        <nav aria-label="Main Navigation" class="hidden items-center gap-8 md:flex">
          <a
            href="#about"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-slate-950 focus:rounded-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
          >
            About
          </a>
          <a
            href="#services"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-slate-950 focus:rounded-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
          >
            Practice
          </a>
          <a
            href="#reviews"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-slate-950 focus:rounded-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
          >
            Client Reviews
          </a>
          <a
            href="#hours"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-slate-950 focus:rounded-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
          >
            Hours
          </a>
          <a
            href="#contact"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-slate-950 focus:rounded-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
          >
            Contact
          </a>

          <a
            v-if="phoneCleanHref"
            :href="phoneCleanHref"
            class="inline-flex h-10 items-center justify-center rounded-lg bg-(--brand) px-4 text-sm font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="mr-2 size-4" aria-hidden="true" />
            <span>{{ phoneNumber }}</span>
          </a>
        </nav>

        <!-- Mobile Menu Toggle Button -->
        <div class="flex items-center gap-2 md:hidden">
          <a
            v-if="phoneCleanHref"
            :href="phoneCleanHref"
            class="inline-flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white shadow-xs hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-slate-900"
            aria-label="Call office"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
          </a>

          <button
            type="button"
            class="inline-flex size-10 items-center justify-center rounded-lg border border-slate-300 text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-navigation"
            aria-label="Toggle navigation menu"
            @click="mobileMenuOpen = !mobileMenuOpen"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-navigation"
        class="border-b border-slate-200 bg-white px-4 pt-2 pb-6 md:hidden"
      >
        <div class="flex flex-col space-y-3">
          <a
            href="#about"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-100"
            @click="closeMobileMenu"
          >
            About
          </a>
          <a
            href="#services"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-100"
            @click="closeMobileMenu"
          >
            Practice
          </a>
          <a
            href="#reviews"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-100"
            @click="closeMobileMenu"
          >
            Client Reviews
          </a>
          <a
            href="#hours"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-100"
            @click="closeMobileMenu"
          >
            Hours
          </a>
          <a
            href="#contact"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-100"
            @click="closeMobileMenu"
          >
            Contact
          </a>
          <a
            v-if="phoneCleanHref"
            :href="phoneCleanHref"
            class="mt-2 inline-flex items-center justify-center rounded-lg bg-(--brand) py-3 text-base font-medium text-white shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="mr-2 size-5" aria-hidden="true" />
            Call {{ phoneNumber }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="relative overflow-hidden border-b border-slate-200 bg-white pt-12 pb-16 lg:pt-20 lg:pb-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 items-center gap-12 lg:grid-cols-12">
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-2 rounded-full border border-slate-200 bg-slate-100/80 px-3.5 py-1 text-xs font-semibold text-slate-800">
                <UIcon name="i-lucide-shield-check" class="size-4 text-emerald-600" aria-hidden="true" />
                <span>Certified Public Accounting Firm &bull; Salt Lake City</span>
              </div>

              <h1 class="mt-6 text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl">
                {{ businessTitle }}
              </h1>

              <p class="mt-5 text-pretty text-lg leading-relaxed text-slate-600 sm:text-xl">
                Reliable, professional public accounting and tax consultation tailored to individuals and businesses. Focused on direct communication, clarity, and dependable financial service.
              </p>

              <!-- Star Rating Indicator -->
              <div class="mt-6 flex flex-wrap items-center gap-3">
                <div class="flex items-center gap-1 text-amber-500" aria-label="5 out of 5 stars">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" aria-hidden="true" />
                </div>
                <span class="text-sm font-bold text-slate-900">5.0 Rating</span>
                <span class="text-slate-400">&bull;</span>
                <span class="text-sm text-slate-600">6 Verified Client Reviews on Google</span>
              </div>

              <!-- Action Buttons -->
              <div class="mt-8 flex flex-col gap-3 sm:flex-row sm:items-center">
                <a
                  v-if="phoneCleanHref"
                  :href="phoneCleanHref"
                  class="inline-flex h-12 items-center justify-center rounded-lg bg-(--brand) px-6 text-base font-semibold text-white shadow-sm transition-colors hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone" class="mr-2.5 size-5" aria-hidden="true" />
                  Call {{ phoneNumber }}
                </a>

                <a
                  v-if="mapsDirectionUrl"
                  :href="mapsDirectionUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex h-12 items-center justify-center rounded-lg border border-slate-300 bg-white px-6 text-base font-medium text-slate-700 transition-colors hover:bg-slate-50 focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-map-pin" class="mr-2.5 size-5 text-slate-500" aria-hidden="true" />
                  Get Directions
                </a>
              </div>

              <div class="mt-8 flex flex-wrap items-center gap-y-2 gap-x-6 text-xs text-slate-500">
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check" class="size-4 text-emerald-600" aria-hidden="true" />
                  <span>Licensed CPA</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check" class="size-4 text-emerald-600" aria-hidden="true" />
                  <span>Wheelchair Accessible Office</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check" class="size-4 text-emerald-600" aria-hidden="true" />
                  <span>Personalized Service</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual Representation -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md overflow-hidden rounded-2xl border border-slate-200 bg-white p-2 shadow-lg">
                <div class="relative aspect-4/3 overflow-hidden rounded-xl bg-slate-100">
                  <img
                    v-if="b?.thumbnail"
                    :src="b.thumbnail"
                    alt="S B White PC Office Building Location"
                    class="h-full w-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="flex h-full w-full items-center justify-center bg-slate-100 p-8 text-slate-400">
                    <UIcon name="i-lucide-building-2" class="size-16" aria-hidden="true" />
                  </div>
                </div>
                <div class="p-4">
                  <div class="flex items-start justify-between">
                    <div>
                      <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Office Location</p>
                      <p class="mt-1 text-sm font-medium text-slate-900">{{ fullAddress }}</p>
                    </div>
                    <span class="inline-flex items-center rounded-md bg-emerald-50 px-2 py-1 text-xs font-medium text-emerald-700 ring-1 ring-emerald-600/20 ring-inset">
                      Suite 200
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Key Business Highlights Bar -->
      <section class="border-b border-slate-200 bg-white py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-6 md:grid-cols-4">
            <div class="flex items-center gap-3">
              <div class="flex size-11 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-award" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wide text-slate-500">Qualification</p>
                <p class="text-sm font-bold text-slate-900">Certified CPA</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="flex size-11 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wide text-slate-500">Reputation</p>
                <p class="text-sm font-bold text-slate-900">5.0 Star Rating</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="flex size-11 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wide text-slate-500">Location</p>
                <p class="text-sm font-bold text-slate-900">Salt Lake City, UT</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="flex size-11 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-accessibility" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wide text-slate-500">Facility</p>
                <p class="text-sm font-bold text-slate-900">Accessible Office</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-12 lg:grid-cols-12 lg:items-center">
            <div class="lg:col-span-6">
              <div class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
                <UIcon name="i-lucide-briefcase" class="size-4" aria-hidden="true" />
                <span>About The Practice</span>
              </div>
              <h2 class="mt-3 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Personalized accounting with direct professional oversight
              </h2>
              <div class="mt-6 space-y-4 text-base leading-relaxed text-slate-600">
                <p>
                  At S B White PC, accounting services are delivered directly with personal attention. Clients work with a dedicated, hands-on CPA who takes time to understand individual tax situations, business accounts, and financial filings.
                </p>
                <p>
                  Long-term client relationships and straightforward financial advice form the foundation of the practice. Whether managing yearly tax filings or addressing complex tax return rejections, clients benefit from clear, professional guidance.
                </p>
              </div>

              <!-- Accessibility Attributes List -->
              <div v-if="enabledAccessibilityOptions.length > 0" class="mt-8 rounded-xl border border-slate-200 bg-white p-6 shadow-xs">
                <h3 class="text-sm font-bold uppercase tracking-wider text-slate-800">
                  Facility Accessibility
                </h3>
                <ul class="mt-4 grid grid-cols-1 gap-3 sm:grid-cols-2">
                  <li v-for="option in enabledAccessibilityOptions" :key="option" class="flex items-center gap-2 text-sm text-slate-700">
                    <UIcon name="i-lucide-check-circle-2" class="size-4.5 text-emerald-600 shrink-0" aria-hidden="true" />
                    <span>{{ option }}</span>
                  </li>
                </ul>
              </div>
            </div>

            <!-- Editorial Callout Card -->
            <div class="lg:col-span-6">
              <div class="rounded-2xl border border-slate-200 bg-white p-8 shadow-sm sm:p-10">
                <h3 class="text-xl font-bold tracking-tight text-slate-900">
                  What Clients Highlight
                </h3>
                <p class="mt-2 text-sm text-slate-500">
                  Documented customer feedback reflects key characteristics of the service:
                </p>

                <div class="mt-6 space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-emerald-50 text-emerald-700">
                      <UIcon name="i-lucide-user-check" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-slate-900">Direct Client Meetings</h4>
                      <p class="mt-1 text-sm text-slate-600">
                        Clients appreciate working directly with the principal CPA rather than being handed off to intermediaries.
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-emerald-50 text-emerald-700">
                      <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-slate-900">Responsive Problem Solving</h4>
                      <p class="mt-1 text-sm text-slate-600">
                        Reviewers note quick, practical advice on urgent deadlines and rejected tax returns.
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-emerald-50 text-emerald-700">
                      <UIcon name="i-lucide-calculator" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-slate-900">Straightforward &amp; Professional</h4>
                      <p class="mt-1 text-sm text-slate-600">
                        Clear communication, transparent accounting, and practical financial service over many years.
                      </p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Practice Areas Section -->
      <section id="services" class="scroll-mt-24 border-t border-slate-200 bg-white py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl">
            <div class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              <UIcon name="i-lucide-file-text" class="size-4" aria-hidden="true" />
              <span>CPA Services</span>
            </div>
            <h2 class="mt-3 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Public accounting and tax solutions
            </h2>
            <p class="mt-4 text-base text-slate-600">
              Professional accounting support for individuals, families, and businesses in the greater Salt Lake City region.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 gap-8 md:grid-cols-3">
            <div class="rounded-xl border border-slate-200 bg-slate-50/50 p-8 transition-shadow hover:shadow-md">
              <div class="flex size-12 items-center justify-center rounded-lg bg-(--brand) text-white">
                <UIcon name="i-lucide-receipt" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="mt-6 text-lg font-bold text-slate-900">Tax Preparation &amp; Filing</h3>
              <p class="mt-3 text-sm leading-relaxed text-slate-600">
                Thorough preparation of individual and business tax filings, ensuring full compliance and resolving problematic or rejected tax returns.
              </p>
            </div>

            <div class="rounded-xl border border-slate-200 bg-slate-50/50 p-8 transition-shadow hover:shadow-md">
              <div class="flex size-12 items-center justify-center rounded-lg bg-(--brand) text-white">
                <UIcon name="i-lucide-bar-chart-3" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="mt-6 text-lg font-bold text-slate-900">Public Accounting</h3>
              <p class="mt-3 text-sm leading-relaxed text-slate-600">
                Straightforward financial review, accounting records maintenance, and professional reporting built on rigorous standards.
              </p>
            </div>

            <div class="rounded-xl border border-slate-200 bg-slate-50/50 p-8 transition-shadow hover:shadow-md">
              <div class="flex size-12 items-center justify-center rounded-lg bg-(--brand) text-white">
                <UIcon name="i-lucide-message-square" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="mt-6 text-lg font-bold text-slate-900">Financial Consultation</h3>
              <p class="mt-3 text-sm leading-relaxed text-slate-600">
                Personalized consultations to discuss tax strategies, financial statements, and general business accounting questions.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page Call to Action Band -->
      <section class="border-y border-slate-200 bg-(--brand-soft) py-12 lg:py-16">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="text-2xl font-bold tracking-tight text-slate-900 sm:text-3xl">
            Need accounting guidance or tax assistance?
          </h2>
          <p class="mx-auto mt-3 max-w-2xl text-base text-slate-600">
            Reach out directly by telephone to discuss your accounting requirements with {{ businessTitle }}.
          </p>
          <div class="mt-8 flex flex-col items-center justify-center gap-4 sm:flex-row">
            <a
              v-if="phoneCleanHref"
              :href="phoneCleanHref"
              class="inline-flex h-12 items-center justify-center rounded-lg bg-(--brand) px-8 text-base font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone" class="mr-2.5 size-5" aria-hidden="true" />
              Call {{ phoneNumber }}
            </a>
            <a
              v-if="mapsDirectionUrl"
              :href="mapsDirectionUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex h-12 items-center justify-center rounded-lg border border-slate-300 bg-white px-6 text-base font-medium text-slate-700 transition-colors hover:bg-slate-50 focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-navigation" class="mr-2.5 size-5 text-slate-500" aria-hidden="true" />
              View Location Map
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col justify-between gap-6 md:flex-row md:items-end">
            <div>
              <div class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="size-4" aria-hidden="true" />
                <span>Client Feedback</span>
              </div>
              <h2 class="mt-3 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Selected reviews
              </h2>
              <p class="mt-2 text-base text-slate-600">
                Feedback shared publicly by clients and colleagues on Google.
              </p>
            </div>

            <!-- Rating Summary Widget -->
            <div class="flex items-center gap-4 rounded-xl border border-slate-200 bg-white p-4 shadow-2xs">
              <div class="text-center">
                <span class="block text-3xl font-extrabold text-slate-900">5.0</span>
                <span class="text-xs text-slate-500">out of 5</span>
              </div>
              <div class="h-10 w-px bg-slate-200" aria-hidden="true"></div>
              <div>
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4.5 fill-amber-400 text-amber-400" aria-hidden="true" />
                </div>
                <p class="mt-1 text-xs font-medium text-slate-600">Based on 6 client ratings</p>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="mt-12 grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
            <div
              v-for="review in allReviews"
              :key="review.review_id"
              class="flex flex-col justify-between rounded-xl border border-slate-200 bg-white p-6 shadow-2xs"
            >
              <div>
                <!-- Rating stars -->
                <div class="flex items-center gap-1 text-amber-400" :aria-label="`${review.Rating || 5} out of 5 stars`">
                  <UIcon
                    v-for="star in (review.Rating || 5)"
                    :key="star"
                    name="i-lucide-star"
                    class="size-4 fill-amber-400 text-amber-400"
                    aria-hidden="true"
                  />
                </div>

                <!-- Review text -->
                <div class="mt-4 text-sm leading-relaxed text-slate-700">
                  <p :class="{ 'line-clamp-4': !expandedReviews[review.review_id || ''] }">
                    &ldquo;{{ review.Description }}&rdquo;
                  </p>
                  <button
                    v-if="(review.Description || '').length > 180"
                    type="button"
                    class="mt-2 text-xs font-semibold text-(--brand-ink) hover:underline focus:outline-hidden"
                    @click="toggleReviewExpand(review.review_id || '')"
                  >
                    {{ expandedReviews[review.review_id || ''] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>

              <!-- Author meta -->
              <div class="mt-6 flex items-center gap-3 border-t border-slate-100 pt-4">
                <div class="flex size-9 shrink-0 items-center justify-center rounded-full bg-slate-100 text-sm font-bold text-slate-700">
                  {{ (review.Name || 'C').charAt(0).toUpperCase() }}
                </div>
                <div class="min-w-0">
                  <p class="truncate text-sm font-semibold text-slate-900">
                    {{ review.Name || 'Client' }}
                  </p>
                  <p class="text-xs text-slate-500">
                    {{ formatReviewDate(review.published_at, review.When) }}
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Office Hours Section -->
      <section id="hours" class="scroll-mt-24 border-t border-slate-200 bg-white py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-12 lg:grid-cols-12 lg:items-center">
            <div class="lg:col-span-5">
              <div class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
                <UIcon name="i-lucide-calendar" class="size-4" aria-hidden="true" />
                <span>Operating Schedule</span>
              </div>
              <h2 class="mt-3 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Office hours
              </h2>
              <p class="mt-4 text-base text-slate-600">
                Office appointments and phone inquiries are welcomed during our regular weekly business hours.
              </p>
              <div class="mt-8 rounded-xl border border-slate-200 bg-slate-50 p-6">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-info" class="size-5 text-slate-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div class="text-sm text-slate-700">
                    <p class="font-semibold text-slate-900">Appointments Recommended</p>
                    <p class="mt-1">
                      To ensure dedicated time with the CPA, please call ahead to confirm schedule availability before visiting.
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Hours Table -->
            <div class="lg:col-span-7">
              <div class="overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-2xs">
                <div class="border-b border-slate-200 bg-slate-50/75 px-6 py-4">
                  <p class="text-sm font-semibold text-slate-900">Weekly Business Schedule</p>
                </div>
                <ul class="divide-y divide-slate-100">
                  <li
                    v-for="item in weeklyHours"
                    :key="item.day"
                    class="flex items-center justify-between px-6 py-3.5 transition-colors"
                    :class="{ 'bg-(--brand-soft)/60 font-semibold text-slate-950': currentClientDay === item.day }"
                  >
                    <span class="flex items-center gap-2 text-sm">
                      <span
                        v-if="currentClientDay === item.day"
                        class="size-2 rounded-full bg-emerald-600"
                        title="Today"
                        aria-hidden="true"
                      ></span>
                      {{ item.day }}
                      <span v-if="currentClientDay === item.day" class="text-xs text-emerald-700 font-medium">(Today)</span>
                    </span>
                    <span
                      class="text-sm"
                      :class="item.isClosed ? 'text-slate-400 font-normal' : 'text-slate-800'"
                    >
                      {{ item.hours }}
                    </span>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Frequently Asked Questions -->
      <section id="faq" class="scroll-mt-24 border-t border-slate-200 bg-slate-50/60 py-16 lg:py-24">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <div class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              <UIcon name="i-lucide-help-circle" class="size-4" aria-hidden="true" />
              <span>Questions &amp; Answers</span>
            </div>
            <h2 class="mt-3 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Frequently asked questions
            </h2>
            <p class="mx-auto mt-3 max-w-2xl text-base text-slate-600">
              Clear information regarding our practice, office location, and accessibility.
            </p>
          </div>

          <div class="mt-12 space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group rounded-xl border border-slate-200 bg-white p-6 shadow-2xs open:border-slate-300 transition-colors"
            >
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-slate-900 focus:outline-hidden">
                <span class="text-base text-balance pr-4">{{ item.q }}</span>
                <UIcon
                  name="i-lucide-chevron-down"
                  class="size-5 text-slate-400 transition-transform duration-200 group-open:rotate-180 shrink-0"
                  aria-hidden="true"
                />
              </summary>
              <p class="mt-4 text-sm leading-relaxed text-slate-600">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Location Section -->
      <section id="contact" class="scroll-mt-24 border-t border-slate-200 bg-white py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl">
            <div class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
              <span>Office &amp; Contact</span>
            </div>
            <h2 class="mt-3 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Get in touch
            </h2>
            <p class="mt-4 text-base text-slate-600">
              Reach out directly to schedule a consultation or inquire about our public accounting and tax filing services.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 gap-12 lg:grid-cols-12">
            <!-- Contact Details Card -->
            <div class="lg:col-span-5 space-y-8">
              <div class="rounded-2xl border border-slate-200 bg-slate-50/50 p-8 shadow-xs">
                <h3 class="text-lg font-bold text-slate-900">Contact Information</h3>
                <p class="mt-1 text-sm text-slate-500">
                  Direct telephone contact is the primary communication method for the office.
                </p>

                <div class="mt-6 space-y-6">
                  <!-- Phone -->
                  <div class="flex items-start gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand) text-white">
                      <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Telephone</p>
                      <a
                        v-if="phoneCleanHref"
                        :href="phoneCleanHref"
                        class="mt-1 block text-base font-bold text-slate-900 hover:text-(--brand) focus:underline focus:outline-hidden"
                      >
                        {{ phoneNumber }}
                      </a>
                      <p v-else class="mt-1 text-base font-semibold text-slate-900">Available upon request</p>
                    </div>
                  </div>

                  <!-- Address -->
                  <div class="flex items-start gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand) text-white">
                      <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Office Address</p>
                      <p class="mt-1 text-sm font-medium text-slate-900 leading-snug">
                        {{ fullAddress }}
                      </p>
                      <a
                        v-if="mapsDirectionUrl"
                        :href="mapsDirectionUrl"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="mt-2 inline-flex items-center text-xs font-semibold text-(--brand-ink) hover:underline focus:outline-hidden"
                      >
                        <span>Open in Google Maps</span>
                        <UIcon name="i-lucide-external-link" class="ml-1 size-3.5" aria-hidden="true" />
                      </a>
                    </div>
                  </div>

                  <!-- Operating Hours Note -->
                  <div class="flex items-start gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand) text-white">
                      <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">General Hours</p>
                      <p class="mt-1 text-sm text-slate-800">
                        Mon–Thu: 9:00 AM – 5:00 PM<br />
                        Fri: 9:00 AM – 12:00 PM
                      </p>
                    </div>
                  </div>
                </div>

                <div class="mt-8 border-t border-slate-200 pt-6">
                  <a
                    v-if="phoneCleanHref"
                    :href="phoneCleanHref"
                    class="flex w-full items-center justify-center rounded-lg bg-(--brand) py-3 text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
                  >
                    <UIcon name="i-lucide-phone" class="mr-2 size-4" aria-hidden="true" />
                    Call to Inquire
                  </a>
                </div>
              </div>
            </div>

            <!-- Embedded Map Display -->
            <div class="lg:col-span-7">
              <div class="overflow-hidden rounded-2xl border border-slate-200 bg-slate-100 shadow-sm">
                <div class="relative h-96 w-full sm:h-112">
                  <iframe
                    v-if="mapEmbedUrl"
                    :src="mapEmbedUrl"
                    title="Office Location Map"
                    class="h-full w-full border-0"
                    loading="lazy"
                    referrerpolicy="no-referrer-when-downgrade"
                  ></iframe>
                  <div v-else class="flex h-full w-full flex-col items-center justify-center p-8 text-center text-slate-500">
                    <UIcon name="i-lucide-map" class="size-12 text-slate-400" aria-hidden="true" />
                    <p class="mt-3 text-sm font-medium">{{ fullAddress }}</p>
                    <a
                      v-if="mapsDirectionUrl"
                      :href="mapsDirectionUrl"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="mt-4 inline-flex items-center text-sm font-semibold text-(--brand-ink) underline"
                    >
                      View on Google Maps
                    </a>
                  </div>
                </div>
                <div class="bg-white px-6 py-4 flex flex-wrap items-center justify-between gap-4">
                  <div>
                    <p class="text-xs font-semibold uppercase text-slate-500">Salt Lake City Office</p>
                    <p class="text-sm font-medium text-slate-900">{{ fullAddress }}</p>
                  </div>
                  <a
                    v-if="mapsDirectionUrl"
                    :href="mapsDirectionUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center rounded-md border border-slate-300 bg-white px-3 py-1.5 text-xs font-semibold text-slate-700 shadow-2xs hover:bg-slate-50 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
                  >
                    <UIcon name="i-lucide-navigation" class="mr-1.5 size-3.5" aria-hidden="true" />
                    Get Directions
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 bg-slate-900 text-slate-300">
      <div class="mx-auto max-w-7xl px-4 py-12 sm:px-6 lg:px-8 lg:py-16">
        <div class="grid grid-cols-1 gap-8 md:grid-cols-12">
          <div class="md:col-span-5">
            <span class="text-xl font-bold tracking-tight text-white">
              {{ businessTitle }}
            </span>
            <p class="mt-1 text-xs font-semibold tracking-wider uppercase text-slate-400">
              {{ businessCategory }}
            </p>
            <p class="mt-4 max-w-sm text-sm leading-relaxed text-slate-400">
              Licensed Certified Public Accountant practice based in Salt Lake City, Utah. Serving individuals and business clients with personal, attentive accounting and tax services.
            </p>
          </div>

          <div class="md:col-span-3">
            <h3 class="text-sm font-bold uppercase tracking-wider text-white">Navigation</h3>
            <ul class="mt-4 space-y-2.5 text-sm">
              <li>
                <a href="#about" class="hover:text-white transition-colors">About</a>
              </li>
              <li>
                <a href="#services" class="hover:text-white transition-colors">Practice Areas</a>
              </li>
              <li>
                <a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a>
              </li>
              <li>
                <a href="#hours" class="hover:text-white transition-colors">Office Hours</a>
              </li>
              <li>
                <a href="#faq" class="hover:text-white transition-colors">FAQ</a>
              </li>
              <li>
                <a href="#contact" class="hover:text-white transition-colors">Contact</a>
              </li>
            </ul>
          </div>

          <div class="md:col-span-4">
            <h3 class="text-sm font-bold uppercase tracking-wider text-white">Office Location</h3>
            <p class="mt-4 text-sm text-slate-400 leading-relaxed">
              {{ fullAddress }}
            </p>
            <p v-if="phoneNumber" class="mt-2 text-sm text-slate-400">
              Telephone:
              <a :href="phoneCleanHref" class="font-medium text-white hover:underline">{{ phoneNumber }}</a>
            </p>
            <div class="mt-4">
              <a
                v-if="mapsDirectionUrl"
                :href="mapsDirectionUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center text-xs font-medium text-slate-300 hover:text-white underline"
              >
                <span>View Google Maps listing</span>
                <UIcon name="i-lucide-external-link" class="ml-1 size-3" aria-hidden="true" />
              </a>
            </div>
          </div>
        </div>

        <div class="mt-12 border-t border-slate-800 pt-8 flex flex-col items-center justify-between gap-4 sm:flex-row text-xs text-slate-500">
          <p>&copy; {{ currentYear }} {{ businessTitle }}. All rights reserved.</p>
          <p>Certified Public Accountant &bull; Salt Lake City, Utah</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bottom Action Bar -->
    <div class="fixed right-0 bottom-0 left-0 z-30 border-t border-slate-200 bg-white/95 px-4 pt-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg backdrop-blur-md md:hidden">
      <div class="flex items-center gap-3">
        <a
          v-if="phoneCleanHref"
          :href="phoneCleanHref"
          class="flex flex-1 h-11 items-center justify-center rounded-lg bg-(--brand) text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) focus:outline-hidden"
        >
          <UIcon name="i-lucide-phone" class="mr-2 size-4" aria-hidden="true" />
          <span>Call Office</span>
        </a>
        <a
          v-if="mapsDirectionUrl"
          :href="mapsDirectionUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex flex-1 h-11 items-center justify-center rounded-lg border border-slate-300 bg-white text-sm font-semibold text-slate-700 shadow-2xs hover:bg-slate-50 focus:outline-hidden"
        >
          <UIcon name="i-lucide-map-pin" class="mr-2 size-4 text-slate-500" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
