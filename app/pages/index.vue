<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value)

// --- SEO & Head ---
const title = computed(() => `${b.value?.title || 'Dental Clinic'} | Dental Clinic in ${b.value?.complete_address?.city || 'Karachi'}`)
const description = computed(() => `Visit ${b.value?.title || 'our dental clinic'} in ${b.value?.complete_address?.city || 'Karachi'}. Professional dental care and services. Contact us at ${b.value?.phone || ''} to book an appointment.`)

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

definePageMeta({
  colorMode: 'light'
})

// --- Helpers ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return result.toLowerCase() === 'n/a' ? '' : result
}

// --- State ---
const isMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// --- Contact Logic ---
function submitForm() {
  if (contactForm.value.website) return // Honeypot
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return

  const email = b.value?.emails?.[0] || ''
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via the website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`
  )

  window.location.href = `mailto:${email}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;">
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <div class="font-bold text-lg tracking-tight truncate max-w-[200px]">{{ b?.title }}</div>
        
        <div class="hidden md:flex items-center gap-6 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
          <UButton :to="`tel:${b?.phone}`" size="sm" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        </div>

        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" class="md:hidden absolute w-full bg-white border-b border-slate-200 p-4 flex flex-col gap-4">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#contact" @click="isMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="py-20 md:py-32 px-4 text-center bg-(--brand-soft)">
        <div class="max-w-3xl mx-auto">
          <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-slate-900 mb-6">{{ b?.title }}</h1>
          <p class="text-xl text-slate-600 mb-8 max-w-2xl mx-auto">Providing professional dental care services in {{ b?.complete_address?.city || 'your area' }}.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton size="lg" to="#contact" class="bg-(--brand) hover:bg-(--brand-dark)">Contact Us</UButton>
            <UButton size="lg" variant="outline" :to="`tel:${b?.phone}`" class="border-(--brand) text-(--brand)">{{ b?.phone }}</UButton>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
          <div v-if="b?.review_rating">
            <div class="text-3xl font-bold">{{ b.review_rating }}</div>
            <div class="text-slate-500 text-sm">Overall Rating</div>
          </div>
          <div>
            <div class="text-3xl font-bold">{{ b?.review_count || 0 }}</div>
            <div class="text-slate-500 text-sm">Google Reviews</div>
          </div>
          <div v-if="b?.complete_address?.city">
            <div class="text-3xl font-bold">{{ b.complete_address.city }}</div>
            <div class="text-slate-500 text-sm">Location</div>
          </div>
          <div v-if="b?.category">
            <div class="text-lg font-semibold truncate">{{ b.category }}</div>
            <div class="text-slate-500 text-sm">Specialty</div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="mb-8 text-slate-600">Contact us for any dental inquiries or to schedule your next appointment.</p>
            <div class="space-y-4">
              <div v-if="b?.phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="text-(--brand)" />
                <span>{{ b.phone }}</span>
              </div>
              <div v-if="b?.complete_address" class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand) mt-1" />
                <span>{{ b.complete_address.street }}, {{ b.complete_address.city }}</span>
              </div>
            </div>
          </div>

          <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
            <form @submit.prevent="submitForm" class="space-y-4">
              <input type="text" name="website" class="hidden" tabindex="-1" v-model="contactForm.website" aria-hidden="true" />
              <div>
                <label class="block text-sm font-medium mb-1" for="name">Name</label>
                <input id="name" v-model="contactForm.name" required class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1" for="email">Email</label>
                <input id="email" type="email" v-model="contactForm.email" required class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1" for="message">Message</label>
                <textarea id="message" v-model="contactForm.message" required class="w-full p-2 border rounded-md h-32" />
              </div>
              <UButton type="submit" class="w-full bg-(--brand)">Send Message</UButton>
              <p v-if="formStatus === 'success'" class="text-sm text-(--brand-ink)">Your email app should have opened. If it did not, contact us directly.</p>
            </form>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="py-12 bg-slate-900 text-slate-400 text-center">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-2 flex gap-2 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center bg-(--brand)">Call</UButton>
      <UButton to="#contact" variant="outline" class="flex-1 justify-center border-(--brand) text-(--brand)">Message</UButton>
    </div>
  </div>
</template>

<style>
/* Basic reset/base styles included in main */
.sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0, 0, 0, 0); border: 0; }
</style>
