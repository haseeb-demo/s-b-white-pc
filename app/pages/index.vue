<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const fallback = {
  longitude: -111.9481088,
  input_id: "2b09f190-8e77-481a-8f42-97581953557a",
  link: "https://www.google.com/maps/place/S+B+White+PC/data=!4m7!3m6!1s0x87528bf9a3a355f9:0x402f43564d3c2b39!8m2!3d40.6527919!4d-111.9481088!16s%2Fg%2F11clwpq17r!19sChIJ-VWjo_mLUocROSs8TVZDL0A?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "4624989380274826041",
  title: "S B White PC",
  categories: [
    "Certified public accountant"
  ],
  category: "Certified public accountant",
  address: "2195 W 5400 S #200, Salt Lake City, UT 84129",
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
  popular_times: {},
  web_site: "",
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
  longtitude: -111.9481088,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=5-JfFKcgamL_YVGMDd6IKg&cb_client=search.gws-prod.grass&w=408&h=240&yaw=47.13254&pitch=0&thumbfov=100",
  timezone: "America/Denver",
  price_range: "",
  data_id: "0x87528bf9a3a355f9:0x402f43564d3c2b39",
  street_view_url": "",
  place_id: "ChIJ-VWjo_mLUocROSs8TVZDL0A",
  images: [],
  reservations: null,
  order_online: null,
  menu: {
    link: "",
    source: ""
  },
  owner: {
    id: "104481035318038050146",
    name: "S B White PC (Owner)",
    link: "https://www.google.com/maps/contrib/104481035318038050146"
  },
  complete_address: {
    borough: "",
    street: "2195 W 5400 S #200",
    city: "Salt Lake City",
    postal_code: "84129",
    state: "Utah",
    country: "US"
  },
  credit_cards_accepted": null,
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
          enabled": true
        },
        {
          name: "Wheelchair accessible restroom",
          enabled": true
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
      Images: null,
      When: "7 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUMwNXY2N1RREAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/113624628829181995613/reviews?hl=en-US",
      posted_at_unix_micros": 1569367845497767,
      updated_at_unix_micros": 1569367845497767,
      language: "en",
      translated_lang": "",
      text_original: "The Steve White CPA firm is led by Steve himself. He's a hands-on professional that meets with clients personally. He's professional, stays up-to-date professionally  & his active lifestyle includes being a Triathalon competitor. Those are attributes that led me as a financial professional prior to my retirement as an investment adviser & financial planner to recommend Steve.",
      text_translated": "",
      published_at: "2019-09-24T23:30:45.497767Z"
    },
    {
      Name: "GMstought",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLnqwAp90AcGqkmdmbv3BdCSjEwY2TQBame4wpiqxbr7kHoig=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Stephen took 10 min out of his busy day (2 days before tax day) to give me some advice on returns that had been rejected and how I should handle it. Good dude, I would come back with actual business for sure.",
      Images: null,
      When: "6 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUM4czhYanNRRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/117397561939542822909/reviews?hl=en-US",
      posted_at_unix_micros": 1594669505405850,
      updated_at_unix_micros": 1594669505405850,
      language: "en",
      translated_lang": "",
      text_original: "Stephen took 10 min out of his busy day (2 days before tax day) to give me some advice on returns that had been rejected and how I should handle it. Good dude, I would come back with actual business for sure.",
      text_translated": "",
      published_at: "2020-07-13T19:45:05.40585Z"
    },
    {
      Name: "Kenneth Young",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjU6dc9g8REFHOeSVwLGd0HcniWFYtUE5oJrnABQMlQBHrufbC_h=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Steve has been our accountant for many years. He has always provided excellent service.",
      Images: null,
      When: "6 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURzdnNQOFlnEAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/117858866586347888844/reviews?hl=en-US",
      posted_at_unix_micros": 1583425929483499,
      updated_at_unix_micros": 1583425929483499,
      language: "en",
      translated_lang": "",
      text_original: "Steve has been our accountant for many years. He has always provided excellent service.",
      text_translated": "",
      published_at: "2020-03-05T16:32:09.483499Z"
    },
    {
      Name: "Daniel Sabo",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXrKR5mRqTYQdxkF1SG4d0f3SaJz3UHCRGdVnORS3MiS1ua2fUk=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "The accounting was straight forward,  professional, and affordable, although this review is a couple of years late. I appreciate the service.",
      Images: null,
      When: "5 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUR5eHJyYW1RRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/111309977059888779625/reviews?hl=en-US",
      posted_at_unix_micros": 1614946009411740,
      updated_at_unix_micros": 1614946009411740,
      language: "en",
      translated_lang": "",
      text_original: "The accounting was straight forward,  professional, and affordable, although this review is a couple of years late. I appreciate the service.",
      text_translated": "",
      published_at: "2021-03-05T12:06:49.41174Z"
    },
    {
      Name: "john gould",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjViapKEvDdSHmVzefMPPcFfYRff-MdZPh9Iie0NPXP_S_LfjgOX=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Called on 09/29/2025 and was told they have retired.",
      Images: null,
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT214VFlVcFZaRGx6TTFOU1FUVm1TVmMyVFZOcWVWRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/104007439799546281395/reviews?hl=en-US",
      posted_at_unix_micros": 1759160752763348,
      updated_at_unix_micros": 1759160752763348,
      language: "en",
      translated_lang": "",
      text_original: "Called on 09/29/2025 and was told they have retired.",
      text_translated": "",
      published_at: "2025-09-29T15:45:52.763348Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value ?? fallback)

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

function isValidHttpUrl(str: unknown): boolean {
  if (typeof str !== 'string' || !str.trim()) return false
  try {
    const url = new URL(str.trim())
    return url.protocol === 'http:' || url.protocol === 'https:'
  } catch {
    return false
  }
}

const title = computed(() => cleanString(b.value?.title) || 'S B White PC')
const category = computed(() => cleanString(b.value?.category) || 'Certified public accountant')
const street = computed(() => cleanString(b.value?.complete_address?.street) || cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Salt Lake City')
const state = computed(() => cleanString(b.value?.complete_address?.state) || 'UT')
const postalCode = computed(() => cleanString(b.value?.complete_address?.postal_code) || '84129')
const phone = computed(() => cleanString(b.value?.phone))
const mapLink = computed(() => isValidHttpUrl(b.value?.link) ? b.value.link.trim() : '')
const rating = computed(() => safeNumber(b.value?.review_rating) ?? 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 6)
const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const fullAddress = computed(() => {
  const parts = [street.value, city.value, state.value, postalCode.value].filter(Boolean)
  return parts.join(', ')
})

const emailRecipient = computed(() => {
  const arr = safeArray<string>(b.value?.emails)
  const first = arr[0]
  return typeof first === 'string' && first.includes('@') ? first.trim() : ''
})

const enabledAttributes = computed(() => {
  const list: string[] = []
  const aboutArr = safeArray<{ name?: string; options?: Array<{ name?: string; enabled?: boolean }> }>(b.value?.about)
  for (const group of aboutArr) {
    const opts = safeArray<{ name?: string; enabled?: boolean }>(group?.options)
    for (const opt of opts) {
      if (opt?.enabled && typeof opt?.name === 'string' && opt.name.trim()) {
        list.push(opt.name.trim())
      }
    }
  }
  return list
})

const hoursList = computed(() => {
  const rawObj = b.value?.open_hours
  if (!rawObj || typeof rawObj !== 'object') return []
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const result: Array<{ day: string; hours: string }> = []
  for (const day of days) {
    const rawVal = (rawObj as Record<string, unknown>)[day]
    const valArray = safeArray<string>(rawVal)
    const hoursStr = valArray.map(s => cleanString(s)).filter(Boolean).join(', ') || 'Closed'
    result.push({ day, hours: hoursStr })
  }
  return result
})

const todayName = ref<string | null>(null)
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'America/Denver'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()] || null
  }
})

