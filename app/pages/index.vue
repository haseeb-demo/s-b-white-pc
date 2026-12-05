<script setup lang="ts">
definePageMeta({
  colorMode: 'light',
})

// Single Source of Truth Fallback Data (Verbatim from input)
const fallback = {
  longitude: -111.9481088,
  latitude: 40.6527919,
  longtitude: -111.9481088,
  title: 'S B White PC',
  category: 'Certified public accountant',
  categories: ['Certified public accountant'],
  address: '2195 W 5400 S #200, Salt Lake City, UT 84129',
  complete_address: {
    street: '2195 W 5400 S #200',
    city: 'Salt Lake City',
    state: 'Utah',
    postal_code: '84129',
    country: 'US',
    borough: '',
  },
  phone: '(801) 963-4036',
  open_hours: {
    Monday: ['9 AM–5 PM'],
    Tuesday: ['9 AM–5 PM'],
    Wednesday: ['9 AM–5 PM'],
    Thursday: ['9 AM–5 PM'],
    Friday: ['9 AM–12 PM'],
    Saturday: ['Closed'],
    Sunday: ['Closed'],
  },
  review_count: 6,
  review_rating: 5,
  reviews_per_rating: {
    '1': 0,
    '2': 0,
    '3': 0,
    '4': 0,
    '5': 6,
  },
  thumbnail:
    'https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=5-JfFKcgamL_YVGMDd6IKg&cb_client=search.gws-prod.grass&w=408&h=240&yaw=47.13254&pitch=0&thumbfov=100',
  timezone: 'America/Denver',
  place_id: 'ChIJ-VWjo_mLUocROSs8TVZDL0A',
  link: 'https://www.google.com/maps/place/S+B+White+PC/data=!4m7!3m6!1s0x87528bf9a3a355f9:0x402f43564d3c2b39!8m2!3d40.6527919!4d-111.9481088!16s%2Fg%2F11clwpq17r!19sChIJ-VWjo_mLUocROSs8TVZDL0A?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        { name: 'Wheelchair accessible entrance', enabled: true },
        { name: 'Wheelchair accessible parking lot', enabled: true },
        { name: 'Wheelchair accessible restroom', enabled: true },
      ],
    },
  ],
  user_reviews: [
    {
      Name: 'Gary Barker',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a-/ALV-UjWbAxAoNY4iD2dIexl6NwXmi7dXG6qhFdIvjIc-bPUVLRHuGXg=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description:
        "The Steve White CPA firm is led by Steve himself. He's a hands-on professional that meets with clients personally. He's professional, stays up-to-date professionally  & his active lifestyle includes being a Triathalon competitor. Those are attributes that led me as a financial professional prior to my retirement as an investment adviser & financial planner to recommend Steve.",
      Images: null,
      When: '7 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUMwNXY2N1RREAE',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url:
        'https://www.google.com/maps/contrib/113624628829181995613/reviews?hl=en-US',
      posted_at_unix_micros: 1569367845497767,
      updated_at_unix_micros: 1569367845497767,
      language: 'en',
      text_original:
        "The Steve White CPA firm is led by Steve himself. He's a hands-on professional that meets with clients personally. He's professional, stays up-to-date professionally  & his active lifestyle includes being a Triathalon competitor. Those are attributes that led me as a financial professional prior to my retirement as an investment adviser & financial planner to recommend Steve.",
      text_translated: '',
      published_at: '2019-09-24T23:30:45.497767Z',
    },
    {
      Name: 'GMstought',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocLnqwAp90AcGqkmdmbv3BdCSjEwY2TQBame4wpiqxbr7kHoig=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description:
        'Stephen took 10 min out of his busy day (2 days before tax day) to give me some advice on returns that had been rejected and how I should handle it. Good dude, I would come back with actual business for sure.',
      Images: null,
      When: '6 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUM4czhYanNRRRAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url:
        'https://www.google.com/maps/contrib/117397561939542822909/reviews?hl=en-US',
      posted_at_unix_micros: 1594669505405850,
      updated_at_unix_micros: 1594669505405850,
      language: 'en',
      text_original:
        'Stephen took 10 min out of his busy day (2 days before tax day) to give me some advice on returns that had been rejected and how I should handle it. Good dude, I would come back with actual business for sure.',
      text_translated: '',
      published_at: '2020-07-13T19:45:05.40585Z',
    },
    {
      Name: 'Kenneth Young',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a-/ALV-UjU6dc9g8REFHOeSVwLGd0HcniWFYtUE5oJrnABQMlQBHrufbC_h=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description:
        'Steve has been our accountant for many years. He has always provided excellent service.',
      Images: null,
      When: '6 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSURzdnNQOFlnEAE',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url:
        'https://www.google.com/maps/contrib/117858866586347888844/reviews?hl=en-US',
      posted_at_unix_micros: 1583425929483499,
      updated_at_unix_micros: 1583425929483499,
      language: 'en',
      text_original:
        'Steve has been our accountant for many years. He has always provided excellent service.',
      text_translated: '',
      published_at: '2020-03-05T16:32:09.483499Z',
    },
    {
      Name: 'Daniel Sabo',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a-/ALV-UjXrKR5mRqTYQdxkF1SG4d0f3SaJz3UHCRGdVnORS3MiS1ua2fUk=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description:
        'The accounting was straight forward,  professional, and affordable, although this review is a couple of years late. I appreciate the service.',
      Images: null,
      When: '5 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUR5eHJyYW1RRRAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url:
        'https://www.google.com/maps/contrib/111309977059888779625/reviews?hl=en-US',
      posted_at_unix_micros: 1614946009411740,
      updated_at_unix_micros: 1614946009411740,
      language: 'en',
      text_original:
        'The accounting was straight forward,  professional, and affordable, although this review is a couple of years late. I appreciate the service.',
      text_translated: '',
      published_at: '2021-03-05T12:06:49.41174Z',
    },
    {
      Name: 'john gould',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a-/ALV-UjViapKEvDdSHmVzefMPPcFfYRff-MdZPh9Iie0NPXP_S_LfjgOX=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Called on 09/29/2025 and was told they have retired.',
      Images: null,
      When: 'a year ago',
      review_id:
        'Ci9DQUlRQUNvZENodHljRjlvT214VFlVcFZaRGx6TTFOU1FUVm1TVmMyVFZOcWVWRRAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url:
        'https://www.google.com/maps/contrib/104007439799546281395/reviews?hl=en-US',
      posted_at_unix_micros: 1759160752763348,
      updated_at_unix_micros: 1759160752763348,
      language: 'en',
      text_original: 'Called on 09/29/2025 and was told they have retired.',
      text_translated: '',
      published_at: '2025-09-29T15:45:52.763348Z',
    },
  ],
  user_reviews_extended: null,
  emails: null,
}

