<template>
  <div class="cart-item">
    <h2>{{ item.name }}</h2>
    <p class="description">{{ item.description }}</p>
    
    <div class="item-details">
      <div class="quantity-control">
        <button @click="decreaseQuantity">-</button>
        <span>{{ item.quantity }}</span>
        <button @click="increaseQuantity">+</button>
      </div>
      <div class="prices">
        <span>R$ {{ (item.price * item.quantity).toFixed(2) }}</span>
        <span>TAXA: R$ {{ (item.tax * item.quantity).toFixed(2) }}</span>
        <button @click="removeItem" class="remove-btn">Remover</button>
      </div>
    </div>
  </div>
</template>

<script>
import { useStore } from 'vuex'

export default {
  name: 'CartItem',
  props: {
    item: {
      type: Object,
      required: true
    }
  },
  setup(props) {
    const store = useStore()
    
    const increaseQuantity = () => {
      store.dispatch('updateQuantity', {
        productId: props.item.id,
        quantity: props.item.quantity + 1
      })
    }
    
    const decreaseQuantity = () => {
      if (props.item.quantity > 1) {
        store.dispatch('updateQuantity', {
          productId: props.item.id,
          quantity: props.item.quantity - 1
        })
      }
    }
    
    const removeItem = () => {
      store.dispatch('removeFromCart', props.item.id)
    }
    
    return {
      increaseQuantity,
      decreaseQuantity,
      removeItem
    }
  }
}
</script>

<style scoped>
.cart-item {
  margin-bottom: 2rem;
  padding: 1.5rem;
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

h2 {
  color: var(--primary);
  margin-top: 0;
  font-size: 1.3rem;
}

.description {
  color: #666;
  font-size: 0.9rem;
  margin: 0.5rem 0 1rem;
  line-height: 1.4;
}

.item-details {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.9rem;
  color: #555;
}

.quantity-control {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.quantity-control button {
  width: 30px;
  height: 30px;
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.prices {
  text-align: right;
}

.prices span {
  display: block;
  margin-bottom: 0.2rem;
}

.remove-btn {
  background-color: #dc3545;
  font-size: 0.8rem;
  padding: 0.3rem 0.6rem;
  margin-top: 0.5rem;
}

.remove-btn:hover {
  background-color: #c82333;
}

@media (max-width: 768px) {
  .item-details {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }
  
  .prices {
    text-align: left;
    width: 100%;
  }
}
</style>