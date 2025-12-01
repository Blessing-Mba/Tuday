<template>
  <section id="services" class="services">
    <div class="services-inner">

      <div class="services-content">
        <div class="services-image">
        </div>
        <div class="service-category">
        <h3>Our Services</h3>
          <div class="service-list">
            <div class="service-item">
              <div class="service-details">
                <div class="service-name">Hair cut only</div>
                <div class="service-dotted"></div>
                <div class="service-price">GHC 200</div>
              </div>
            </div>
            <div class="service-item">
            
              <div class="service-details">
                <div class="service-name">Shape up only</div>
                <div class="service-dotted"></div>
                <div class="service-price">GHC 150</div>
              </div>
            </div>
            <div class="service-item">
              <div class="service-details">
                <div class="service-name">Hair cut and shave</div>
                <div class="service-dotted"></div>
                <div class="service-price">GHC 250</div>
              </div>
            </div>
            <div class="service-item">
              <div class="service-details">
                <div class="service-name">Hair wash only</div>
                <div class="service-dotted"></div>
                <div class="service-price">GHC 100</div>
              </div>
            </div>
            <div class="service-item premium">
              <div class="service-details">
                <div class="service-name">Premium service haircut</div>
                <div class="service-dotted"></div>
                <div class="service-price">GHC 300</div>
              </div>
              <div class="service-description">Includes all services + hair washing</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default { name: 'ServicesSection' }
</script>

<style scoped>
.services {
  padding: 120px 0;
  background: #fff;
}

.services-inner {
  margin: 0 auto;
  padding: 0 20px;
}

.services-content {
  display: flex;
  align-items: flex-start;
  gap: 2rem;
}

.services-image {
  width: 100%;
  display: flex;
  height: 600px;
 
  background-image: url('@/assets/tudays  _80.jpg');
  background-size: cover;

  box-shadow: 0 4px 24px rgba(0,0,0,0.12);
  min-height: 350px;
}
.services-image img {
  width: 100%;
  height: auto;
  
  box-shadow: 0 4px 24px rgba(0,0,0,0.12);
  object-fit: cover;
}

.service-category {
  flex: 1;
  margin-bottom: 60px;
}

h2 {
  font-size: 45px;
  text-align: center;
  color: rgb(36, 36, 36);
  margin-bottom: 60px;
  font-family: 'League Spartan', sans-serif;
  font-weight: 400;
}

h3 {
  font-size: 28px;
  color: rgb(36, 36, 36);
  margin-bottom: 40px;
  text-align: center;
  font-family: 'League Spartan', sans-serif;
  font-weight: 400;
}

.service-list {
  max-width: 600px;
  margin: 0 auto;
}

.service-item {
  margin-bottom: 24px;
  overflow: hidden;
}
.service-details {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  width: 100%;
  opacity: 0;
  transform: translateX(-40px);
  animation: slideInLeft 0.7s cubic-bezier(0.77,0,0.175,1) forwards;
}
.service-item:nth-child(1) .service-details { animation-delay: 0.1s; }
.service-item:nth-child(2) .service-details { animation-delay: 0.2s; }
.service-item:nth-child(3) .service-details { animation-delay: 0.3s; }
.service-item:nth-child(4) .service-details { animation-delay: 0.4s; }
.service-item:nth-child(5) .service-details { animation-delay: 0.5s; }
@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-40px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}
.service-name {
  font-size: 20px;
  color: rgb(36, 36, 36);
  white-space: nowrap;
  font-family: 'League Spartan Light', 'League Spartan', sans-serif;
  font-weight: 300;
}

.service-dotted {
  flex: 1;
  border-bottom: 2px dotted rgba(36, 36, 36, 0.2);
  margin: 0 15px;
}

.service-price {
  font-size: 20px;
  color: rgb(36, 36, 36);
  white-space: nowrap;
  font-family: 'League Spartan Light', 'League Spartan', sans-serif;
  font-weight: 300;
}

.service-description {
  font-size: 16px;
  color: rgba(36, 36, 36, 0.7);
  margin-top: 8px;
  font-style: italic;
  padding-left: 20px;
}

.premium .service-name,
.premium .service-price {
  font-weight: 400;
}

@media (max-width: 900px) {
  .services-content {
    flex-direction: column;
    align-items: center;
  }
  .services-image img {
    width: 100%;
    max-width: 320px;
    margin-bottom: 2rem;
  }
}

@media (max-width: 768px) {
  .services {
    padding: 80px 0;
  }
  h2 {
    font-size: 36px;
    margin-bottom: 40px;
  }
  h3 {
    font-size: 24px;
    margin-bottom: 30px;
  }
  .service-name,
  .service-price {
    font-size: 18px;
  }
  .service-description {
    font-size: 14px;
  }
}
@media (max-width:500px){
  .services-inner{padding:0 4px;}
  .services-content{gap:1rem;}
  .services-image{height:180px;min-height:120px;}
  .service-list{max-width:100%;}
  h2{font-size:24px;margin-bottom:24px;}
  h3{font-size:18px;margin-bottom:18px;}
  .service-name,.service-price{font-size:15px;}
  .service-description{font-size:12px;padding-left:8px;}
}
</style>
