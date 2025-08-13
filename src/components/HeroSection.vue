<template>
  <section class="hero">
    <div class="hero-content">
      <h1>AMENDOGATO</h1>
      <p>Sabores artesanais que encantam os paladares mais exigentes</p>
      <router-link to="/products" class="cta-button">CONHEÇA NOSSOS PRODUTOS</router-link>
    </div>
  </section>
</template>

<script>
export default {
  name: 'HeroSection'
}
</script>

<style scoped>
.hero {
  background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), 
              url('https://thumbs.dreamstime.com/b/doces-com-amendoim-pe-de-moleque-em-brasil-e-chikki-na-%C3%ADndia-115832291.jpg');
  background-size: cover;
  background-position: center;
  height: 80vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: var(--light);
}

.hero-content {
  max-width: 800px;
  padding: 0 2rem;
}

.hero h1 {
  font-size: 3.5rem;
  margin-bottom: 1rem;
  color: var(--secondary);
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
}

.hero p {
  font-size: 1.5rem;
  margin-bottom: 2rem;
  color: var(--light);
}

.cta-button {
  background-color: var(--secondary);
  color: var(--dark);
  padding: 1rem 2rem;
  font-size: 1.2rem;
  border-radius: 4px;
  transition: all 0.3s;
  display: inline-block;
}

.cta-button:hover {
  background-color: var(--accent);
  transform: translateY(-3px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
}

@media (max-width: 768px) {
  .hero h1 {
    font-size: 2.5rem;
  }
  
  .hero p {
    font-size: 1.2rem;
  margin-bottom: 1.5rem;
  }
  
  .cta-button {
    padding: 0.8rem 1.5rem;
    font-size: 1rem;
  margin-bottom: 1rem;
  }
}
</style>