// Data fetching with fallback
const { data: live } = await useFetch('/api/info.json', {
  default: () => null,
})
const business = computed(() => live.value ?? fallback)

// Brand styling definitions (Professional CPA Theme: Deep Slate Blue)
const brandStyle = {
  '--brand': '#1e3a8a',
  '--brand-dark': '#0f172a',
  '--brand-soft': '#eff6ff',
  '--brand-ink': '#1e3a8a',
}

// Navigation items
const navItems = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Why Choose Us', href: '#why-us' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Hours', href: '#hours' },
  { label: 'Contact', href: '#contact' },
]

// State management
const mobileMenuOpen = ref(false)
const currentDayName = ref<string | null>(null)
const expandedReviews = ref<Record<string, boolean>>({})
const brokenImages = ref<Record<string, boolean>>({})

// Form state
const runtimeConfig = useRuntimeConfig()
const contactEndpoint = computed(
  () => (runtimeConfig.public?.contactEndpoint as string) || ''
)
const primaryEmail = computed(() => business.value.emails?.[0] || '')
const hasContactForm = computed(() => {
  const ep = contactEndpoint.value.trim()
  return (
    (ep.startsWith('http://') || ep.startsWith('https://')) ||
    Boolean(primaryEmail.value)
  )
})

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '', // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

// Computed Helpers
const formattedAddress = computed(() => {
  const ca = business.value.complete_address
  if (ca && ca.street && ca.city && ca.state && ca.postal_code) {
    return `${ca.street}, ${ca.city}, ${ca.state} ${ca.postal_code}`.trim()
  }
  return (business.value.address || '').replace(/\|/g, '').trim()
})

const cleanPhone = computed(() => business.value.phone || '')
const phoneTelLink = computed(() => {
  if (!cleanPhone.value) return '#'
  const digits = cleanPhone.value.replace(/[^\d+]/g, '')
  return `tel:${digits}`
})

const validLat = computed(() => {
  const lat = business.value.latitude
  return typeof lat === 'number' && isFinite(lat) ? lat : null
})
const validLng = computed(() => {
  const lng = business.value.longitude ?? business.value.longtitude
  return typeof lng === 'number' && isFinite(lng) ? lng : null
})

const directionsUrl = computed(() => {
  if (validLat.value !== null && validLng.value !== null) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${validLat.value},${validLng.value}`
    if (business.value.place_id) {
      url += `&destination_place_id=${business.value.place_id}`
    }
    return url
  }
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(
    formattedAddress.value
  )}`
})

