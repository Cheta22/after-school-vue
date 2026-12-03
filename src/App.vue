
<script setup>
import { ref, computed, onMounted } from 'vue'

const sortBy = ref('subject')
const sortOrder = ref('ascending')
const cart = ref([])
const showCart = ref(false)
const customerName = ref('')
const customerPhone = ref('')
const orderSubmitted = ref(false)
const lastCustomerName = ref('')



const cartTotal = computed(() => {
  return cart.value.reduce((total, lesson) => {
    return total + lesson.price
  }, 0)
})

const isNameValid = computed(() => {
  return /^[A-Za-z ]+$/.test(customerName.value.trim())
})

const isPhoneValid = computed(() => {
  return /^[0-9]+$/.test(customerPhone.value)
})

const lessons = ref([])
const teachers = ref([])
const selectedTeacherId = ref('')

const searchQuery = ref('')

async function fetchLessons() {
  try {
    const response = await fetch('https://after-school-backend-94r9.onrender.com/lessons')

    if (!response.ok) {
      throw new Error('Failed to fetch lessons')
    }

    lessons.value = await response.json()
  } catch (error) {
    console.error('Error fetching lessons:', error)
  }
}


async function fetchTeachers() {
  try {
    const response = await fetch('https://after-school-backend-94r9.onrender.com/teachers')

    if (!response.ok) {
      throw new Error('Failed to fetch teachers')
    }

    teachers.value = await response.json()
    alert(JSON.stringify(teachers.value))

  } catch (error) {
    console.error('Error fetching teachers:', error)
  }
}



onMounted(() => {
  fetchLessons()
  fetchTeachers()
})

async function searchLessons() {
  try {
    if (!searchQuery.value.trim()) {
      await fetchLessons()
      return
    }

    const response = await fetch(
      `https://after-school-backend-94r9.onrender.com/search?q=${encodeURIComponent(searchQuery.value)}`
    )

    if (!response.ok) {
      throw new Error('Search failed')
    }

    lessons.value = await response.json()

  } catch (error) {
    console.error('Error searching lessons:', error)
  }
}

const sortedLessons = computed(() => {
  let filteredLessons = [...lessons.value]

  if (selectedTeacherId.value !== '') {
    filteredLessons = filteredLessons.filter(
      lesson => lesson.teacherId === Number(selectedTeacherId.value)
    )
  }


  return filteredLessons.sort((a, b) => {
    let result

    if (sortBy.value === 'subject' || sortBy.value === 'location') {
      result = a[sortBy.value].localeCompare(b[sortBy.value])
    } else {
      result = a[sortBy.value] - b[sortBy.value]
    }

    return sortOrder.value === 'ascending' ? result : -result
  })
})

function addToCart(lesson){
 if (orderSubmitted.value) return

  if(lesson.spaces > 0){
    cart.value.push(lesson)
    lesson.spaces--
  }
}


function removeFromCart(index) {
  if (orderSubmitted.value) return

  const lesson = cart.value[index]
  lesson.spaces++
  cart.value.splice(index, 1)
}

async function checkout() {
  try {
    if (cart.value.length === 0 || orderSubmitted.value) return
    const order = {
      customerName: customerName.value,
      customerPhone: customerPhone.value,
      lessons: cart.value.map(lesson => ({
        id: lesson.id,
        subject: lesson.subject,
        price: lesson.price
      })),
      total: cartTotal.value
    }

    const response = await fetch('https://after-school-backend-94r9.onrender.com/orders', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(order)
    })

    if (!response.ok) {
      throw new Error('Failed to submit order')
    }

    const uniqueLessons = [...new Set(cart.value.map(lesson => lesson.id))]

    for (const id of uniqueLessons) {
  const lesson = lessons.value.find(item => item.id === id)

  const updateResponse = await fetch(`https://after-school-backend-94r9.onrender.com/lessons/${id}`, {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      attribute: 'spaces',
      value: lesson.spaces
    })
  })

  if (!updateResponse.ok) {
    throw new Error('Failed to update lesson spaces')
  }
}
lastCustomerName.value = customerName.value

function startNewOrder() {
  orderSubmitted.value = false
  lastCustomerName.value = ''
}

cart.value = []
customerName.value = ''
customerPhone.value = ''
orderSubmitted.value = true

  } catch (error) {
    console.error('Error submitting order:', error)
    alert('Something went wrong. Please try again.')
  }
}



</script>

<template>

  <div class="app-container">

    
    
<nav class="navbar">
  <div class="logo" @click="showCart = false">
    LearnSpace <span></span>
  </div>

  <div class="nav-links">
    <button
      class="nav-link"
      :class="{ active: !showCart }"
      @click="showCart = false">
      Home
    </button>

    <button
      class="nav-link"
      :class="{ active: !showCart }"
      @click="showCart = false">
      Explore Lessons
    </button>

    <button
      class="cart-button"
      :class="{ active: showCart }"
      @click="showCart = true"
      :disabled="cart.length === 0">
      🛒 Cart ({{ cart.length }})
    </button>
  </div>
