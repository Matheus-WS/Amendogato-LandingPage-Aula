/* eslint-disable */
<template>
  <main>
    <section class="products-page">
      <div class="container">
        <h1>NOSSOS PRODUTOS</h1>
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
  </main>
</template>

<script>
import ProductCard from '@/components/ProductCard.vue'
import { computed } from 'vue'
import { useStore } from 'vuex'

export default {
  name: 'ProductsView',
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
  margin-left: 2rem;
  margin-right: 2rem;
  border-radius: 16px;
}

.products-page h1 {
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

@media (max-width: 768px) {
  .products-page {
    padding: 3rem 0;
  }
}
</style>