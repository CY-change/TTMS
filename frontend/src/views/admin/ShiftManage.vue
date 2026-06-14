<template>
  <div class="admin-layout">
    <div class="admin-content">
      <div class="page-header">
        <h2>交接班管理</h2>
      </div>
      <el-row :gutter="16">
        <el-col :span="12">
          <div class="card">
            <div class="card-header"><h3>当前班次</h3></div>
            <div v-if="activeShift" style="padding:20px">
              <el-descriptions :column="1" size="small" border>
                <el-descriptions-item label="开始时间">{{ activeShift.startTime ? new Date(activeShift.startTime).toLocaleString('zh-CN') : '--' }}</el-descriptions-item>
                <el-descriptions-item label="收银金额">¥{{ activeShift.cashAmount || 0 }}</el-descriptions-item>
                <el-descriptions-item label="微信收款">¥{{ activeShift.wechatAmount || 0 }}</el-descriptions-item>
                <el-descriptions-item label="支付宝收款">¥{{ activeShift.alipayAmount || 0 }}</el-descriptions-item>
                <el-descriptions-item label="订单数">{{ activeShift.orderCount || 0 }}</el-descriptions-item>
              </el-descriptions>
              <el-button type="primary" style="margin-top:16px;width:100%" :loading="ending" @click="handleEndShift">交班结算</el-button>
            </div>
            <div v-else style="padding:40px;text-align:center">
              <el-empty description="当前没有活跃班次" :image-size="80" />
              <el-button type="primary" style="margin-top:12px" :loading="starting" @click="handleStartShift">开始接班</el-button>
            </div>
          </div>
        </el-col>
        <el-col :span="12">
          <div class="card">
            <div class="card-header"><h3>历史班次</h3></div>
            <el-table :data="shifts" v-loading="loading" size="small" max-height="400">
              <el-table-column label="开始时间" width="140">
                <template #default="{ row }">{{ row.startTime ? new Date(row.startTime).toLocaleString('zh-CN') : '--' }}</template>
              </el-table-column>
              <el-table-column label="结束时间" width="140">
                <template #default="{ row }">{{ row.endTime ? new Date(row.endTime).toLocaleString('zh-CN') : '--' }}</template>
              </el-table-column>
              <el-table-column label="收款总额" width="100">
                <template #default="{ row }">¥{{ (row.cashAmount || 0) + (row.wechatAmount || 0) + (row.alipayAmount || 0) }}</template>
              </el-table-column>
            </el-table>
          </div>
        </el-col>
      </el-row>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { startShift, endShift, getActiveShift, getShiftList } from '@/api/shift'
import { ElMessage } from 'element-plus'
const activeShift = ref(null); const shifts = ref([]); const loading = ref(false); const starting = ref(false); const ending = ref(false)

async function fetchData() { try { activeShift.value = (await getActiveShift()).data } catch (e) { activeShift.value = null }; loading.value = true; try { const r = await getShiftList({ page: 1, size: 20 }); shifts.value = r.data?.records || r.data || [] } catch (e) { shifts.value = [] }; loading.value = false }
async function handleStartShift() { starting.value = true; try { await startShift(); ElMessage.success('接班成功'); fetchData() } catch (e) {} starting.value = false }
async function handleEndShift() { ending.value = true; try { await endShift({ cashAmount: 0, wechatAmount: 0, alipayAmount: 0 }); ElMessage.success('已交班'); fetchData() } catch (e) {} ending.value = false }
onMounted(fetchData)
</script>

<style scoped>
.admin-layout { min-height: 100vh; background: var(--bg-secondary); }
.admin-content { max-width: 1400px; margin: 0 auto; padding: 24px; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
.page-header h2 { font-size: 22px; font-weight: 700; color: var(--text-primary); }
.card { background: var(--bg-card); border-radius: var(--radius-md); box-shadow: var(--shadow-light); margin-bottom:16px; overflow:hidden; }
.card-header { display: flex; justify-content: space-between; align-items: center; padding: 16px 20px; border-bottom: 1px solid var(--border-light); }
.card-header h3 { font-size: 16px; font-weight: 600; color: var(--text-primary); }
</style>
