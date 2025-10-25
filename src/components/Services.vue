<template>
  <section id="services" class="services">
    <div class="services-inner">
      <h2>Our Services</h2>
      <div class="service-category">
    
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
  max-width: 800px;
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

.service-category {
  margin-bottom: 60px;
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
}

.service-details {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  width: 100%;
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
</style>
