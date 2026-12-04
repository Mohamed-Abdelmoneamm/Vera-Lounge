<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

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
const contactMessage = ref('')
const contactForm = ref({ name: '', email: '', subject: '', message: '' })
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

function submitContact() {
  contactMessage.value = 'Thanks for reaching out. This demo keeps your message in the browser and does not send it.'
  contactForm.value = { name: '', email: '', subject: '', message: '' }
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
    <header id="home" class="site-header">
      <nav class="site-nav" aria-label="Main navigation">
        <a class="wordmark" href="#home" @click="mobileNavOpen = false"><img :src="logoMark" alt="" /><span>VERA<small>LOUNGE</small></span></a>
        <button class="nav-toggle" type="button" :aria-expanded="mobileNavOpen" aria-label="Toggle navigation" @click="mobileNavOpen = !mobileNavOpen"><span /><span /><span /></button>
        <div class="nav-links" :class="{ 'nav-links-open': mobileNavOpen }">
          <a v-for="link in [{ id: 'home', label: 'Home' }, { id: 'about', label: 'Our story' }, { id: 'offers', label: 'Offers' }, { id: 'menu', label: 'Menu' }, { id: 'gallery', label: 'Gallery' }, { id: 'contact', label: 'Visit us' }]" :key="link.id" :href="`#${link.id}`" :class="{ 'nav-link-active': activeSection === link.id }" @click="mobileNavOpen = false">{{ link.label }}</a>
          <button class="nav-order" type="button" @click="cartOpen = true">Your basket <span>{{ cartCount }}</span></button>
        </div>
      </nav>

      <div class="hero-content content-wrap">
        <p class="hero-kicker"><span /> GOOD FOOD. GOOD COMPANY.</p>
        <h1>An evening<br />well <em>spent.</em></h1>
        <p class="hero-description">The kind of place where one more story turns into one more hour. Come as you are; we’ll take care of the rest.</p>
        <div class="hero-actions"><button class="button button-cream" type="button" @click="reservationOpen = true">Reserve your table <span aria-hidden="true">↗</span></button><a class="hero-menu-link" href="#menu">Take a look at the menu <span aria-hidden="true">↓</span></a></div>
        <div class="hero-proof"><div class="proof-stars" aria-label="Rated 4.8 out of 5">★★★★★</div><span><strong>4.8 / 5</strong> · loved by our guests</span></div>
        <div class="hero-side-note"><span>EST. 1999</span><i /></div>
      </div>
      <a class="scroll-cue" href="#about"><span>SCROLL TO DISCOVER</span><i /></a>
    </header>

    <main>
      <section id="about" class="story-section section-pad">
        <div class="content-wrap story-grid">
          <div class="story-image-wrap"><img class="story-image" :src="aboutImage" alt="A freshly made Vera Lounge pizza ready to share" /><span class="story-stamp"><strong>25</strong><small>YEARS OF<br />GATHERING</small></span><span class="image-caption">MADE WITH CARE, SERVED WITH HEART</span></div>
          <div class="story-copy"><p class="section-kicker">A LITTLE ABOUT US</p><h2>Good things happen<br />around a <em>table.</em></h2><p class="story-lead">Vera started with a simple thought: a meal should feel like a welcome.</p><p>For more than two decades, our kitchen has brought fresh ingredients, generous plates, and warm hospitality together. From a slow weekday lunch to a table full of friends, there’s always room for one more.</p><div class="story-signature"><span class="signature-mark">V</span><span><strong>Made for sharing</strong><small>Since 1999 · Mansoura, Egypt</small></span></div><a class="text-link" href="#contact">Come say hello <span aria-hidden="true">↗</span></a></div>
        </div>
      </section>

      <section id="offers" class="offers-section section-pad">
        <div class="content-wrap">
          <div class="section-heading section-heading-light"><div><p class="section-kicker">A LITTLE SOMETHING EXTRA</p><h2>Worth making<br /><em>room for.</em></h2></div><p>Good things, at a good price. Our current favorites are here for a limited time.</p></div>
          <div class="offer-grid"><article v-for="(offer, index) in offers" :key="offer.name" class="offer-card"><div class="offer-photo"><img :src="offer.image" :alt="offer.name" loading="lazy" /><span class="offer-number">0{{ index + 1 }}</span></div><div class="offer-details"><div class="offer-title-row"><h3>{{ offer.name }}</h3><span class="offer-price">${{ offer.price }}</span></div><p>{{ offer.description }}</p><div class="offer-bottom"><span><del>${{ offer.oldPrice }}</del><span class="save-label">SAVE ${{ offer.oldPrice - offer.price }}</span></span><button class="offer-add" type="button" :aria-label="`Add ${offer.name} to basket`" @click="addOffer(offer)">Add to basket <span>+</span></button></div></div></article></div>
        </div>
      </section>

      <section id="menu" class="menu-section section-pad">
        <div class="content-wrap">
          <div class="section-heading"><div><p class="section-kicker">FROM OUR KITCHEN</p><h2>A menu made<br />for <em>the moment.</em></h2></div><p>Fresh, familiar, and always made with care. Find a new favorite or come back to an old one.</p></div>
          <div class="menu-controls"><div class="menu-categories" role="group" aria-label="Filter menu by category"><button v-for="category in categories" :key="category" type="button" :class="{ 'category-active': activeCategory === category }" @click="activeCategory = category">{{ category }}</button></div><label class="price-filter"><span>Price</span><select v-model="menuPriceRange" aria-label="Filter menu by price"><option>Any price</option><option>Under $15</option><option>$15–$30</option><option>Over $30</option></select></label><label class="menu-search"><span aria-hidden="true">⌕</span><input v-model="menuSearch" type="search" aria-label="Search menu" placeholder="Find something good" /></label></div>
          <div class="menu-grid"><article v-for="item in filteredMenu" :key="item.id" class="menu-card"><div class="dish-image"><img :src="item.image" :alt="item.name" loading="lazy" /><span v-if="item.badge" class="dish-badge">{{ item.badge }}</span></div><div class="dish-details"><div class="dish-title"><div><span class="dish-category">{{ item.category }}</span><h3>{{ item.name }}</h3></div><strong>${{ item.price.toFixed(2) }}</strong></div><p>{{ item.description }}</p><button class="dish-add" type="button" @click="addToCart(item)"><span>Add to basket</span><span aria-hidden="true">+</span></button></div></article><p v-if="!filteredMenu.length" class="menu-empty">Nothing on the menu matches that search. Try another dish.</p></div>
          <div class="menu-footer"><span>Good food takes time. We make it worth the wait.</span><button class="button button-dark" type="button" @click="cartOpen = true">View your basket <span>({{ cartCount }})</span></button></div>
        </div>
      </section>

      <section class="daytime-section" aria-label="Opening hours by time of day"><div class="content-wrap daytime-grid"><article><span class="daytime-icon">☀</span><h3>Breakfast</h3><p>8:00 am — 10:00 am</p></article><article><span class="daytime-icon">◒</span><h3>Lunch</h3><p>1:00 pm — 4:00 pm</p></article><article><span class="daytime-icon">◐</span><h3>Dinner</h3><p>6:00 pm — 1:00 am</p></article><article><span class="daytime-icon">✳</span><h3>Dessert</h3><p>Whenever you like</p></article></div></section>

      <section id="gallery" class="gallery-section section-pad"><div class="content-wrap"><div class="section-heading"><div><p class="section-kicker">LIFE AT VERA</p><h2>Pull up a chair.</h2></div><p>A few snapshots from the table. The best moments are the ones you make here.</p></div><div class="gallery-grid"><button v-for="(photo, index) in galleryImages" :key="photo.src" class="gallery-tile" type="button" :aria-label="`View photo ${index + 1}: ${photo.alt}`" @click="galleryIndex = index"><img :src="photo.src" :alt="photo.alt" loading="lazy" /><span>VIEW PHOTO <i aria-hidden="true">↗</i></span></button></div></div></section>

      <section id="contact" class="contact-section section-pad"><div class="content-wrap contact-grid"><div class="contact-copy"><p class="section-kicker">FIND YOUR WAY HERE</p><h2>We saved<br />you a <em>seat.</em></h2><p>Come for the food. Stay for the conversation. We’re easy to find and even easier to enjoy.</p><div class="contact-detail"><span class="contact-icon">⌖</span><div><strong>Find us</strong><a href="https://maps.google.com/?q=Mit+Badr+Khamis+Mansoura+Egypt" target="_blank" rel="noreferrer">Ring Road, Mit Badr Khamis<br />Mansoura, Egypt ↗</a></div></div><div class="contact-detail"><span class="contact-icon">↗</span><div><strong>Give us a call</strong><a href="tel:+201017557333">+20 101 755 7333</a></div></div><div class="contact-detail"><span class="contact-icon">@</span><div><strong>Drop us a note</strong><a href="mailto:hebaalaa@vera.com">hebaalaa@vera.com</a></div></div><div class="hours-card"><span>OPEN EVERY DAY</span><strong>9:00 am — 2:00 am</strong><small>Weekend lunch starts at 1:00 pm</small></div></div>
          <form class="contact-form" @submit.prevent="submitContact"><div class="form-heading"><p class="section-kicker">SAY HELLO</p><h3>Let’s make it a good one.</h3><p>Questions, celebrations, or just saying hi — we’re listening.</p></div><label for="contact-name">Your name<input id="contact-name" v-model="contactForm.name" type="text" autocomplete="name" required placeholder="How should we call you?" /></label><label for="contact-email">Email address<input id="contact-email" v-model="contactForm.email" type="email" autocomplete="email" required placeholder="you@example.com" /></label><label for="contact-subject">Subject<input id="contact-subject" v-model="contactForm.subject" type="text" required placeholder="What’s on your mind?" /></label><label for="contact-message">Message<textarea id="contact-message" v-model="contactForm.message" rows="4" required placeholder="Tell us a little more..."></textarea></label><button class="button button-dark" type="submit">Send your message <span>↗</span></button><p class="form-status" role="status">{{ contactMessage }}</p></form>
        </div></section>
    </main>

    <footer class="site-footer"><div class="content-wrap footer-top"><a class="wordmark footer-wordmark" href="#home"><img :src="logoMark" alt="" /><span>VERA<small>LOUNGE</small></span></a><p>Good food. Good company.<br />Always room for one more.</p><a class="back-to-top" href="#home">BACK TO TOP <span>↑</span></a></div><div class="content-wrap footer-bottom"><span>© 2025 Vera Lounge. Made with care in Mansoura.</span><div><a href="#about">Our story</a><a href="#menu">Menu</a><a href="#contact">Contact</a></div></div></footer>

    <div v-if="reservationOpen" class="dialog-backdrop" @click.self="reservationOpen = false"><section class="reservation-dialog" role="dialog" aria-modal="true" aria-labelledby="reservation-title"><button class="dialog-close" type="button" aria-label="Close reservation form" @click="reservationOpen = false">×</button><p class="section-kicker">MAKE IT A DATE</p><h2 id="reservation-title">Let’s save you<br /><em>a seat.</em></h2><p class="dialog-intro">Tell us a little about your visit. We’ll keep your request in this browser demo.</p><form v-if="!reservationMessage" class="reservation-form" @submit.prevent="submitReservation"><label for="reservation-name">Your name<input id="reservation-name" v-model="reservation.name" type="text" autocomplete="name" required /></label><label for="reservation-email">Email<input id="reservation-email" v-model="reservation.email" type="email" autocomplete="email" required /></label><label for="reservation-phone">Phone<input id="reservation-phone" v-model="reservation.phone" type="tel" autocomplete="tel" required /></label><label for="reservation-guests">Guests<select id="reservation-guests" v-model="reservation.guests"><option v-for="guestCount in 10" :key="guestCount" :value="String(guestCount)">{{ guestCount }} {{ guestCount === 1 ? 'guest' : 'guests' }}</option></select></label><label for="reservation-date">Date<input id="reservation-date" v-model="reservation.date" type="date" :min="today" required @change="reservationError = ''" /></label><label for="reservation-time">Time<select id="reservation-time" v-model="reservation.time"><option v-for="time in reservationTimes" :key="time">{{ time }}</option></select></label><div class="reservation-summary"><span>YOUR REQUEST</span><strong>{{ reservationSummary }}</strong><small>We’ll call to confirm availability.</small></div><label class="reservation-notes" for="reservation-notes">Anything we should know? <span>Optional</span><textarea id="reservation-notes" v-model="reservation.notes" rows="2" placeholder="A special occasion, seating preference..."></textarea></label><p v-if="reservationError" class="reservation-error" role="alert">{{ reservationError }}</p><button class="button button-dark reservation-submit" type="submit">Request a table <span>↗</span></button></form><div v-else class="reservation-success" role="status"><span>✓</span><p>{{ reservationMessage }}</p><button class="button button-dark" type="button" @click="reservationOpen = false; reservationMessage = ''; reservationError = ''">Lovely, thanks</button></div></section></div>

    <div v-if="cartOpen" class="drawer-backdrop" @click.self="cartOpen = false"><aside class="basket-drawer" aria-label="Your basket"><div class="drawer-heading"><div><p class="section-kicker">VERA LOUNGE</p><h2>Your basket <span>({{ cartCount }})</span></h2></div><button class="dialog-close" type="button" aria-label="Close basket" @click="cartOpen = false">×</button></div><div v-if="cart.length" class="basket-items"><article v-for="item in cart" :key="item.id" class="basket-item"><img :src="item.image" :alt="''" /><div class="basket-item-copy"><strong>{{ item.name }}</strong><span>${{ (item.price * item.quantity).toFixed(2) }}</span><div class="quantity-control"><button type="button" :aria-label="`Remove one ${item.name}`" @click="changeQuantity(item.id, -1)">−</button><span>{{ item.quantity }}</span><button type="button" :aria-label="`Add one ${item.name}`" @click="changeQuantity(item.id, 1)">+</button></div></div></article></div><div v-else class="basket-empty"><span>✳</span><strong>A little room for something good.</strong><p>Your basket is empty for now.</p><button class="button button-dark" type="button" @click="cartOpen = false; scrollToMenu()">Explore the menu</button></div><div v-if="cart.length" class="basket-summary"><form class="promo-form" @submit.prevent="applyPromo"><label for="promo-code">Promo code</label><div><input id="promo-code" v-model="promoInput" type="text" maxlength="24" placeholder="Enter code" /><button type="submit">Apply</button></div><p :class="{ 'promo-success': promoCode }" role="status">{{ promoMessage }}</p></form><p><span>Subtotal</span><strong>${{ cartTotal.toFixed(2) }}</strong></p><p v-if="promoDiscount"><span>VERA10 discount</span><strong>−${{ promoDiscount.toFixed(2) }}</strong></p><p class="order-total"><span>Total</span><strong>${{ orderTotal.toFixed(2) }}</strong></p><small>Ordering is a demo interaction. Call us to place your order.</small><button class="button button-dark" type="button" @click="continueOrder">Continue <span>↗</span></button></div></aside></div>

    <div v-if="galleryIndex >= 0" class="lightbox" role="dialog" aria-modal="true" aria-label="Photo gallery" @click.self="galleryIndex = -1"><button class="lightbox-close" type="button" aria-label="Close gallery" @click="galleryIndex = -1">×</button><button class="lightbox-arrow lightbox-prev" type="button" aria-label="Previous photo" @click="galleryIndex = (galleryIndex - 1 + galleryImages.length) % galleryImages.length">‹</button><figure><img :src="galleryImages[galleryIndex].src" :alt="galleryImages[galleryIndex].alt" /><figcaption>{{ galleryImages[galleryIndex].alt }} · {{ galleryIndex + 1 }} / {{ galleryImages.length }}</figcaption></figure><button class="lightbox-arrow lightbox-next" type="button" aria-label="Next photo" @click="galleryIndex = (galleryIndex + 1) % galleryImages.length">›</button></div>

    <div v-if="orderMessage" class="toast-message" role="status"><span>✓</span>{{ orderMessage }}<button type="button" aria-label="Dismiss message" @click="orderMessage = ''">×</button></div>
  </div>
</template>