const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  if (typeof window !== 'undefined') {
    window.addEventListener('keydown', handleKeydown)
  }
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeydown)
  }
})

const reviewsList = computed(() => {
  const combined = [...safeArray<Record<string, unknown>>(b.value?.user_reviews), ...safeArray<Record<string, unknown>>(b.value?.user_reviews_extended)]
  const seen = new Set<string>()
  const result: Array<{
    id: string
    name: string
    rating: number
    text: string
    date: string
    avatar: string
    initials: string
  }> = []

  for (const item of combined) {
    if (!item || typeof item !== 'object') continue
    const id = cleanString(item.review_id) || cleanString(item.Name) + cleanString(item.published_at)
    if (seen.has(id)) continue
    seen.add(id)

    const text = cleanString(item.text_original) || cleanString(item.text_translated) || cleanString(item.Description)
    if (!text) continue

    const name = cleanString(item.Name) || 'Satisfied Client'
    const r = safeNumber(item.Rating) ?? safeNumber(item.rating_float) ?? 5
    const pubAt = cleanString(item.published_at)
    let dateStr = cleanString(item.When)
    if (pubAt) {
      try {
        dateStr = new Date(pubAt).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
      } catch {
        // use fallback dateStr
      }
    }
    const avatar = isValidHttpUrl(item.ProfilePicture) ? (item.ProfilePicture as string).trim() : ''
    const initials = name.split(' ').map(n => n[0]).join('').slice(0, 2).toUpperCase() || 'C'

    result.push({
      id,
      name,
      rating: Math.min(5, Math.max(1, Math.round(r))),
      text,
      date: dateStr,
      avatar,
      initials
    })
  }

  return result.slice(0, 6)
})

const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

