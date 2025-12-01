<template>
  <section id="home" class="hero">
    <div class="hero-inner">
      <div class="hero-content">
        
        <h1 class="hero-title">Accra's Modern Hair Salon</h1>
    
        <div class="ctas">
          <a class="btn primary" href="#contact">Book Appointment</a>
          <a class="btn ghost" href="#services">View Services</a>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default { name: 'HomeSection' }
</script>

<style scoped>
.hero{position:relative;height:100vh;min-height:420px;background-image:url('/src//assets/tudays\ \ _1.jpg');
background-size:cover;background-position:center;border-radius:4px;overflow:hidden;display:flex;align-items:center}
.hero::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg, rgba(3,3,3,0.45), rgba(3,3,3,0.6));}
.hero-inner{position:relative;z-index:2;width:100%}
.hero-content{max-width:900px;margin:0 auto;padding:48px 24px;text-align:center;color:#fff}
.hero-content .hero-logo{width:120px;height:auto;margin-bottom:18px;border-radius:12px;box-shadow:0 2px 12px rgba(0,0,0,0.12)}
.hero-title{font-size:64px;line-height:1.1;margin-bottom:10px;font-weight:900;letter-spacing:-0.5px;color: #fff;}
.ctas{display:flex;gap:12px;justify-content:center}
.btn{display:inline-block;padding:12px 18px;border-radius:6px;text-decoration:none;border:1px solid rgba(255,255,255,0.12);color:inherit}
.btn.primary{background:#ff0000;color:var(--brand-dark);font-weight:700}
.btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.25);color:#fff}
@media (max-width:800px){.hero{height:52vh}.hero-content h1{font-size:28px}}
@media (max-width:500px){
  .hero-content{padding:24px 4px;}
  .hero-title{font-size:32px;}
  .ctas{flex-direction:column;gap:8px;}
  .btn{width:100%;font-size:16px;padding:10px 0;}
}
</style>
