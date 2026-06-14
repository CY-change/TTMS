<template>
  <div class="admin-layout">
    <div class="admin-content">
      <div class="page-header">
        <h2>卖品管理</h2>
      </div>
      <div class="card">
        <el-tabs v-model="activeTab" type="border-card">
          <el-tab-pane label="卖品列表" name="snacks">
            <div style="padding:16px">
              <div style="margin-bottom:16px;display:flex;gap:12px;align-items:center">
                <el-select v-model="filterCategory" placeholder="分类筛选" clearable style="width:160px">
                  <el-option label="全部" value="" />
                  <el-option label="爆米花" value="POPCORN" />
                  <el-option label="饮料" value="DRINK" />
                  <el-option label="零食" value="SNACK" />
                  <el-option label="套餐" value="COMBO" />
                </el-select>
                <el-button type="primary" :icon="Plus" @click="openSnackDialog">添加卖品</el-button>
              </div>
              <el-table :data="filteredSnacks" v-loading="snacksLoading" stripe>
                <el-table-column prop="name" label="名称" min-width="120" />
                <el-table-column prop="category" label="分类" width="100" />
                <el-table-column label="价格" width="100"><template #default="{ row }">¥{{ row.price }}</template></el-table-column>
                <el-table-column label="库存" width="80">
                  <template #default="{ row }"><span :style="{ color: row.stock < 10 ? 'var(--color-danger)' : '' }">{{ row.stock }}</span></template>
                </el-table-column>
                <el-table-column label="操作" width="140" fixed="right">
                  <template #default="{ row }">
                    <el-button size="small" :icon="Edit" @click="openSnackDialog(row)">编辑</el-button>
                    <el-popconfirm title="确定删除？" @confirm="handleSnackDelete(row.id)">
                      <template #reference><el-button size="small" type="danger" :icon="Delete" /></template>
                    </el-popconfirm>
                  </template>
                </el-table-column>
              </el-table>
            </div>
          </el-tab-pane>
          <el-tab-pane label="套餐管理" name="combos">
            <div style="padding:16px">
              <el-button type="primary" :icon="Plus" @click="openComboDialog" style="margin-bottom:16px">添加套餐</el-button>
              <el-row :gutter="16">
                <el-col :xs="24" :sm="12" :md="8" v-for="combo in combos" :key="combo.id">
                  <div class="combo-card">
                    <div v-if="combo.image" style="height:120px;overflow:hidden;background:var(--bg-hover)">
                      <img :src="combo.image" style="width:100%;height:100%;object-fit:cover" />
                    </div>
                    <div style="padding:12px">
                      <h4 style="font-weight:600;margin-bottom:4px">{{ combo.name }}</h4>
                      <div style="display:flex;justify-content:space-between;align-items:center">
                        <span style="color:var(--color-primary);font-weight:700">¥{{ combo.price }}</span>
                        <span v-if="combo.originalPrice" style="font-size:12px;color:var(--text-tertiary);text-decoration:line-through">¥{{ combo.originalPrice }}</span>
                      </div>
                    </div>
                  </div>
                </el-col>
              </el-row>
              <el-empty v-if="combos.length === 0" description="暂无套餐" :image-size="80" />
            </div>
          </el-tab-pane>
          <el-tab-pane label="销售记录" name="orders">
            <div style="padding:16px">
              <el-table :data="snackOrders" v-loading="ordersLoading" stripe>
                <el-table-column prop="orderNo" label="订单号" width="160" />
                <el-table-column label="商品" min-width="200">
                  <template #default="{ row }">
                    <span v-if="row.items">
                      <template v-for="(item, i) in parseSnackItems(row.items)" :key="i">
                        {{ item.name }}×{{ item.qty }}<span v-if="i < parseSnackItems(row.items).length - 1">, </span>
                      </template>
                    </span>
                  </template>
                </el-table-column>
                <el-table-column label="金额" width="100"><template #default="{ row }">¥{{ row.totalAmount }}</template></el-table-column>
                <el-table-column label="时间" width="160"><template #default="{ row }">{{ row.createTime ? new Date(row.createTime).toLocaleString('zh-CN') : '--' }}</template></el-table-column>
              </el-table>
            </div>
          </el-tab-pane>
        </el-tabs>
      </div>

      <el-dialog v-model="showSnackDialog" :title="editingSnack ? '编辑卖品' : '添加卖品'" width="460px" :close-on-click-modal="false">
        <el-form ref="snackFormRef" :model="snackForm" :rules="snackRules" label-width="80px">
          <el-form-item label="名称" prop="name"><el-input v-model="snackForm.name" /></el-form-item>
          <el-form-item label="分类" prop="category">
            <el-select v-model="snackForm.category" style="width:100%">
              <el-option label="爆米花" value="POPCORN" /><el-option label="饮料" value="DRINK" />
              <el-option label="零食" value="SNACK" /><el-option label="套餐" value="COMBO" />
            </el-select>
          </el-form-item>
          <el-form-item label="价格" prop="price"><el-input-number v-model="snackForm.price" :min="0" style="width:100%" /></el-form-item>
          <el-form-item label="库存" prop="stock"><el-input-number v-model="snackForm.stock" :min="0" style="width:100%" /></el-form-item>
        </el-form>
        <template #footer>
          <el-button @click="showSnackDialog = false">取消</el-button>
          <el-button type="primary" :loading="snackSubmitting" @click="handleSnackSubmit">保存</el-button>
        </template>
      </el-dialog>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { getSnacks, addSnack, updateSnack, deleteSnack, getCombos, getSnackOrders } from '@/api/snack'