const mapsEmbedUrl = computed(() => {
  if (validLat.value !== null && validLng.value !== null) {
    return `https://www.google.com/maps?q=${validLat.value},${validLng.value}&output=embed`
  }
  return ''
})

const enabledAttributes = computed(() => {
  const attrs: string[] = []
  if (!business.value.about) return attrs
  for (const group of business.value.about) {
    if (group.options) {
      for (const opt of group.options) {
        if (opt.enabled) {
          attrs.push(opt.name)
        }
      }
    }
  }
  return attrs
})

const formattedReviews = computed(() => {
  const reviews = business.value.user_reviews || []
  return reviews.map((r, idx) => {
    const text = r.text_original || r.text_translated || r.Description || ''
    let pubDate = ''
    if (r.published_at) {
      const d = new Date(r.published_at)
      if (!isNaN(d.getTime())) {
        pubDate = d.toLocaleDateString('en-US', {
          month: 'short',
          year: 'numeric',
        })
      }
    }
    return {
      id: r.review_id || `review-${idx}`,
      name: r.Name || 'Client',
      rating: r.Rating || r.rating_float || 5,
      picture: r.ProfilePicture || '',
      text,
      date: pubDate,
    }
  })
})

const heroImage = computed(() => {
  const raw = business.value.thumbnail
  if (!raw) return ''
  if (raw.includes('googleusercontent.com')) {
    return raw.replace(/=w\d+-h\d+.*$/, '=w1200-k-no')
  }
  return raw
})

// FAQ Items array (Single source of truth for page render & Schema Org)
const faqItems = computed(() => [
  {
    question: 'What accounting services does S B White PC provide?',
    answer:
      'S B White PC provides certified public accounting services, offering hands-on consultation, tax return advice, and straightforward financial and accounting guidance for individuals and businesses.',
  },
  {
    question: 'Where is S B White PC located in Salt Lake City?',
    answer: `Our office is located at ${formattedAddress.value}. We feature wheelchair accessible entrance, parking, and restroom options.`,
  },
  {
    question: 'What are your office hours?',
    answer:
      'S B White PC is open Monday through Thursday from 9:00 AM to 5:00 PM, and Friday from 9:00 AM to 12:00 PM. We are closed on Saturday and Sunday.',
  },
  {
    question: 'How can I schedule a consultation or get in touch?',
    answer: `You can reach our office directly by calling ${cleanPhone.value}. We meet with clients personally to assist with tax and accounting questions.`,
  },
  {
    question: 'Is your office building wheelchair accessible?',
    answer:
      'Yes. S B White PC features a wheelchair accessible entrance, wheelchair accessible parking lot, and wheelchair accessible restroom facility.',
  },
])

// Lifecycle & Client side calculations
onMounted(() => {
  if (business.value.timezone) {
    try {
      currentDayName.value = new Intl.DateTimeFormat('en-US', {
        weekday: 'long',
        timeZone: business.value.timezone,
      }).format(new Date())
    } catch {
      currentDayName.value = new Intl.DateTimeFormat('en-US', {
        weekday: 'long',
      }).format(new Date())
    }
  }
})

