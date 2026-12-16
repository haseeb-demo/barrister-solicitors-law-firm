<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Clean Data Helpers
const cleanString = (val: unknown): string => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const safeArray = <T>(val: unknown): T[] => (Array.isArray(val) ? val as T[] : [])

// Derived State
const businessName = computed(() => cleanString(b.value?.title) || 'Barrister & Solicitors Law Firm')
const category = computed(() => cleanString(b.value?.category) || 'Legal Services')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const addressString = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return ''
  return [addr.street, addr.borough, addr.city, addr.country].filter(Boolean).join(', ')
})

// SEO
useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `Professional legal services provided by ${businessName.value} in ${city.value}. We specialize in comprehensive legal solutions with a commitment to professionalism.`,
  ogTitle: `${businessName.value} | ${category.value}`,
  ogDescription: `Professional legal services in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value}`,
  twitterDescription: `Professional legal services in ${city.value}.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// UI State
const mobileMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

// Contact Form
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent(`Enquiry from ${form.value.name}`)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}

onMounted(() => {
  document.addEventListener('keydown', (e) => { if (e.key === 'Escape') mobileMenuOpen.value = false })
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <a href="#main" class="sr-only">Skip to content</a>

    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <div class="font-bold text-xl tracking-tight text-gray-900">{{ businessName }}</div>
        
        <div class="hidden md:flex gap-8 items-center">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
          <a href="#contact" class="bg-(--brand) text-white px-5 py-2.5 rounded-md text-sm font-semibold hover:bg-(--brand-dark)">Contact Us</a>
        </div>

        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-expanded="false" aria-controls="mobile-menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <section class="py-24 px-4 sm:px-6 max-w-7xl mx-auto">
        <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight mb-6 text-gray-900">{{ businessName }}</h1>
        <p class="text-xl text-gray-600 max-w-2xl mb-10 leading-relaxed">Dedicated legal professionals providing expert counsel and representation in {{ city }}. We prioritize professional integrity and efficient resolution for all our clients.</p>
        <div class="flex gap-4">
          <a href="#contact" class="bg-(--brand) text-white px-8 py-4 rounded-md font-semibold hover:bg-(--brand-dark)">Request Consultation</a>
          <a :href="`tel:${b?.phone}`" class="border border-gray-300 px-8 py-4 rounded-md font-semibold hover:bg-gray-50">Call {{ b?.phone }}</a>
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Expert Legal Counsel</h2>
            <p class="text-gray-700 mb-4 leading-relaxed">At {{ businessName }}, we understand that navigating legal challenges requires clarity, strategy, and expertise. Our firm is built on the foundation of providing accessible and professional legal services to the {{ city }} community.</p>
            <p class="text-gray-700 leading-relaxed">Our approach focuses on achieving the best possible outcomes through meticulous attention to detail and a commitment to our clients' unique needs. Whether you are dealing with civil matters or require specialized solicitor services, our team is equipped to guide you effectively.</p>
          </div>
          <img src="https://images.unsplash.com/photo-1589829545856-d13d5540307f?q=80&w=1200&auto=format&fit=crop" alt="Legal services professional setting" class="rounded-2xl shadow-xl" width="600" height="400" loading="lazy" referrerpolicy="no-referrer">
        </div>
      </section>

      <section id="services" class="py-20 px-4 sm:px-6 max-w-7xl mx-auto">
        <h2 class="text-3xl font-bold text-center mb-16">Our Services</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div class="p-8 border border-gray-100 rounded-xl bg-white shadow-sm">
            <UIcon name="i-lucide-gavel" class="size-8 text-(--brand) mb-4" />
            <h3 class="text-xl font-semibold mb-3">Legal Representation</h3>
            <p class="text-gray-600">Comprehensive representation in court and tribunal settings, tailored to protect your interests.</p>
          </div>
          <div class="p-8 border border-gray-100 rounded-xl bg-white shadow-sm">
            <UIcon name="i-lucide-scroll-text" class="size-8 text-(--brand) mb-4" />
            <h3 class="text-xl font-semibold mb-3">Solicitor Services</h3>
            <p class="text-gray-600">Document preparation, legal advice, and procedural guidance for civil and personal matters.</p>
          </div>
          <div class="p-8 border border-gray-100 rounded-xl bg-white shadow-sm">
            <UIcon name="i-lucide-users" class="size-8 text-(--brand) mb-4" />
            <h3 class="text-xl font-semibold mb-3">Consultation</h3>
            <p class="text-gray-600">Strategic legal consultations to evaluate your position and determine the best course of action.</p>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 bg-gray-50 px-4 sm:px-6">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold text-center mb-12">Selected reviews ({{ b?.review_rating }}/5)</h2>
          <div class="space-y-6">
            <div v-for="review in safeArray(b?.user_reviews).slice(0, 4)" :key="review.review_id" class="p-6 bg-white rounded-lg shadow-sm">
              <div class="flex items-center gap-4 mb-3">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-semibold">{{ review.Name }}</div>
                  <div class="text-sm text-gray-500">{{ review.When }}</div>
                </div>
              </div>
              <p class="text-gray-700 italic">"{{ review.Description || review.text_original }}"</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 max-w-7xl mx-auto px-4 sm:px-6">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="text-gray-600 mb-8">We are available for consultations at our {{ city }} office. Reach out to discuss how we can assist you with your legal needs.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ addressString }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-xl border border-gray-100 shadow-sm">
            <div class="grid gap-4">
              <input type="text" v-model="form.name" placeholder="Name" required class="w-full p-3 border rounded-md" aria-label="Name">
              <input type="email" v-model="form.email" placeholder="Email" required class="w-full p-3 border rounded-md" aria-label="Email">
              <textarea v-model="form.message" placeholder="Message" required class="w-full p-3 border rounded-md h-32" aria-label="Message"></textarea>
              <input type="text" v-model="form.website" tabindex="-1" class="hidden" aria-hidden="true">
              <button type="submit" class="bg-(--brand) text-white p-3 rounded-md font-bold">Open Email App to Send</button>
            </div>
            <p class="mt-4 text-sm text-gray-500">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 bg-gray-900 text-gray-400 text-center text-sm">
      <p class="mb-2">{{ businessName }} &copy; {{ new Date().getFullYear() }}</p>
      <p>{{ addressString }} | {{ b?.phone }}</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-2 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center bg-(--brand) text-white py-3 rounded font-bold">Call</a>
      <a href="#contact" class="flex-1 text-center bg-gray-100 py-3 rounded font-bold text-gray-900">Enquiry</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
