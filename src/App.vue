<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import ContactSection from './components/ContactSection.vue'
import DaytimeHours from './components/DaytimeHours.vue'
import GallerySection from './components/GallerySection.vue'
import MenuSection from './components/MenuSection.vue'
import OffersSection from './components/OffersSection.vue'
import RestaurantFooter from './components/RestaurantFooter.vue'
import RestaurantHero from './components/RestaurantHero.vue'
import RestaurantNavigation from './components/RestaurantNavigation.vue'
import StorySection from './components/StorySection.vue'

const logoMark = new URL('../img/logo.png', import.meta.url).href
const aboutImage = new URL('../img/about_img.png', import.meta.url).href
const menuItems = [
  { id: 1, name: 'Lasal cheese', description: 'Warm house bread, whipped cheese, garden herbs.', price: 18, category: 'Starters', image: new URL('../img/food1.png', import.meta.url).href, badge: 'Guest favorite' },
  { id: 2, name: 'Jumbo crab shrimp', description: 'Sweet crab, seared shrimp, lemon butter.', price: 24, category: 'Starters', image: new URL('../img/food2.png', import.meta.url).href },
  { id: 3, name: 'Koktail juice', description: 'Fresh seasonal fruit, squeezed to order.', price: 12, category: 'Drinks', image: new URL('../img/food3.png', import.meta.url).href },
  { id: 4, name: 'Capo steak', description: 'Char-grilled cut, rosemary potatoes, pepper jus.', price: 60, category: 'Mains', image: new URL('../img/food4.png', import.meta.url).href, badge: 'Chef’s pick' },
  { id: 5, name: 'Organic fruit salad', description: 'Ripe fruit, mint, and a touch of citrus.', price: 8, category: 'Desserts', image: new URL('../img/food5.png', import.meta.url).href },
  { id: 6, name: 'Cheese pizza', description: 'Slow-fermented dough, tomato, three cheeses.', price: 18, category: 'Mains', image: new URL('../img/food6.png', import.meta.url).href },
  { id: 7, name: 'Kofta meat', description: 'Charcoal-grilled kofta, tahini, warm flatbread.', price: 40, category: 'Mains', image: new URL('../img/food7.jpeg', import.meta.url).href },
  { id: 8, name: 'Spanish pies', description: 'Golden pastry filled with spiced vegetables.', price: 14, category: 'Starters', image: new URL('../img/food8.jpeg', import.meta.url).href },
  { id: 9, name: 'Cheese toast', description: 'Sourdough, aged cheese, and roasted tomato.', price: 6, category: 'Breakfast', image: new URL('../img/food9.jpeg', import.meta.url).href },
  { id: 10, name: 'Fruit salad', description: 'A bright bowl of fruit picked at its best.', price: 14, category: 'Desserts', image: new URL('../img/food10.jpeg', import.meta.url).href },
  { id: 11, name: 'Chicken shawarma', description: 'Slow-roasted chicken, pickles, garlic sauce.', price: 20, category: 'Mains', image: new URL('../img/food11.jpeg', import.meta.url).href, badge: 'House favorite' },
  { id: 12, name: 'Mega cheese pizza', description: 'A generous classic made for sharing.', price: 30, category: 'Mains', image: new URL('../img/food12.jpeg', import.meta.url).href },
]
const offers = [
  { name: 'Crispy strips meal', oldPrice: 200, price: 149, image: new URL('../vera/of-1.jpg', import.meta.url).href, description: 'Golden chicken strips, house dip, and a side of your choice.' },
  { name: 'The Vera burger', oldPrice: 220, price: 149, image: new URL('../vera/of-2.jpg', import.meta.url).href, description: 'A juicy grilled burger with all the good things.' },
  { name: 'Butter croissant', oldPrice: 150, price: 99, image: new URL('../vera/of-3.jpg', import.meta.url).href, description: 'Flaky, buttery layers, baked fresh every morning.' },
]
const galleryImages = [
  { src: new URL('../vera/g1.jpg', import.meta.url).href, alt: 'A beautifully plated Vera Lounge dish' },
  { src: new URL('../vera/g2.jpg', import.meta.url).href, alt: 'Freshly prepared food at Vera Lounge' },
  { src: new URL('../vera/g3.jpg', import.meta.url).href, alt: 'A cozy table ready for dinner' },
  { src: new URL('../vera/g4.jpg', import.meta.url).href, alt: 'A colorful plate made with fresh ingredients' },
  { src: new URL('../vera/g5.jpg', import.meta.url).href, alt: 'A close look at a Vera Lounge favorite' },
  { src: new URL('../vera/g6.jpg', import.meta.url).href, alt: 'A relaxed evening at the lounge' },
]
const categories = ['All', 'Starters', 'Mains', 'Breakfast', 'Desserts', 'Drinks']
const activeCategory = ref('All')
const menuSearch = ref('')
const menuPriceRange = ref('Any price')
const filteredMenu = computed(() => menuItems.filter((item) => {
  const matchesCategory = activeCategory.value === 'All' || item.category === activeCategory.value
  const matchesSearch = `${item.name} ${item.description}`.toLowerCase().includes(menuSearch.value.toLowerCase())
  const matchesPrice = menuPriceRange.value === 'Any price'
    || (menuPriceRange.value === 'Under $15' && item.price < 15)
    || (menuPriceRange.value === '$15–$30' && item.price >= 15 && item.price <= 30)
    || (menuPriceRange.value === 'Over $30' && item.price > 30)
  return matchesCategory && matchesSearch && matchesPrice
}))

