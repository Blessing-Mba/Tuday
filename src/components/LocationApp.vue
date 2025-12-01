<template>
  <section class="location-section">
    <div class="location-grid extreme-right">
      
      <div class="location-image"></div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'LocationApp'
}
</script>

<style scoped>
.location-section {
  position: relative;
  width: 100%;
  padding: 0;
  background: #fff;
  display: flex;
  justify-content: center;
  overflow-x: hidden;
}
.location-grid {
  display: flex;
  width: 100%;
  max-width: 100%;
  min-height: 340px;
  box-shadow: 0 2px 16px rgba(0,0,0,0.07);
  border-radius: 16px;
  overflow: hidden;
  background: #faf9f6;
  position: relative;
}
.location-image {
  width: 70vw;
  min-width: 100vw;
  max-width: 70vw;
  min-height: 800px;
  background-image: url('@/assets/tudays  _72.jpg');
  background-size: cover;
  background-position: center right;
  background-repeat: no-repeat !important;
  border-radius: 0;
  margin-right: 0;
}
.location-details {
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 20vw;
  min-width: 240px;
  padding: 48px 32px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: flex-start;
  background: rgba(250,249,246,0.95);
  z-index: 2;
  box-shadow: 0 2px 16px rgba(0,0,0,0.07);
  border-radius: 16px;
}
@media (max-width: 900px) {
  .location-section {
    padding: 24px 0;
    position: static;
  }
  .location-grid {
    flex-direction: column;
    min-height: 0;
    max-width: 100vw;
    box-shadow: none;
    border-radius: 0;
    position: static;
  }
  .location-image {
    width: 100vw;
    min-width: 100vw;
    height: 220px;
    min-height: 0;
    margin-right: 0;
    border-radius: 0;
  }
  .location-details {
    position: static;
    width: 100%;
    min-width: 0;
    padding: 24px 12px;
    align-items: flex-start;
    background: #faf9f6;
    box-shadow: none;
    border-radius: 0;
    transform: none;
    top: auto;
    left: auto;
  }
}
@media (max-width: 600px) {
  .location-section {
    padding: 12px 0;
  }
  .location-details {
    padding: 16px 6px;
  }
  .location-title {
    font-size: 18px;
    margin-bottom: 8px;
  }
  .address, .hours, .phone {
    font-size: 14px;
    margin-bottom: 6px;
  }
}
@media (max-width:400px){
  .location-section{padding:8px 0;}
  .location-details{padding:8px 4px;font-size:13px;}
  .location-image{height:120px;min-height:80px;}
}
</style>