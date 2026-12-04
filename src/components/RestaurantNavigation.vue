<script setup>
defineProps({
  logo: { type: String, required: true },
  activeSection: { type: String, default: 'home' },
  cartCount: { type: Number, default: 0 },
  mobileOpen: { type: Boolean, default: false },
})
const emit = defineEmits(['update:mobileOpen', 'open-cart'])
const links = [
  { id: 'home', label: 'Home' },
  { id: 'about', label: 'Our story' },
  { id: 'offers', label: 'Offers' },
  { id: 'menu', label: 'Menu' },
  { id: 'gallery', label: 'Gallery' },
  { id: 'contact', label: 'Visit us' },
]
</script>

<template>
  <nav class="site-nav" aria-label="Main navigation">
    <a class="wordmark" href="#home" @click="emit('update:mobileOpen', false)"><img :src="logo" alt="" /><span>VERA<small>LOUNGE</small></span></a>
    <button class="nav-toggle" type="button" :aria-expanded="mobileOpen" :aria-label="mobileOpen ? 'Close navigation' : 'Open navigation'" @click="emit('update:mobileOpen', !mobileOpen)"><span /><span /><span /></button>
    <div class="nav-links" :class="{ 'nav-links-open': mobileOpen }">
      <a v-for="link in links" :key="link.id" :href="`#${link.id}`" :class="{ 'nav-link-active': activeSection === link.id }" @click="emit('update:mobileOpen', false)">{{ link.label }}</a>
      <button class="nav-order" type="button" @click="emit('open-cart')">Your basket <span>{{ cartCount }}</span></button>
    </div>
  </nav>
</template>