const reservationOpen = ref(false)
const reservationMessage = ref('')
const reservationError = ref('')
const reservation = ref({ name: '', email: '', phone: '', date: '', time: '19:00', guests: '2', notes: '' })
const today = new Date().toISOString().slice(0, 10)
const reservationTimes = ['13:00', '14:00', '16:00', '18:00', '19:00', '20:00', '21:00', '22:00']
const reservationSummary = computed(() => {
  if (!reservation.value.date) return 'Choose a date to see your request summary.'
  const date = new Date(`${reservation.value.date}T12:00:00`)
  const formattedDate = new Intl.DateTimeFormat('en', { weekday: 'long', month: 'short', day: 'numeric' }).format(date)
  return `${formattedDate} at ${reservation.value.time} · ${reservation.value.guests} ${reservation.value.guests === '1' ? 'guest' : 'guests'}`
})
const cart = ref([])
const cartOpen = ref(false)
const orderMessage = ref('')
const cartCount = computed(() => cart.value.reduce((total, item) => total + item.quantity, 0))
const cartTotal = computed(() => cart.value.reduce((total, item) => total + item.price * item.quantity, 0))
const promoInput = ref('')
const promoCode = ref('')
const promoMessage = ref('')
const promoDiscount = computed(() => promoCode.value === 'VERA10' ? cartTotal.value * 0.1 : 0)
const orderTotal = computed(() => cartTotal.value - promoDiscount.value)
const galleryIndex = ref(-1)
const mobileNavOpen = ref(false)
const activeSection = ref('home')
let sectionObserver
let scrollListener

onMounted(() => {
  try {
    cart.value = JSON.parse(localStorage.getItem('vera-cart') || '[]')
    const savedReservation = JSON.parse(localStorage.getItem('vera-reservation') || 'null')
    if (savedReservation) reservation.value = { ...reservation.value, ...savedReservation }
  } catch {
    cart.value = []
  }

  sectionObserver = new IntersectionObserver((entries) => {
    const visible = entries.filter((entry) => entry.isIntersecting).sort((first, second) => second.intersectionRatio - first.intersectionRatio)[0]
    if (visible) activeSection.value = visible.target.id
  }, { rootMargin: '-25% 0px -55% 0px', threshold: [0, 0.25, 0.5] })
  document.querySelectorAll('main section[id], header[id]').forEach((section) => sectionObserver.observe(section))
  scrollListener = () => document.body.classList.toggle('has-scrolled', window.scrollY > 18)
  window.addEventListener('scroll', scrollListener, { passive: true })
  scrollListener()
  window.addEventListener('keydown', handleKeydown)
})

onBeforeUnmount(() => {
  sectionObserver?.disconnect()
  window.removeEventListener('scroll', scrollListener)
  window.removeEventListener('keydown', handleKeydown)
})

watch(cart, (value) => localStorage.setItem('vera-cart', JSON.stringify(value)), { deep: true })

function addToCart(product) {
  const entry = cart.value.find((item) => item.id === product.id)
  if (entry) entry.quantity += 1
  else cart.value.push({ ...product, quantity: 1 })
  orderMessage.value = `${product.name} added to your basket.`
  window.setTimeout(() => { orderMessage.value = '' }, 2800)
}

function addOffer(offer) {
  addToCart({ id: `offer-${offer.name}`, name: offer.name, price: offer.price, image: offer.image })
}

