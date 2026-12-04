<script setup>
defineProps({ image: { type: String, required: true } })
</script>

<template>
  <section id="about" class="story-section section-pad">
    <div class="content-wrap story-grid">
      <div class="story-image-wrap">
        <img class="story-image" :src="image" alt="A freshly made Vera Lounge pizza ready to share" loading="lazy" />
        <span class="story-stamp"><strong>25</strong><small>YEARS OF<br />GATHERING</small></span>
        <span class="image-caption">MADE WITH CARE, SERVED WITH HEART</span>
      </div>
      <div class="story-copy">
        <p class="section-kicker">A LITTLE ABOUT US</p>
        <h2>Good things happen<br />around a <em>table.</em></h2>
        <p class="story-lead">Vera started with a simple thought: a meal should feel like a welcome.</p>
        <p>For more than two decades, our kitchen has brought fresh ingredients, generous plates, and warm hospitality together. From a slow weekday lunch to a table full of friends, there’s always room for one more.</p>
        <div class="story-signature"><span class="signature-mark">V</span><span><strong>Made for sharing</strong><small>Since 1999 · Mansoura, Egypt</small></span></div>
        <a class="text-link" href="#contact">Come say hello <span aria-hidden="true">↗</span></a>
      </div>
    </div>
  </section>
</template>