// UI handlers
function toggleReview(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

function handleImageError(id: string) {
  brokenImages.value[id] = true
}

// Form submission handler
async function handleFormSubmit() {
  if (form.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const ep = contactEndpoint.value.trim()
  if (ep.startsWith('http://') || ep.startsWith('https://')) {
    try {
      await $fetch(ep, {
        method: 'POST',
        body: {
          name: form.name.trim(),
          email: form.email.trim(),
          phone: form.phone.trim(),
          message: form.message.trim(),
          business: business.value.title,
          source: 'landing-page',
        },
      })
      formStatus.value = 'success'
      form.name = ''
      form.email = ''
      form.phone = ''
      form.message = ''
    } catch {
      formStatus.value = 'error'
      formErrorMessage.value =
        'Failed to send message. Please call us directly.'
    }
  } else if (primaryEmail.value) {
    const subject = encodeURIComponent(
      `Enquiry from ${form.name} via the website`
    )
    const bodyText = `${form.message.trim()}\n\nSender: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone}`
    const mailtoUrl = `mailto:${primaryEmail.value}?subject=${subject}&body=${encodeURIComponent(
      bodyText
    )}`
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }
}

// SEO Composables
const metaTitle = `${business.value.title} | Certified Public Accountant in Salt Lake City, UT`
const metaDesc = `S B White PC provides hands-on certified public accountant services, personal financial advice, and tax consultation in Salt Lake City, Utah.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth',
  },
})

useSeoMeta({
  title: metaTitle,
  description: metaDesc,
  ogTitle: metaTitle,
  ogDescription: metaDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDesc,
})

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'AccountingService',
    name: business.value.title,
    telephone: cleanPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: business.value.complete_address?.street || '',
      addressLocality: business.value.complete_address?.city || 'Salt Lake City',
      addressRegion: business.value.complete_address?.state || 'UT',
      postalCode: business.value.complete_address?.postal_code || '84129',
      addressCountry: business.value.complete_address?.country || 'US',
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: validLat.value || 40.6527919,
      longitude: validLng.value || -111.9481088,
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: business.value.review_rating || 5,
      reviewCount: business.value.review_count || 6,
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday'],
        opens: '09:00',
        closes: '17:00',
      },
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: 'Friday',
        opens: '09:00',
        closes: '12:00',
      },
    ],
  }),
  {
    '@type': 'FAQPage',
    mainEntity: faqItems.value.map((item) => ({
      '@type': 'Question',
      name: item.question,
      acceptedAnswer: {
        '@type': 'Answer',
        text: item.answer,
      },
    })),
  },
])

// MANDATORY UNCONDITIONAL OG IMAGE CALLS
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
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased pb-16 md:pb-0">
    <!-- Skip to main content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand)"
    >
      Skip to main content
    </a>

    <!-- Header Landmark -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Business Name -->
        <a href="#" class="text-xl font-serif font-bold text-slate-900 tracking-tight hover:text-(--brand-ink) transition-colors">
          {{ business.title }}
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center space-x-8" aria-label="Main Navigation">
          <a
            v-for="nav in navItems"
            :key="nav.href"
            :href="nav.href"
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors"
          >
            {{ nav.label }}
          </a>
        </nav>

        <!-- Desktop Primary CTA -->
        <div class="hidden md:flex items-center">
          <a
            :href="phoneTelLink"
            class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 shrink-0 shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call {{ cleanPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-md text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-aria-expanded="mobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white"
        :class="mobileMenuOpen ? 'block' : 'hidden'"
      >
        <div class="px-4 pt-2 pb-6 space-y-3">
          <a
            v-for="nav in navItems"
            :key="nav.href"
            :href="nav.href"
            class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="mobileMenuOpen = false"
          >
            {{ nav.label }}
          </a>
          <div class="pt-4 border-t border-slate-100">
            <a
              :href="phoneTelLink"
              class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-lg bg-(--brand) text-white font-medium text-base shadow-xs"
              @click="mobileMenuOpen = false"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ cleanPhone }}</span>
            </a>
          </div>
        </div>
      </div>
    </header>

    <!-- Main Content Landmark -->
    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-linear-to-b from-slate-100 to-slate-50 pt-12 pb-16 md:pt-20 md:pb-24 border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Hero Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>{{ business.category }} · Salt Lake City</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-slate-900 tracking-tight text-balance">
                {{ business.title }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl text-pretty leading-relaxed">
                Hands-on certified public accountant offering personalized financial advice, individual and business tax consulting, and straightforward client service.
              </p>

              <!-- Rating Badge -->
              <div v-if="business.review_rating" class="flex items-center gap-3 py-1">
                <div class="flex items-center text-amber-500" aria-label="5 out of 5 stars rating">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-slate-900">
                  {{ business.review_rating }}.0
                </span>
                <span class="text-slate-400">·</span>
                <a href="#reviews" class="text-sm text-slate-600 hover:text-(--brand-ink) underline font-medium">
                  {{ business.review_count }} Google Reviews
                </a>
              </div>

              <!-- Hero Actions -->
              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <a
                  :href="phoneTelLink"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-base shadow-sm transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Call {{ cleanPhone }}</span>
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg bg-white border border-slate-300 hover:bg-slate-50 text-slate-700 font-medium text-base shadow-xs transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-slate-400"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-slate-500" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden bg-slate-200 border border-slate-300 shadow-md">
                <img
                  v-if="heroImage && !brokenImages['hero']"
                  :src="heroImage"
                  :alt="`${business.title} – ${business.category}`"
                  width="600"
                  height="450"
                  fetchpriority="high"
                  loading="eager"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="w-full h-80 lg:h-96 object-cover"
                  @error="handleImageError('hero')"
                />
                <div v-else class="w-full h-80 lg:h-96 bg-slate-800 flex flex-col items-center justify-center p-8 text-white text-center">
                  <UIcon name="i-lucide-calculator" class="size-16 text-slate-400 mb-4" />
                  <span class="text-2xl font-serif font-bold">{{ business.title }}</span>
                  <span class="text-slate-300 text-sm mt-2">Certified Public Accountant</span>
                  <span class="text-slate-400 text-xs mt-1">{{ formattedAddress }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS STRIP -->
      <section class="bg-white border-b border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left divide-y md:divide-y-0 md:divide-x divide-slate-200">
            <div class="pt-2 md:pt-0 md:px-4">
              <div class="text-xs uppercase font-semibold text-slate-400 tracking-wider">Rating</div>
              <div class="text-lg font-bold text-slate-900 mt-1 flex items-center justify-center md:justify-start gap-1">
                <span>5.0 / 5.0</span>
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-current" />
              </div>
            </div>

            <div class="pt-2 md:pt-0 md:px-4">
              <div class="text-xs uppercase font-semibold text-slate-400 tracking-wider">Location</div>
              <div class="text-lg font-bold text-slate-900 mt-1">Salt Lake City, UT</div>
            </div>

            <div class="pt-2 md:pt-0 md:px-4">
              <div class="text-xs uppercase font-semibold text-slate-400 tracking-wider">Schedule</div>
              <div class="text-lg font-bold text-slate-900 mt-1">Mon–Thu 9–5, Fri 9–12</div>
            </div>

            <div class="pt-2 md:pt-0 md:px-4">
              <div class="text-xs uppercase font-semibold text-slate-400 tracking-wider">Facility</div>
              <div class="text-lg font-bold text-slate-900 mt-1">Wheelchair Accessible</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 md:py-24 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-block text-sm font-bold uppercase tracking-wider text-(--brand-ink)">
                About S B White PC
              </div>

              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
                Personalized Accounting & Professional Consultation
              </h2>

              <p class="text-slate-600 text-lg leading-relaxed">
                S B White PC is a certified public accounting firm based in Salt Lake City, Utah. Led directly by Steve White, the firm provides hands-on consultation and tax guidance to individuals and local business clients.
              </p>

              <p class="text-slate-600 text-base leading-relaxed">
                Clients highlight Steve’s accessible approach, timely advice on complex returns, and straightforward, professional service built over years of dedicated accounting practice.
              </p>

              <!-- Attributes List -->
              <div v-if="enabledAttributes.length" class="pt-4">
                <h3 class="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-3">Office Accessibility & Features</h3>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <li v-for="attr in enabledAttributes" :key="attr" class="flex items-center gap-2 text-slate-700 text-sm">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 shrink-0" />
                    <span>{{ attr }}</span>
                  </li>
                </ul>
              </div>
            </div>

            <div class="lg:col-span-5 bg-slate-50 border border-slate-200 rounded-2xl p-8 space-y-6 shadow-xs">
              <h3 class="text-xl font-serif font-bold text-slate-900">Direct Office Contact</h3>
              
              <div class="space-y-4">
                <div class="flex items-start gap-3 text-slate-700">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <div class="font-medium">Office Address</div>
                    <div class="text-sm text-slate-500">{{ formattedAddress }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-3 text-slate-700">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <div class="font-medium">Phone Number</div>
                    <a :href="phoneTelLink" class="text-sm text-(--brand-ink) font-semibold hover:underline">
                      {{ cleanPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3 text-slate-700">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <div class="font-medium">Hours</div>
                    <div class="text-sm text-slate-500">Mon–Thu: 9 AM–5 PM | Fri: 9 AM–12 PM</div>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-200">
                <a
                  :href="phoneTelLink"
                  class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call Office</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-16 md:py-24 bg-slate-50 border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="text-sm font-bold uppercase tracking-wider text-(--brand-ink)">Accounting Services</div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              CPA Consultation & Services
            </h2>
            <p class="text-slate-600 text-lg">
              Providing professional accounting advice, tax return assistance, and straightforward service tailored to client needs.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-white rounded-xl p-8 border border-slate-200 shadow-xs space-y-4">
              <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-file-text" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900">Tax Return Guidance</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Personalized advice on complex or rejected tax returns, ensuring straightforward resolution and complete client support.
              </p>
            </div>

            <!-- Service 2 -->
            <div class="bg-white rounded-xl p-8 border border-slate-200 shadow-xs space-y-4">
              <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900">Hands-on CPA Consultation</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Direct, one-on-one consultation with client meetings to handle accounting needs with personal attention.
              </p>
            </div>

            <!-- Service 3 -->
            <div class="bg-white rounded-xl p-8 border border-slate-200 shadow-xs space-y-4">
              <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-calculator" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900">Financial & Accounting Review</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Straightforward, professional, and affordable accounting services for individuals and ongoing accounting clients.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section id="why-us" class="py-16 md:py-24 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="text-sm font-bold uppercase tracking-wider text-(--brand-ink)">Client Insights</div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              Why Clients Recommend S B White PC
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 space-y-3">
              <div class="text-amber-500 flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <h3 class="font-serif font-bold text-slate-900 text-lg">Hands-On Professionalism</h3>
              <p class="text-slate-600 text-sm italic">
                "A hands-on professional that meets with clients personally. He's professional & stays up-to-date professionally."
              </p>
              <div class="text-xs font-semibold text-slate-500">— Gary B., Financial Professional</div>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 space-y-3">
              <div class="text-amber-500 flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <h3 class="font-serif font-bold text-slate-900 text-lg">Responsive Advice</h3>
              <p class="text-slate-600 text-sm italic">
                "Took 10 min out of his busy day to give me some advice on returns that had been rejected and how I should handle it."
              </p>
              <div class="text-xs font-semibold text-slate-500">— GMstought</div>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 space-y-3">
              <div class="text-amber-500 flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <h3 class="font-serif font-bold text-slate-900 text-lg">Straightforward & Affordable</h3>
              <p class="text-slate-600 text-sm italic">
                "The accounting was straight forward, professional, and affordable... I appreciate the service."
              </p>
              <div class="text-xs font-semibold text-slate-500">— Daniel S.</div>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="bg-(--brand) text-white py-12 md:py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold">
            Need Professional Accounting Assistance in Salt Lake City?
          </h2>
          <p class="text-blue-100 max-w-2xl mx-auto text-base sm:text-lg">
            Call S B White PC directly to inquire about CPA consultation and tax advice.
          </p>
          <div class="pt-2 flex flex-col sm:flex-row justify-center gap-4">
            <a
              :href="phoneTelLink"
              class="inline-flex items-center justify-center gap-2 px-6 py-3 rounded-lg bg-white text-slate-900 font-medium text-base hover:bg-slate-100 transition-colors shadow-xs"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
              <span>Call {{ cleanPhone }}</span>
            </a>
            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center gap-2 px-6 py-3 rounded-lg border border-blue-200/40 text-white font-medium text-base hover:bg-white/10 transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="size-5" />
              <span>Visit Office</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-16 md:py-24 bg-slate-50 border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <!-- Section Header -->
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6">
            <div class="space-y-3">
              <div class="text-sm font-bold uppercase tracking-wider text-(--brand-ink)">Selected Client Feedback</div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
                Google Reviews (5.0 Rating)
              </h2>
            </div>

            <a
              v-if="business.link"
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline"
            >
              <span>Read all reviews on Google</span>
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>

          <!-- Rating Breakdown Card -->
          <div class="bg-white p-6 sm:p-8 rounded-xl border border-slate-200 shadow-xs max-w-xl">
            <div class="flex items-center gap-6">
              <div class="text-center">
                <div class="text-4xl font-serif font-bold text-slate-900">5.0</div>
                <div class="flex text-amber-500 my-1 justify-center">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-xs text-slate-500 font-medium">6 Google Reviews</div>
              </div>

              <!-- Rating Bars -->
              <div class="flex-1 space-y-1.5 border-l border-slate-200 pl-6">
                <div v-for="ratingNum in [5, 4, 3, 2, 1]" :key="ratingNum" class="flex items-center gap-2 text-xs text-slate-600">
                  <span class="w-3">{{ ratingNum }}</span>
                  <UIcon name="i-lucide-star" class="size-3 text-amber-500 fill-current" />
                  <div class="flex-1 h-2 bg-slate-100 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-amber-500 rounded-full"
                      :style="{ width: ratingNum === 5 ? '100%' : '0%' }"
                    />
                  </div>
                  <span class="w-4 text-right font-medium">{{ ratingNum === 5 ? 6 : 0 }}</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div
              v-for="rev in formattedReviews"
              :key="rev.id"
              class="bg-white rounded-xl p-6 border border-slate-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar
                      v-if="rev.picture && !brokenImages[rev.id]"
                      :src="rev.picture"
                      :alt="rev.name"
                      size="md"
                      @error="handleImageError(rev.id)"
                    />
                    <div v-else class="size-10 rounded-full bg-slate-200 text-slate-700 flex items-center justify-center font-bold text-sm">
                      {{ rev.name.charAt(0) }}
                    </div>
                    <div>
                      <div class="font-bold text-slate-900 text-sm">{{ rev.name }}</div>
                      <div v-if="rev.date" class="text-xs text-slate-400">{{ rev.date }}</div>
                    </div>
                  </div>

                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                </div>

                <p
                  class="text-slate-700 text-sm leading-relaxed whitespace-pre-line"
                  :class="!expandedReviews[rev.id] && rev.text.length > 200 ? 'line-clamp-4' : ''"
                >
                  {{ rev.text }}
                </p>

                <button
                  v-if="rev.text.length > 200"
                  type="button"
                  class="text-xs font-semibold text-(--brand-ink) hover:underline"
                  @click="toggleReview(rev.id)"
                >
                  {{ expandedReviews[rev.id] ? 'Show less' : 'Read more' }}
                </button>
              </div>

              <div class="pt-3 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span>Verified Google Review</span>
                <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-500" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 md:py-24 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto space-y-8">
            <div class="text-center space-y-4">
              <div class="text-sm font-bold uppercase tracking-wider text-(--brand-ink)">Business Schedule</div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
                Office Hours
              </h2>
            </div>

            <div class="bg-slate-50 border border-slate-200 rounded-xl overflow-hidden shadow-xs">
              <div class="divide-y divide-slate-200">
                <div
                  v-for="(ranges, day) in business.open_hours"
                  :key="day"
                  class="flex items-center justify-between px-6 py-4 text-sm"
                  :class="currentDayName === day ? 'bg-blue-50/80 font-bold text-(--brand-ink)' : 'text-slate-700'"
                >
                  <span class="flex items-center gap-2">
                    <span>{{ day }}</span>
                    <span v-if="currentDayName === day" class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-semibold bg-(--brand) text-white">
                      Today
                    </span>
                  </span>
                  <span class="font-medium" :class="ranges.includes('Closed') ? 'text-slate-400 font-normal' : 'text-slate-900'">
                    {{ ranges.join(', ') }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- VISIT US SECTION -->
      <section class="py-16 md:py-24 bg-slate-50 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="text-sm font-bold uppercase tracking-wider text-(--brand-ink)">Location</div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              Visit S B White PC
            </h2>
            <p class="text-slate-600 text-base">
              Conveniently located in Salt Lake City with accessible entry and parking.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <div class="lg:col-span-5 bg-white p-8 rounded-xl border border-slate-200 shadow-xs space-y-6">
              <h3 class="text-2xl font-serif font-bold text-slate-900">Office Details</h3>

              <div class="space-y-4 text-sm text-slate-700">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-slate-900">Address</div>
                    <div>{{ formattedAddress }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-slate-900">Telephone</div>
                    <a :href="phoneTelLink" class="text-(--brand-ink) hover:underline font-semibold">
                      {{ cleanPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-building" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-slate-900">Building Access</div>
                    <div>Wheelchair accessible entrance, parking lot, and restroom</div>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-200">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Driving Directions</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Container -->
            <div class="lg:col-span-7 bg-slate-200 border border-slate-300 rounded-xl overflow-hidden h-96 shadow-xs">
              <iframe
                v-if="mapsEmbedUrl"
                :src="mapsEmbedUrl"
                width="100%"
                height="100%"
                style="border: 0;"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :title="`Map showing ${business.title}`"
                class="w-full h-full"
              />
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center bg-slate-100 text-slate-600">
                <UIcon name="i-lucide-map-pin" class="size-12 text-slate-400 mb-2" />
                <span class="font-medium text-slate-900">{{ formattedAddress }}</span>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="mt-4 text-sm font-semibold text-(--brand-ink) hover:underline"
                >
                  View on Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section class="py-16 md:py-24 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center space-y-4">
            <div class="text-sm font-bold uppercase tracking-wider text-(--brand-ink)">Frequently Asked Questions</div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              Questions & Information
            </h2>
          </div>

          <div class="space-y-4">
            <UAccordion
              :items="faqItems.map(item => ({ label: item.question, content: item.answer }))"
              :ui="{
                item: 'border-b border-slate-200 py-4',
                button: 'text-left font-serif font-bold text-slate-900 text-lg hover:text-(--brand-ink)',
                content: 'text-slate-600 text-sm leading-relaxed pt-2'
              }"
            />
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="py-16 md:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="text-sm font-bold uppercase tracking-wider text-(--brand-ink)">Contact</div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              Get in Touch with S B White PC
            </h2>
            <p class="text-slate-600 text-base">
              Call our office directly during business hours to consult with Steve White regarding accounting and tax services.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Direct Methods -->
            <div
              :class="hasContactForm ? 'lg:col-span-5' : 'lg:col-span-8 lg:col-start-3'"
              class="bg-white p-8 rounded-xl border border-slate-200 shadow-xs space-y-6"
            >
              <h3 class="text-2xl font-serif font-bold text-slate-900">Direct Office Contact</h3>

              <div class="space-y-6 text-slate-700">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900">Phone</div>
                    <a :href="phoneTelLink" class="text-lg text-(--brand-ink) font-semibold hover:underline">
                      {{ cleanPhone }}
                    </a>
                    <div class="text-xs text-slate-500 mt-0.5">Mon–Thu 9am–5pm, Fri 9am–12pm</div>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900">Address</div>
                    <div class="text-sm text-slate-600">{{ formattedAddress }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check-circle" class="size-5" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900">Personal Service</div>
                    <div class="text-sm text-slate-600">Direct client consultations led by Steve White.</div>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-slate-200">
                <a
                  :href="phoneTelLink"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-base shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Call {{ cleanPhone }}</span>
                </a>
              </div>
            </div>

            <!-- Optional Contact Form -->
            <div v-if="hasContactForm" class="lg:col-span-7 bg-white p-8 rounded-xl border border-slate-200 shadow-xs space-y-6">
              <h3 class="text-2xl font-serif font-bold text-slate-900">Send an Enquiry</h3>
              <p class="text-slate-600 text-sm">
                Fill out the form below to reach our office regarding CPA services.
              </p>

              <form class="space-y-4" @submit.prevent="handleFormSubmit">
                <!-- Honeypot -->
                <input
                  v-model="form.website"
                  type="text"
                  name="website"
                  tabindex="-1"
                  autocomplete="off"
                  aria-hidden="true"
                  class="absolute -left-[9999px]"
                />

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="form-name" class="block text-sm font-medium text-slate-700 mb-1">
                      Your Name <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="form-name"
                      v-model="form.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-3 py-2 border border-slate-300 rounded-md shadow-xs focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                    />
                  </div>

                  <div>
                    <label for="form-email" class="block text-sm font-medium text-slate-700 mb-1">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="form-email"
                      v-model="form.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-3 py-2 border border-slate-300 rounded-md shadow-xs focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                    />
                  </div>
                </div>

                <div>
                  <label for="form-phone" class="block text-sm font-medium text-slate-700 mb-1">
                    Phone Number
                  </label>
                  <input
                    id="form-phone"
                    v-model="form.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-3 py-2 border border-slate-300 rounded-md shadow-xs focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                  />
                </div>

                <div>
                  <label for="form-message" class="block text-sm font-medium text-slate-700 mb-1">
                    Message <span class="text-rose-500">*</span>
                  </label>
                  <textarea
                    id="form-message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-3 py-2 border border-slate-300 rounded-md shadow-xs focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                  />
                </div>

                <div aria-live="polite">
                  <div v-if="formStatus === 'success'" class="p-3 bg-emerald-50 text-emerald-800 rounded-md text-sm border border-emerald-200">
                    <span v-if="primaryEmail">Your email app should have opened. If it did not, call us directly at {{ cleanPhone }}.</span>
                    <span v-else>Thank you! Your message has been sent successfully.</span>
                  </div>
                  <div v-if="formStatus === 'error'" class="p-3 bg-rose-50 text-rose-800 rounded-md text-sm border border-rose-200">
                    {{ formErrorMessage || 'Failed to submit. Please call our office directly.' }}
                  </div>
                </div>

                <button
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="w-full py-3 px-6 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-lg text-sm transition-colors shadow-xs disabled:opacity-50 min-h-[44px]"
                >
                  {{ formStatus === 'sending' ? 'Sending...' : 'Send Message' }}
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer Landmark -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-3">
            <div class="text-xl font-serif font-bold text-white">{{ business.title }}</div>
            <p class="text-sm text-slate-400">
              Certified public accountant in Salt Lake City, Utah offering personal tax and accounting consultations.
            </p>
          </div>

          <div>
            <div class="text-xs uppercase font-bold text-slate-300 tracking-wider mb-3">Quick Navigation</div>
            <ul class="space-y-2 text-sm">
              <li v-for="nav in navItems" :key="nav.href">
                <a :href="nav.href" class="hover:text-white transition-colors">{{ nav.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <div class="text-xs uppercase font-bold text-slate-300 tracking-wider mb-3">Office Info</div>
            <div class="text-sm space-y-2">
              <div>{{ formattedAddress }}</div>
              <div>Phone: <a :href="phoneTelLink" class="text-white underline">{{ cleanPhone }}</a></div>
            </div>
          </div>

          <div>
            <div class="text-xs uppercase font-bold text-slate-300 tracking-wider mb-3">Hours</div>
            <div class="text-sm space-y-1">
              <div>Mon–Thu: 9:00 AM – 5:00 PM</div>
              <div>Friday: 9:00 AM – 12:00 PM</div>
              <div>Sat–Sun: Closed</div>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
          </div>
          <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white underline">
            View on Google Maps
          </a>
        </div>
      </div>
    </footer>

    <!-- Sticky Mobile Bottom Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-slate-200 p-3 z-40 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="phoneTelLink"
          class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-lg bg-(--brand) text-white font-medium text-sm"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call</span>
        </a>
        <a
          :href="directionsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-lg bg-slate-100 border border-slate-300 text-slate-800 font-medium text-sm"
        >
          <UIcon name="i-lucide-map-pin" class="size-4" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
