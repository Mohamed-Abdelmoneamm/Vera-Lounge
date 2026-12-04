<script setup>
defineProps({
  categories: { type: Array, required: true },
  activeCategory: { type: String, required: true },
  search: { type: String, default: '' },
  priceRange: { type: String, required: true },
  items: { type: Array, required: true },
  cartCount: { type: Number, required: true },
})
const emit = defineEmits(['update:activeCategory', 'update:search', 'update:priceRange', 'add', 'open-cart'])
</script>

<template>
  <section id="menu" class="menu-section section-pad">
    <div class="content-wrap">
      <div class="section-heading"><div><p class="section-kicker">FROM OUR KITCHEN</p><h2>A menu made<br />for <em>the moment.</em></h2></div><p>Fresh, familiar, and always made with care. Find a new favorite or come back to an old one.</p></div>
      <div class="menu-controls">
        <div class="menu-categories" role="group" aria-label="Filter menu by category">
          <button v-for="category in categories" :key="category" type="button" :aria-pressed="activeCategory === category" :class="{ 'category-active': activeCategory === category }" @click="emit('update:activeCategory', category)">{{ category }}</button>
        </div>
        <label class="price-filter"><span>Price</span><select :value="priceRange" aria-label="Filter menu by price" @change="emit('update:priceRange', $event.target.value)"><option>Any price</option><option>Under $15</option><option>$15–$30</option><option>Over $30</option></select></label>
        <label class="menu-search"><span aria-hidden="true">⌕</span><input :value="search" type="search" aria-label="Search menu" placeholder="Find something good" @input="emit('update:search', $event.target.value)" /></label>
      </div>
      <div class="menu-grid">
        <article v-for="item in items" :key="item.id" class="menu-card">
          <div class="dish-image"><img :src="item.image" :alt="item.name" loading="lazy" /><span v-if="item.badge" class="dish-badge">{{ item.badge }}</span></div>
          <div class="dish-details"><div class="dish-title"><div><span class="dish-category">{{ item.category }}</span><h3>{{ item.name }}</h3></div><strong>${{ item.price.toFixed(2) }}</strong></div><p>{{ item.description }}</p><button class="dish-add" type="button" @click="emit('add', item)"><span>Add to basket</span><span aria-hidden="true">+</span></button></div>
        </article>
        <p v-if="!items.length" class="menu-empty">Nothing on the menu matches that search. Try another dish.</p>
      </div>
      <div class="menu-footer"><span>Good food takes time. We make it worth the wait.</span><button class="button button-dark" type="button" @click="emit('open-cart')">View your basket <span>({{ cartCount }})</span></button></div>
    </div>
  </section>
</template>
