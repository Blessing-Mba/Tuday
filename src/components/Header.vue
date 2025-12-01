<template>
  <header class="site-header">
    <div class="container">
      <div class="brand">
        <a href="#home" class="logo">
          <img src="@/assets/tuday-logo.jpg" alt="Tuday" class="logo-img">
        </a>
      </div>

      <nav class="nav" :class="{open}">
        <a href="#home" @click="closeMenu">Home</a>
        <a href="#services" @click="closeMenu">Services</a>
        <a href="#contact" @click="closeMenu" class="book">Book Now</a>
        <a href="#contact" @click="closeMenu">Contact</a>
      </nav>

      <!-- menu button (two short horizontal lines) placed at far right -->
      <button
        class="menu-btn"
        :aria-expanded="open.toString()"
        aria-label="Toggle navigation"
        @click="toggleMenu"
      >
        <span class="line"></span>
        <span class="line"></span>
      </button>
    
    <!-- backdrop when menu is open (click to close) -->
    <div v-if="open" class="backdrop" @click="closeMenu" aria-hidden="true"></div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'AppHeader',
  data(){
    return { open: false }
  },
  methods:{
    toggleMenu(){ this.open = !this.open },
    closeMenu(){ this.open = false }
  }
}
</script>

<style scoped>
.site-header{background:#fff;color:var(--brand-dark);padding:12px 0;box-shadow:0 2px 6px rgba(0,0,0,0.08);position:relative;z-index:40}
.container{max-width:1100px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;padding:0 16px}
.brand{display:flex;align-items:center;margin-left:-3rem}
.logo{text-decoration:none;display:block}
.logo-img{height:72px;width:auto;display:block}

/* Menu button (two short horizontal lines) */
.menu-btn{display:flex;background:transparent;border:none;padding:8px;cursor:pointer;align-items:center;position:absolute;right:16px;top:50%;transform:translateY(-50%);z-index:70;width:40px;height:40px;justify-content:center;flex-direction:column;gap:4px}
.menu-btn:focus{outline:2px solid rgba(212,160,23,0.25);outline-offset:2px}
.menu-btn .line{display:block;width:25px;height:2px;background:var(--brand-dark);border-radius:2px;margin:0;transition:transform 0.3s ease}

/* X animation when menu is open */
.menu-btn[aria-expanded="true"] .line:first-child{transform:rotate(45deg) translate(3px, 4px)}
.menu-btn[aria-expanded="true"] .line:last-child{transform:rotate(-45deg) translate(3px, -4px)}

.nav{display:none;
  align-items:center;
  gap:16px}
.nav a{color:var(--brand-dark);text-decoration:none;padding:8px 12px;border-radius:6px}
.nav a:hover{opacity:0.8}
.nav a.book{background:var(--accent);color:var(--brand-dark);font-weight:700}

/* Desktop: side panel that is off-screen by default and slides in when open */
@media (min-width:801px){
  .nav{display:flex;position:fixed;top:0;right:0;height:100vh;width:20rem;transform:translateX(100%);transition:transform .28s ease,visibility 0s linear .28s;display:flex;flex-direction:column;align-items:center;justify-content:flex-start;padding:32px 20px;gap:12px;visibility:hidden;background:#fff;box-shadow:-8px 0 24px rgba(2,2,2,0.06);z-index:70}
  .nav a{color:var(--brand-dark);text-decoration:none;padding:10px 14px;border-radius:6px;text-align:center;width:100%}
  .nav.open{transform:translateX(0);visibility:visible;transition:transform .28s ease}
  .nav.open a.book{margin-top:8px;background:var(--accent);color:var(--brand-dark)}
}

/* Mobile: full-screen overlay when open */
@media (max-width:800px){
  .tag{display:none}
  .nav{display:none}
  .nav.open{position:fixed;inset:0;background:#fff;display:flex;flex-direction:column;gap:18px;align-items:center;justify-content:center;padding:40px 20px;z-index:80}
  .nav.open a{font-size:20px;color:var(--brand-dark);padding:12px 18px}
  .nav.open a.book{background:var(--accent);color:var(--brand-dark);border-radius:8px}
}

/* Backdrop that appears when menu is open (desktop) */
.backdrop{position:fixed;inset:0;background:rgba(0,0,0,0.4);z-index:50}
@media (max-width:600px){
  .site-header{padding:8px 0;}
  .container{padding:0 6px;}
  .brand{margin-left:0;}
  .logo-img{height:48px;}
  .menu-btn{right:8px;width:32px;height:32px;}
  .nav.open a{font-size:18px;padding:10px 12px;}
}
</style>
