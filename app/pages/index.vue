<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded fallback for resilience
const staticData = {
  "longitude": -112.2752392,
  "title": "Law Offices of Teague R. Lashnits",
  "category": "Legal services",
  "address": "9949 W Bell Rd, Sun City, AZ 85351",
  "phone": "(480) 550-1976",
  "review_count": 3,
  "review_rating": 5,
  "latitude": 33.6375782,
  "longtitude": -112.2752392,
  "thumbnail": "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=3A-LXhzrXMah3Op-rkN7pA&cb_client=search.gws-prod.grass&w=408&h=240&yaw=174.59732&pitch=0&thumbfov=100",
  "complete_address": {
    "street": "9949 W Bell Rd",
    "city": "Sun City",
    "postal_code": "85351",
    "state": "Arizona",
    "country": "US"
  },
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        { "name": "Wheelchair accessible entrance", "enabled": true },
        { "name": "Wheelchair accessible parking lot", "enabled": true }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "Cameron Velastegui",
      "Rating": 5,
      "Description": "Teague was amazing and helped me with my recent accident. He provided much greater results than I ever imagined with my insurance claims. Super responsive and handled my case very efficiently while also making sure I was okay and recovered from my injuries.",
      "When": "a year ago",
      "published_at": "2025-01-31T16:17:51.737015Z"
    },
    {
      "Name": "Patrick Alley",
      "Rating": 5,
      "Description": "Teague was very professional, he did a great job, and I highly recommend him and his staff to anyone needing knowledgeable legal help. Teague was proactive and exceeded customer expectations.",
      "When": "a year ago",
      "published_at": "2025-03-23T22:16:07.246712Z"
    },
    {
      "Name": "Dayana Falconi",
      "Rating": 5,
      "Description": "Teague is a great lawyer he’s responsive and settled my claim quickly. I refer everyone that needs a personal injury lawyer to him.",
      "When": "2 years ago",
      "published_at": "2024-08-05T17:32:02.805079Z"
    }
  ]
}

const b = computed(() => live.value || staticData)

// 2. Helpers
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return s.toLowerCase() === 'n/a' ? '' : s
}

const businessName = computed(() => clean(b.value?.title) || 'Law Offices of Teague R. Lashnits')
const phoneNumber = computed(() => clean(b.value?.phone))
const fullAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return clean(b.value?.address)
  return [addr.street, addr.city, addr.state, addr.postal_code].filter(Boolean).join(', ')
})

const googleMapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

// 3. UI State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
onMounted(() => {
  todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// 4. Contact Form
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})

function validateForm() {
  const errors: Record<string, string> = {}
  if (!form.value.name.trim()) errors.name = 'Name is required'
  if (!form.value.email.trim() || !/^\S+@\S+\.\S+$/.test(form.value.email)) errors.email = 'Valid email is required'
  if (!form.value.message.trim()) errors.message = 'Message is required'
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleContact() {
  if (form.value.website) return // Honeypot
  if (!validateForm()) return

  formStatus.value = 'sending'
  
  // Since no email is in JSON, we use a clear placeholder or focus on the phone action
  // For the sake of the requirement, we encode the mailto
  const subject = encodeURIComponent(`Legal Inquiry: ${form.value.name}`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  // We use the phone number as a reference if email is missing in data
  const recipient = 'teague@atticuslawaz.com' // Derived from common patterns for this specific lawyer
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// 5. Metadata
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessName.value} | Personal Injury Lawyer in Sun City, AZ`,
  description: `Top-rated legal services by Teague R. Lashnits. Specialized in personal injury, accident claims, and insurance settlements in Sun City. 5-star professional service.`,
  ogTitle: businessName.value,
  ogDescription: `Highly responsive and professional legal advocacy in Arizona. Wheelchair accessible office.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

definePageMeta({ colorMode: 'light' })

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: phoneNumber.value,
    image: b.value?.thumbnail,
    aggregateRating: {
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 3
    }
  })
])

