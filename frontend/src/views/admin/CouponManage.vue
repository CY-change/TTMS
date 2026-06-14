<template>
  <div class="admin-layout">
    <div class="admin-content">
      <div class="page-header">
        <h2>优惠券管理</h2>
        <el-button type="primary" :icon="Plus" @click="openAdd">创建优惠券</el-button>
      </div>
      <div class="card">
        <el-table :data="coupons" v-loading="loading" stripe>
          <el-table-column prop="name" label="优惠券名称" min-width="150" />
          <el-table-column label="类型" width="100">
            <template #default="{ row }">
              <el-tag :type="row.type === 'FIXED' ? 'primary' : 'success'" size="small">
                {{ row.type === 'FIXED' ? '固定金额' : '百分比' }}
              </el-tag>
            </template>
          </el-table-column>
          <el-table-column label="面值" width="100">
            <template #default="{ row }">{{ row.type === 'FIXED' ? '¥' + row.value : row.value + '%' }}</template>
          </el-table-column>
          <el-table-column label="最低消费" width="100">
            <template #default="{ row }">¥{{ row.minOrderAmount || 0 }}</template>
          </el-table-column>
          <el-table-column label="库存" width="80">
            <template #default="{ row }">
              <span :class="{ 'stock-low': row.remainingQty < row.totalQty * 0.2 }">
                {{ row.remainingQty }}/{{ row.totalQty }}
              </span>
            </template>
          </el-table-column>
          <el-table-column prop="expireDays" label="有效期(天)" width="100" />
          <el-table-column label="操作" width="80" fixed="right">
            <template #default="{ row }">
              <el-popconfirm title="确定删除？" @confirm="handleDelete(row.id)">
                <template #reference>
                  <el-button type="danger" size="small" :icon="Delete" circle />
                </template>
              </el-popconfirm>
            </template>
          </el-table-column>
        </el-table>
      </div>

      <el-dialog v-model="showDialog" title="创建优惠券" width="480px" :close-on-click-modal="false">
        <el-form ref="formRef" :model="form" :rules="rules" label-width="100px" size="default">
          <el-form-item label="名称" prop="name"><el-input v-model="form.name" /></el-form-item>
          <el-form-item label="类型" prop="type">
            <el-radio-group v-model="form.type">
              <el-radio value="FIXED">固定金额</el-radio>
              <el-radio value="PERCENT">百分比折扣</el-radio>
            </el-radio-group>
          </el-form-item>
          <el-form-item :label="form.type === 'FIXED' ? '金额' : '折扣率(%)'" prop="value">
            <el-input-number v-model="form.value" :min="1" :max="form.type === 'FIXED' ? 1000 : 90" />
          </el-form-item>
          <el-form-item label="最低消费" prop="minOrderAmount">
            <el-input-number v-model="form.minOrderAmount" :min="0" :step="10" />
          </el-form-item>
          <el-form-item label="发行数量" prop="totalQty">
            <el-input-number v-model="form.totalQty" :min="1" :max="10000" />
          </el-form-item>
          <el-form-item label="有效期(天)" prop="expireDays">
            <el-input-number v-model="form.expireDays" :min="1" :max="365" />
          </el-form-item>
        </el-form>
        <template #footer>
          <el-button @click="showDialog = false">取消</el-button>
          <el-button type="primary" :loading="submitting" @click="handleSubmit">创建</el-button>
        </template>
      </el-dialog>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { getCouponList, createCoupon, deleteCoupon } from '@/api/coupon'
import { ElMessage } from 'element-plus'
import { Plus, Delete } from '@element-plus/icons-vue'
const coupons = ref([]); const loading = ref(false); const showDialog = ref(false); const submitting = ref(false); const formRef = ref(null)
const form = reactive({ name: '', type: 'FIXED', value: 10, minOrderAmount: 0, totalQty: 100, expireDays: 30 })
const rules = { name: [{ required: true, message: '请输入优惠券名称', trigger: 'blur' }], value: [{ required: true, message: '请输入面值', trigger: 'blur' }] }

async function fetchData() { loading.value = true; try { const res = await getCouponList(); coupons.value = res.data || [] } catch (e) {} loading.value = false }
function openAdd() { Object.assign(form, { name: '', type: 'FIXED', value: 10, minOrderAmount: 0, totalQty: 100, expireDays: 30 }); showDialog.value = true }
async function handleSubmit() { if (!formRef.value) return; const v = await formRef.value.validate().catch(() => false); if (!v) return; submitting.value = true; try { await createCoupon({ ...form }); ElMessage.success('创建成功'); showDialog.value = false; fetchData() } catch (e) {} submitting.value = false }
async function handleDelete(id) { try { await deleteCoupon(id); ElMessage.success('已删除'); fetchData() } catch (e) {} }
onMounted(fetchData)
</script>

<style scoped>
.admin-layout { min-height: 100vh; background: var(--bg-secondary); }
.admin-content { max-width: 1400px; margin: 0 auto; padding: 24px; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
.page-header h2 { font-size: 22px; font-weight: 700; color: var(--text-primary); }
.card { background: var(--bg-card); border-radius: var(--radius-md); box-shadow: var(--shadow-light); }
.stock-low { color: var(--color-danger) !important; }
</style>