</nav>


    
    <main v-if="!showCart">

      <section class="hero">
        <p class="eyebrow">LEARN • EXPLORE • GROW</p>
        <h1>Discover something <span>new today!</span></h1>
        <p>Explore exciting after-school lessons and develop skills that last a lifetime.</p>
      </section>

      
      <section class="lessons-section">

        <div class="section-heading">
          <div>
            <h2>Explore our lessons </h2>
            <p>Find the perfect class for you.</p>
          </div>

          <div class="sorting">
            <label for="sort">Sort by:</label>
            <select id="sort" v-model="sortBy">
              <option value="subject">Subject</option>
              <option value="location">Location</option>
              <option value="price">Price</option>
              <option value="spaces">Available spaces</option>
            </select>

            <select id="sortOrder" v-model="sortOrder">
              <option value="ascending">Ascending</option>
              <option value="descending">Descending</option>
            </select>
          </div>
        </div>


<div class="search-container">
  <input
    type="text"
    v-model="searchQuery"
    @input="searchLessons"
    placeholder="Search by subject, location, price..."
  >
</div>

<div class="teacher-filter">
  <label for="teacher">Filter by teacher:</label>

  <select id="teacher" v-model="selectedTeacherId">
    <option value="">All teachers</option>

    <option
      v-for="teacher in teachers"
      :key="teacher.id"
      :value="teacher.id"
    >
      {{ teacher.firstName }} {{ teacher.lastName }}
    </option>
  </select>
</div>

<p v-if="sortedLessons.length === 0" class="no-results">
  No lessons found. Try another search.
</p>
        
        <div class="lesson-grid">
          <div class="lesson-card"
            v-for="lesson in sortedLessons"
            :key="lesson.id">

           <div class="lesson-illustration">
  <img
    :src="`https://after-school-backend-94r9.onrender.com/images/${lesson.subject.toLowerCase().replaceAll(' ', '')}.jpg`"
    :alt="lesson.subject"
  >
</div>

            <div class="lesson-content">
              <h3>{{ lesson.subject }}</h3>
              <p> {{ lesson.location }}</p>

              <div class="lesson-details">
                <strong>Rs {{ lesson.price }}</strong>
                <span>{{ lesson.spaces }} spaces left</span>
              </div>

              <button class="add-button"
                @click="addToCart(lesson)"
                :disabled="lesson.spaces === 0">
                {{ lesson.spaces === 0 ? 'Fully Booked' : 'Add to Cart +' }}
              </button>
            </div>

          </div>
        </div>

      </section>
    </main>

    
    <main v-else class="cart-page">

      <section class="cart-heading">
        <p class="eyebrow">SHOP LESSONS</p>
        <h1>Your Shopping Cart </h1>
        <p>Review your selected lessons before checkout.</p>
      </section>

      <div v-if="orderSubmitted" class="success-message">
      <h2>Thank you, {{ lastCustomerName }}!</h2>
      <p>Your order has been submitted successfully.</p>
      <button @click="startNewOrder">Continue Shopping</button>
      </div>

     <div v-else-if="cart.length === 0" class="empty-cart">
    <h2>Your cart is empty</h2>
    <p>Explore more lessons on the home page</p>
    </div>

      <div v-else class="cart-layout">

        <section class="cart-items">
          <h2>Selected Lessons</h2>

          <div v-for="(lesson, index) in cart"
            :key="index" class="cart-item">

            <div>
              <h3>{{ lesson.subject }}</h3>
              <p> {{ lesson.location }}</p>
              <strong>Rs {{ lesson.price }}</strong>
            </div>

            <button class="remove-button"
              @click="removeFromCart(index)">
              Remove
            </button>

          </div>
        </section>

        <section class="checkout-card">
          <h2>Checkout</h2>

          <div class="total">
            <span>Total amount</span>
            <strong>Rs {{ cartTotal }}</strong>
          </div>

          <label for="customerName">Full Name</label>
          <input
            id="customerName"
            type="text"
            v-model="customerName"
            placeholder="Enter your full name"
          />

          <p v-if="customerName && !isNameValid" class="error-message">
            Please enter a name using letters only.
          </p>

          <label for="customerPhone">Phone Number</label>
          <input
            id="customerPhone"
            type="text"
            v-model="customerPhone"
            placeholder="Enter your phone number"
          />

          <p v-if="customerPhone && !isPhoneValid" class="error-message">
            Please enter digits only for your phone number.
          </p>

          <button class="checkout-button"
            @click="checkout"
            :disabled="cart.length === 0 || !isNameValid || !isPhoneValid">
            Confirm Booking
          </button>

        </section>
      </div>

    </main>

    <footer class="footer">
      <p>LearnSpace © 2026 - Shop for lessons</p>
    </footer>

  </div>


</template>

<style scoped>


.app-container {
  min-height: 100vh;
  background: #f7faf5;
  color: #263d32;
  font-family: 'Trebuchet MS', Arial, sans-serif;
}

* {
  box-sizing: border-box;
}


.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 8%;
  background: white;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.05);
}

.logo {
  font-size: 25px;
  font-weight: bold;
  color: #276749;
  cursor: pointer;
}

.logo span {
  color: #f4b942;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 25px;
}

