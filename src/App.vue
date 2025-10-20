<script setup>
import AppHeader from './components/AppHeader.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import SteamSection from './components/SteamSection.vue'
import ProgramsSection from './components/ProgramsSection.vue'
import EventsSection from './components/EventsSection.vue'
import AchievementsSection from './components/AchievementsSection.vue'
import ContactSection from './components/ContactSection.vue'
import AppFooter from './components/AppFooter.vue'
</script>

<template>
  <AppHeader />
  <main>
    <HeroSection />
    <AboutSection />
    <SteamSection />
    <ProgramsSection />
    <EventsSection />
    <AchievementsSection />
    <ContactSection />
  </main>
  <AppFooter />
</template>

<style scoped>
main {
  flex: 1;
}
</style>
