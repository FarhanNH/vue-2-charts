<template>
  <div>
    <h2>CanvasJS - Doughnut Chart</h2>
    <div ref="chartContainer" style="width: 100%; height: 400px;"></div>
  </div>
</template>

<script>
export default {
  name: 'CanvasJsChart',
  mounted() {
    this.renderChart()
  },
  beforeDestroy() {
    if (this.chart) {
      this.chart.destroy()
    }
  },
  methods: {
    renderChart() {
      if (window.CanvasJS) {
        this.chart = new window.CanvasJS.Chart(this.$refs.chartContainer, {
          animationEnabled: true,
          title: {
            text: ''
          },
          data: [{
            type: 'doughnut',
            startAngle: 60,
            indexLabelFontSize: 14,
            indexLabel: '{label} - {y}',
            toolTipContent: '<b>{label}</b>: {y} (#percent%)',
            dataPoints: [
              { y: 67, label: 'Banana' },
              { y: 55, label: 'Apple' },
              { y: 45, label: 'Orange' },
              { y: 33, label: 'Mango' }
            ]
          }]
        })
        this.chart.render()
      } else {
        // Load CanvasJS from CDN if not available
        const script = document.createElement('script')
        script.src = 'https://cdn.canvasjs.com/canvasjs.min.js'
        script.onload = () => {
          this.chart = new window.CanvasJS.Chart(this.$refs.chartContainer, {
            animationEnabled: true,
            title: {
              text: ''
            },
            data: [{
              type: 'doughnut',
              startAngle: 60,
              indexLabelFontSize: 14,
              indexLabel: '{label} - {y}',
              toolTipContent: '<b>{label}</b>: {y} (#percent%)',
              dataPoints: [
                { y: 67, label: 'Banana' },
                { y: 55, label: 'Apple' },
                { y: 45, label: 'Orange' },
                { y: 33, label: 'Mango' }
              ]
            }]
          })
          this.chart.render()
        }
        document.head.appendChild(script)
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
