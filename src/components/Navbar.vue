<template>
  <nav class="navbar">
    <div class="logo">
      <router-link to="/">
        <img src="@/assets/images/logo-img.png" alt="Logo" class="logo-img" />
        
      </router-link>
    </div>
    <div class="nav-links">
      <router-link to="/">INÍCIO</router-link>
      <router-link to="/products">PRODUTOS</router-link>
      <router-link to="/cart" class="cart-link">
        CARRINHO ({{ cartItemCount }})
      </router-link>
    </div>
  </nav>
</template>

<script>
import { computed } from 'vue'
import { useStore } from 'vuex'

export default {
  name: 'AppNavbar',
  setup() {
    const store = useStore()
    const cartItemCount = computed(() => store.getters.cartItemCount)
    
    return {
      cartItemCount
    }
  }
}
</script>

<style scoped>
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 5%;
  background-color: #7B1C16;
  color: var(--light);
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.logo {
  display: flex;
  align-items: center;
}
.logo-img {
  height: 80px;
  width: 80px;
  margin-right: 0.7rem;
  object-fit: cover;
}
.logo-text {
  font-size: 1.8rem;
  font-weight: bold;
  color: var(--secondary);
  font-family: 'Playfair Display', serif;
}

.nav-links {
  display: flex;
  gap: 2rem;
}

.nav-links a {
  color: var(--light);
  font-weight: 500;
  padding: 0.5rem 0;
  position: relative;
}

.nav-links a:after {
  content: '';
  position: absolute;
  width: 0;
  height: 2px;
  bottom: 0;
  left: 0;
  background-color: var(--secondary);
  transition: width 0.3s;
}

.nav-links a:hover:after {
  width: 100%;
}

.cart-link {
  background-color: var(--primary);
  padding: 0.5rem 1rem !important;
  border-radius: 20px;
}

.cart-link:hover {
  background-color: var(--accent);
}
</style>