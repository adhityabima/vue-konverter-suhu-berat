<template>
  <div class="container">
    <p>Konverter Berat</p>
    <b>1 kilogram = 1000 gram</b>
    <div class="converter-container">
      <div class="input-group">
        <input type="number" v-model="nilaiSatu" @change="convert" />
        <select id="from" v-model="fromUnit" @change="convert" size="4">
          <option value="kilogram">Kilogram (kg)</option>
          <option value="gram">Gram (g)</option>
          <option value="milligram">milligram (mg)</option>
          <option value="pound">Pound</option>
        </select>
      </div>
      <button class="swap-button" @click="{
        const temp = fromUnit;
        fromUnit = toUnit;
        toUnit = temp;
        convert();
      }">⇄</button>
      <div class="input-group">
        <input type="number" v-model="nilaiDua" @change="convert"/>
        <select id="from" v-model="toUnit" @change="convert" size="4">
          <option value="kilogram">Kilogram (kg)</option>
          <option value="gram">Gram (g)</option>
          <option value="milligram">milligram (mg)</option>
          <option value="pound">Pound</option>
        </select>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'BeratConverter', 
  data() {
    return {
      nilaiSatu: 0,
      nilaiDua: 0,
      result: null,
      fromUnit: 'kilogram',
      toUnit: 'gram'
    }
  },
  methods: {
    convert() {
      let gramSatu;
      // let gramDua;

      // Konversi input ke Gram terlebih dahulu
      if (this.fromUnit === 'kilogram') {
        gramSatu = this.nilaiSatu * 1000;
      } else if (this.fromUnit === 'gram') {
        gramSatu = this.nilaiSatu;
      } else if (this.fromUnit === 'milligram') {
        gramSatu = this.nilaiSatu / 1000;
      } else if (this.fromUnit === 'pound') {
        gramSatu = this.nilaiSatu * 453.592;
      }

      if (this.toUnit === 'kilogram') {
        this.nilaiDua = gramSatu / 1000;
      } else if (this.toUnit === 'gram') {
        this.nilaiDua = gramSatu;
      } else if (this.toUnit === 'milligram') {
        this.nilaiDua = gramSatu * 1000;
      } else if (this.toUnit === 'pound') {
        this.nilaiDua = gramSatu / 453.592;
      }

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

select {
  border: 1px solid #aaa;
  border-radius: 6px;
  background-color: #fff;
  width: 200px;
  height: 70px;
  overflow-y: auto;
  cursor: pointer;
}
</style>