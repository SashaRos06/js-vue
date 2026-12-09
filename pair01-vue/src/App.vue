<script setup>
import { ref } from 'vue';
let quantity = ref(1);
let price = 2499;

function increase(){
  quantity.value++;
}
function decrease(){
  if (quantity.value > 1){
    quantity.value--;
  }
}
function resetCount(){
  quantity.value = 1;
}
</script>

<template>
<main class="shop">
  <h1>Vue shop</h1>
  <article class="product-card">
    <img src="./assets/1.jpg" class="product-image" alt="Навушники">
    <h2>Бездротові навушники</h2>
    <p class="description">Bluetooth 5.3, до 40 годин роботи</p>
    <p class="price">2499 грн.</p>
    <div class="quantity">
      <span>Кількість</span>
      <button type="button" @click = 'decrease'>-</button>
      <span class="number">{{ quantity }}</span>
      <button type="button" @click = 'increase'>+</button>
    </div>
    <p class="totalCost">Загальна вартість: {{ price*quantity }} грн.</p>
    <button type="button" class="reset" @click = 'resetCount'>Скинути кількість</button>
  </article>
</main>

</template>

<style scoped>
*{
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  text-decoration: none;
  list-style: none;
}
body{
  background-color: #f5f5f5;
  color: #0e1923;
}
.shop{
  max-width: 420px;
  margin: 40px 0;
  padding: 0 20px;
}
h1{
  text-align: center;
  color: #133a5e;
}
.product-card{
  padding: 20px;
  background-color: #edf0f4;
  border-radius: 8px;
  box-shadow: 0 4px 24px #00000015;
}
h2{
  font-size: 12px;
  margin: 20px 0 12px 0;
}
.description{
  color: #243340;
}
.price{
  font-size: 24px;
  font-weight: bold;
}
.quantity{
  display: flex;
  align-items: center;
  gap: 8px;
}
.quantity span:first-child{
  margin-right: auto;
}
button{
  border: 0;
  border-radius: 8px;
  padding: 8px 12px;
  background-color: #a0c8ec;
  color: #fff;
  font-size: 16px;
  cursor: pointer;
}
button:hover{
  background: #7aa7cf;
}
.number{
  min-width: 24px;
  text-align: center;
  font-weight: bold;
}
.totalCost{
  margin-top: 20px;
  padding: 16px 0 8px 0;
  border-top: 1px solid #e0e3ef;
  font-weight: bolder;
  color: #2b4257;
}
.reset{
  width: 100%;
  background: #6e6b68;
}
.product-image{
  width: 100%;
  height: 220px;
  object-fit: contain;
  border-radius: 15px;
}
</style>
