<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Mandatory Open Graph Declarations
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

// Data fetching
const { data: live } = await useFetch('/api/info.json', { default: () => null })

// Business data access
const b = computed(() => live.value)

// SEO and Meta
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: computed(() => `${b.value?.title || 'Accounting Services'} | CPA in ${b.value?.complete_address?.city || 'Salt Lake City'}`),
  description: computed(() => `Professional accounting services in ${b.value?.complete_address?.city || 'Salt Lake City'}. Serving the community with expert financial guidance and tax support.`),
  ogTitle: computed(() => `${b.value?.title || 'Accounting Services'}`),
  ogDescription: computed(() => `Professional accounting services in ${b.value?.complete_address?.city || 'Salt Lake City'}.`),
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Helper functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

// State
const isMobileMenuOpen = ref(false)
const currentYear = new Date().getFullYear()

// Constants
const brandColor = '#0f172a' // Slate-900 (Professional)

// Navigation
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh flex flex-col font-sans text-slate-900 bg-white" :style="{ '--brand': brandColor, '--brand-dark': '#1e293b', '--brand-soft': '#f1f5f9', '--brand-ink': '#0f172a' }">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold tracking-tight text-slate-950">{{ b?.title || 'Business' }}</a>
        
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-slate-950">{{ link.name }}</a>
          <a href="#contact" class="px-5 py-2.5 bg-(--brand) text-white rounded-md text-sm font-semibold hover:bg-(--brand-dark) transition">Contact Us</a>
        </div>

        <button class="md:hidden p-2 text-slate-600" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu" :aria-expanded="isMobileMenuOpen" aria-controls="mobile-menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden border-t border-slate-100 p-6 flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-lg font-medium" @click="isMobileMenuOpen = false">{{ link.name }}</a>
      </div>
    </header>

    <main id="main-content" class="flex-grow">
      <!-- Hero -->
      <section id="hero" class="py-20 md:py-32 px-6">
        <div class="max-w-4xl mx-auto text-center">
          <UBadge color="neutral" variant="subtle" class="mb-4 uppercase tracking-widest">{{ b?.category || 'Professional Services' }}</UBadge>
          <h1 class="text-5xl md:text-7xl font-extrabold tracking-tighter text-slate-950 mb-6 text-balance">{{ b?.title }}</h1>
          <p class="text-xl text-slate-600 mb-10 max-w-2xl mx-auto">Providing expert accounting and financial support in {{ b?.complete_address?.city || 'your area' }}.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <a href="#contact" class="px-8 py-4 bg-(--brand) text-white rounded-lg font-semibold hover:bg-(--brand-dark) transition">Send an Enquiry</a>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="px-8 py-4 border border-slate-200 rounded-lg font-semibold hover:bg-slate-50 transition">Call (801) 963-4036</a>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-6 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center">
            <p class="text-3xl font-bold">{{ b?.review_rating || '5.0' }}</p>
            <p class="text-sm text-slate-600">Rating</p>
          </div>
          <div class="text-center">
            <p class="text-3xl font-bold">{{ b?.review_count || 0 }}</p>
            <p class="text-sm text-slate-600">Reviews</p>
          </div>
          <div class="text-center col-span-2 md:col-span-1">
            <p class="text-3xl font-bold truncate">{{ b?.complete_address?.city || 'Salt Lake City' }}</p>
            <p class="text-sm text-slate-600">Location</p>
          </div>
          <div class="text-center">
             <div class="flex justify-center gap-1">
               <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 text-amber-500 fill-amber-500" />
             </div>
             <p class="text-sm text-slate-600 mt-1">Excellent</p>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 max-w-5xl mx-auto px-6">
        <h2 class="text-3xl font-bold mb-8">About Our Firm</h2>
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div class="text-lg text-slate-700 leading-relaxed">
            <p class="mb-4">S B White PC is a dedicated accounting firm providing professional financial services. Our hands-on approach ensures that every client receives personalized attention and expert advice tailored to their specific needs.</p>
            <p>Our commitment to staying up-to-date with professional standards allows us to deliver accurate and reliable support for individuals and businesses alike.</p>
          </div>
          <div class="bg-slate-100 rounded-2xl p-8">
             <h3 class="font-bold mb-4">Accessibility Features</h3>
             <ul class="space-y-2">
               <li v-for="opt in safeArray(b?.about?.[0]?.options).filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-2">
                 <UIcon name="i-lucide-check-circle" class="text-(--brand)" />
                 {{ opt.name }}
               </li>
             </ul>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-6">
          <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <article v-for="rev in safeArray(b?.user_reviews).slice(0, 6)" :key="rev.review_id" class="p-6 border border-slate-200 rounded-xl hover:shadow-md transition">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
                <div>
                  <p class="font-semibold text-sm">{{ rev.Name }}</p>
                  <div class="flex gap-0.5">
                    <UIcon v-for="i in rev.Rating" :key="i" name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 text-sm line-clamp-4 italic">"{{ rev.Description }}"</p>
            </article>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="mb-8 text-slate-600">This form opens your email app with your message ready to send. Alternatively, contact us directly.</p>
            
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</p>
            </div>
          </div>

          <form class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200" @submit.prevent>
            <div class="space-y-4">
              <div>
                <label class="block text-sm font-medium mb-1" for="name">Name</label>
                <input type="text" id="name" required class="w-full px-4 py-2 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1" for="email">Email</label>
                <input type="email" id="email" required class="w-full px-4 py-2 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1" for="message">Message</label>
                <textarea id="message" required class="w-full px-4 py-2 border rounded-md min-h-32"></textarea>
              </div>
              <!-- Honeypot -->
              <input type="text" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" class="hidden" />
              
              <button type="submit" class="w-full py-3 bg-(--brand) text-white rounded-md font-semibold hover:bg-(--brand-dark) transition">Prepare Email</button>
            </div>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="py-12 border-t border-slate-200 bg-white">
      <div class="max-w-7xl mx-auto px-6 text-center text-sm text-slate-500">
        <p class="font-bold text-slate-900 mb-2">{{ b?.title }}</p>
        <p>&copy; {{ currentYear }} All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<style>
  html { scroll-behavior: smooth; }
  :root { --brand: #0f172a; --brand-dark: #1e293b; --brand-soft: #f1f5f9; --brand-ink: #0f172a; }
</style>