function changeQuantity(productId, amount) {
  const entry = cart.value.find((item) => item.id === productId)
  if (!entry) return
  entry.quantity += amount
  if (entry.quantity < 1) cart.value = cart.value.filter((item) => item.id !== productId)
}

function applyPromo() {
  if (promoInput.value.trim().toUpperCase() === 'VERA10') {
    promoCode.value = 'VERA10'
    promoMessage.value = '10% off has been applied.'
    return
  }
  promoCode.value = ''
  promoMessage.value = 'That code did not match. Try VERA10.'
}

function continueOrder() {
  orderMessage.value = `Your demo order total is $${orderTotal.value.toFixed(2)}. Call +20 101 755 7333 to place it.`
  cartOpen.value = false
}

function submitReservation() {
  reservationError.value = ''
  if (!reservation.value.date || reservation.value.date < today) {
    reservationError.value = 'Choose a date from today onward.'
    return
  }
  if (!reservationTimes.includes(reservation.value.time)) {
    reservationError.value = 'Choose one of the listed seating times.'
    return
  }
  const guestCount = Number(reservation.value.guests)
  if (!Number.isInteger(guestCount) || guestCount < 1 || guestCount > 10) {
    reservationError.value = 'Choose a party size between 1 and 10.'
    return
  }
  localStorage.setItem('vera-reservation', JSON.stringify(reservation.value))
  reservationMessage.value = `Thanks, ${reservation.value.name}. Your request is saved here. Please call us to confirm your table.`
}

function handleKeydown(event) {
  if (event.key === 'Escape') {
    reservationOpen.value = false
    cartOpen.value = false
    galleryIndex.value = -1
    mobileNavOpen.value = false
  }
  if (galleryIndex.value >= 0 && event.key === 'ArrowRight') galleryIndex.value = (galleryIndex.value + 1) % galleryImages.length
  if (galleryIndex.value >= 0 && event.key === 'ArrowLeft') galleryIndex.value = (galleryIndex.value - 1 + galleryImages.length) % galleryImages.length
}

