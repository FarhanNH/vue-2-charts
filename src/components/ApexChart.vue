<template>
  <div>
    <h2>ApexCharts.js - Doughnut Chart</h2>
    <apexchart type="donut" :options="chartOptions" :series="series" height="300"></apexchart>
  </div>
</template>

<script>
import VueApexCharts from 'vue-apexcharts'

export default {
  name: 'ApexChart',
  components: {
    apexchart: VueApexCharts
  },
  data() {
    return {
      series: [44, 55, 13, 33],
      chartOptions: {
        chart: {
          type: 'donut',
          height: 300
        },
        labels: ['Team A', 'Team B', 'Team C', 'Team D'],
        colors: ['#008FFB', '#00E396', '#FEB019', '#FF4560'],
        legend: {
          position: 'bottom'
        }
      }
    }
  }
}
</script>

<style scoped>
h2 {
  margin-bottom: 20px;
  color: #333;
}
</style>
