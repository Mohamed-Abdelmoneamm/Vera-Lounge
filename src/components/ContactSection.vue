<script setup>
import { ref } from 'vue'

const message = ref('')
const form = ref({ name: '', email: '', subject: '', message: '' })

function submitContact() {
  message.value = 'Thanks for reaching out. This demo keeps your message in the browser and does not send it.'
  form.value = { name: '', email: '', subject: '', message: '' }
}
</script>

<template>
  <section id="contact" class="contact-section section-pad">
    <div class="content-wrap contact-grid">
      <div class="contact-copy">
        <p class="section-kicker">FIND YOUR WAY HERE</p><h2>We saved<br />you a <em>seat.</em></h2>
        <p>Come for the food. Stay for the conversation. We’re easy to find and even easier to enjoy.</p>
        <div class="contact-detail"><span class="contact-icon">⌖</span><div><strong>Find us</strong><a href="https://maps.google.com/?q=Mit+Badr+Khamis+Mansoura+Egypt" target="_blank" rel="noreferrer">Ring Road, Mit Badr Khamis<br />Mansoura, Egypt ↗</a></div></div>
        <div class="contact-detail"><span class="contact-icon">↗</span><div><strong>Give us a call</strong><a href="tel:+201017557333">+20 101 755 7333</a></div></div>
        <div class="contact-detail"><span class="contact-icon">@</span><div><strong>Drop us a note</strong><a href="mailto:hebaalaa@vera.com">hebaalaa@vera.com</a></div></div>
        <div class="hours-card"><span>OPEN EVERY DAY</span><strong>9:00 am — 2:00 am</strong><small>Weekend lunch starts at 1:00 pm</small></div>
      </div>
      <form class="contact-form" @submit.prevent="submitContact">
        <div class="form-heading"><p class="section-kicker">SAY HELLO</p><h3>Let’s make it a good one.</h3><p>Questions, celebrations, or just saying hi — we’re listening.</p></div>
        <label for="contact-name">Your name<input id="contact-name" v-model="form.name" type="text" autocomplete="name" required placeholder="How should we call you?" /></label>
        <label for="contact-email">Email address<input id="contact-email" v-model="form.email" type="email" autocomplete="email" required placeholder="you@example.com" /></label>
        <label for="contact-subject">Subject<input id="contact-subject" v-model="form.subject" type="text" required placeholder="What’s on your mind?" /></label>
        <label for="contact-message">Message<textarea id="contact-message" v-model="form.message" rows="4" required placeholder="Tell us a little more..."></textarea></label>
        <button class="button button-dark" type="submit">Send your message <span>↗</span></button>
        <p class="form-status" role="status" aria-live="polite">{{ message }}</p>
      </form>
    </div>
  </section>
</template>
