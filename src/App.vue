<template>
  <div id="app">
    <div class="container">
      <h1>Vue 2 Charts Demo</h1>
      
      <div class="button-group">
        <button 
          v-for="chart in charts" 
          :key="chart.name"
          @click="activeChart = chart.name"
          :class="{ active: activeChart === chart.name }"
        >
          {{ chart.label }}
        </button>
      </div>

      <div class="chart-container">
        <component :is="activeChart" v-if="activeChart"></component>
      </div>
    </div>
  </div>
</template>

<script>
import ApexChart from './components/ApexChart.vue'
import ChartJsChart from './components/ChartJsChart.vue'
import EChartsChart from './components/EChartsChart.vue'
import FrappeChart from './components/FrappeChart.vue'
import CanvasJsChart from './components/CanvasJsChart.vue'

export default {
  name: 'App',
  components: {
    ApexChart,
    ChartJsChart,
    EChartsChart,
    FrappeChart,
    CanvasJsChart
  },
  data() {
    return {
      activeChart: 'ApexChart',
      charts: [
        { name: 'ApexChart', label: 'ApexCharts.js' },
        { name: 'ChartJsChart', label: 'Chart.js' },
        { name: 'EChartsChart', label: 'Apache ECharts' },
        { name: 'FrappeChart', label: 'Frappe Charts' },
        { name: 'CanvasJsChart', label: 'CanvasJS' }
      ]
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

#app {
  font-family: Arial, sans-serif;
  padding: 20px;
  background: #f5f5f5;
  min-height: 100vh;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
}

.button-group {
  display: flex;
  gap: 10px;
  justify-content: center;
  flex-wrap: wrap;
  margin-bottom: 30px;
}

button {
  padding: 12px 24px;
  font-size: 14px;
  border: 2px solid #4CAF50;
  background: white;
  color: #4CAF50;
  cursor: pointer;
  border-radius: 5px;
  transition: all 0.3s;
}

button:hover {
  background: #4CAF50;
  color: white;
}

button.active {
  background: #4CAF50;
  color: white;
}

.chart-container {
  background: white;
  padding: 30px;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}
</style>
