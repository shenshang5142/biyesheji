<template>
  <div class="learning-radar-container">
    <div class="page-header">
      <h2>学习成长雷达图</h2>
      <p class="subtitle">基于已上传文件的关键词频率分析</p>
    </div>

    <!-- 操作区域 -->
    <div class="action-section">
      <button
        class="analyze-btn"
        :disabled="analyzing"
        @click="fetchKeywordAnalysis"
      >
        <span v-if="!analyzing">开始分析关键词</span>
        <span v-else>分析中...</span>
      </button>
    </div>

    <!-- 加载状态 -->
    <div v-if="analyzing" class="loading-section">
      <div class="loading-spinner"></div>
      <p>正在分析已上传文件的关键词，请稍候...</p>
    </div>

    <!-- 分析结果 -->
    <div v-if="!analyzing && keywordData" class="result-section">
      <!-- 雷达图 -->
      <div class="radar-section">
        <h3 class="section-title">核心关键词雷达图（Top 6）</h3>
        <div ref="radarChart" class="radar-chart"></div>
      </div>

      <!-- 关键词频率表格（其余关键词） -->
      <div v-if="otherKeywords.length > 0" class="table-section">
        <h3 class="section-title">关键词频率明细</h3>
        <table class="keyword-table">
          <thead>
            <tr>
              <th>关键词</th>
              <th>词频</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(item, idx) in otherKeywords" :key="idx">
              <td>{{ item.name }}</td>
              <td>{{ item.value }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- 空状态 -->
    <div v-if="!analyzing && !keywordData" class="empty-section">
      <p>点击上方按钮，开始分析已上传文件中的关键词</p>
    </div>
  </div>
</template>

<script>
import axios from 'axios'
import * as echarts from 'echarts'

export default {
  name: 'LearningRadar',
  data() {
    return {
      analyzing: false,
      keywordData: null
    }
  },
  computed: {
    top6() {
      if (!this.keywordData) return []
      return this.keywordData.top6 || []
    },
    otherKeywords() {
      if (!this.keywordData) return []
      return this.keywordData.others || []
    }
  },
  methods: {
    async fetchKeywordAnalysis() {
      this.analyzing = true
      this.keywordData = null
      try {
        const res = await axios.post('http://localhost:4567/analyze-keywords')
        this.keywordData = res.data
      } catch (err) {
        console.error('关键词分析失败：', err)
        alert('分析失败，请检查后端服务是否正常运行')
      } finally {
        this.analyzing = false
      }
      // analyzing=false 之后 v-if 条件才满足，DOM 才会渲染雷达图容器
      if (this.keywordData) {
        this.$nextTick(() => {
          this.renderRadarChart()
        })
      }
    },

    renderRadarChart() {
      const chartDom = this.$refs.radarChart
      if (!chartDom || !this.top6.length) return

      // 销毁旧实例
      if (this.chartInstance) {
        this.chartInstance.dispose()
      }

      this.chartInstance = echarts.init(chartDom)

      const indicators = this.top6.map(item => ({
        name: item.name,
        max: Math.max(...this.top6.map(i => i.value)) * 1.2
      }))

      const values = this.top6.map(item => item.value)

      const option = {
        tooltip: {
          trigger: 'item'
        },
        legend: {
          data: ['关键词频率'],
          bottom: 0
        },
        radar: {
          center: ['50%', '52%'],
          radius: '65%',
          indicator: indicators,
          axisName: {
            color: '#334155',
            fontSize: 13,
            borderRadius: 3,
            padding: [3, 5]
          }
        },
        series: [
          {
            type: 'radar',
            name: '关键词频率',
            data: [{ value: values, name: '关键词频率' }],
            areaStyle: {
              color: 'rgba(59, 130, 246, 0.25)'
            },
            lineStyle: {
              color: '#3b82f6',
              width: 2
            },
            itemStyle: {
              color: '#3b82f6'
            },
            symbol: 'circle',
            symbolSize: 6
          }
        ]
      }

      this.chartInstance.setOption(option)

      // 响应窗口大小变化
      window.addEventListener('resize', () => {
        this.chartInstance && this.chartInstance.resize()
      })
    }
  },

  beforeUnmount() {
    if (this.chartInstance) {
      this.chartInstance.dispose()
    }
  }
}
</script>

<style scoped>
.learning-radar-container {
  max-width: 900px;
  margin: 0 auto;
  padding: 10px;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

.page-header {
  text-align: center;
  margin-bottom: 24px;
}
.page-header h2 {
  margin: 0 0 6px 0;
  color: #1e293b;
  font-weight: 600;
}
.subtitle {
  margin: 0;
  color: #64748b;
  font-size: 14px;
}

/* 操作区域 */
.action-section {
  text-align: center;
  margin-bottom: 28px;
}
.analyze-btn {
  padding: 12px 36px;
  border: none;
  border-radius: 10px;
  font-size: 15px;
  font-weight: 500;
  cursor: pointer;
  background: #3b82f6;
  color: white;
  transition: all 0.2s ease;
}
.analyze-btn:disabled {
  background: #93c5fd;
  cursor: not-allowed;
}
.analyze-btn:hover:not(:disabled) {
  background: #2563eb;
}

/* 加载 */
.loading-section {
  text-align: center;
  padding: 40px;
  color: #64748b;
}
.loading-spinner {
  width: 36px;
  height: 36px;
  border: 3px solid #e2e8f0;
  border-top-color: #3b82f6;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
  margin: 0 auto 16px auto;
}
@keyframes spin {
  to { transform: rotate(360deg); }
}

/* 雷达图 */
.radar-section {
  margin-bottom: 32px;
}
.section-title {
  color: #1e293b;
  font-size: 16px;
  font-weight: 600;
  margin: 0 0 16px 0;
  padding-left: 12px;
  border-left: 3px solid #3b82f6;
}
.radar-chart {
  width: 100%;
  height: 450px;
  background: #fafbfc;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
}

/* 关键词表格 */
.table-section {
  margin-bottom: 20px;
}
.keyword-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}
.keyword-table thead {
  border-top: 2px solid #1e293b;
  border-bottom: 1px solid #1e293b;
}
.keyword-table th {
  padding: 10px 16px;
  text-align: left;
  color: #1e293b;
  font-weight: 600;
  background: #f8fafc;
}
.keyword-table td {
  padding: 10px 16px;
  color: #334155;
  border-bottom: 1px solid #e2e8f0;
}
.keyword-table tbody tr:hover {
  background: #f1f5f9;
}
.keyword-table tbody {
  border-bottom: 2px solid #1e293b;
}

/* 空状态 */
.empty-section {
  text-align: center;
  padding: 60px 20px;
  color: #94a3b8;
}
</style>
