<script setup lang="ts">
/**
 * Pakistan Law Company - Professional Legal Services Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: info } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => info.value || {})

// Helper functions for defensive programming
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const safeNumber = (val: unknown): number | null => {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Normalized values
const title = computed(() => cleanString(b.value?.title) || 'Pakistan Law Company')
const category = computed(() => cleanString(b.value?.category) || 'Legal Services')
const fullAddress = computed(() => cleanString(b.value?.address))
const phone = computed(() => cleanString(b.value?.phone))
const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 0)

// Coordinate logic (handling typo in JSON)
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

// --- SEO & Metadata ---

const seoTitle = computed(() => `${title.value} | Expert ${category.value} in Lahore`)
const seoDescription = computed(() => {
  const city = b.value?.complete_address?.city || 'Lahore'
  return `Professional law firm offering sincere legal advice and representation in ${city}. Highly rated legal experts dedicated to justice and client success.`
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: title.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: (lat.value && lng.value) ? {
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    telephone: phone.value,
    ratingValue: rating.value,
    reviewCount: reviewCount.value
  })
])

// --- Component State ---

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  // Use localized timezone if possible, else fallback to local
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value?.timezone || 'Asia/Karachi' })
    todayDay.value = formatter.format(now)
  } catch {
    todayDay.value = days[now.getDay()]
  }
})

// --- Form Logic ---

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContactSubmit = () => {
  if (formData.website) {
    formStatus.value = 'success'
    return
  }

  if (!formData.name || !formData.email || !formData.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${formData.name.trim()} - Website`)
  const body = encodeURIComponent(
    `Name: ${formData.name.trim()}\n` +
    `Email: ${formData.email.trim()}\n` +
    `Phone: ${formData.phone.trim() || 'Not provided'}\n\n` +
    `Message:\n${formData.message.trim()}`
  )

  const mailtoUrl = `mailto:pakistanlawcompany@example.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// --- Imagery Logic ---

const heroImage = 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop' // Professional Law Library
const fallbackLegalImage = 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=2070&auto=format&fit=crop' // Gavel/Scales

const galleryImages = computed(() => {
  const imgs = safeArray<{ image: string }>(b.value?.images).map(i => i.image)
  if (b.value?.thumbnail) imgs.unshift(b.value?.thumbnail)
  return [...new Set(imgs)].filter(Boolean).slice(0, 9)
})

const reviews = computed(() => {
  const items = safeArray<any>(b.value?.user_reviews)
  return items
    .filter(r => cleanString(r.text_original || r.Description))
    .slice(0, 6)
})

const faqItems = [
  {
    label: 'What legal services do you offer?',
    content: 'Pakistan Law Company provides comprehensive legal services including civil litigation, family law, corporate consultancy, and property disputes. Our team is recognized for providing sincere and professional advice.'
  },
  {
    label: 'How can I schedule a consultation?',
    content: 'You can reach us directly via phone at +92 42 37358002 or visit our office in Mozang Chungi, Lahore during business hours (8 AM – 6 PM, Monday to Saturday).'
  },
  {
    label: 'Are you open on weekends?',
    content: 'We are open on Saturdays from 8 AM to 6 PM. We remain closed on Sundays to prepare for the upcoming week\'s court proceedings and client meetings.'
  },
  {
    label: 'Is your office wheelchair accessible?',
    content: 'Yes, our premises include wheelchair-accessible parking for the convenience of all our clients.'
  }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100 selection:text-blue-900" :style="{ '--brand': '#0f172a', '--brand-dark': '#020617', '--brand-soft': '#f1f5f9', '--brand-ink': '#1e293b' }">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:border-2 focus:border-(--brand) focus:rounded-md focus:shadow-lg">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-md border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-16 md:h-20">
        <div class="flex-shrink-0 flex items-center gap-2">
          <div class="size-8 bg-(--brand) rounded flex items-center justify-center">
            <span class="text-white font-serif font-bold text-lg">P</span>
          </div>
          <span class="text-lg md:text-xl font-serif font-bold tracking-tight text-(--brand-ink)">{{ title }}</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" :href="`#${link.toLowerCase()}`" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link }}
          </a>
          <UButton :href="phone ? `tel:${phone}` : '#contact'" color="black" class="rounded-full px-6 font-semibold shadow-sm hover:shadow-md transition-all active:scale-95">
            Book Consultation
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="md:hidden">
          <button 
            @click="isMenuOpen = !isMenuOpen" 
            class="p-2 rounded-md text-slate-600 hover:bg-slate-100 focus:outline-none focus:ring-2 focus:ring-(--brand)"
            :aria-expanded="isMenuOpen"
            aria-label="Toggle navigation menu"
          >
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0" 
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden absolute top-16 left-0 w-full bg-white border-b border-slate-200 shadow-xl overflow-hidden">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" :href="`#${link.toLowerCase()}`" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 border-b border-slate-50">
              {{ link }}
            </a>
            <div class="pt-4 px-3">
              <UButton block :href="phone ? `tel:${phone}` : '#contact'" color="black" size="xl" class="rounded-lg shadow-sm">
                Call Now
              </UButton>
            </div>
          </div>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[80vh] flex items-center pt-12 pb-20 overflow-hidden">
        <div class="absolute inset-0 z-0">
          <div class="absolute inset-0 bg-slate-900/60 z-10"></div>
          <img 
            :src="heroImage" 
            alt="Professional law library background" 
            class="w-full h-full object-cover" 
            loading="eager" 
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
        </div>

        <div class="relative z-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <UBadge v-if="category" variant="subtle" color="white" class="mb-6 uppercase tracking-widest px-3 py-1 bg-white/20 text-white backdrop-blur-sm border-white/30">
              {{ category }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-serif font-bold text-white mb-6 leading-tight text-balance">
              {{ title }}
            </h1>
            <p class="text-lg md:text-xl text-slate-100 mb-10 leading-relaxed text-pretty opacity-90">
              Serving the legal needs of Lahore with integrity, sincerity, and professional expertise. From complex litigation to personal legal advice, we are your advocates for justice.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton 
                size="xl" 
                class="bg-white text-(--brand-ink) hover:bg-slate-100 rounded-lg px-8 font-bold shadow-lg"
                href="#contact"
              >
                Get Sincere Legal Advice
              </UButton>
              <UButton 
                v-if="phone"
                size="xl" 
                variant="outline" 
                class="text-white border-white/50 hover:bg-white/10 rounded-lg px-8 font-bold"
                :href="`tel:${phone}`"
              >
                Call +92 42 37358002
              </UButton>
            </div>

            <!-- Social Proof -->
            <div v-if="reviewCount > 0" class="mt-12 flex items-center gap-4">
              <div class="flex items-center">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 text-yellow-400 fill-yellow-400" />
              </div>
              <p class="text-white/80 text-sm font-medium">
                <span class="text-white font-bold">{{ rating }}/5</span> based on {{ reviewCount }} client reviews in Lahore
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white relative -mt-10 z-30 max-w-6xl mx-auto px-4 lg:px-0">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4 md:gap-8 bg-white p-8 rounded-2xl shadow-xl border border-slate-100">
          <div class="text-center">
            <div class="text-2xl md:text-3xl font-serif font-bold text-(--brand-ink)">5.0</div>
            <div class="text-xs md:text-sm text-slate-500 uppercase tracking-widest mt-1">Google Rating</div>
          </div>
          <div class="text-center border-l border-slate-100">
            <div class="text-2xl md:text-3xl font-serif font-bold text-(--brand-ink)">Professional</div>
            <div class="text-xs md:text-sm text-slate-500 uppercase tracking-widest mt-1">Counseling</div>
          </div>
          <div class="text-center border-l border-slate-100">
            <div class="text-2xl md:text-3xl font-serif font-bold text-(--brand-ink)">Lahore</div>
            <div class="text-xs md:text-sm text-slate-500 uppercase tracking-widest mt-1">Primary Office</div>
          </div>
          <div class="text-center border-l border-slate-100">
            <div class="text-2xl md:text-3xl font-serif font-bold text-(--brand-ink)">{{ todayDay === 'Sunday' ? 'Closed' : 'Open Today' }}</div>
            <div class="text-xs md:text-sm text-slate-500 uppercase tracking-widest mt-1">{{ todayDay === 'Sunday' ? 'Reopening Monday' : 'Until 6:00 PM' }}</div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-square rounded-2xl overflow-hidden shadow-2xl">
                <img 
                  :src="b.value?.images?.[0]?.image || fallbackLegalImage" 
                  alt="Pakistan Law Company Office Exterior" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.src = fallbackLegalImage"
                />
              </div>
              <div class="absolute -bottom-8 -right-8 size-48 bg-(--brand-soft) rounded-2xl -z-10 hidden md:block"></div>
            </div>
            
            <div>
              <h2 class="text-sm font-bold text-blue-600 uppercase tracking-[0.2em] mb-4">Dedicated Advocates</h2>
              <h3 class="text-3xl md:text-4xl font-serif font-bold text-(--brand-ink) mb-6 leading-tight">
                Providing Sincere Legal Advice for Over a Decade in Lahore
              </h3>
              <p class="text-slate-600 mb-6 leading-relaxed">
                At Pakistan Law Company, we understand that legal challenges can be overwhelming. Located in the heart of Lahore, our firm is built on the foundation of trust, professional integrity, and a deep commitment to our clients' success.
              </p>
              <p class="text-slate-600 mb-8 leading-relaxed">
                Our team of professional lawyers specializes in navigating the complexities of the Pakistani legal system. We take pride in offering sincere, transparent advice that empowers our clients to make informed decisions about their civil, family, and corporate matters.
              </p>
              
              <ul class="space-y-4">
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-600 shrink-0 mt-1" />
                  <span class="text-slate-700 font-medium">Expert legal representation in all major courts.</span>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-600 shrink-0 mt-1" />
                  <span class="text-slate-700 font-medium">Sincere and practical counseling for personal cases.</span>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-600 shrink-0 mt-1" />
                  <span class="text-slate-700 font-medium">Wheelchair accessible facilities for easy visit.</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-serif font-bold text-(--brand-ink) mb-6">Our Areas of Expertise</h2>
            <p class="text-slate-600">Comprehensive legal solutions tailored to meet the specific requirements of individuals and corporate entities across Punjab.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(service, idx) in [
              { title: 'Civil Litigation', desc: 'Expert handling of property disputes, contract enforcement, and civil recovery suits.', icon: 'i-lucide-gavel' },
              { title: 'Family Law', desc: 'Compassionate representation for marriage, divorce, child custody, and inheritance matters.', icon: 'i-lucide-users' },
              { title: 'Corporate Services', desc: 'Full-service legal support for business formation, compliance, and commercial agreements.', icon: 'i-lucide-building-2' },
              { title: 'Property Law', desc: 'Legal verification, registration, and dispute resolution for real estate transactions.', icon: 'i-lucide-home' },
              { title: 'Legal Counseling', desc: 'Strategic advisory services providing clear paths for complex legal situations.', icon: 'i-lucide-scroll-text' },
              { title: 'Notary & Documentation', desc: 'Professional drafting of legal notices, deeds, and official documentation.', icon: 'i-lucide-pen-tool' }
            ]" :key="idx" class="bg-white p-8 rounded-xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-(--brand-soft) rounded-lg flex items-center justify-center mb-6">
                <UIcon :name="service.icon" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-(--brand-ink) mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand) rounded-3xl overflow-hidden shadow-2xl flex flex-col lg:flex-row">
            <div class="lg:w-1/2 p-8 md:p-16">
              <h2 class="text-3xl md:text-4xl font-serif font-bold text-white mb-8">Why Clients Trust Us</h2>
              <div class="space-y-10">
                <div class="flex gap-6">
                  <div class="shrink-0 size-12 bg-white/10 rounded-full flex items-center justify-center text-white">
                    <UIcon name="i-lucide-award" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-xl font-bold text-white mb-2">Proven Professionalism</h3>
                    <p class="text-slate-300">As noted by our clients, we maintain the highest standards of professional conduct in all our dealings.</p>
                  </div>
                </div>
                <div class="flex gap-6">
                  <div class="shrink-0 size-12 bg-white/10 rounded-full flex items-center justify-center text-white">
                    <UIcon name="i-lucide-heart-handshake" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-xl font-bold text-white mb-2">Sincere Advice</h3>
                    <p class="text-slate-300">We don't just provide services; we provide honest advice that prioritizes your best interests and legal safety.</p>
                  </div>
                </div>
                <div class="flex gap-6">
                  <div class="shrink-0 size-12 bg-white/10 rounded-full flex items-center justify-center text-white">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-xl font-bold text-white mb-2">Accessible Location</h3>
                    <p class="text-slate-300">Located centrally in Mozang Chungi, Lahore, making us easily accessible for residents across the city.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:w-1/2 bg-slate-200 relative min-h-[300px]">
              <img 
                src="https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=2070&auto=format&fit=crop" 
                alt="Lawyer signing documents" 
                class="absolute inset-0 w-full h-full object-cover"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" v-if="reviews.length > 0" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <h2 class="text-3xl md:text-4xl font-serif font-bold text-(--brand-ink) mb-4">What Our Clients Say</h2>
              <p class="text-slate-600">Actual feedback from individuals who have trusted Pakistan Law Company.</p>
            </div>
            <div class="bg-white p-4 rounded-xl border border-slate-200 flex items-center gap-6 shadow-sm">
              <div class="text-center">
                <div class="text-3xl font-bold text-(--brand-ink)">5.0</div>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <div class="text-sm text-slate-500">
                Based on {{ reviewCount }}<br>Google reviews
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-xl border border-slate-100 shadow-sm flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" :fallback="review.Name?.charAt(0)" />
                <div>
                  <div class="font-bold text-(--brand-ink)">{{ review.Name || 'Anonymous' }}</div>
                  <div class="text-xs text-slate-400">{{ review.When || 'Verified Client' }}</div>
                </div>
              </div>
              <div class="flex text-yellow-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <blockquote class="text-slate-700 italic leading-relaxed mb-6">
                "{{ review.text_original || review.Description }}"
              </blockquote>
              <div class="mt-auto pt-4 border-t border-slate-50 flex items-center justify-between text-xs text-slate-400">
                <span>Via {{ review.source || 'Google' }}</span>
                <UIcon name="i-lucide-quote" class="size-4 opacity-20" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & FAQ Section -->
      <section class="py-24 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div>
              <h2 class="text-2xl md:text-3xl font-serif font-bold text-(--brand-ink) mb-8">Business Hours</h2>
              <div class="bg-slate-50 rounded-2xl p-6 md:p-10 border border-slate-100">
                <div class="space-y-4">
                  <div v-for="(hours, day) in b.value?.open_hours" :key="day" 
                    class="flex items-center justify-between py-2 border-b border-slate-200 last:border-0"
                    :class="{ 'font-bold text-blue-700': todayDay === day }"
                  >
                    <span class="text-slate-600" :class="{ 'text-blue-700': todayDay === day }">{{ day }}</span>
                    <span class="text-(--brand-ink)">
                      <template v-if="Array.isArray(hours)">{{ hours[0] }}</template>
                      <template v-else-if="typeof hours === 'string'">{{ hours }}</template>
                      <template v-else>Closed</template>
                    </span>
                  </div>
                </div>
                <div class="mt-8 flex items-center gap-3 text-sm text-slate-500 italic">
                  <UIcon name="i-lucide-info" class="size-4" />
                  <span>Appointments are recommended for detailed consultations.</span>
                </div>
              </div>
            </div>

            <!-- FAQ -->
            <div>
              <h2 class="text-2xl md:text-3xl font-serif font-bold text-(--brand-ink) mb-8">Frequently Asked Questions</h2>
              <UAccordion 
                :items="faqItems" 
                multiple
                class="space-y-4"
                variant="ghost"
              >
                <template #default="{ item, open }">
                  <div class="flex items-center justify-between w-full py-4 text-left font-bold text-(--brand-ink) border-b border-slate-100 group">
                    <span>{{ item.label }}</span>
                    <UIcon 
                      :name="open ? 'i-lucide-minus' : 'i-lucide-plus'" 
                      class="size-5 transition-transform duration-200"
                    />
                  </div>
                </template>
                <template #item="{ item }">
                  <div class="py-4 text-slate-600 leading-relaxed bg-slate-50/50 px-4 rounded-lg">
                    {{ item.content }}
                  </div>
                </template>
              </UAccordion>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl md:text-4xl font-serif font-bold text-(--brand-ink) mb-6">Contact Our Office</h2>
              <p class="text-slate-600 mb-10 leading-relaxed">
                Reach out to us to discuss your legal matters. Whether you require immediate representation or seek sincere legal guidance, our team in Lahore is ready to assist you.
              </p>

              <div class="space-y-8">
                <div v-if="fullAddress" class="flex items-start gap-5">
                  <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 mb-1">Our Location</h3>
                    <p class="text-slate-600 text-sm leading-relaxed">{{ fullAddress }}</p>
                    <a v-if="lat && lng" :href="`https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`" target="_blank" rel="noopener noreferrer" class="text-blue-600 text-xs font-bold uppercase tracking-wider mt-2 inline-block hover:underline">
                      Get Directions
                    </a>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-5">
                  <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 mb-1">Call Us</h3>
                    <p class="text-slate-600 text-sm">{{ phone }}</p>
                    <p class="text-xs text-slate-400 mt-1">Mon-Sat: 8:00 AM - 6:00 PM</p>
                  </div>
                </div>

                <div class="flex items-start gap-5">
                  <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 mb-1">Email Us</h3>
                    <p class="text-slate-600 text-sm">pakistanlawcompany@example.com</p>
                  </div>
                </div>
              </div>
              
              <!-- Map Embed -->
              <div v-if="lat && lng" class="mt-12 rounded-2xl overflow-hidden h-64 border border-slate-200 shadow-sm bg-slate-100">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${lat},${lng}`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-slate-50 rounded-2xl p-8 md:p-12 border border-slate-200 shadow-sm h-fit">
              <h3 class="text-2xl font-serif font-bold text-(--brand-ink) mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 text-sm mb-8">Provide your details and we will get in touch with you shortly.</p>
              
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <label for="website">Website</label>
                  <input v-model="formData.website" id="website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">Full Name *</label>
                    <input 
                      v-model="formData.name" 
                      id="name" 
                      type="text" 
                      required 
                      maxlength="100" 
                      placeholder="Enter your name"
                      class="w-full bg-white border border-slate-300 rounded-lg px-4 py-3 text-slate-900 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-none transition-all placeholder:text-slate-400"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">Email Address *</label>
                    <input 
                      v-model="formData.email" 
                      id="email" 
                      type="email" 
                      required 
                      maxlength="254" 
                      placeholder="email@example.com"
                      class="w-full bg-white border border-slate-300 rounded-lg px-4 py-3 text-slate-900 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-none transition-all placeholder:text-slate-400"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">Phone Number (Optional)</label>
                  <input 
                    v-model="formData.phone" 
                    id="phone" 
                    type="tel" 
                    maxlength="30" 
                    placeholder="+92 XXX XXXXXXX"
                    class="w-full bg-white border border-slate-300 rounded-lg px-4 py-3 text-slate-900 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-none transition-all placeholder:text-slate-400"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">How can we help? *</label>
                  <textarea 
                    v-model="formData.message" 
                    id="message" 
                    required 
                    rows="4" 
                    maxlength="2000" 
                    placeholder="Briefly describe your legal concern..."
                    class="w-full bg-white border border-slate-300 rounded-lg px-4 py-3 text-slate-900 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-none transition-all placeholder:text-slate-400 resize-none"
                  ></textarea>
                </div>

                <div class="pt-4">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-lg shadow-lg"
                    :disabled="formStatus === 'sending'"
                    :loading="formStatus === 'sending'"
                  >
                    Send Enquiry
                  </UButton>
                </div>

                <div aria-live="polite" class="mt-4">
                  <p v-if="formStatus === 'success'" class="text-sm font-medium text-green-700 bg-green-50 p-4 rounded-lg border border-green-100 flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5" />
                    <span>Your email app should have opened. If not, please contact us at pakistanlawcompany@example.com</span>
                  </p>
                  <p v-if="formStatus === 'idle'" class="text-[10px] text-slate-400 text-center uppercase tracking-widest font-bold">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-white rounded flex items-center justify-center">
                <span class="text-slate-900 font-serif font-bold text-lg">P</span>
              </div>
              <span class="text-xl font-serif font-bold tracking-tight text-white">{{ title }}</span>
            </div>
            <p class="text-slate-400 max-w-sm leading-relaxed mb-6">
              Professional legal advocacy in Lahore, providing sincere legal advice and representation for civil, family, and corporate cases.
            </p>
            <div class="flex items-center gap-4">
              <UButton v-if="b.value?.link" :href="b.value.link" target="_blank" rel="noopener noreferrer" icon="i-lucide-map" color="white" variant="ghost" class="text-slate-400 hover:text-white" label="Google Maps" />
            </div>
          </div>

          <div>
            <h4 class="font-bold text-white mb-6 uppercase tracking-widest text-sm">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase()}`" class="text-slate-400 hover:text-white transition-colors text-sm">{{ link }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-white mb-6 uppercase tracking-widest text-sm">Office Location</h4>
            <p class="text-slate-400 text-sm leading-relaxed mb-4">
              {{ fullAddress || 'Hussain Ellahi Building, 7/A Street 3, Mozang Chungi, Lahore, Pakistan' }}
            </p>
            <p v-if="phone" class="text-slate-400 text-sm">{{ phone }}</p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-xs">
            © {{ new Date().getFullYear() }} {{ title }}. All Rights Reserved.
          </p>
          <div class="flex items-center gap-6">
            <span class="text-slate-500 text-xs">Professional Excellence</span>
            <span class="text-slate-500 text-xs">Sincere Legal Guidance</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white border-t border-slate-200 p-4 shadow-[0_-4px_12px_rgba(0,0,0,0.1)] flex gap-4 pb-[calc(1rem+env(safe-area-inset-bottom))]">
      <UButton 
        v-if="phone" 
        block 
        size="lg" 
        class="bg-(--brand) text-white font-bold rounded-lg flex-1" 
        :href="`tel:${phone}`"
        icon="i-lucide-phone"
      >
        Call Us
      </UButton>
      <UButton 
        v-if="lat && lng" 
        block 
        size="lg" 
        variant="outline"
        class="border-(--brand) text-(--brand-ink) font-bold rounded-lg flex-1" 
        :href="`https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`"
        icon="i-lucide-map-pin"
      >
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom Serif for Typography Authority */
@import url('https://fonts.googleapis.com/css2?family=Libre+Baskerville:wght@400;700&family=Inter:wght@400;500;600;700&display=swap');

.font-serif {
  font-family: 'Libre+Baskerville', serif;
}

body {
  font-family: 'Inter', sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom Scroll Padding for Anchors */
:target {
  scroll-margin-top: 5rem;
}
</style>
</template>
