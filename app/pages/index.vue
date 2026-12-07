<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value)

const businessName = computed(() => b.value?.title || 'Dental Clinic')
const category = computed(() => b.value?.category || 'Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const address = computed(() => b.value?.address || '')
const phone = computed(() => b.value?.phone || '')

useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `Professional ${category.value.toLowerCase()} located in ${city.value}. Providing comprehensive dental care. Contact us at ${phone.value || 'our location'}.`,
  ogTitle: `${businessName.value} | ${category.value} in ${city.value}`,
  ogDescription: `Professional ${category.value.toLowerCase()} located in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value}`,
  twitterDescription: `Professional ${category.value.toLowerCase()} in ${city.value}.`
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

const isMobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function cleanString(val: unknown) {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

function submitForm() {
  if (contactForm.value.website) return // Honeypot
  
  formStatus.value = 'sending'
  const mailto = `mailto:${encodeURIComponent(b.value?.emails?.[0] || 'info@dentalclinic.com')}?subject=${encodeURIComponent('Enquiry from ' + contactForm.value.name + ' via website')}&body=${encodeURIComponent('Name: ' + contactForm.value.name + '\nEmail: ' + contactForm.value.email + '\nPhone: ' + contactForm.value.phone + '\n\nMessage:\n' + contactForm.value.message)}`
  
  window.location.href = mailto
  formStatus.value = 'success'
}

const year = new Date().getFullYear()
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <div class="font-bold text-xl tracking-tight text-(--brand-ink)">{{ businessName }}</div>
        
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
          <a :href="'tel:' + phone" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-4 py-2 rounded-lg text-sm font-semibold transition">Call Now</a>
        </div>

        <button @click="isMobileMenuOpen = !isMobileMenuOpen" class="md:hidden p-2" aria-label="Menu" aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <div v-if="isMobileMenuOpen" class="md:hidden fixed inset-0 z-50 bg-white pt-24 px-6 flex flex-col gap-6">
      <a href="#about" @click="isMobileMenuOpen = false" class="text-lg font-semibold">About</a>
      <a href="#reviews" @click="isMobileMenuOpen = false" class="text-lg font-semibold">Reviews</a>
      <a href="#contact" @click="isMobileMenuOpen = false" class="text-lg font-semibold">Contact</a>
    </div>

    <main id="main">
      <section class="max-w-7xl mx-auto px-4 sm:px-6 py-24 sm:py-32">
        <h1 class="text-5xl sm:text-6xl font-extrabold tracking-tight mb-6 text-balance">{{ businessName }}</h1>
        <p class="text-xl sm:text-2xl text-gray-600 mb-10 max-w-2xl text-balance">Professional dental care services providing quality treatment and a comfortable experience in {{ city }}.</p>
        <div class="flex flex-wrap gap-4">
          <a href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-xl font-semibold hover:bg-(--brand-dark) transition">Book Appointment</a>
          <a :href="'tel:' + phone" class="bg-(--brand-soft) text-(--brand-ink) px-8 py-3 rounded-xl font-semibold hover:bg-blue-100 transition">Call {{ phone }}</a>
        </div>
      </section>

      <section id="about" class="bg-gray-50 py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid md:grid-cols-2 gap-16 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Quality Dental Care</h2>
            <p class="text-gray-600 text-lg leading-relaxed">We pride ourselves on providing high-quality dental services to our patients in {{ city }}. Our clinic is equipped to handle your oral health needs with precision, care, and a focus on long-term well-being.</p>
          </div>
          <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm">
            <div class="flex items-center gap-4 mb-6">
              <UIcon name="i-lucide-map-pin" class="text-(--brand) size-8" />
              <div>
                <div class="font-bold">Location</div>
                <div class="text-sm text-gray-500">{{ address }}</div>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <UIcon name="i-lucide-phone" class="text-(--brand) size-8" />
              <div>
                <div class="font-bold">Contact</div>
                <div class="text-sm text-gray-500">{{ phone }}</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-24 max-w-7xl mx-auto px-4 sm:px-6">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected reviews</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="review in b?.user_reviews?.slice(0, 6)" :key="review.review_id" class="border border-gray-100 p-6 rounded-2xl bg-white shadow-xs">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <div class="font-bold">{{ review.Name }}</div>
                <div class="text-sm text-gray-500">{{ new Date(review.published_at).toLocaleDateString() }}</div>
              </div>
            </div>
            <div class="flex text-(--brand) mb-2">
              <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4" />
            </div>
            <p class="text-gray-600">{{ review.text_original || review.text_translated || 'Great experience!' }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in touch</h2>
            <p class="text-gray-600 mb-8">Reach out to book an appointment or ask any questions about our dental services.</p>
            <div class="space-y-4">
              <div class="flex gap-4">
                <UIcon name="i-lucide-phone" class="text-(--brand) size-6" />
                <span>{{ phone }}</span>
              </div>
              <div class="flex gap-4">
                <UIcon name="i-lucide-map-pin" class="text-(--brand) size-6" />
                <span>{{ address }}</span>
              </div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-gray-50 p-8 rounded-2xl border border-gray-100">
            <div class="grid gap-6">
              <div class="hidden">
                <label for="website">Honeypot</label>
                <input id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" aria-hidden="true" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1" for="name">Name</label>
                <input id="name" v-model="contactForm.name" required class="w-full p-3 rounded-lg border border-gray-200" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1" for="email">Email</label>
                <input id="email" type="email" v-model="contactForm.email" required class="w-full p-3 rounded-lg border border-gray-200" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1" for="message">Message</label>
                <textarea id="message" v-model="contactForm.message" required rows="4" class="w-full p-3 rounded-lg border border-gray-200"></textarea>
              </div>
              <button type="submit" class="bg-(--brand) text-white py-3 rounded-lg font-semibold hover:bg-(--brand-dark) transition" :disabled="formStatus === 'sending'">Send Message</button>
              <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 text-center text-sm">
        <p class="mb-4 text-white font-bold">{{ businessName }}</p>
        <p>&copy; {{ year }} {{ businessName }}. All rights reserved.</p>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-gray-100 pb-[env(safe-area-inset-bottom)] flex gap-4">
      <a :href="'tel:' + phone" class="flex-1 bg-(--brand) text-white text-center py-3 rounded-xl font-bold">Call</a>
      <a href="#contact" class="flex-1 bg-gray-100 text-gray-900 text-center py-3 rounded-xl font-bold">Enquire</a>
    </div>
  </div>
</template>

<style>
html { scroll-behavior: smooth; }
</style>