function scrollToMenu() {
  document.querySelector('#menu')?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <div class="restaurant-app">
    <RestaurantHero @reserve="reservationOpen = true">
      <template #navigation>
        <RestaurantNavigation
          v-model:mobile-open="mobileNavOpen"
          :logo="logoMark"
          :active-section="activeSection"
          :cart-count="cartCount"
          @open-cart="cartOpen = true"
        />
      </template>
    </RestaurantHero>

    <main>
      <StorySection :image="aboutImage" />
      <OffersSection :offers="offers" @add="addOffer" />
      <MenuSection
        v-model:active-category="activeCategory"
        v-model:search="menuSearch"
        v-model:price-range="menuPriceRange"
        :categories="categories"
        :items="filteredMenu"
        :cart-count="cartCount"
        @add="addToCart"
        @open-cart="cartOpen = true"
      />
      <DaytimeHours />
      <GallerySection :images="galleryImages" @select="galleryIndex = $event" />
      <ContactSection />
    </main>

    <RestaurantFooter :logo="logoMark" />

    <div v-if="reservationOpen" class="dialog-backdrop" @click.self="reservationOpen = false">
      <section class="reservation-dialog" role="dialog" aria-modal="true" aria-labelledby="reservation-title">
        <button class="dialog-close" type="button" aria-label="Close reservation form" @click="reservationOpen = false">×</button>
        <p class="section-kicker">MAKE IT A DATE</p>
        <h2 id="reservation-title">Let’s save you<br /><em>a seat.</em></h2>
        <p class="dialog-intro">Tell us a little about your visit. We’ll keep your request in this browser demo.</p>
        <form v-if="!reservationMessage" class="reservation-form" @submit.prevent="submitReservation">
          <label for="reservation-name">Your name<input id="reservation-name" v-model="reservation.name" type="text" autocomplete="name" required /></label>
          <label for="reservation-email">Email<input id="reservation-email" v-model="reservation.email" type="email" autocomplete="email" required /></label>
          <label for="reservation-phone">Phone<input id="reservation-phone" v-model="reservation.phone" type="tel" autocomplete="tel" required /></label>
          <label for="reservation-guests">Guests<select id="reservation-guests" v-model="reservation.guests"><option v-for="guestCount in 10" :key="guestCount" :value="String(guestCount)">{{ guestCount }} {{ guestCount === 1 ? 'guest' : 'guests' }}</option></select></label>
          <label for="reservation-date">Date<input id="reservation-date" v-model="reservation.date" type="date" :min="today" required @change="reservationError = ''" /></label>
          <label for="reservation-time">Time<select id="reservation-time" v-model="reservation.time"><option v-for="time in reservationTimes" :key="time">{{ time }}</option></select></label>
          <div class="reservation-summary"><span>YOUR REQUEST</span><strong>{{ reservationSummary }}</strong><small>We’ll call to confirm availability.</small></div>
          <label class="reservation-notes" for="reservation-notes">Anything we should know? <span>Optional</span><textarea id="reservation-notes" v-model="reservation.notes" rows="2" placeholder="A special occasion, seating preference..."></textarea></label>
          <p v-if="reservationError" class="reservation-error" role="alert">{{ reservationError }}</p>
          <button class="button button-dark reservation-submit" type="submit">Request a table <span>↗</span></button>
        </form>
        <div v-else class="reservation-success" role="status"><span>✓</span><p>{{ reservationMessage }}</p><button class="button button-dark" type="button" @click="reservationOpen = false; reservationMessage = ''; reservationError = ''">Lovely, thanks</button></div>
      </section>
    </div>

    <div v-if="cartOpen" class="drawer-backdrop" @click.self="cartOpen = false">
      <aside class="basket-drawer" aria-label="Your basket">
        <div class="drawer-heading"><div><p class="section-kicker">VERA LOUNGE</p><h2>Your basket <span>({{ cartCount }})</span></h2></div><button class="dialog-close" type="button" aria-label="Close basket" @click="cartOpen = false">×</button></div>
        <div v-if="cart.length" class="basket-items">
          <article v-for="item in cart" :key="item.id" class="basket-item">
            <img :src="item.image" alt="" />
            <div class="basket-item-copy"><strong>{{ item.name }}</strong><span>${{ (item.price * item.quantity).toFixed(2) }}</span><div class="quantity-control"><button type="button" :aria-label="`Remove one ${item.name}`" @click="changeQuantity(item.id, -1)">−</button><span>{{ item.quantity }}</span><button type="button" :aria-label="`Add one ${item.name}`" @click="changeQuantity(item.id, 1)">+</button></div></div>
          </article>
        </div>
        <div v-else class="basket-empty"><span>✳</span><strong>A little room for something good.</strong><p>Your basket is empty for now.</p><button class="button button-dark" type="button" @click="cartOpen = false; scrollToMenu()">Explore the menu</button></div>
        <div v-if="cart.length" class="basket-summary">
          <form class="promo-form" @submit.prevent="applyPromo"><label for="promo-code">Promo code</label><div><input id="promo-code" v-model="promoInput" type="text" maxlength="24" placeholder="Enter code" /><button type="submit">Apply</button></div><p :class="{ 'promo-success': promoCode }" role="status">{{ promoMessage }}</p></form>
          <p><span>Subtotal</span><strong>${{ cartTotal.toFixed(2) }}</strong></p>
          <p v-if="promoDiscount"><span>VERA10 discount</span><strong>−${{ promoDiscount.toFixed(2) }}</strong></p>
          <p class="order-total"><span>Total</span><strong>${{ orderTotal.toFixed(2) }}</strong></p>
          <small>Ordering is a demo interaction. Call us to place your order.</small>
          <button class="button button-dark" type="button" @click="continueOrder">Continue <span>↗</span></button>
        </div>
      </aside>
    </div>

    <div v-if="galleryIndex >= 0" class="lightbox" role="dialog" aria-modal="true" aria-label="Photo gallery" @click.self="galleryIndex = -1">
      <button class="lightbox-close" type="button" aria-label="Close gallery" @click="galleryIndex = -1">×</button>
      <button class="lightbox-arrow lightbox-prev" type="button" aria-label="Previous photo" @click="galleryIndex = (galleryIndex - 1 + galleryImages.length) % galleryImages.length">‹</button>
      <figure><img :src="galleryImages[galleryIndex].src" :alt="galleryImages[galleryIndex].alt" /><figcaption>{{ galleryImages[galleryIndex].alt }} · {{ galleryIndex + 1 }} / {{ galleryImages.length }}</figcaption></figure>
      <button class="lightbox-arrow lightbox-next" type="button" aria-label="Next photo" @click="galleryIndex = (galleryIndex + 1) % galleryImages.length">›</button>
    </div>

    <div v-if="orderMessage" class="toast-message" role="status"><span>✓</span>{{ orderMessage }}<button type="button" aria-label="Dismiss message" @click="orderMessage = ''">×</button></div>
  </div>
</template>
