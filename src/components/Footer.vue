<template>
  <footer class="site-footer">
    <div class="container">
      <div class="col">
        <div class="logo gold">Tuday</div>
        <div class="muted">Unisex Salon & Grooming</div>
      </div>
      <div class="col contact">
        <div>📍 123 Main Street, City</div>
        <div>📞 +1 (555) 123-4567</div>
        <div>⏰ Mon–Sat: 9am–7pm</div>
      </div>
      <div class="col social">
        <a href="#">Instagram</a>
        <a href="#">Facebook</a>
      </div>
    </div>
    <div class="copyright gold">© Tuday • All rights reserved</div>
  </footer>
</template>

<script>
export default { name: 'AppFooter' }
</script>

<style scoped>
.site-footer{background:#fff;border-top:1px solid #e6e6e6;padding:28px 0;margin-top:40px}
.container{max-width:1100px;margin:0 auto;display:flex;justify-content:space-between;padding:0 16px;gap:18px}
.col{display:flex;flex-direction:column;gap:6px}
.logo{font-weight:700;color:var(--brand-dark)}
.muted{color:var(--muted)}
.contact div{color:var(--brand-dark)}
.social a{color:var(--brand-dark);text-decoration:none}
.social a + a{margin-left:12px}
.copyright{max-width:1100px;margin:8px auto 0;padding:0 16px;color:#9ca3af;font-size:13px}
@media (max-width:800px){.container{flex-direction:column;align-items:center;text-align:center}}
.logo.gold{color:var(--accent);font-weight:900;font-size:22px;letter-spacing:1px;}
.copyright.gold{color:var(--accent);font-weight:700;}
@media (max-width:600px){
  .site-footer{padding:18px 0;}
  .container{padding:0 8px;gap:10px;}
  .col{align-items:center;text-align:center;}
  .logo.gold{font-size:18px;}
  .copyright{font-size:11px;padding:0 8px;}
}
</style>