const mapEmbedUrl = computed(() => {
  const lat = latitude.value
  const lng = longitude.value
  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  if (fullAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (mapLink.value) return mapLink.value
  if (fullAddress.value) return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress.value)}`
  return ''
})

const faqList = [
  {
    q: 'What accounting services are offered at S B White PC?',
    a: 'S B White PC provides certified public accounting services in Salt Lake City, focusing on personal tax guidance, accounting consultation, tax return review, and individual client service.'
  },
  {
    q: 'Where is the office located?',
    a: `The office is located at 2195 W 5400 S #200, Salt Lake City, UT 84129. It is convenient to reach with dedicated parking in the area.`
  },
  {
    q: 'What are your standard business hours?',
    a: 'Regular office hours are Monday through Thursday from 9:00 AM to 5:00 PM, and Friday from 9:00 AM to 12:00 PM. The office is closed on Saturday and Sunday.'
  },
  {
    q: 'Is the facility wheelchair accessible?',
    a: 'Yes, the office features a wheelchair accessible entrance, wheelchair accessible parking lot, and wheelchair accessible restroom facility.'
  },
  {
    q: 'How can I schedule a consultation or get in touch?',
    a: 'You can call the office directly at (801) 963-4036 during business hours, or send an enquiry message using the contact form on this page.'
  },
  {
    q: 'What rating does S B White PC have from clients?',
    a: 'S B White PC holds a perfect 5.0 out of 5-star rating on Google based on client reviews praising hands-on personal service, professional expertise, and clear advice.'
  }
]

const formState = ref<{
  name: string
  email: string
  phone: string
  message: string
  website: string
  status: 'idle' | 'sending' | 'success' | 'error'
  errors: { name?: string; email?: string; message?: string }
  feedback: string
}>({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '',
  status: 'idle',
  errors: {},
  feedback: ''
})

function validateForm() {
  const errs: { name?: string; email?: string; message?: string } = {}
  const nameTrim = formState.value.name.trim()
  const emailTrim = formState.value.email.trim()
  const msgTrim = formState.value.message.trim()

  if (!nameTrim) {
    errs.name = 'Full name is required.'
  } else if (nameTrim.length > 100) {
    errs.name = 'Name must be 100 characters or fewer.'
  }

  if (!emailTrim) {
    errs.email = 'Email address is required.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailTrim)) {
    errs.email = 'Please enter a valid email address.'
  } else if (emailTrim.length > 254) {
    errs.email = 'Email must be 254 characters or fewer.'
  }

  if (!msgTrim) {
    errs.message = 'Message is required.'
  } else if (msgTrim.length > 2000) {
    errs.message = 'Message must be 2000 characters or fewer.'
  }

  formState.value.errors = errs
  return Object.keys(errs).length === 0
}

function handleFormSubmit() {
  if (formState.value.website.trim() !== '') {
    formState.value.status = 'success'
    formState.value.feedback = 'Thank you for reaching out. Your enquiry has been processed.'
    return
  }

  if (!validateForm()) {
    formState.value.status = 'error'
    formState.value.feedback = 'Please resolve the highlighted errors before submitting.'
    return
  }

  formState.value.status = 'sending'

  const recipient = emailRecipient.value || 'info@example.com'
  const subject = encodeURIComponent(`Enquiry from ${formState.value.name.trim()} via Website`)
  const bodyLines = [
    `Name: ${formState.value.name.trim()}`,
    `Email: ${formState.value.email.trim()}`,
    formState.value.phone.trim() ? `Phone: ${formState.value.phone.trim()}` : null,
    `\nMessage:\n${formState.value.message.trim()}`
  ].filter(Boolean).join('\n')

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${encodeURIComponent(bodyLines)}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  formState.value.status = 'success'
  formState.value.feedback = recipient.includes('example.com')
    ? 'Your mail application should have opened. You can also reach the office directly by phone at (801) 963-4036.'
    : `Your mail application should have opened. If it did not, please send your email directly to ${recipient}.`
}

const pageTitle = computed(() => `${title.value} | ${category.value} in ${city.value}, ${state.value}`)
const pageDesc = computed(() => `S B White PC is a 5.0-star rated Certified Public Accountant firm in Salt Lake City, UT offering hands-on tax consulting, personal accounting, and financial guidance.`)