.nav-link {
  background: transparent;
  border: none;
  color: #62766a;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
  padding: 10px 0;
}

.nav-link:hover,
.nav-link.active {
  color: #276749;
}

.cart-button {
  background: #276749;
  color: white;
  border: none;
  padding: 12px 22px;
  border-radius: 25px;
  cursor: pointer;
  font-weight: bold;
}

.cart-button.active {
  background: #32845b;
}

.cart-button:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}



.hero {
  margin: 35px 8%;
  padding: 55px 45px;
  border-radius: 22px;
  background: #dff1e5;
}

.eyebrow {
  color: #38845e;
  font-size: 12px;
  font-weight: bold;
  letter-spacing: 2px;
}

.hero h1,
.cart-heading h1 {
  font-size: 38px;
  margin: 15px 0;
}

.hero h1 span {
  color: #278456;
}

.hero p:last-child,
.cart-heading > p:last-child {
  color: #62766a;
  line-height: 1.7;
}


.lessons-section {
  margin: 50px 8%;
}

.section-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  flex-wrap: wrap;
  margin-bottom: 30px;
}

.section-heading h2 {
  margin-bottom: 5px;
}

.section-heading p {
  color: #75847b;
  margin-top: 5px;
}

.sorting {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.sorting label {
  font-weight: bold;
}

.sorting select {
  padding: 10px;
  border: 1px solid #d5e2d8;
  border-radius: 8px;
  background: white;
  color: #263d32;
}


.lesson-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 25px;
}

.lesson-card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
  transition: transform 0.2s, box-shadow 0.2s;
}

.lesson-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 22px rgba(0, 0, 0, 0.09);
}

.lesson-illustration {
  height: 160px;
  overflow: hidden;
  background: #e3f3e8;
}

.lesson-illustration img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.lesson-card:nth-child(4n + 2) .lesson-illustration {
  background: #fff0d6;
}

.lesson-card:nth-child(4n + 3) .lesson-illustration {
  background: #e2edff;
}

.lesson-card:nth-child(4n + 4) .lesson-illustration {
  background: #f8e5ed;
}

.lesson-content {
  padding: 20px;
}

.lesson-content h3 {
  margin-top: 0;
  font-size: 20px;
}

.lesson-content p {
  color: #75847b;
  font-size: 14px;
}

.lesson-details {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 20px 0;
  gap: 8px;
}

.lesson-details strong {
  color: #276749;
  font-size: 19px;
}

.lesson-details span {
  font-size: 12px;
  color: #75847b;
}


.add-button,
.checkout-button {
  width: 100%;
  background: #32845b;
  color: white;
  border: none;
  padding: 13px;
  border-radius: 9px;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
}

.add-button:hover,
.checkout-button:hover {
  background: #246b47;
}

.add-button:disabled,
.checkout-button:disabled {
  background: #aab9af;
  cursor: not-allowed;
}


.cart-page {
  margin: 45px 8%;
}

.cart-heading {
  margin-bottom: 35px;
}

.cart-layout {
  display: grid;
  grid-template-columns: 1.4fr 1fr;
  gap: 30px;
  align-items: start;
}

.cart-items,
.checkout-card,
.empty-cart {
  background: white;
  padding: 25px;
  border-radius: 16px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
}

.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  padding: 18px 0;
  border-bottom: 1px solid #edf1ed;
}

.cart-item p {
  color: #75847b;
  font-size: 14px;
}

.remove-button {
  background: #fff0ed;
  color: #c45145;
  border: none;
  border-radius: 8px;
  padding: 9px 13px;
  cursor: pointer;
}

.checkout-card {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.checkout-card label {
  font-weight: bold;
  font-size: 14px;
}

.checkout-card input {
  padding: 13px;
  border: 1px solid #d5e2d8;
  border-radius: 8px;
  outline: none;
}

.checkout-card input:focus {
  border-color: #32845b;
}

.total {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 0;
  margin-bottom: 10px;
  border-bottom: 1px solid #edf1ed;
}

.total strong {
  color: #276749;
  font-size: 23px;
}

.error-message {
  color: #c45145;
  font-size: 12px;
  margin: 0;
}

.success-message {
  color: #276749;
  background: #e3f3e8;
  padding: 13px;
  border-radius: 8px;
  font-size: 14px;
}


.footer {
  text-align: center;
  padding: 25px;
  color: #75847b;
  font-size: 13px;
}


@media (max-width: 700px) {
  .navbar {
    padding: 18px 5%;
  }

  .hero {
    margin: 25px 5%;
    padding: 35px 25px;
  }

  .hero h1,
  .cart-heading h1 {
    font-size: 29px;
  }

  .lessons-section,
  .cart-page {
    margin: 35px 5%;
  }

  .cart-layout {
    grid-template-columns: 1fr;
  }

  .sorting {
    width: 100%;
  }

  .sorting select {
    flex: 1;
    min-width: 0;
  }

  .nav-links {
  gap: 10px;
}

.nav-link {
  font-size: 12px;
}

.logo {
  font-size: 20px;
}

.cart-button {
  padding: 10px 13px;
  font-size: 12px;
}
}


</style>
