<template>
  <section id="home" class="hero">
    <div class="hero-inner">
      <div class="hero-content">
        <h1>Precision Cuts. Timeless Grooming.</h1>
        <p class="lead">Pamfection brings classic barbering and modern grooming together — premium services tailored for men and anyone who loves a sharp look.</p>
        <div class="ctas">
          <a class="btn primary" href="#contact">Book Online</a>
          <a class="btn ghost" href="#services">Our Services</a>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default { name: 'HomeSection' }
</script>

<style scoped>
.hero{position:relative;height:64vh;min-height:420px;background-image:url('https://images.unsplash.com/photo-1505685296765-3a2736de412f?q=80&w=1600&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder');background-size:cover;background-position:center;border-radius:4px;overflow:hidden;display:flex;align-items:center}
.hero::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg, rgba(3,3,3,0.45), rgba(3,3,3,0.6));}
.hero-inner{position:relative;z-index:2;width:100%}
.hero-content{max-width:900px;margin:0 auto;padding:48px 24px;text-align:center;color:#fff}
.hero-content h1{font-size:44px;line-height:1.02;margin:0 0 12px;font-weight:800;letter-spacing:-0.5px}
.hero-content .lead{color:rgba(255,255,255,0.9);font-size:18px;margin-bottom:18px}
.ctas{display:flex;gap:12px;justify-content:center}
.btn{display:inline-block;padding:12px 18px;border-radius:6px;text-decoration:none;border:1px solid rgba(255,255,255,0.12);color:inherit}
.btn.primary{background:var(--accent);color:var(--brand-dark);font-weight:700}
.btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.25);color:#fff}
@media (max-width:800px){.hero{height:52vh}.hero-content h1{font-size:28px}}
</style>
