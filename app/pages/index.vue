<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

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

const title = computed(() => b.value?.title || 'Faraz Nawaz Dental Clinic')
const category = computed(() => b.value?.category || 'Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const addressStr = computed(() => b.value?.address || 'P.E.C.H.S., Karachi, Pakistan')
const phone = computed(() => b.value?.phone || '+92 333 3005895')
const rating = computed(() => b.value?.review_rating || 4.4)
const reviewCount = computed(() => b.value?.review_count || 19)
const thumbnail = computed(() => b.value?.thumbnail || '')

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional dental care services at ${title.value} located in ${city.value}. Expert treatments, modern dentistry, and patient care.`,
  ogTitle: `${title.value} | ${category.value} in ${city.value}`,
  ogDescription: `Professional dental care services at ${title.value} located in ${city.value}. Expert treatments, modern dentistry, and patient care.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value} in ${city.value}`,
  twitterDescription: `Professional dental care services at ${title.value} located in ${city.value}.`
})

const currentYear = new Date().getFullYear()
const mobileMenuOpen = ref(false)

const openHours = computed(() => b.value?.open_hours || {
  Monday: ['6–10 PM'],
  Tuesday: ['6–10 PM'],
  Wednesday: ['6–10 PM'],
  Thursday: ['6–10 PM'],
  Friday: ['6–10 PM'],
  Saturday: ['6–10 PM'],
  Sunday: ['Closed']
})

const todayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  todayName.value = days[now.getDay()]
})

const userReviews = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return reviews.filter(r => typeof r?.Description === 'string' && r.Description.trim().length > 0)
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function handleContactSubmit() {
  if (formWebsite.value) {
    // Honeypot triggered
    formStatus.value = 'success'
    formFeedback.value = `Your email app should have opened. If it did not, contact us directly at ${phone.value}.`
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const phoneVal = formPhone.value.trim()
  const message = formMessage.value.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill out all required fields (Name, Email, Message).'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formFeedback.value = 'Input exceeds maximum allowed length.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formFeedback.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phoneVal || 'N/A'}\n\nMessage:\n${message}`
  )

  // Use a fallback mailto or phone contact since clinic email is not explicitly provided in root
  const recipient = 'info@faraznawazdental.example'
  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
    formFeedback.value = `Your email app should have opened. If it did not, contact us directly at ${phone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedback.value = `Could not open email application. Please contact us directly at ${phone.value}.`
  }
}
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-neutral-900 selection:bg-teal-500 selection:text-white antialiased [--brand:#0d9488] [--brand-dark:#0f766e] [--brand-soft:#f0fdfa] [--brand-ink:#115e59]"
  >
    <!-- Skip to content link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900 shadow-md"
    >
      Skip to main content
    </a>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-bold text-xl tracking-tight text-neutral-900 flex items-center gap-2">
          <span class="size-8 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-semibold">
            FD
          </span>
          <span class="truncate max-w-[240px] sm:max-w-xs">{{ title }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-neutral-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-neutral-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-neutral-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a 
            :href="`tel:${phone}`" 
            class="inline-flex items-center justify-center px-4 py-2 rounded-lg text-sm font-medium bg-(--brand) hover:bg-(--brand-dark) text-white transition-colors shadow-xs"
          >
            Call Clinic
          </a>
        </div>

        <!-- Mobile menu button -->
        <button 
          class="md:hidden p-2 rounded-lg text-neutral-600 hover:text-neutral-900 hover:bg-neutral-100"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          class="block py-2 text-neutral-600 font-medium hover:text-neutral-900"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a 
          href="#services" 
          class="block py-2 text-neutral-600 font-medium hover:text-neutral-900"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          class="block py-2 text-neutral-600 font-medium hover:text-neutral-900"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a 
          href="#hours" 
          class="block py-2 text-neutral-600 font-medium hover:text-neutral-900"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a 
          href="#location" 
          class="block py-2 text-neutral-600 font-medium hover:text-neutral-900"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a 
          href="#faq" 
          class="block py-2 text-neutral-600 font-medium hover:text-neutral-900"
          @click="mobileMenuOpen = false"
        >
          FAQ
        </a>
        <div class="pt-2">
          <a 
            :href="`tel:${phone}`" 
            class="w-full inline-flex items-center justify-center px-4 py-3 rounded-lg text-sm font-medium bg-(--brand) text-white"
          >
            Call Clinic
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative py-16 md:py-24 overflow-hidden bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-teal-100 text-(--brand-ink) text-xs font-semibold uppercase tracking-wider shadow-2xs">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                Verified Dental Clinic in {{ city }}
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-neutral-900 text-balance">
                {{ title }}
              </h1>
              <p class="text-lg text-neutral-600 text-pretty max-w-2xl leading-relaxed">
                Dedicated and professional dental care providing expert treatments, modern procedures, and patient-focused attention right in {{ city }}.
              </p>
              
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a 
                  :href="`tel:${phone}`"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-medium bg-(--brand) hover:bg-(--brand-dark) text-white shadow-sm transition-all"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  Call {{ phone }}
                </a>
                <a 
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-medium bg-white hover:bg-neutral-50 text-neutral-900 border border-neutral-300 shadow-2xs transition-all"
                >
                  <UIcon name="i-lucide-mail" class="size-5" />
                  Send Enquiry
                </a>
              </div>

              <!-- Rating badge info -->
              <div class="flex items-center gap-4 pt-4 text-sm text-neutral-600 border-t border-teal-900/10">
                <div class="flex items-center gap-1 text-amber-500 font-semibold">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-500" />
                  <span>{{ rating }} / 5.0</span>
                </div>
                <span>•</span>
                <span>Based on {{ reviewCount }} Google Reviews</span>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl bg-white border border-neutral-200 aspect-4/3">
                <img 
                  v-if="thumbnail"
                  :src="thumbnail" 
                  :alt="title"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-neutral-100 text-neutral-400">
                  <UIcon name="i-lucide-hospital" class="size-16 mb-2" />
                  <span class="text-sm font-medium">{{ title }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-neutral-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          <div class="p-4 rounded-xl bg-neutral-50 border border-neutral-100">
            <div class="text-neutral-500 text-xs font-semibold uppercase tracking-wider mb-1">Category</div>
            <div class="font-semibold text-neutral-900">{{ category }}</div>
          </div>
          <div class="p-4 rounded-xl bg-neutral-50 border border-neutral-100">
            <div class="text-neutral-500 text-xs font-semibold uppercase tracking-wider mb-1">Location</div>
            <div class="font-semibold text-neutral-900 truncate">{{ city }}</div>
          </div>
          <div class="p-4 rounded-xl bg-neutral-50 border border-neutral-100">
            <div class="text-neutral-500 text-xs font-semibold uppercase tracking-wider mb-1">Rating</div>
            <div class="font-semibold text-neutral-900 flex items-center justify-center gap-1">
              <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
              {{ rating }} ({{ reviewCount }} reviews)
            </div>
          </div>
          <div class="p-4 rounded-xl bg-neutral-50 border border-neutral-100">
            <div class="text-neutral-500 text-xs font-semibold uppercase tracking-wider mb-1">Status</div>
            <div class="font-semibold text-teal-700">Open for Patients</div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="text-(--brand-ink) text-sm font-bold uppercase tracking-wider">About Our Practice</div>
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl text-balance">
                Professional Dental Care Focused on Comfort & Health
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                Located in {{ city }} at {{ addressStr }}, {{ title }} provides dependable dental treatments. Reviewers frequently highlight the friendly atmosphere, pain-free implant procedures, and respectful patient care provided by Dr. Faraz Nawaz and the team.
              </p>
              <ul class="space-y-3 pt-2 text-neutral-700 font-medium">
                <li class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  Modern dental procedures and diagnostics
                </li>
                <li class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  Experienced and dedicated dental professionals
                </li>
                <li class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  Patient-focused care and comfortable treatments
                </li>
              </ul>
            </div>
            <div class="lg:col-span-6 bg-neutral-50 rounded-2xl p-8 border border-neutral-200">
              <h3 class="text-xl font-semibold text-neutral-900 mb-4 flex items-center gap-2">
                <UIcon name="i-lucide-info" class="size-5 text-(--brand)" />
                Clinic Information
              </h3>
              <dl class="space-y-4 text-sm text-neutral-600">
                <div class="flex justify-between pb-3 border-b border-neutral-200">
                  <dt class="font-medium text-neutral-900">Clinic Name</dt>
                  <dd class="text-right">{{ title }}</dd>
                </div>
                <div class="flex justify-between pb-3 border-b border-neutral-200">
                  <dt class="font-medium text-neutral-900">Primary Category</dt>
                  <dd class="text-right">{{ category }}</dd>
                </div>
                <div class="flex justify-between pb-3 border-b border-neutral-200">
                  <dt class="font-medium text-neutral-900">Phone</dt>
                  <dd class="text-right"><a :href="`tel:${phone}`" class="text-(--brand) hover:underline">{{ phone }}</a></dd>
                </div>
                <div class="flex justify-between pb-3 border-b border-neutral-200">
                  <dt class="font-medium text-neutral-900">Address</dt>
                  <dd class="text-right max-w-xs">{{ addressStr }}</dd>
                </div>
                <div class="flex justify-between">
                  <dt class="font-medium text-neutral-900">Google Rating</dt>
                  <dd class="text-right font-semibold text-amber-600">{{ rating }} / 5.0 ({{ reviewCount }} reviews)</dd>
                </div>
              </dl>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">Our Dental Services</h2>
            <p class="text-neutral-600">
              Comprehensive dental care tailored to your oral health requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Dental Implants</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Advanced implant procedures performed with patient comfort in mind, praised by patients for a smooth and effective process.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Root Canal Treatments</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Expert root canal treatments designed to relieve pain and restore dental health with skilled professional care.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">General Consultation</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Comprehensive examinations, preventative guidance, and personalized care recommendations for all patients.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">Why Patients Choose Us</h2>
            <p class="text-neutral-600">
              Insights supported by feedback from our valued patients.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-xl border border-neutral-200 bg-neutral-50 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-5" />
              </div>
              <h3 class="font-semibold text-neutral-900">Compassionate Care</h3>
              <p class="text-sm text-neutral-600">Reviewers frequently highlight the respectful, kind-hearted approach and professional integrity of Dr. Faraz Nawaz.</p>
            </div>
            <div class="p-6 rounded-xl border border-neutral-200 bg-neutral-50 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <h3 class="font-semibold text-neutral-900">Skilled & Knowledgeable</h3>
              <p class="text-sm text-neutral-600">Patients commend the expert handling of advanced dental procedures like implants and root canals.</p>
            </div>
            <div class="p-6 rounded-xl border border-neutral-200 bg-neutral-50 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <h3 class="font-semibold text-neutral-900">Convenient Evening Hours</h3>
              <p class="text-sm text-neutral-600">Open 6 days a week from 6:00 PM to 10:00 PM to accommodate your busy schedule.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) text-neutral-900 border-y border-teal-100">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Ready to Schedule Your Visit?</h2>
          <p class="text-neutral-600 max-w-xl mx-auto">
            Contact us today to speak with our staff or book an appointment at our Karachi clinic.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <a 
              :href="`tel:${phone}`"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl font-medium bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-sm"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              Call {{ phone }}
            </a>
            <a 
              href="#contact"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl font-medium bg-white text-neutral-900 border border-neutral-300 hover:bg-neutral-50 transition-colors"
            >
              <UIcon name="i-lucide-mail" class="size-5" />
              Send Message
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-3">
              <div class="text-(--brand-ink) text-sm font-bold uppercase tracking-wider">Patient Testimonials</div>
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">Selected Reviews</h2>
            </div>
            <div class="flex items-center gap-3 bg-neutral-50 p-4 rounded-xl border border-neutral-200">
              <div class="flex items-center gap-1 text-amber-500 font-bold text-xl">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
                <span>{{ rating }}</span>
              </div>
              <div class="text-xs text-neutral-500">
                <div>Rating Score</div>
                <div>{{ reviewCount }} Google Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in userReviews" 
              :key="review.review_id"
              class="bg-white p-6 rounded-2xl border border-neutral-200 shadow-2xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2">
                    <img 
                      v-if="review.ProfilePicture"
                      :src="review.ProfilePicture" 
                      :alt="review.Name"
                      class="size-10 rounded-full object-cover"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                      {{ (review.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <div class="font-semibold text-sm text-neutral-900">{{ review.Name || 'Patient' }}</div>
                      <div class="text-xs text-neutral-400">{{ review.When || 'Recent' }}</div>
                    </div>
                  </div>
                  <div class="flex items-center gap-0.5 text-amber-500">
                    <UIcon 
                      v-for="n in 5" 
                      :key="n" 
                      name="i-lucide-star" 
                      :class="['size-3.5', n <= (review.Rating || 5) ? 'fill-amber-500' : 'text-neutral-300']" 
                    />
                  </div>
                </div>
                <p class="text-neutral-600 text-sm leading-relaxed italic">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>
              <div class="text-xs text-neutral-400 pt-2 border-t border-neutral-100 flex items-center justify-between">
                <span>Verified Google Review</span>
                <a 
                  v-if="review.author_url" 
                  :href="review.author_url" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="text-(--brand) hover:underline flex items-center gap-1"
                >
                  Source <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">Opening Hours</h2>
            <p class="text-neutral-600">Visit us during our clinic hours.</p>
          </div>

          <div class="bg-white rounded-2xl border border-neutral-200 overflow-hidden shadow-xs">
            <div 
              v-for="(hoursList, dayName) in openHours" 
              :key="dayName"
              :class="[
                'flex items-center justify-between px-6 py-4 border-b border-neutral-100 text-sm',
                todayName === dayName ? 'bg-teal-50/50 font-semibold text-(--brand-ink)' : 'text-neutral-700'
              ]"
            >
              <div class="flex items-center gap-2">
                <span>{{ dayName }}</span>
                <span v-if="todayName === dayName" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
              </div>
              <div class="font-medium">
                <span v-if="Array.isArray(hoursList) && hoursList.length > 0">
                  {{ hoursList.join(', ') }}
                </span>
                <span v-else class="text-neutral-400">Closed</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="text-(--brand-ink) text-sm font-bold uppercase tracking-wider">Visit Our Clinic</div>
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">Location & Contact</h2>
              <p class="text-neutral-600 leading-relaxed">
                Conveniently located in {{ city }}. Drop by our office or reach out via phone for appointment bookings and enquiries.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="font-semibold text-neutral-900">Address</div>
                    <div class="text-sm text-neutral-600">{{ addressStr }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="font-semibold text-neutral-900">Phone</div>
                    <a :href="`tel:${phone}`" class="text-sm text-(--brand) hover:underline">{{ phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressStr)}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-xl font-medium bg-neutral-900 hover:bg-neutral-800 text-white text-sm transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  Open in Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="w-full h-96 rounded-2xl overflow-hidden border border-neutral-200 shadow-md bg-neutral-100">
                <iframe
                  title="Clinic Location Map"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(addressStr)}`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">Frequently Asked Questions</h2>
            <p class="text-neutral-600">Common questions about our dental clinic.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-xl border border-neutral-200 p-6 shadow-2xs open:ring-2 open:ring-(--brand)/20 transition-all">
              <summary class="font-semibold text-neutral-900 cursor-pointer flex justify-between items-center">
                What are your opening hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-neutral-400" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                We are open Monday through Saturday from 6:00 PM to 10:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-neutral-200 p-6 shadow-2xs open:ring-2 open:ring-(--brand)/20 transition-all">
              <summary class="font-semibold text-neutral-900 cursor-pointer flex justify-between items-center">
                Where is the clinic located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-neutral-400" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                Our clinic is located at {{ addressStr }}.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-neutral-200 p-6 shadow-2xs open:ring-2 open:ring-(--brand)/20 transition-all">
              <summary class="font-semibold text-neutral-900 cursor-pointer flex justify-between items-center">
                How can I contact or book an appointment?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-neutral-400" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                You can easily contact us by calling {{ phone }} or by filling out the enquiry form on our website.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-neutral-200 p-6 shadow-2xs open:ring-2 open:ring-(--brand)/20 transition-all">
              <summary class="font-semibold text-neutral-900 cursor-pointer flex justify-between items-center">
                What dental treatments do you offer?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-neutral-400" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                We offer dental implants, root canal treatments, and general dental consultations.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="text-(--brand-ink) text-sm font-bold uppercase tracking-wider">Get in Touch</div>
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">Send Us an Enquiry</h2>
              <p class="text-neutral-600 leading-relaxed">
                Have questions or want to reach out? Fill out the form and your email application will prepare a message directly to our clinic.
              </p>

              <div class="space-y-4 pt-4 border-t border-neutral-200">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-400">Phone</div>
                    <a :href="`tel:${phone}`" class="font-semibold text-neutral-900 hover:text-(--brand)">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-400">Location</div>
                    <div class="font-semibold text-neutral-900 text-sm">{{ city }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-neutral-50 p-8 rounded-2xl border border-neutral-200 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-medium text-neutral-900">Your Name *</label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="John Doe"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-medium text-neutral-900">Email Address *</label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="formEmail" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-medium text-neutral-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="formPhone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="+92 ..."
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-medium text-neutral-900">Your Message *</label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    maxlength="2000"
                    rows="4"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div class="space-y-3">
                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl font-medium bg-(--brand) hover:bg-(--brand-dark) text-white transition-colors shadow-sm disabled:opacity-50 flex items-center justify-center gap-2"
                  >
                    <UIcon name="i-lucide-send" class="size-5" />
                    Send Message via Email App
                  </button>
                  <p class="text-xs text-neutral-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formFeedback" aria-live="polite" :class="['p-4 rounded-xl text-sm font-medium', formStatus === 'error' ? 'bg-red-50 text-red-700' : 'bg-teal-50 text-teal-800']">
                  {{ formFeedback }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-4 gap-10">
        <div class="space-y-4 md:col-span-2">
          <div class="text-white font-bold text-xl flex items-center gap-2">
            <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-semibold">
              FD
            </span>
            {{ title }}
          </div>
          <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
            Professional dental care services in {{ city }}. Dedicated to comfort, health, and professional integrity.
          </p>
          <div class="text-xs text-neutral-500">
            &copy; {{ currentYear }} {{ title }}. All rights reserved.
          </div>
        </div>

        <div class="space-y-3">
          <div class="text-white font-semibold text-sm">Quick Links</div>
          <ul class="space-y-2 text-sm">
            <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
            <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
            <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
            <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
            <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
          </ul>
        </div>

        <div class="space-y-3">
          <div class="text-white font-semibold text-sm">Contact Info</div>
          <div class="space-y-2 text-sm">
            <p>{{ addressStr }}</p>
            <p><a :href="`tel:${phone}`" class="hover:text-white">{{ phone }}</a></p>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        :href="`tel:${phone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl font-medium bg-(--brand) text-white text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        Call Clinic
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl font-medium bg-neutral-100 text-neutral-900 text-sm border border-neutral-200"
      >
        <UIcon name="i-lucide-mail" class="size-4" />
        Enquire
      </a>
    </div>
  </div>
</template>
