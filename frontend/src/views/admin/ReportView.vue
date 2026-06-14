<template>
  <div class="admin-layout">
    <div class="admin-content">
      <div class="page-header">
        <h2>经营报表</h2>
        <div style="display:flex;gap:12px;align-items:center">
          <el-radio-group v-model="reportType" size="default">
            <el-radio-button value="DAILY">日报</el-radio-button>
            <el-radio-button value="WEEKLY">周报</el-radio-button>
            <el-radio-button value="MONTHLY">月报</el-radio-button>
          </el-radio-group>
          <el-button type="primary" :loading="generating" @click="handleGenerate">生成报表</el-button>
        </div>
      </div>
      <div class="card">
        <el-table :data="reports" v-loading="loading" stripe>
          <el-table-column label="报表类型" width="100">
            <template #default="{ row }">
              <el-tag size="small">{{ row.type === 'DAILY' ? '日报' : row.type === 'WEEKLY' ? '周报' : '月报' }}</el-tag>
            </template>
          </el-table-column>
          <el-table-column prop="reportDate" label="日期" width="120" />
          <el-table-column label="内容摘要" min-width="250" show-overflow-tooltip>
            <template #default="{ row }">{{ (row.content || '').substring(0, 120) }}</template>
          </el-table-column>
          <el-table-column prop="createTime" label="生成时间" width="160" />
        </el-table>
        <el-empty v-if="!loading && reports.length === 0" description="暂无报表" :image-size="100" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue'
import { getReportList, generateReport } from '@/api/report'
import { ElMessage } from 'element-plus'
const reports = ref([]); const loading = ref(false); const generating = ref(false); const reportType = ref('DAILY')
async function fetchData() { loading.value = true; try { const r = await getReportList({ type: reportType.value }); reports.value = r.data || [] } catch (e) { reports.value = [] } loading.value = false }
async function handleGenerate() { generating.value = true; try { await generateReport({ type: reportType.value, date: new Date().toISOString().substring(0, 10) }); ElMessage.success('报表生成成功'); fetchData() } catch (e) {} generating.value = false }
watch(reportType, fetchData)
onMounted(fetchData)
</script>

<style scoped>
.admin-layout { min-height: 100vh; background: var(--bg-secondary); }
.admin-content { max-width: 1400px; margin: 0 auto; padding: 24px; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
.page-header h2 { font-size: 22px; font-weight: 700; color: var(--text-primary); }
.card { background: var(--bg-card); border-radius: var(--radius-md); box-shadow: var(--shadow-light); }
</style>
