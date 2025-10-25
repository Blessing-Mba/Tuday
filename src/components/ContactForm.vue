<template>
  <section id="contact" class="contact">
    <h2>Contact & Bookings</h2>
    <p class="muted">Prefer call? +1 (555) 123-4567 — or use the form below.</p>
    <form @submit.prevent="onSubmit" class="form">
      <label>
        Name
        <input v-model="form.name" required />
      </label>
      <label>
        Phone or Email
        <input v-model="form.contact" required />
      </label>
      <label>
        Message
        <textarea v-model="form.message" rows="4" />
      </label>
      <button class="btn primary" type="submit">Send Request</button>
    </form>
    <div v-if="sent" class="sent">Thanks — we received your request. We'll contact you soon.</div>
  </section>
</template>

<script>
export default {
  name: 'ContactForm',
  data(){
    return {
      form:{name:'',contact:'',message:''},
      sent:false
    }
  },
  methods:{
    onSubmit(){
      // No backend yet: show success and reset form
      this.sent = true
      setTimeout(()=>{ this.sent = false }, 6000)
      this.form = {name:'',contact:'',message:''}
    }
  }
}
</script>

<style scoped>
.contact{padding:28px 0}
.form{display:grid;gap:12px;max-width:520px}
label{display:block;font-size:14px}
input,textarea{width:100%;padding:8px;border-radius:6px;border:1px solid #e5e7eb}
.sent{margin-top:12px;color:green}
.btn{display:inline-block;padding:10px 16px;border-radius:6px;text-decoration:none;border:1px solid #ddd;color:var(--brand)}
.btn.primary{background:var(--accent);color:#111827;border:none}
</style>
