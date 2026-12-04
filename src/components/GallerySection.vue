<script setup>
defineProps({ images: { type: Array, required: true } })
defineEmits(['select'])
</script>

<template>
  <section id="gallery" class="gallery-section section-pad">
    <div class="content-wrap">
      <div class="section-heading"><div><p class="section-kicker">LIFE AT VERA</p><h2>Pull up a chair.</h2></div><p>A few snapshots from the table. The best moments are the ones you make here.</p></div>
      <div class="gallery-grid"><button v-for="(photo, index) in images" :key="photo.src" class="gallery-tile" type="button" :aria-label="`View photo ${index + 1}: ${photo.alt}`" @click="$emit('select', index)"><img :src="photo.src" :alt="photo.alt" loading="lazy" /><span>VIEW PHOTO <i aria-hidden="true">↗</i></span></button></div>
    </div>
  </section>
</template>
