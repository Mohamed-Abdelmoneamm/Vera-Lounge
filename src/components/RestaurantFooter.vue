<script setup>
defineProps({ logo: { type: String, required: true } })
</script>

<template>
  <footer class="site-footer">
    <div class="content-wrap footer-top">
      <a class="wordmark footer-wordmark" href="#home"><img :src="logo" alt="" /><span>VERA<small>LOUNGE</small></span></a>
      <p>Good food. Good company.<br />Always room for one more.</p>
      <a class="back-to-top" href="#home">BACK TO TOP <span>↑</span></a>
    </div>
    <div class="content-wrap footer-bottom"><span>© {{ new Date().getFullYear() }} Vera Lounge. Made with care in Mansoura.</span><div><a href="#about">Our story</a><a href="#menu">Menu</a><a href="#contact">Contact</a></div></div>
  </footer>
</template>
