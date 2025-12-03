<template>
  <div class="app">
    <h1>🍳 Cooking Masterclass</h1>
    
    <div class="container">

      <div class="products">
        <h2>Classes</h2>
        <div class="product-list">
          <div 
            v-for="product in products" 
            :key="product.id"
            class="product-card"
            :class="{ 'sold-out': product.stock === 0 }"
          >
            <h3>{{ product.title }}</h3>
            <p>{{ product.description }}</p>
            <div class="product-footer">
              <span class="price">${{ product.price }}</span>
              <button 
                @click="addToCart(product)"
                :disabled="product.stock === 0"
                class="btn"
              >
                {{ product.stock === 0 ? 'Sold Out' : 'Add to Cart' }}
              </button>
            </div>
          </div>
        </div>
      </div>

      <div class="cart">
        <h2>🛒 Your Cart</h2>
        
        <div v-if="cart.length === 0" class="empty">Cart is empty</div>
        
        <div v-else>
          <div v-for="item in cart" :key="item.id" class="cart-item">
            <div class="item-info">
              <h4>{{ item.title }}</h4>
              <p>${{ item.price }}</p>
            </div>
            <div class="item-controls">
              <button @click="updateQuantity(item, -1)" class="btn-sm">-</button>
              <span>{{ item.quantity }}</span>
              <button @click="updateQuantity(item, 1)" class="btn-sm">+</button>
              <button @click="removeFromCart(item)" class="btn-remove">×</button>
            </div>
          </div>

          <div class="discount">
            <input v-model="discountCode" placeholder="Discount code">
            <button @click="applyDiscount" class="btn">Apply</button>
          </div>

          <div class="totals">
            <div class="row">
              <span>Subtotal:</span>
              <span>${{ subtotal.toFixed(2) }}</span>
            </div>
            <div class="row">
              <span>Tax (10%):</span>
              <span>${{ tax.toFixed(2) }}</span>
            </div>
            <div v-if="discountApplied" class="row discount-row">
              <span>Discount:</span>
              <span>-${{ discountAmount.toFixed(2) }}</span>
            </div>
            <div class="row total">
              <span>Total:</span>
              <span>${{ total.toFixed(2) }}</span>
            </div>
            <button @click="clearCart" class="btn-clear">Clear Cart</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      discountCode: '',
      discountApplied: false,
      products: [
        { id: 1, title: 'Artisan Bread', description: 'Sourdough techniques', price: 89.99, stock: 10 },
        { id: 2, title: 'French Pastry', description: 'Croissants & macarons', price: 129.99, stock: 5 },
        { id: 3, title: 'Asian Street Food', description: 'Authentic flavors', price: 79.99, stock: 15 },
        { id: 4, title: 'Italian Pasta', description: 'Handmade pasta', price: 99.99, stock: 0 },
        { id: 5, title: 'Vegan Gourmet', description: 'Plant-based cuisine', price: 94.99, stock: 8 },
      ],
      cart: []
    }
  },
  computed: {
    subtotal() {
      return this.cart.reduce((sum, item) => sum + (item.price * item.quantity), 0)
    },
    tax() {
      return this.subtotal * 0.10
    },
    discountAmount() {
      return this.discountApplied ? this.subtotal * 0.10 : 0
    },
    total() {
      return this.subtotal + this.tax - this.discountAmount
    }
  },
  methods: {
    addToCart(product) {
      if (product.stock === 0) return
      
      const existing = this.cart.find(item => item.id === product.id)
      if (existing) {
        existing.quantity++
      } else {
        this.cart.push({ ...product, quantity: 1 })
      }
    },
    updateQuantity(item, change) {
      const newQty = item.quantity + change
      if (newQty < 1) {
        this.removeFromCart(item)
      } else {
        item.quantity = newQty
      }
    },
    removeFromCart(item) {
      this.cart = this.cart.filter(cartItem => cartItem.id !== item.id)
    },
    clearCart() {
      this.cart = []
    },
    applyDiscount() {
      if (this.discountCode.toUpperCase() === 'SAVE10') {
        this.discountApplied = true
        this.discountCode = ''
      }
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: system-ui, sans-serif;
  background: linear-gradient(135deg, #0f0c29 0%, #302b63 100%);
  color: #fff;
  min-height: 100vh;
}

.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

h1 {
  text-align: center;
  margin-bottom: 2rem;
  color: #b8b3ff;
  font-size: 2.5rem;
}

.container {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 2rem;
}

@media (max-width: 768px) {
  .container {
    grid-template-columns: 1fr;
  }
}

.products h2, .cart h2 {
  margin-bottom: 1rem;
  color: #b8b3ff;
}

.product-list {
  display: grid;
  gap: 1rem;
}

.product-card {
  background: rgba(40, 35, 80, 0.8);
  padding: 1.5rem;
  border-radius: 10px;
  border: 1px solid #4a3f8a;
}

.product-card.sold-out {
  opacity: 0.5;
}

.product-card h3 {
  margin-bottom: 0.5rem;
}

.product-card p {
  color: #b8b3ff;
  margin-bottom: 1rem;
  font-size: 0.9rem;
}

.product-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.price {
  font-size: 1.2rem;
  font-weight: bold;
  color: #9d4edd;
}

.btn {
  background: #9d4edd;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 5px;
  cursor: pointer;
}

.btn:disabled {
  background: #666;
  cursor: not-allowed;
}

.cart {
  background: rgba(30, 25, 60, 0.9);
  padding: 1.5rem;
  border-radius: 10px;
  border: 1px solid #44368a;
}

.empty {
  text-align: center;
  padding: 2rem;
  color: #888;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 0;
  border-bottom: 1px solid #44368a;
}

.item-info h4 {
  margin-bottom: 0.25rem;
}

.item-controls {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.btn-sm {
  background: #44368a;
  color: white;
  border: none;
  width: 25px;
  height: 25px;
  border-radius: 50%;
  cursor: pointer;
}

.btn-remove {
  background: #ff4757;
  color: white;
  border: none;
  width: 25px;
  height: 25px;
  border-radius: 50%;
  cursor: pointer;
  margin-left: 0.5rem;
}

.discount {
  margin: 1rem 0;
  display: flex;
  gap: 0.5rem;
}

.discount input {
  flex: 1;
  padding: 0.5rem;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid #4a3f8a;
  border-radius: 5px;
  color: white;
}

.totals {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 2px solid #44368a;
}

.row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
}

.row.total {
  font-size: 1.2rem;
  font-weight: bold;
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #9d4edd;
}

.discount-row {
  color: #4cd964;
}

.btn-clear {
  width: 100%;
  background: #ff4757;
  color: white;
  border: none;
  padding: 0.75rem;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 1rem;
}
</style>