useSeoMeta({
  title: pageTitle.value,
  description: pageDesc.value,
  ogTitle: pageTitle.value,
  ogDescription: pageDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle.value,
  twitterDescription: pageDesc.value
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

import { defineLocalBusiness, defineWebSite, defineWebPage, useSchemaOrg } from '#imports'

useSchemaOrg([
  defineWebPage(),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    '@type': 'AccountingService',
    name: title.value,
    description: pageDesc.value,
    telephone: phone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: street.value,
      addressLocality: city.value,
      addressRegion: state.value,
      postalCode: postalCode.value,
      addressCountry: 'US'
    },
    geo: (latitude.value !== null && longitude.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    } : undefined,
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday'],
        opens: '09:00',
        closes: '17:00'
      },
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Friday'],
        opens: '09:00',
        closes: '12:00'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-slate-200"
    style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;"
  >
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand) focus:shadow-md focus:rounded-md focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
    >
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
        <a href="#" class="group flex items-center gap-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 rounded-lg p-1">
          <div class="size-11 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-lg shadow-sm group-hover:bg-(--brand-dark) transition-colors">
            SB
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-lg tracking-tight text-slate-900 group-hover:text-(--brand) transition-colors">
              {{ title }}
            </span>
            <span class="text-xs font-medium text-slate-500">
              {{ category }}
            </span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8" aria-label="Main navigation">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2">Services</a>
          <a href="#why-choose-us" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2">Why Us</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2">Hours</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2">Location</a>
          <a href="#faq" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors py-2">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a
            v-if="phone"
            :href="`tel:${phone.replace(/\D/g, '')}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg border border-slate-300 text-sm font-semibold text-slate-700 bg-white hover:bg-slate-50 hover:border-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-1 transition-all"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ phone }}</span>
          </a>
          <a
            href="#contact"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-1 transition-all"
          >
            <span>Contact Office</span>
            <UIcon name="i-lucide-arrow-right" class="size-4" />
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2.5 text-slate-600 hover:text-slate-900 rounded-lg hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a
          href="#about"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="closeMobileMenu"
        >About</a>
        <a
          href="#services"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Services</a>
        <a
          href="#why-choose-us"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Why Us</a>
        <a
          href="#reviews"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Reviews</a>
        <a
          href="#hours"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Hours</a>
        <a
          href="#location"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Location</a>
        <a
          href="#faq"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="closeMobileMenu"
        >FAQ</a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-2">
          <a
            v-if="phone"
            :href="`tel:${phone.replace(/\D/g, '')}`"
            class="flex items-center justify-center gap-2 w-full py-3 px-4 rounded-lg border border-slate-300 text-sm font-semibold text-slate-800 bg-white"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>Call {{ phone }}</span>
          </a>
          <a
            href="#contact"
            class="flex items-center justify-center gap-2 w-full py-3 px-4 rounded-lg text-sm font-semibold text-white bg-(--brand)"
            @click="closeMobileMenu"
          >
            <span>Contact Office</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-gradient-to-b from-white via-slate-50 to-slate-100/70 pt-12 pb-20 md:pt-20 md:pb-28 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) border border-blue-200/60 text-xs font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Certified Public Accountant • {{ city }}, {{ state }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight">
                {{ title }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Hands-on certified public accounting and tax guidance tailored for individuals and local businesses in {{ city }}. Professional, experienced, and dedicated personal service.
              </p>

              <!-- Star Rating Summary -->
              <div class="flex items-center gap-4 pt-1">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <div class="text-sm font-medium text-slate-700">
                  <span class="font-bold text-slate-900">{{ rating.toFixed(1) }}</span> Rating
                  <span class="text-slate-400 mx-1">•</span>
                  <span class="text-slate-600">{{ reviewCount }} Verified Client Reviews</span>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap items-center gap-4">
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md hover:shadow-lg focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 transition-all"
                >
                  <span>Get in Touch</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>

                <a
                  v-if="phone"
                  :href="`tel:${phone.replace(/\D/g, '')}`"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl border border-slate-300 text-base font-semibold text-slate-800 bg-white hover:bg-slate-50 hover:border-slate-400 shadow-xs focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 transition-all"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
                  <span>Call {{ phone }}</span>
                </a>
              </div>

              <!-- Key Quick Attributes -->
              <div v-if="enabledAttributes.length > 0" class="pt-6 border-t border-slate-200/80 flex flex-wrap items-center gap-y-2 gap-x-6 text-xs font-medium text-slate-600">
                <div v-for="attr in enabledAttributes" :key="attr" class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600 shrink-0" />
                  <span>{{ attr }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Visual Card Layout for Financial/CPA Brand -->
                <div class="bg-white rounded-2xl p-6 sm:p-8 shadow-xl border border-slate-200/80 space-y-6">
                  <div class="flex items-center justify-between border-b border-slate-100 pb-5">
                    <div class="flex items-center gap-3">
                      <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                        <UIcon name="i-lucide-file-text" class="size-6" />
                      </div>
                      <div>
                        <h2 class="text-base font-bold text-slate-900">Tax & Accounting Office</h2>
                        <p class="text-xs text-slate-500">{{ street }}</p>
                      </div>
                    </div>
                    <UBadge color="neutral" variant="subtle" size="sm">Salt Lake City</UBadge>
                  </div>

                  <div class="space-y-3">
                    <div class="flex items-start gap-3 p-3.5 rounded-xl bg-slate-50 border border-slate-100">
                      <UIcon name="i-lucide-user-check" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                      <div>
                        <p class="text-xs font-semibold text-slate-900">Personal Practitioner</p>
                        <p class="text-xs text-slate-600">Direct, hands-on consultation and tax preparation with client-focused attention.</p>
                      </div>
                    </div>

                    <div class="flex items-start gap-3 p-3.5 rounded-xl bg-slate-50 border border-slate-100">
                      <UIcon name="i-lucide-shield-check" class="size-5 text-emerald-600 shrink-0 mt-0.5" />
                      <div>
                        <p class="text-xs font-semibold text-slate-900">Certified Professional</p>
                        <p class="text-xs text-slate-600">Licensed CPA expertise adhering to current regulations and standards.</p>
                      </div>
                    </div>

                    <div class="flex items-start gap-3 p-3.5 rounded-xl bg-slate-50 border border-slate-100">
                      <UIcon name="i-lucide-clock" class="size-5 text-amber-600 shrink-0 mt-0.5" />
                      <div>
                        <p class="text-xs font-semibold text-slate-900">Office Schedule</p>
                        <p class="text-xs text-slate-600">Mon–Thu: 9 AM–5 PM • Fri: 9 AM–12 PM</p>
                      </div>
                    </div>
                  </div>

                  <div class="pt-2">
                    <a
                      href="#location"
                      class="w-full flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 transition-colors"
                    >
                      <UIcon name="i-lucide-map-pin" class="size-4 text-slate-500" />
                      <span>View Map & Directions</span>
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-y border-slate-200/80 py-8 shadow-2xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="text-3xl font-extrabold text-slate-900 tracking-tight flex items-center justify-center gap-1">
                <span>{{ rating.toFixed(1) }}</span>
                <UIcon name="i-lucide-star" class="size-6 text-amber-400 fill-amber-400" />
              </div>
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500 mt-1">Google Rating</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="text-3xl font-extrabold text-slate-900 tracking-tight">
                {{ reviewCount }}
              </div>
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500 mt-1">5-Star Reviews</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="text-xl font-bold text-slate-900 tracking-tight truncate px-2">
                {{ category }}
              </div>
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500 mt-1">Professional License</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="text-xl font-bold text-slate-900 tracking-tight truncate px-2">
                {{ city }}, {{ state }}
              </div>
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500 mt-1">Service Area</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <UBadge color="neutral" variant="soft" size="md">Accounting Practice</UBadge>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Personalized Tax & Financial Accounting
            </h2>
            <p class="text-lg text-slate-600 leading-relaxed text-balance">
              Providing hands-on public accounting services with direct client interaction and dedicated focus in Salt Lake City.
            </p>
          </div>

          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <h3 class="text-2xl font-bold text-slate-900">
                Direct Professional Service You Can Rely On
              </h3>
              <p class="text-slate-600 leading-relaxed">
                At {{ title }}, accounting is conducted with a hands-on approach. Clients meet personally with an experienced Certified Public Accountant who takes the time to understand specific tax scenarios and financial details.
              </p>
              <p class="text-slate-600 leading-relaxed">
                Whether dealing with straightforward annual filings or evaluating rejected tax returns during high-demand tax seasons, the practice is committed to practical advice, active staying up-to-date with tax regulations, and straightforward service.
              </p>

              <div class="pt-4 grid sm:grid-cols-2 gap-4">
                <div class="p-4 rounded-xl bg-white border border-slate-200/80 shadow-2xs">
                  <div class="flex items-center gap-3 mb-2">
                    <UIcon name="i-lucide-users" class="size-5 text-(--brand-ink)" />
                    <h4 class="font-bold text-slate-900 text-sm">Direct Consultation</h4>
                  </div>
                  <p class="text-xs text-slate-600">Personal meetings and direct communication for all your accounting needs.</p>
                </div>

                <div class="p-4 rounded-xl bg-white border border-slate-200/80 shadow-2xs">
                  <div class="flex items-center gap-3 mb-2">
                    <UIcon name="i-lucide-check-check" class="size-5 text-emerald-600" />
                    <h4 class="font-bold text-slate-900 text-sm">Practical Guidance</h4>
                  </div>
                  <p class="text-xs text-slate-600">Clear solutions and professional advise tailored to your specific return.</p>
                </div>
              </div>
            </div>

            <!-- Attributes & Facility Info -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-sm space-y-6">
              <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">
                Office & Accessibility Features
              </h3>

              <div class="space-y-4">
                <div v-for="attr in enabledAttributes" :key="attr" class="flex items-center gap-3 p-3 rounded-lg bg-slate-50">
                  <UIcon name="i-lucide-check" class="size-5 text-emerald-600 shrink-0" />
                  <span class="text-sm font-semibold text-slate-800">{{ attr }}</span>
                </div>

                <div class="flex items-center gap-3 p-3 rounded-lg bg-slate-50">
                  <UIcon name="i-lucide-building" class="size-5 text-(--brand-ink) shrink-0" />
                  <span class="text-sm font-semibold text-slate-800">Suite 200 Office Building</span>
                </div>

                <div class="flex items-center gap-3 p-3 rounded-lg bg-slate-50">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0" />
                  <span class="text-sm font-semibold text-slate-800">Direct Phone Support</span>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-100">
                <div class="text-xs text-slate-500 leading-relaxed">
                  Located at {{ street }} in {{ city }}, Utah. Office appointments available during weekday business hours.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <UBadge color="neutral" variant="soft" size="md">Core Offerings</UBadge>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              CPA & Financial Services
            </h2>
            <p class="text-lg text-slate-600">
              Professional accounting solutions structured to meet individual and local business needs.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-slate-50/80 rounded-2xl p-8 border border-slate-200/80 hover:border-slate-300 transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-calculator" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Tax Preparation & Guidance</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Individual and professional tax planning, preparation, and support to ensure compliance and accurate filing.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60 text-xs font-semibold text-slate-500 flex items-center gap-1">
                <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600" />
                <span>Personal Tax Support</span>
              </div>
            </div>

            <div class="bg-slate-50/80 rounded-2xl p-8 border border-slate-200/80 hover:border-slate-300 transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-file-text" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Return Review & Consultation</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Troubleshooting rejected tax returns and providing practical instructions on how to handle tax notices and adjustments.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60 text-xs font-semibold text-slate-500 flex items-center gap-1">
                <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600" />
                <span>Notice Resolution Advice</span>
              </div>
            </div>

            <div class="bg-slate-50/80 rounded-2xl p-8 border border-slate-200/80 hover:border-slate-300 transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-briefcase" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Personal CPA Advisory</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Straightforward financial consultation and accounting advisory delivered with direct, personal client engagement.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60 text-xs font-semibold text-slate-500 flex items-center gap-1">
                <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600" />
                <span>Individualized Attention</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section id="why-choose-us" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <UBadge color="neutral" variant="soft" size="md">Client Feedback Highlights</UBadge>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Why Clients Recommend S B White PC
            </h2>
            <p class="text-lg text-slate-600">
              Key qualities highlighted by client reviews and financial professionals.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-2xs space-y-4">
              <div class="size-10 rounded-lg bg-amber-50 text-amber-600 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-user-check" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Hands-on Professionalism</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Clients frequently emphasize meeting personally with their CPA rather than being handed off to junior staff.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-2xs space-y-4">
              <div class="size-10 rounded-lg bg-blue-50 text-blue-600 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-heart-handshake" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Responsive & Helpful</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Reviewers note that time is taken even during busy tax periods to offer guidance on urgent tax return issues.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-2xs space-y-4">
              <div class="size-10 rounded-lg bg-emerald-50 text-emerald-600 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-star" class="size-5 fill-emerald-600 text-emerald-600" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">5.0 Star Rating</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Consistent 5-star ratings from long-term accounting clients and financial planners recommending the practice.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA Banner -->
      <section class="bg-(--brand) text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-balance">
            Need Accounting Assistance or Tax Return Guidance?
          </h2>
          <p class="text-blue-100 text-lg max-w-2xl mx-auto text-pretty">
            Contact the Salt Lake City office during weekday business hours to speak regarding your accounting needs.
          </p>
          <div class="pt-2 flex flex-wrap justify-center gap-4">
            <a
              href="#contact"
              class="inline-flex items-center gap-2 px-8 py-3.5 rounded-xl text-base font-semibold text-(--brand-ink) bg-white hover:bg-slate-100 shadow-md transition-all"
            >
              <span>Contact the Office</span>
              <UIcon name="i-lucide-arrow-right" class="size-5" />
            </a>
            <a
              v-if="phone"
              :href="`tel:${phone.replace(/\D/g, '')}`"
              class="inline-flex items-center gap-2 px-7 py-3.5 rounded-xl text-base font-semibold text-white border border-white/40 hover:bg-white/10 transition-all"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <UBadge color="neutral" variant="soft" size="md">Client Feedback</UBadge>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Client Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-amber-400 text-amber-400" />
              </div>
              <span class="text-slate-900 font-bold text-lg">{{ rating.toFixed(1) }}</span>
              <span class="text-slate-500 text-sm">({{ reviewCount }} ratings)</span>
            </div>
          </div>

          <div v-if="reviewsList.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="rev in reviewsList"
              :key="rev.id"
              class="bg-slate-50 rounded-2xl p-6 border border-slate-200/80 flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar
                      :src="rev.avatar"
                      :alt="rev.name"
                      :text="rev.initials"
                      size="md"
                      class="bg-slate-200 text-slate-700 font-semibold"
                    />
                    <div>
                      <h3 class="text-sm font-bold text-slate-900">{{ rev.name }}</h3>
                      <p class="text-xs text-slate-500">{{ rev.date }}</p>
                    </div>
                  </div>
                </div>

                <div class="flex items-center gap-0.5 text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in rev.rating" :key="i" class="size-4 fill-amber-400" />
                </div>

                <div class="text-sm text-slate-700 leading-relaxed">
                  <p :class="{ 'line-clamp-4': !expandedReviews[rev.id] }">
                    "{{ rev.text }}"
                  </p>
                  <button
                    v-if="rev.text.length > 160"
                    type="button"
                    class="mt-2 text-xs font-semibold text-(--brand-ink) hover:underline focus:outline-hidden"
                    @click="toggleReviewExpand(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>

              <div class="pt-3 border-t border-slate-200/60 text-xs text-slate-400 flex items-center justify-between">
                <span>Verified Google Review</span>
                <UIcon name="i-lucide-quote" class="size-4 text-slate-300" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <UBadge color="neutral" variant="soft" size="md">Office Hours</UBadge>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Weekly Schedule
            </h2>
            <p class="text-sm text-slate-500">
              Times displayed in {{ cleanString(b.timezone) || 'America/Denver' }} timezone.
            </p>
          </div>

          <div class="max-w-xl mx-auto bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
            <div class="p-6 bg-slate-900 text-white flex items-center justify-between">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-6 text-blue-400" />
                <div>
                  <h3 class="font-bold text-base">Office Availability</h3>
                  <p class="text-xs text-slate-400">Regular Consultation Hours</p>
                </div>
              </div>
              <UBadge color="neutral" variant="subtle" size="sm">Salt Lake City</UBadge>
            </div>

            <ul class="divide-y divide-slate-100" role="list">
              <li
                v-for="item in hoursList"
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between transition-colors"
                :class="[
                  todayName === item.day ? 'bg-blue-50/60 font-semibold' : 'hover:bg-slate-50/50'
                ]"
              >
                <div class="flex items-center gap-3">
                  <span class="text-sm text-slate-900 font-medium">{{ item.day }}</span>
                  <UBadge v-if="todayName === item.day" color="info" variant="soft" size="xs">Today</UBadge>
                </div>
                <span
                  class="text-sm font-semibold"
                  :class="item.hours === 'Closed' ? 'text-slate-400' : 'text-slate-700'"
                >
                  {{ item.hours }}
                </span>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <UBadge color="neutral" variant="soft" size="md">Office Location</UBadge>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Visit S B White PC
            </h2>
            <p class="text-lg text-slate-600">
              Conveniently located in Salt Lake City, Utah.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-start">
            <div class="lg:col-span-5 bg-slate-50 rounded-2xl p-8 border border-slate-200/80 space-y-6">
              <h3 class="text-xl font-bold text-slate-900">Address & Contact</h3>

              <div class="space-y-4 text-sm text-slate-700">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <p class="font-bold text-slate-900">Address</p>
                    <p class="text-slate-600 leading-relaxed">{{ fullAddress }}</p>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <p class="font-bold text-slate-900">Phone</p>
                    <a :href="`tel:${phone.replace(/\D/g, '')}`" class="text-(--brand-ink) hover:underline font-medium">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-accessibility" class="size-5 text-emerald-600 shrink-0 mt-0.5" />
                  <div>
                    <p class="font-bold text-slate-900">Accessibility</p>
                    <p class="text-xs text-slate-600">Wheelchair accessible entrance, parking lot & restroom.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-200/80 flex flex-col gap-3">
                <a
                  v-if="directionsUrl"
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>

                <a
                  v-if="phone"
                  :href="`tel:${phone.replace(/\D/g, '')}`"
                  class="w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-semibold text-slate-700 bg-white border border-slate-300 hover:bg-slate-50 transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call Office</span>
                </a>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7 bg-slate-100 rounded-2xl overflow-hidden border border-slate-200/80 h-[380px] lg:h-[420px] shadow-xs relative">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer"
                title="S B White PC Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center text-slate-500">
                <UIcon name="i-lucide-map-pin" class="size-10 text-slate-400 mb-2" />
                <p class="font-semibold text-slate-700">{{ fullAddress }}</p>
                <a
                  v-if="directionsUrl"
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="mt-4 px-4 py-2 bg-white rounded-lg border border-slate-300 text-xs font-semibold text-slate-700 shadow-2xs"
                >
                  Open in Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <UBadge color="neutral" variant="soft" size="md">Common Questions</UBadge>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-lg text-slate-600">
              Clear information about our office, services, and consultations.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-white rounded-xl border border-slate-200/80 p-5 shadow-2xs [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base focus:outline-hidden focus:text-(--brand-ink)">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0 ml-4" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <UBadge color="neutral" variant="soft" size="md">Get In Touch</UBadge>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Contact S B White PC
            </h2>
            <p class="text-lg text-slate-600">
              Send an enquiry or call directly during office hours.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <!-- Left Info Panel -->
            <div class="lg:col-span-5 space-y-8 bg-slate-50 p-8 rounded-2xl border border-slate-200/80">
              <div>
                <h3 class="text-xl font-bold text-slate-900 mb-2">Office Information</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  We are available for consultations during business hours in Salt Lake City.
                </p>
              </div>

              <div class="space-y-5">
                <div v-if="phone" class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h4 class="text-xs font-semibold uppercase text-slate-500">Phone</h4>
                    <a :href="`tel:${phone.replace(/\D/g, '')}`" class="text-base font-bold text-slate-900 hover:text-(--brand)">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h4 class="text-xs font-semibold uppercase text-slate-500">Office Location</h4>
                    <p class="text-sm font-semibold text-slate-900">{{ street }}</p>
                    <p class="text-xs text-slate-600">{{ city }}, {{ state }} {{ postalCode }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h4 class="text-xs font-semibold uppercase text-slate-500">Working Hours</h4>
                    <p class="text-xs font-medium text-slate-700">Mon–Thu: 9:00 AM – 5:00 PM</p>
                    <p class="text-xs font-medium text-slate-700">Friday: 9:00 AM – 12:00 PM</p>
                    <p class="text-xs text-slate-400">Sat–Sun: Closed</p>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-200 text-xs text-slate-500">
                <p>Appointments and consultations can be arranged by calling our office during open hours.</p>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs">
              <h3 class="text-2xl font-bold text-slate-900 mb-1">Send an Enquiry</h3>
              <p class="text-xs text-slate-500 mb-6">
                This form prepares your email app with your message ready to send.
              </p>

              <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                <!-- Honeypot -->
                <div class="sr-only" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input
                    id="website-field"
                    type="text"
                    v-model="formState.website"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <div>
                  <label for="name" class="block text-sm font-semibold text-slate-900 mb-1.5">
                    Full Name <span class="text-red-500">*</span>
                  </label>
                  <input
                    id="name"
                    type="text"
                    v-model="formState.name"
                    autocomplete="name"
                    required
                    maxlength="100"
                    class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm text-slate-900"
                    :class="{ 'border-red-500 ring-1 ring-red-500': formState.errors.name }"
                    :aria-invalid="!!formState.errors.name"
                    :aria-describedby="formState.errors.name ? 'name-error' : undefined"
                    placeholder="Jane Doe"
                  />
                  <p v-if="formState.errors.name" id="name-error" class="mt-1 text-xs text-red-600">
                    {{ formState.errors.name }}
                  </p>
                </div>

                <div class="grid sm:grid-cols-2 gap-5">
                  <div>
                    <label for="email" class="block text-sm font-semibold text-slate-900 mb-1.5">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="email"
                      type="email"
                      v-model="formState.email"
                      autocomplete="email"
                      required
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm text-slate-900"
                      :class="{ 'border-red-500 ring-1 ring-red-500': formState.errors.email }"
                      :aria-invalid="!!formState.errors.email"
                      :aria-describedby="formState.errors.email ? 'email-error' : undefined"
                      placeholder="jane@example.com"
                    />
                    <p v-if="formState.errors.email" id="email-error" class="mt-1 text-xs text-red-600">
                      {{ formState.errors.email }}
                    </p>
                  </div>

                  <div>
                    <label for="phone-input" class="block text-sm font-semibold text-slate-900 mb-1.5">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="phone-input"
                      type="tel"
                      v-model="formState.phone"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm text-slate-900"
                      placeholder="(801) 000-0000"
                    />
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-slate-900 mb-1.5">
                    Message <span class="text-red-500">*</span>
                  </label>
                  <textarea
                    id="message"
                    v-model="formState.message"
                    rows="4"
                    required
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm text-slate-900"
                    :class="{ 'border-red-500 ring-1 ring-red-500': formState.errors.message }"
                    :aria-invalid="!!formState.errors.message"
                    :aria-describedby="formState.errors.message ? 'message-error' : undefined"
                    placeholder="How can we help with your accounting or tax needs?"
                  ></textarea>
                  <p v-if="formState.errors.message" id="message-error" class="mt-1 text-xs text-red-600">
                    {{ formState.errors.message }}
                  </p>
                </div>

                <div v-if="formState.feedback" aria-live="polite" class="p-4 rounded-lg text-sm" :class="[
                  formState.status === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'
                ]">
                  {{ formState.feedback }}
                </div>

                <button
                  type="submit"
                  :disabled="formState.status === 'sending'"
                  class="w-full min-h-[44px] px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) disabled:opacity-50 transition-all focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
                >
                  <span v-if="formState.status === 'sending'">Preparing Email...</span>
                  <span v-else>Open Email App to Send</span>
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid md:grid-cols-4 gap-8">
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3 text-white">
              <div class="size-9 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold text-base">
                SB
              </div>
              <span class="font-bold text-lg tracking-tight">{{ title }}</span>
            </div>
            <p class="text-xs text-slate-400 max-w-sm leading-relaxed">
              Certified Public Accountant practice providing hands-on accounting, tax preparation, and advisory services in {{ city }}, Utah.
            </p>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3">Navigation</h4>
            <ul class="space-y-2 text-xs" role="list">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#why-choose-us" class="hover:text-white transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3">Office Contact</h4>
            <p class="text-xs text-slate-300">{{ street }}</p>
            <p class="text-xs text-slate-400 mb-2">{{ city }}, {{ state }} {{ postalCode }}</p>
            <p v-if="phone" class="text-xs font-semibold text-white">
              <a :href="`tel:${phone.replace(/\D/g, '')}`" class="hover:underline">{{ phone }}</a>
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p class="text-slate-500">{{ category }} • {{ city }}, {{ state }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a
        v-if="phone"
        :href="`tel:${phone.replace(/\D/g, '')}`"
        class="flex-1 min-h-[44px] flex items-center justify-center gap-2 px-4 rounded-xl text-sm font-semibold text-slate-800 bg-slate-100 hover:bg-slate-200 transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
        <span>Call Now</span>
      </a>

      <a
        v-if="directionsUrl"
        :href="directionsUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 min-h-[44px] flex items-center justify-center gap-2 px-4 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
      >
        <UIcon name="i-lucide-navigation" class="size-4" />
        <span>Directions</span>
      </a>
    </div>
  </div>
</template>
