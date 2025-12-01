<template>
  <section id="contact" class="contact">
    <h2 class="contact-title">Contact us</h2>
    <form @submit.prevent="onSubmit" class="form contact-form-grid">
      <div class="form-row">
        <div class="form-group">
          <label for="firstName">First name</label>
          <input id="firstName" v-model="form.firstName" placeholder="First name" required />
        </div>
        <div class="form-group">
          <label for="lastName">Last name</label>
          <input id="lastName" v-model="form.lastName" placeholder="Last name" required />
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label for="email">Email *</label>
          <input id="email" v-model="form.email" type="email" placeholder="Email" required />
        </div>
        <div class="form-group">
          <label for="phone">Phone</label>
          <input id="phone" v-model="form.phone" placeholder="Phone" />
        </div>
      </div>
      <div class="form-group">
        <label for="message">Message *</label>
        <textarea id="message" v-model="form.message" rows="3" placeholder="Message" required></textarea>
      </div>
      <button class="btn submit-btn" type="submit">Submit</button>
    </form>
    <div v-if="sent" class="sent">Thanks — we received your request. We'll contact you soon.</div>
  </section>
</template>

<script>
export default {
  name: 'ContactForm',
  data(){
    return {
      form:{firstName:'',lastName:'',email:'',phone:'',message:''},
      sent:false
    }
  },
  methods:{
    onSubmit(){
      this.sent = true
      setTimeout(()=>{ this.sent = false }, 6000)
      this.form = {firstName:'',lastName:'',email:'',phone:'',message:''}
    }
  }
}
</script>

<style scoped>
.contact {
  padding: 48px 0;
  background: #fff;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  max-width: 700px;
  margin: 0 auto;
}
.contact-title {
  color: #111;
  font-size: 32px;
  font-weight: 700;
  margin-bottom: 32px;
  text-align: left;
}
.contact-form-grid {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 24px;
}
.form-row {
  display: flex;
  gap: 24px;
}
.form-group {
  flex: 1;
  display: flex;
  flex-direction: column;
}
label {
  font-size: 15px;
  font-weight: 500;
  margin-bottom: 8px;
  color: #222;
}
input, textarea {
  width: 100%;
  padding: 10px 12px;
  border-radius: 6px;
  border: 1px solid #bbb;
  font-size: 16px;
  background: #faf9f6;
  margin-bottom: 0;
}
input:focus, textarea:focus {
  outline: 2px solid #ff000;
  border-color: #ff000;
}
.submit-btn {
  background: #ff0000;
  color: #fff;
  font-weight: 700;
  border: none;
  border-radius: 6px;
  padding: 12px 32px;
  font-size: 18px;
  margin-top: 12px;
  cursor: pointer;
  transition: background 0.2s;
}
.submit-btn:hover {
  background: #a48c5e;
}
.sent {
  margin-top: 18px;
  color: green;
  font-size: 16px;
}
@media (max-width: 700px) {
  .contact {
    max-width: 100%;
    padding: 24px 8px;
  }
  .form-row {
    flex-direction: column;
    gap: 12px;
  }
  @media (max-width:400px){
    .contact-title{font-size:22px;margin-bottom:18px;}
    .contact-form-grid{gap:12px;}
    .form-group label{font-size:13px;margin-bottom:4px;}
    input, textarea{font-size:14px;padding:8px 8px;}
    .submit-btn{font-size:15px;padding:10px 0;}
  }
}
</style>
