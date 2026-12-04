<script setup>
defineEmits(['reserve'])
</script>

<template>
  <header id="home" class="site-header">
    <slot name="navigation" />
    <div class="hero-content content-wrap">
      <p class="hero-kicker"><span /> GOOD FOOD. GOOD COMPANY.</p>
      <h1>An evening<br />well <em>spent.</em></h1>
      <p class="hero-description">The kind of place where one more story turns into one more hour. Come as you are; we’ll take care of the rest.</p>
      <div class="hero-actions">
        <button class="button button-cream" type="button" @click="$emit('reserve')">Reserve your table <span aria-hidden="true">↗</span></button>
        <a class="hero-menu-link" href="#menu">Take a look at the menu <span aria-hidden="true">↓</span></a>
      </div>
      <div class="hero-proof"><div class="proof-stars" aria-label="Rated 4.8 out of 5">★★★★★</div><span><strong>4.8 / 5</strong> · loved by our guests</span></div>
      <div class="hero-side-note"><span>EST. 1999</span><i /></div>
    </div>
    <a class="scroll-cue" href="#about"><span>SCROLL TO DISCOVER</span><i /></a>
  </header>
</template>
