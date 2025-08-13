
<template>
  <div id="app">
    <AppNavbar />
    <HeroSection />
    <router-view />
    <AppFooter />
  </div>
</template>

<script>

import AppNavbar from './components/Navbar.vue'
import AppFooter from './components/AppFooter.vue'
import HeroSection from './components/HeroSection.vue'

export default {
  name: 'App',
  components: {
    AppNavbar,
    HeroSection,
    AppFooter
  }
}
</script>

<style>
@import './assets/styles/main.css';
</style>