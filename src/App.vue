<template>
  <div id="app">
    <Header />
    <main>
      <Home />
      <AboutUs />
      <Services />
      <ContactForm />
      <LocationApp />
    </main>
    <AddressMap />
    <Footer />
  </div>
</template>

<script>
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
import Home from './components/Home.vue'
import Services from './components/Services.vue'
import ContactForm from './components/ContactForm.vue'
import AboutUs from './components/AboutUs.vue'
import LocationApp from './components/LocationApp.vue'
import AddressMap from './components/AddressMap.vue'

export default {
  name: 'App',
  components: {
    Header,
    Footer,
    Home,
    AboutUs,
    Services,
    ContactForm,
    LocationApp,
    AddressMap
  }
}
</script>

<style>
/* Global app styles */
:root{
  --brand-dark:#0b0b0b;
  --brand:#111827;
  --accent:#d4a017; /* gold accent */
  --muted:#9ca3af;
  --page-bg:#fafafa;
}
body, #app {
  margin: 0;
  font-family: Inter, Avenir, Helvetica, Arial, sans-serif;
  color: #111827;
  background: var(--page-bg);
}
main{
  margin: 0 auto;
  padding: 24px;
}

.home-section,
.about-section,
.services-section {
  max-width: 1100px;
  margin: 0 auto;
}

/* small responsive tweak */
@media (max-width:600px){
  main{padding:16px}
}
</style>