import { ElMessage } from 'element-plus'
import { Plus, Edit, Delete } from '@element-plus/icons-vue'

const activeTab = ref('snacks'); const filterCategory = ref('')
const snacks = ref([]); const snacksLoading = ref(false)
const combos = ref([])
const snackOrders = ref([]); const ordersLoading = ref(false)
const showSnackDialog = ref(false); const editingSnack = ref(null); const snackSubmitting = ref(false)
const snackFormRef = ref(null)
const snackForm = ref({ name: '', category: 'POPCORN', price: 0, stock: 0 })
const snackRules = { name: [{ required: true, message: '请输入名称' }], price: [{ required: true, message: '请输入价格' }] }

const filteredSnacks = computed(() => filterCategory.value ? snacks.value.filter(s => s.category === filterCategory.value) : snacks.value)

function parseSnackItems(items) { try { return typeof items === 'string' ? JSON.parse(items) : items } catch { return [] } }

async function fetchSnacks() { snacksLoading.value = true; try { const r = await getSnacks(); snacks.value = r.data || [] } catch {} snacksLoading.value = false }
async function fetchCombos() { try { const r = await getCombos(); combos.value = r.data || [] } catch {} }
async function fetchOrders() { ordersLoading.value = true; try { const r = await getSnackOrders(); snackOrders.value = r.data || [] } catch {} ordersLoading.value = false }

function openSnackDialog(row) { editingSnack.value = row || null; snackForm.value = row ? { ...row } : { name: '', category: 'POPCORN', price: 0, stock: 0 }; showSnackDialog.value = true }
function openComboDialog() { ElMessage.info('套餐功能请通过后端接口管理') }
async function handleSnackSubmit() { if (!snackFormRef.value) return; const v = await snackFormRef.value.validate().catch(() => false); if (!v) return; snackSubmitting.value = true; try { if (editingSnack.value) await updateSnack({ ...snackForm.value, id: editingSnack.value.id }); else await addSnack({ ...snackForm.value }); ElMessage.success(editingSnack.value ? '已更新' : '已添加'); showSnackDialog.value = false; fetchSnacks() } catch {} snackSubmitting.value = false }
async function handleSnackDelete(id) { try { await deleteSnack(id); ElMessage.success('已删除'); fetchSnacks() } catch {} }
onMounted(() => { fetchSnacks(); fetchCombos(); fetchOrders() })
</script>

<style scoped>
.admin-layout { min-height: 100vh; background: var(--bg-secondary); }
.admin-content { max-width: 1400px; margin: 0 auto; padding: 24px; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
.page-header h2 { font-size: 22px; font-weight: 700; color: var(--text-primary); }
.card { background: var(--bg-card); border-radius: var(--radius-md); box-shadow: var(--shadow-light); }
.combo-card { background: var(--bg-card); border: 1px solid var(--border-light); border-radius: var(--radius-md); overflow: hidden; margin-bottom: 16px; transition: all 0.2s ease; }
.combo-card:hover { transform: translateY(-2px); box-shadow: var(--shadow-card-hover); }
</style>
