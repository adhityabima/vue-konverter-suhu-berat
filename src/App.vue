<template>
  <div class="nav">
      <button 
      :class="{ active: currentComponent === 'BeratConverter' }" 
      @click="currentComponent = 'BeratConverter'">Konverter Berat</button>
      <button
      :class="{ active: currentComponent === 'SuhuConverter' }" 
      @click="currentComponent = 'SuhuConverter'">Konverter Suhu</button>
    </div>

    <!-- Render selected component -->
    <component :is="currentComponent" />
</template>
<script>
import BeratConverter from './components/BeratConverter.vue';
import SuhuConverter from './components/SuhuConverter.vue';

export default {
  name: 'App',
  components: {
    SuhuConverter,
    BeratConverter
  },
  data() {
    return {
      currentComponent: 'BeratConverter' // Default component to display
    }
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  /* margin-top: 60px; */
}

.nav {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
  background-color: rgb(226, 223, 223);
}
button {
  margin-right: 10px;
  padding: 8px 14px;
  border: 1px solid #aaa;
  border-radius: 6px;
  background-color: #f5f5f5;
  cursor: pointer;
}
button.active {
  background-color: #ffffff; /* Vue green */
  color: #42b983;
  border-color: #42b983;
}

</style>