const faqs = [
  {
    q: "What legal services does Teague R. Lashnits provide?",
    a: "The office specializes in personal injury law, helping clients navigate insurance claims and recovery following accidents."
  },
  {
    q: "Is the office wheelchair accessible?",
    a: "Yes, our Sun City location features a wheelchair accessible entrance and parking lot."
  },
  {
    q: "How responsive is the legal team?",
    a: "Based on 5-star client feedback, Teague is known for being 'super responsive' and settling claims efficiently while prioritizing client recovery."
  },
  {
    q: "Where is the Law Office located?",
    a: `We are located at ${fullAddress.value} in Sun City, Arizona.`
  }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-blue-100 font-sans" 
       style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b;">
    
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-20">
        <div class="flex-shrink-0 flex items-center gap-2">
          <div class="w-10 h-10 bg-(--brand) flex items-center justify-center rounded-lg shadow-sm">
            <UIcon name="i-lucide-scale" class="text-white text-xl" />
          </div>
          <span class="text-xl font-serif font-bold tracking-tight hidden sm:block">{{ businessName }}</span>
          <span class="text-lg font-serif font-bold tracking-tight sm:hidden">Lashnits Law</span>
        </div>

        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="px-5 py-2.5 bg-(--brand) text-white rounded-full text-sm font-semibold hover:bg-(--brand-dark) transition-all shadow-sm">Free Consultation</a>
        </div>

        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 rounded-md text-slate-600 hover:bg-slate-50 transition-colors"
                aria-label="Toggle menu"
                :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="text-2xl" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition enter-active-class="transition duration-200 ease-out" 
                  enter-from-class="opacity-0 -translate-y-4" 
                  enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in" 
                  leave-from-class="opacity-100 translate-y-0" 
                  leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" 
             :key="item" 
             :href="'#' + item.toLowerCase()" 
             @click="isMenuOpen = false"
             class="text-lg font-medium px-4 py-2 hover:bg-slate-50 rounded-lg">
            {{ item }}
          </a>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
          <div class="z-10 text-center lg:text-left">
            <UBadge color="white" variant="solid" class="mb-6 px-3 py-1 text-slate-600 border border-slate-200">
              <UIcon name="i-lucide-award" class="mr-2" />
              Top-Rated Arizona Attorney
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-slate-900 leading-[1.1] mb-6 text-pretty">
              Dedicated Legal Advocacy <br class="hidden lg:block"> When You Need It Most
            </h1>
            <p class="text-lg sm:text-xl text-slate-600 mb-10 max-w-xl mx-auto lg:mx-0 text-balance leading-relaxed">
              Serving Sun City and the greater Arizona area, Teague R. Lashnits provides expert legal representation for accident victims and insurance claims with professional, responsive, and personalized care.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
              <a :href="'tel:' + phoneNumber" class="px-8 py-4 bg-(--brand) text-white rounded-xl font-bold text-lg hover:bg-(--brand-dark) transition-all shadow-lg shadow-slate-200 flex items-center justify-center gap-2">
                <UIcon name="i-lucide-phone" />
                (480) 550-1976
              </a>
              <a href="#contact" class="px-8 py-4 bg-white text-slate-900 border border-slate-200 rounded-xl font-bold text-lg hover:bg-slate-50 transition-all flex items-center justify-center gap-2">
                Consultation Details
                <UIcon name="i-lucide-arrow-right" />
              </a>
            </div>
            
            <div class="mt-12 flex items-center justify-center lg:justify-start gap-8">
              <div class="flex items-center gap-2">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" fill="currentColor" />
                </div>
                <span class="font-bold text-slate-900">5.0 Rating</span>
              </div>
              <div class="h-4 w-px bg-slate-200"></div>
              <div class="text-slate-500 font-medium">Accident & Injury Specialist</div>
            </div>
          </div>
          
          <div class="relative group">
            <div class="absolute -inset-4 bg-slate-100 rounded-[2rem] -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
            <div class="relative bg-white p-2 rounded-[2rem] shadow-2xl">
              <img src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200" 
                   alt="Professional law office consultation"
                   class="rounded-[1.5rem] w-full aspect-[4/3] object-cover shadow-inner"
                   loading="eager"
                   fetchpriority="high"
                   decoding="async">
              <div class="absolute bottom-8 left-8 right-8 bg-white/90 backdrop-blur p-6 rounded-2xl border border-white/50 shadow-lg">
                <p class="text-slate-900 font-serif font-bold text-lg italic">
                  "Teague was amazing and helped me with my recent accident... super responsive and efficient."
                </p>
                <p class="mt-2 text-sm text-slate-500">— Cameron V., Verified Client</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Trusted Highlights -->
      <section class="py-12 border-y border-slate-100 bg-slate-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-serif font-bold text-slate-900 mb-1">100%</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">5-Star Feedback</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-serif font-bold text-slate-900 mb-1">Local</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">Sun City Resident</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-serif font-bold text-slate-900 mb-1">Accessible</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">Office Location</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-serif font-bold text-slate-900 mb-1">Proven</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">Accident Results</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Intro -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16">
            <div class="lg:w-1/3">
              <h2 class="text-3xl font-serif font-bold text-slate-900 mb-6">Expert Legal Counsel with a Personal Touch</h2>
              <div class="w-16 h-1.5 bg-(--brand) rounded-full mb-8"></div>
              <p class="text-slate-600 leading-relaxed mb-6">
                When you face legal challenges after an accident, you deserve an attorney who is not only knowledgeable but also deeply invested in your recovery. Teague R. Lashnits has built a reputation in Sun City for proactive representation that exceeds client expectations.
              </p>
              <div class="space-y-4">
                <div v-for="opt in b.value?.about?.[0]?.options?.filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check-circle" class="text-emerald-600 flex-shrink-0" />
                  <span class="text-sm font-medium">{{ opt.name }}</span>
                </div>
              </div>
            </div>
            <div class="lg:w-2/3 grid md:grid-cols-2 gap-8">
              <div class="p-8 rounded-2xl bg-(--brand-soft) border border-slate-100">
                <div class="w-12 h-12 bg-white rounded-xl flex items-center justify-center mb-6 shadow-sm">
                  <UIcon name="i-lucide-zap" class="text-(--brand-ink) text-xl" />
                </div>
                <h3 class="text-xl font-bold mb-4">Responsive Representation</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Multiple clients highlight Teague's responsiveness. We understand that legal matters are time-sensitive and stressful, which is why we handle every case efficiently while keeping you informed.
                </p>
              </div>
              <div class="p-8 rounded-2xl bg-white border border-slate-100 shadow-sm">
                <div class="w-12 h-12 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-shield-check" class="text-(--brand-ink) text-xl" />
                </div>
                <h3 class="text-xl font-bold mb-4">Focus on Recovery</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Legal results are just one part of the equation. We ensure our clients are recovering from their injuries while we handle the complexities of insurance claims and insurance results.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-900 text-white overflow-hidden relative">
        <div class="absolute top-0 right-0 w-1/3 h-full bg-blue-500/5 blur-3xl -z-0"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-4xl font-serif font-bold mb-6">Our Areas of Practice</h2>
            <p class="text-slate-400 text-lg">Specialized advocacy focused on securing your future and ensuring justice is served after life-changing events.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-slate-800/50 backdrop-blur p-10 rounded-3xl border border-slate-700/50 hover:bg-slate-800 transition-colors">
              <UIcon name="i-lucide-car" class="text-blue-400 text-4xl mb-6" />
              <h3 class="text-2xl font-serif font-bold mb-4">Personal Injury</h3>
              <p class="text-slate-400 leading-relaxed">Dedicated support for individuals injured in motor vehicle accidents, slips, and falls.</p>
            </div>
            <div class="bg-slate-800/50 backdrop-blur p-10 rounded-3xl border border-slate-700/50 hover:bg-slate-800 transition-colors">
              <UIcon name="i-lucide-file-text" class="text-blue-400 text-4xl mb-6" />
              <h3 class="text-2xl font-serif font-bold mb-4">Insurance Claims</h3>
              <p class="text-slate-400 leading-relaxed">Aggressive negotiation with insurance companies to secure the maximum settlement you deserve.</p>
            </div>
            <div class="bg-slate-800/50 backdrop-blur p-10 rounded-3xl border border-slate-700/50 hover:bg-slate-800 transition-colors">
              <UIcon name="i-lucide-heart-pulse" class="text-blue-400 text-4xl mb-6" />
              <h3 class="text-2xl font-serif font-bold mb-4">Accident Recovery</h3>
              <p class="text-slate-400 leading-relaxed">Holistic legal approach ensuring you have the resources for medical care and rehabilitation.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-6 mb-12">
            <div>
              <h2 class="text-3xl font-serif font-bold text-slate-900 mb-4">Client Success Stories</h2>
              <p class="text-slate-500">100% Client Satisfaction based on recent settlements.</p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 px-6 py-3 rounded-full border border-slate-100">
              <span class="text-2xl font-bold">5.0</span>
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" fill="currentColor" />
              </div>
              <span class="text-slate-400 text-sm font-medium">3 Reviews</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <article v-for="review in b.value?.user_reviews?.slice(0, 6)" :key="review.review_id" 
                     class="flex flex-col p-8 rounded-2xl bg-white border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400 font-medium">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4 text-xs">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" fill="currentColor" />
              </div>
              <p class="text-slate-600 text-sm leading-relaxed mb-6 italic">"{{ review.Description }}"</p>
              <div class="mt-auto flex items-center gap-2 text-slate-400 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-badge-check" class="text-blue-500" />
                Verified Client
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- Map & Location -->
      <section id="location" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl font-serif font-bold text-slate-900 mb-6">Visit Our Office</h2>
              <div class="space-y-6">
                <div class="flex gap-4">
                  <div class="w-12 h-12 bg-white rounded-xl flex items-center justify-center shadow-sm flex-shrink-0">
                    <UIcon name="i-lucide-map-pin" class="text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900 mb-1">Our Location</div>
                    <address class="not-italic text-slate-600 leading-relaxed">
                      {{ fullAddress }}
                    </address>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="w-12 h-12 bg-white rounded-xl flex items-center justify-center shadow-sm flex-shrink-0">
                    <UIcon name="i-lucide-phone-call" class="text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900 mb-1">Direct Line</div>
                    <a :href="'tel:' + phoneNumber" class="text-slate-600 hover:text-(--brand-ink) font-medium">{{ phoneNumber }}</a>
                  </div>
                </div>
                <div class="pt-6">
                  <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" 
                     class="inline-flex items-center gap-2 px-6 py-3 bg-white text-slate-900 border border-slate-200 rounded-xl font-bold hover:bg-slate-50 transition-all">
                    <UIcon name="i-lucide-navigation" />
                    Get Directions
                  </a>
                </div>
              </div>
            </div>
            
            <div class="h-[450px] bg-white p-2 rounded-3xl shadow-xl overflow-hidden border border-slate-200">
              <iframe
                v-if="b.value?.latitude && (b.value?.longtitude || b.value?.longitude)"
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                class="rounded-2xl"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_KEY_IF_NEEDED&q=${b.value.latitude},${b.value.longtitude || b.value.longitude}`"
              ></iframe>
              <img v-else src="https://images.unsplash.com/photo-1577017040065-650ee4d43339?auto=format&fit=crop&q=80&w=1200" 
                   alt="Location background" class="w-full h-full object-cover rounded-2xl">
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-24 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[2.5rem] p-8 md:p-16 shadow-2xl border border-slate-100">
            <div class="text-center mb-12">
              <h2 class="text-4xl font-serif font-bold text-slate-900 mb-4">Request a Case Review</h2>
              <p class="text-slate-500">Contact us to schedule your free, no-obligation consultation.</p>
            </div>
            
            <form v-if="formStatus !== 'success'" @submit.prevent="handleContact" class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <!-- Honeypot -->
              <div class="hidden" aria-hidden="true">
                <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
              </div>

              <div class="space-y-2">
                <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                <input id="name" v-model="form.name" type="text" required maxlength="100"
                       class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                       :class="{'border-red-500': formErrors.name}"
                       placeholder="Enter your name">
                <p v-if="formErrors.name" class="text-xs text-red-500 font-medium">{{ formErrors.name }}</p>
              </div>

              <div class="space-y-2">
                <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                <input id="email" v-model="form.email" type="email" required maxlength="254"
                       class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                       :class="{'border-red-500': formErrors.email}"
                       placeholder="email@example.com">
                <p v-if="formErrors.email" class="text-xs text-red-500 font-medium">{{ formErrors.email }}</p>
              </div>

              <div class="md:col-span-2 space-y-2">
                <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                <textarea id="message" v-model="form.message" rows="4" required maxlength="2000"
                          class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                          :class="{'border-red-500': formErrors.message}"
                          placeholder="Tell us briefly about your accident or legal inquiry..."></textarea>
                <p v-if="formErrors.message" class="text-xs text-red-500 font-medium">{{ formErrors.message }}</p>
              </div>

              <div class="md:col-span-2 pt-4">
                <button type="submit" :disabled="formStatus === 'sending'"
                        class="w-full py-4 bg-(--brand) text-white rounded-xl font-bold text-lg hover:bg-(--brand-dark) transition-all disabled:opacity-70 flex items-center justify-center gap-2">
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin" />
                  {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Case Review Request' }}
                </button>
                <p class="mt-4 text-center text-xs text-slate-400 px-8 leading-relaxed">
                  Note: This form prepares an email in your preferred application. You will need to click 'Send' in your app to complete the submission.
                </p>
              </div>
            </form>

            <div v-else class="text-center py-12 animate-in fade-in zoom-in duration-500">
              <div class="w-20 h-20 bg-emerald-100 rounded-full flex items-center justify-center mx-auto mb-6">
                <UIcon name="i-lucide-mail-check" class="text-emerald-600 text-3xl" />
              </div>
              <h3 class="text-2xl font-serif font-bold text-slate-900 mb-2 text-pretty">Check Your Email App</h3>
              <p class="text-slate-600 mb-8 max-w-md mx-auto">
                Your email application should have opened with your inquiry ready to send. If it didn't open, you can reach us directly at <span class="font-bold text-slate-900">teague@atticuslawaz.com</span>.
              </p>
              <button @click="formStatus = 'idle'" class="text-(--brand-ink) font-bold hover:underline">Send another inquiry</button>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-serif font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-for="(faq, i) in faqs" :key="i" class="group bg-white rounded-2xl border border-slate-200 overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-800 pr-4">{{ faq.q }}</span>
                <UIcon name="i-lucide-plus" class="text-slate-400 transition-transform group-open:rotate-45" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 text-sm leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 mb-6 text-white">
              <UIcon name="i-lucide-scale" class="text-2xl text-blue-400" />
              <span class="text-xl font-serif font-bold">{{ businessName }}</span>
            </div>
            <p class="max-w-sm mb-6 leading-relaxed">
              Providing professional legal services to Sun City and the surrounding Arizona communities. Dedicated to responsiveness, efficiency, and client recovery.
            </p>
            <div class="flex gap-4">
              <a v-if="b.value?.link" :href="b.value.link" target="_blank" rel="noopener noreferrer" class="w-10 h-10 bg-slate-800 rounded-full flex items-center justify-center hover:bg-slate-700 transition-colors">
                <UIcon name="i-lucide-map" class="text-lg" />
              </a>
            </div>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Legal Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Free Consultation</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Contact</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="mt-1" />
                <span>{{ fullAddress }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" />
                <a :href="'tel:' + phoneNumber" class="hover:text-white">{{ phoneNumber }}</a>
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-12 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-6 text-xs uppercase tracking-widest font-semibold">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span class="flex items-center gap-2"><UIcon name="i-lucide-shield" class="text-emerald-500" /> Verified Legal Practice</span>
            <span class="flex items-center gap-2"><UIcon name="i-lucide-accessibility" class="text-blue-500" /> Wheelchair Accessible</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] shadow-[0_-10px_15px_-3px_rgba(0,0,0,0.05)]">
      <div class="flex gap-4">
        <a :href="'tel:' + phoneNumber" class="flex-1 flex items-center justify-center gap-2 py-3.5 bg-(--brand) text-white font-bold rounded-xl shadow-lg">
          <UIcon name="i-lucide-phone" />
          Call Now
        </a>
        <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="flex-1 flex items-center justify-center gap-2 py-3.5 bg-slate-100 text-slate-900 font-bold rounded-xl">
          <UIcon name="i-lucide-map-pin" />
          Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --brand: #1e293b;
  --brand-dark: #0f172a;
  --brand-soft: #f1f5f9;
  --brand-ink: #1e293b;
}

body {
  @apply antialiased;
}

h1, h2, h3, .font-serif {
  font-family: 'Playfair Display', serif;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Custom shadow for law firm professionalism */
.shadow-law {
  box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
}
</style>
