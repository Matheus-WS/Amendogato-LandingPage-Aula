/* eslint-disable */
<template>
  <main>
    <div class="cart-container">
      <h1>CARRINHO</h1>
      
      <div v-if="cartItems.length === 0" class="empty-cart">
        <p>Seu carrinho está vazio</p>
        <router-link to="/products" class="cta-button">VER PRODUTOS</router-link>
      </div>
      
      <div v-else>
        <div class="cart-items">
          <CartItem 
            v-for="item in cartItems"
            :key="item.id"
            :item="item"
          />
        </div>
        
        <div class="cart-summary">
          <div class="divider"></div>
          <div class="total">
            <span>TOTAL:</span>
            <span>R$ {{ cartTotal.toFixed(2) }}</span>
          </div>
          <div class="tax">
            <span>TAXA:</span>
            <span>R$ {{ cartTaxTotal.toFixed(2) }}</span>
          </div>
          <div class="divider"></div>
          
          <div class="items-list">
            <div v-for="item in cartItems" :key="'list-'+item.id">
              {{ item.quantity }} UN. {{ item.name }}
            </div>
          </div>
          
          <div class="divider"></div>
          
          <button class="checkout-button">FINALIZAR COMPRA</button>
        </div>
      </div>
    </div>
  </main>
</template>

<script>
import CartItem from '@/components/CartItem.vue'
import { computed } from 'vue'
import { useStore } from 'vuex'

export default {
  name: 'CartView',
  components: {
    CartItem
  },
  setup() {
    const store = useStore()
    
    const cartItems = computed(() => store.getters.cartItems)
    const cartTotal = computed(() => store.getters.cartTotal)
    const cartTaxTotal = computed(() => {
      return store.getters.cartItems.reduce((total, item) => total + (item.tax * item.quantity), 0)
    })
    
    return {
      cartItems,
      cartTotal,
      cartTaxTotal
    }
  }
}
</script>

<style scoped>
.cart-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
}

h1 {
  text-align: center;
  color: var(--primary);
  margin-bottom: 2rem;
  font-size: 2rem;
  text-transform: uppercase;
  letter-spacing: 2px;
}

.empty-cart {
  text-align: center;
  padding: 2rem;
}

.empty-cart p {
  font-size: 1.2rem;
  margin-bottom: 1.5rem;
}

.cta-button {
  background-color: var(--secondary);
  color: var(--dark);
  padding: 0.8rem 1.5rem;
  font-size: 1rem;
  border-radius: 4px;
  transition: all 0.3s;
}

.cta-button:hover {
  background-color: var(--accent);
}

.cart-items {
  margin-bottom: 2rem;
}

.divider {
  height: 1px;
  background-color: #e0e0e0;
  margin: 1rem 0;
}

.total, .tax {
  display: flex;
  justify-content: space-between;
  font-weight: bold;
  margin: 0.5rem 0;
}

.total span:last-child {
  color: var(--primary);
  font-size: 1.2rem;
}

.items-list {
  margin: 1rem 0;
  font-size: 0.9rem;
  color: #555;
}

.checkout-button {
  width: 100%;
  padding: 1rem;
  background-color: var(--primary);
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.3s;
  margin: 1rem 0;
}

.checkout-button:hover {
  background-color: var(--accent);
}

@media (max-width: 768px) {
  .cart-container {
    padding: 1rem;
  }
}
</style>