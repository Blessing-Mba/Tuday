<template>
  <section id="location" class="address-section">
    <div class="address-container">
      
      <div class="address-content">
        <div class="address-info">
          <h3 class="address-sub">Find Us At</h3>
          <p class="address">
            95 Orphan Cres,<br>
            Accra, Ghana
          </p>
          <div class="contact-hours">
            <p class="phone">+233 20 000 0000</p>
            <div class="hours">
              <p>Monday - Saturday</p>
              <p>9:00 AM - 8:00 PM</p>
            </div>
          </div>
        </div>
        <div class="map-container">
          <iframe 
            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3970.9734830746347!2d-0.1844847!3d5.5787464!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0xfdf9b79b56d4e1d%3A0x7e1c8487747d6c03!2s95%20Orphan%20Cres%2C%20Accra!5e0!3m2!1sen!2sgh!4v1635152634693!5m2!1sen!2sgh"
            width="100%"
            height="450"
            style="border:0;"
            allowfullscreen=""
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade">
          </iframe>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'AddressMap'
}
</script>

<style scoped>
.address-section {
  padding: 120px 0;
  background: #fff;
}

.address-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

h2 {
  font-size: 45px;
  text-align: center;
  color: rgb(36, 36, 36);
  margin-bottom: 60px;
  font-family: 'League Spartan', sans-serif;
  font-weight: 400;
}

.address-content {
  display: grid;
  grid-template-columns: 300px 1fr;
  gap: 60px;
  align-items: start;
}

.address-info {
  text-align: left;
}

h3 {
  font-size: 24px;
  color: rgb(36, 36, 36);
  margin: 0 0 20px;
  font-family: 'League Spartan', sans-serif;
  font-weight: 400;
}

.address {
  font-family: 'League Spartan Light', 'League Spartan', sans-serif;
  font-size: 20px;
  line-height: 1.6;
  color: rgb(36, 36, 36);
  margin-bottom: 30px;
}

.contact-hours {
  margin-top: 30px;
  font-family: 'League Spartan Light', 'League Spartan', sans-serif;
}

.phone {
  font-size: 18px;
  color: rgb(36, 36, 36);
  margin-bottom: 20px;
}

.hours {
  color: rgb(36, 36, 36);
  font-size: 16px;
  line-height: 1.5;
}

.hours p {
  margin: 5px 0;
}

.map-container {
  width: 100%;
  height: 450px;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
}

@media (max-width: 992px) {
  .address-content {
    grid-template-columns: 250px 1fr;
    gap: 40px;
  }
}

@media (max-width: 768px) {
  .address-section {
    padding: 80px 0;
  }
  
  h2 {
    font-size: 36px;
    margin-bottom: 40px;
  }

  .address-content {
    grid-template-columns: 1fr;
    gap: 30px;
  }
  
  .address-info {
    text-align: center;
  }
  
  .address {
    font-size: 18px;
  }
  
  .map-container {
    height: 350px;
  }
}
@media (max-width:500px){
  .address-section{padding:32px 0;}
  .address-container{padding:0 4px;}
  .address-content{gap:16px;}
  .address-info{padding:0;}
  .address{font-size:15px;}
  .map-container{height:180px;}
  h2{font-size:22px;margin-bottom:18px;}
  h3{font-size:15px;margin-bottom:10px;}
}
.address-title{color:var(--accent);font-size:45px;text-align:center;margin-bottom:32px;font-weight:700;}
.address-sub.gold{color:var(--accent);font-weight:700;}
</style>