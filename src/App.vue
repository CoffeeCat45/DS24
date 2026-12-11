<script setup>
import AppFooter from './components/AppFooter.vue';
import AppHeader from './components/AppHeader.vue';
import EcosystemSection from './components/EcosystemSection.vue';
import FaqSection from './components/FaqSection.vue';
import HeroSection from './components/HeroSection.vue';
import ProductsSection from './components/ProductsSection.vue';
import ReviewsSection from './components/ReviewsSection.vue';
import RolesSection from './components/RolesSection.vue';
import TrustSection from './components/TrustSection.vue';
import UiButton from './components/UiButton.vue';
</script>

<template>
  <AppHeader />
  <main>
    <HeroSection />
    <EcosystemSection />
    <ProductsSection />
    <RolesSection />
    <TrustSection />
    <ReviewsSection />
    <FaqSection />
  </main>
  <AppFooter />


</template>
