<!-- Vue.js bileşeninin JavaScript kısmı - burada veri ve fonksiyonları tanımlıyoruz -->
<script setup lang="ts">
// Vue'da reactive veri tanımlama - HTML'de böyle olmaz
import { ref, computed } from 'vue'

// Sayaç değeri - HTML/JS'de manuel güncelleme gerekir, Vue'da otomatik
const count = ref(0)
const message = ref('Vue.js öğreniyorum!')

// Görev listesi için veriler
const newTask = ref('')
const tasks = ref(['Vue öğren', 'Proje yap'])

// v-show ve v-if örneği için
const showBox = ref(false)

// Computed property - değer otomatik hesaplanır, HTML/JS'de fonksiyon çağırmak gerekir
const doubleCount = computed(() => count.value * 2)

// Vue fonksiyonları - HTML'de onclick="function()" şeklinde yazılır
const increment = () => {
  count.value++
}

const decrement = () => {
  count.value--
}

// Görev ekleme fonksiyonu
const addTask = () => {
  if (newTask.value.trim()) {
    tasks.value.push(newTask.value)
    newTask.value = ''
  }
}

// Görev silme fonksiyonu
const removeTask = (index: number) => {
  tasks.value.splice(index, 1)
}
</script>

<!-- Vue template - HTML'den farkı: {{}} ile JavaScript ifadeleri yazabiliyoruz -->
<template>
  <div>
    <h1>{{ message }}</h1>
    <p>HTML'de böyle değişken kullanamayız, Vue'da kullanabiliyoruz</p>
    
    <!-- Vue'da reactive veri gösterimi - HTML'de getElementById ile manuel güncelleme gerekir -->
    <div>
      <h2>Sayaç Örneği</h2>
      <p>Normal değer: <strong>{{ count }}</strong></p>
      <p>İki katı (computed): <strong>{{ doubleCount }}</strong></p>
      
      <!-- Vue event handling - HTML'de onclick="functionName()" yazarız -->
      <button @click="increment">Artır (+)</button>
      <button @click="decrement">Azalt (-)</button>
    </div>

    <!-- Vue directives - HTML'de böyle özellikler yok -->
    <div>
      <h2>Vue Directives Örneği</h2>
      <!-- v-if: koşullu gösterim - HTML'de JavaScript ile display:none yaparız -->
      <p v-if="count > 0" style="color: green;">Sayı pozitif!</p>
      <p v-else-if="count < 0" style="color: red;">Sayı negatif!</p>
      <p v-else style="color: gray;">Sayı sıfır!</p>
    </div>

    <!-- Etkileşimli Örnek: Template Syntax -->
    <div>
      <h2>Template Syntax - Mesaj Değiştirme</h2>
      <input v-model="message" placeholder="Mesajı değiştir...">
      <p>Yazdığın şey direkt burada görünür: <strong>{{ message }}</strong></p>
    </div>

    <!-- Etkileşimli Örnek: v-for Directive -->
    <div>
      <h2>v-for Directive - Liste Örneği</h2>
      <input v-model="newTask" @keyup.enter="addTask" placeholder="Görev ekle ve Enter'a bas">
      <button @click="addTask">Görev Ekle</button>
      <ul>
        <li v-for="(task, index) in tasks" :key="index" style="display: flex; justify-content: space-between; align-items: center; margin: 5px 0;">
          <span>{{ task }}</span>
          <button @click="removeTask(index)" style="background: #ff4444; color: white; border: none; padding: 5px 10px; border-radius: 3px; cursor: pointer;">Sil</button>
        </li>
      </ul>
    </div>

    <!-- Etkileşimli Örnek: v-show ve v-if -->
    <div>
      <h2>v-show vs v-if Farkı</h2>
      <button @click="showBox = !showBox">Kutuyu Aç/Kapat</button>
      <div v-show="showBox" style="background: lightblue; padding: 20px; margin: 10px;">
        v-show: DOM'da var ama gizli (HTML kodda var, sadece style="display: none")
      </div>
      <div v-if="showBox" style="background: lightgreen; padding: 20px; margin: 10px;">
        v-if: DOM'a eklenir/çıkarılır (HTML koddan tamamen çıkar/girer)
      </div>
    </div>
  </div>
</template>

<!-- Vue scoped CSS - sadece bu bileşen için geçerli, HTML'de global CSS kullanırız -->
<style scoped>
/* Bu stiller sadece bu Vue bileşeni için geçerli - HTML'de tüm sayfaya etki eder */
div {
  padding: 20px;
  max-width: 800px;
  margin: 0 auto;
  font-family: Arial, sans-serif;
}

h1 {
  color: #4fc08d;
  text-align: center;
}

button {
  padding: 10px 20px;
  margin: 5px;
  background: #4fc08d;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background: #369870;
}

ul {
  background: #f5f5f5;
  padding: 20px;
  border-radius: 8px;
  line-height: 1.6;
}

li {
  margin: 10px 0;
}
</style>
