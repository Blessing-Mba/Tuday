<template>
  <section id="about" class="about-section">
    <div class="container">
      <div class="about-content">
      
        <div class="about-grid">
          <div class="about-text">
            <p>Tuday is a modern barbering studio redefining grooming with a blend of style, comfort, and precision. Designed for today's ladies and gentlemen, we offer a full range of premium services from classic and contemporary haircuts, shaving, dreadlocking, manicures, pedicures, and rejuvenating spa treatments.</p>
            <p>Every visit is a tailored experience, combining expert craftsmanship with a relaxing atmosphere to help you look sharp, feel confident, and unwind in style.</p>
          </div>
        </div>
        <div class="testimonials">
          <h3 class="testimonials-title">What Our Clients Say</h3>
          <div class="testimonial-list">
            <div class="testimonial">
              <p class="testimonial-text">“This was not just a haircut—it was a transformation. The team at Tuday sculpt masterpieces. I left feeling reborn!”</p>
              <span class="testimonial-author">— Mark M.</span>
            </div>
            <div class="testimonial">
              <p class="testimonial-text">“After a bad experience elsewhere, Tuday gave me the best cut I’ve had in years. Highly recommend!”</p>
              <span class="testimonial-author">— Cody W.</span>
            </div>
            <div class="testimonial">
              <p class="testimonial-text">“Consistent, professional, and always a chill atmosphere. I drive across town just for Tuday’s service.”</p>
              <span class="testimonial-author">— Peter P.</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'AboutSection'
}
</script>

<style scoped>
.about-section {
  padding: 80px 0;
  background: #fff;
  width: 100%;
}

.container {
  width: 100%;
  margin: 0 auto;
  padding: 0;
  text-align: center;
}

h2 {
  font-size: 45px;
  color: rgb(36, 36, 36);
  margin-bottom: 16px;
  text-align: center;
  font-weight: 400;
  line-height: 63px;
  font-style: normal;
}

.lead {
  font-size: 1.25rem;
  color: var(--muted);
  margin-bottom: 48px;
}

.about-grid {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  margin: 0;
  padding: 0;
  margin-top: 4rem;
}

.about-text {
  display: flex;
  flex-direction: column;
  gap: 24px;
  width: 100%;
}

.about-text p {
  color: rgb(36, 36, 36);
  line-height: 38px;
  text-align: center;
  margin: 0;
  width: 100%;
  font-family: 'League Spartan Light', 'League Spartan', sans-serif;
  font-weight: 300;
  font-size: 24px;
}

.highlights {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  margin-top: 24px;
  text-align: center;
}

.highlight {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.highlight strong {
  font-size: 1.5rem;
  color: var(--brand-dark);
}

.highlight span {
  font-size: 0.875rem;
  color: var(--muted);
}

.about-image {
  position: relative;
}

.shop-image {
  width: 100%;
  height: auto;
  border-radius: 12px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.1);
}

@media (max-width: 800px) {
  .about-section {
    padding: 60px 0;
  }
  
  .about-grid {
    grid-template-columns: 1fr;
  }
  
  .about-image {
    order: -1;
  }
  
  h2 {
    font-size: 2rem;
  }
  
  .lead {
    font-size: 1.125rem;
    margin-bottom: 32px;
  }
}
.about-title{color:var(--accent);font-size:45px;text-align:center;margin-bottom:16px;font-weight:700;}
.about-lead{font-size:20px;color:var(--muted);text-align:center;margin-bottom:32px;}
.testimonials{margin-top:48px;}
.testimonials-title{color:var(--brand-dark);font-size:28px;text-align:center;margin-bottom:24px;font-weight:700;}
.testimonial-list{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:24px;}
.testimonial{background:rgba(212,160,23,0.07);border-radius:8px;padding:24px;box-shadow:0 2px 12px rgba(0,0,0,0.06);}
.testimonial-text{font-size:18px;color:var(--brand-dark);margin-bottom:12px;}
.testimonial-author{font-size:16px;color:var(--muted);font-style:italic;}
@media (max-width:500px){
  .about-section{padding:32px 0;}
  .container{padding:0 4px;}
  .about-text p{font-size:16px;line-height:24px;}
  .testimonials-title{font-size:18px;margin-bottom:12px;}
  .testimonial-list{gap:12px;}
  .testimonial-text{font-size:14px;}
  .testimonial-author{font-size:12px;}
}
</style>