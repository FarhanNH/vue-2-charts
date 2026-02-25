<template>
  <div>
    <h2>Chart.js - Doughnut Chart</h2>
    <div style="max-width: 400px; margin: 0 auto;">
      <doughnut-chart :chart-data="chartData" :options="chartOptions"></doughnut-chart>
    </div>
  </div>
</template>

<script>
import { Doughnut } from 'vue-chartjs'

export default {
  name: 'ChartJsChart',
  components: {
    DoughnutChart: {
      extends: Doughnut,
      props: ['chartData', 'options'],
      mounted() {
        this.renderChart(this.chartData, this.options)
      }
    }
  },
  data() {
    return {
      chartData: {
        labels: ['Red', 'Blue', 'Yellow', 'Green'],
        datasets: [{
          data: [300, 50, 100, 80],
          backgroundColor: ['#FF6384', '#36A2EB', '#FFCE56', '#4BC0C0']
        }]
      },
      chartOptions: {
        responsive: true,
        maintainAspectRatio: true,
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
