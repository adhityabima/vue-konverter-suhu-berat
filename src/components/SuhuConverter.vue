<template>
  <div class="container">
    <p>Konverter Suhu</p>
    <p>Nilai Temperatur :</p>
    <input type="number" v-model="nilai" />
    <div class="converter-container">
      <div class="input-group">
        <label for="from">Dari :</label>
        <select id="from" v-model="fromUnit">
          <option value="Celsius">Celsius</option>
          <option value="Fahrenheit">Fahrenheit</option>
          <option value="Kelvin">Kelvin</option>
        </select>
      </div>
      <button class="swap-button" @click="{
        const temp = fromUnit;
        fromUnit = toUnit;
        toUnit = temp;
      }">⇄</button>
      <div class="input-group">
        <label for="to">Ke :</label>
        <select id="to" v-model="toUnit">
          <option value="Celsius">Celsius</option>
          <option value="Fahrenheit">Fahrenheit</option>
          <option value="Kelvin">Kelvin</option>
        </select>
      </div>
    </div>
    <button @click="convert">Hitung</button>
    <div v-if="result !== null" class="result">
      <h2>Hasil Konversi:</h2>
      <p>{{ nilai }} {{ fromUnit }} = {{ result }} {{ toUnit }}</p>
    </div>
    
  </div>
</template>

<script>
export default {
  name: 'SuhuCoverter', 
  data() {
    return {
      nilai: 0,
      fromUnit: 'Celsius',
      toUnit: 'Fahrenheit',
      result: null
    }
  },
  methods: {
    convert() {
      let celsius;

      if (this.fromUnit === 'Celsius') {
        celsius = this.nilai;
      } else if (this.fromUnit === 'Fahrenheit') {
        celsius = (this.nilai - 32) * 5 / 9;
      } else if (this.fromUnit === 'Kelvin') {
        celsius = this.nilai - 273.15;
      }

      if (this.toUnit === 'Celsius') {
        this.result = celsius;
      } else if (this.toUnit === 'Fahrenheit') {
        this.result = (celsius * 9 / 5) + 32;
      } else if (this.toUnit === 'Kelvin') {
        this.result = celsius + 273.15;
      }

      this.result = Math.round(this.result);
    }
  }
  
}
</script>

<style scoped>
.converter-container {
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 20px 0;
}
.input-group {
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  margin: 20px 0;
}
</style>