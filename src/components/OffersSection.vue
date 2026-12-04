<script setup>
defineProps({ offers: { type: Array, required: true } })
defineEmits(['add'])
</script>

<template>
  <section id="offers" class="offers-section section-pad">
    <div class="content-wrap">
      <div class="section-heading section-heading-light">
        <div><p class="section-kicker">A LITTLE SOMETHING EXTRA</p><h2>Worth making<br /><em>room for.</em></h2></div>
        <p>Good things, at a good price. Our current favorites are here for a limited time.</p>
      </div>
      <div class="offer-grid">
        <article v-for="(offer, index) in offers" :key="offer.name" class="offer-card">
          <div class="offer-photo"><img :src="offer.image" :alt="offer.name" loading="lazy" /><span class="offer-number">0{{ index + 1 }}</span></div>
          <div class="offer-details">
            <div class="offer-title-row"><h3>{{ offer.name }}</h3><span class="offer-price">${{ offer.price }}</span></div>
            <p>{{ offer.description }}</p>
            <div class="offer-bottom"><span><del>${{ offer.oldPrice }}</del><span class="save-label">SAVE ${{ offer.oldPrice - offer.price }}</span></span><button class="offer-add" type="button" :aria-label="`Add ${offer.name} to basket`" @click="$emit('add', offer)">Add to basket <span>+</span></button></div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>
