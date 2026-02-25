<template>
  <div>
    <h2>Frappe Charts - Doughnut Chart</h2>
    <div ref="chart"></div>
  </div>
</template>

<script>
import { Chart } from 'frappe-charts/dist/frappe-charts.min.esm'

export default {
  name: 'FrappeChart',
  mounted() {
    const chart = new Chart(this.$refs.chart, {
      title: '',
      data: {
        labels: ['Product A', 'Product B', 'Product C', 'Product D'],
        datasets: [
          {
            values: [25, 40, 30, 35]
          }
        ]
      },
      type: 'donut',
      height: 300,
      colors: ['#7cd6fd', '#5e64ff', '#743ee2', '#ff5858']
    })
  }
}
</script>

<style scoped>
h2 {
  margin-bottom: 20px;
  color: #333;
}
</style>
