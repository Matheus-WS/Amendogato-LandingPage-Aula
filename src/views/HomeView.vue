/* eslint-disable */
<template>
  <main>
    <HeroSection />
    <section class="products-page">
      <div class="container">
        <h2>NOSSOS PRODUTOS</h2>
        <div class="products-grid">
          <ProductCard 
            v-for="product in allProducts"
            :key="product.id"
            :item="product"
            :imageUrl="getImageUrl(product.id)"
          />
        </div>
      </div>
    </section>
    <section class="about-section">
      <div class="container">
        <h2>SOBRE NÓS</h2>
        <div class="about-content">
          <div class="about-text">
            <p>Na AmendoGato Doceria, transformamos amendoins em experiências gastronômicas únicas. Nossos doces são produzidos artesanalmente com ingredientes selecionados e muito cuidado.</p>
            <p>Desde 2010, levamos sabor e qualidade para os momentos mais especiais da vida.</p>
          </div>
          <div class="about-image">
            <img src="https://thumbs.dreamstime.com/b/doces-com-amendoim-pe-de-moleque-em-brasil-e-chikki-na-%C3%ADndia-115832291.jpg" alt="Sobre a AmendoGato Doceria">
          </div>
        </div>
      </div>
    </section>
  </main>
</template>

<script>
import ProductCard from '@/components/ProductCard.vue'
import { computed } from 'vue'
import { useStore } from 'vuex'

export default {
  name: 'HomeView',
  components: {
    ProductCard
  },
  setup() {
    const store = useStore()
    const allProducts = computed(() => store.getters.allProducts)
    const getImageUrl = (id) => {
     
      const images = {
        1: 'https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=400&q=80',
        2: 'https://images.unsplash.com/photo-1519864600265-abb23847ef2c?auto=format&fit=crop&w=400&q=80',
        3: 'https://images.unsplash.com/photo-1502741338009-cac2772e18bc?auto=format&fit=crop&w=400&q=80',
        4: 'https://images.unsplash.com/photo-1464306076886-debca5e8a6b0?auto=format&fit=crop&w=400&q=80',
        5: 'https://images.unsplash.com/photo-1505250469679-203ad9ced0cb?auto=format&fit=crop&w=400&q=80',
        6: 'https://images.unsplash.com/photo-1519864600265-abb23847ef2c?auto=format&fit=crop&w=400&q=80'
      }
      return images[id] || 'https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=400&q=80';
    }
    return {
      allProducts,
      getImageUrl
    }
  }
}
</script>

<style scoped>

.products-page {
  padding: 5rem 0;
  background-color: white;
}

.products-page h2 {
  text-align: center;
  margin-bottom: 3rem;
  font-size: 2.5rem;
  color: var(--primary);
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 2rem;
}


.about-section {
  padding: 6rem 0 6rem 0;
  background-color: var(--light);
  margin-left: 2rem;
  margin-right: 2rem;
  border-radius: 16px;
}

.about-section h2 {
  text-align: center;
  margin-bottom: 3rem;
  font-size: 2.5rem;
  color: var(--primary);
}


.about-content {
  display: flex;
  align-items: center;
  gap: 5rem;
  margin-top: 2rem;
  margin-bottom: 2rem;
}


.about-text {
  flex: 1;
  font-size: 1.15rem;
  line-height: 1.7;
  margin-right: 2rem;
}


.about-text p {
  margin-bottom: 2rem;
}


.about-image {
  flex: 1;
  margin-left: 2rem;
}

.about-image img {
  width: 100%;
  border-radius: 8px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

@media (max-width: 768px) {
  .featured-products,
  .about-section {
    padding: 3rem 0;
  }
  
  .about-content {
    flex-direction: column;
  }
  
  .about-text {
    order: 2;
  }
  
  .about-image {
    order: 1;
    margin-bottom: 2rem;
  }
}
</style>