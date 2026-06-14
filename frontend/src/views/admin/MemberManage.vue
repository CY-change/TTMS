<template>
  <div class="admin-layout">
    <div class="admin-content">
      <div class="page-header"><h2>会员管理</h2></div>
      <div class="card">
        <el-tabs v-model="activeTab" type="border-card">
          <!-- 会员等级 -->
          <el-tab-pane label="会员等级" name="levels">
            <div style="padding:16px">
              <el-button type="primary" :icon="Plus" @click="openLevelDialog()" style="margin-bottom:16px">添加等级</el-button>
              <el-table :data="levels" v-loading="levelsLoading" stripe>
                <el-table-column prop="levelName" label="等级名称" min-width="120" />
                <el-table-column label="折扣率" width="100">
                  <template #default="{ row }">{{ (row.discountRate * 100).toFixed(0) }}%</template>
                </el-table-column>
                <el-table-column prop="minSpending" label="最低消费" width="100">
                  <template #default="{ row }">¥{{ row.minSpending || 0 }}</template>
                </el-table-column>
                <el-table-column label="操作" width="160" fixed="right">
                  <template #default="{ row }">
                    <el-button size="small" :icon="Edit" @click="openLevelDialog(row)">编辑</el-button>
                    <el-popconfirm title="确定删除该等级？" @confirm="handleLevelDelete(row.id)">
                      <template #reference>
                        <el-button size="small" type="danger" :icon="Delete">删除</el-button>
                      </template>
                    </el-popconfirm>
                  </template>
                </el-table-column>
              </el-table>
            </div>
          </el-tab-pane>

          <!-- 会员用户 -->
          <el-tab-pane label="会员用户" name="users">
            <div style="padding:16px">
              <el-table :data="memberUsers" v-loading="usersLoading" stripe>
                <el-table-column prop="username" label="用户名" width="120" />
                <el-table-column prop="realName" label="姓名" width="100" />
                <el-table-column prop="phone" label="手机号" width="130" />
                <el-table-column label="会员等级" width="100">
                  <template #default="{ row }">
                    <el-tag size="small">{{ row.levelName || row.level || '普通会员' }}</el-tag>
                  </template>
                </el-table-column>
                <el-table-column prop="points" label="积分" width="80" />
                <el-table-column label="余额" width="100">
                  <template #default="{ row }">¥{{ row.balance || 0 }}</template>
                </el-table-column>
                <el-table-column label="操作" width="240" fixed="right">
                  <template #default="{ row }">
                    <el-button size="small" @click="openSetLevel(row)">设置等级</el-button>
                    <el-button size="small" @click="openAdjustPoints(row)">调整积分</el-button>
                    <el-popconfirm title="确定删除该用户？" @confirm="handleDeleteUser(row)">
                      <template #reference>
                        <el-button size="small" type="danger" :icon="Delete" />
                      </template>
                    </el-popconfirm>
                  </template>
                </el-table-column>
              </el-table>
              <el-pagination
                v-if="usersTotal > 10"
                v-model:current-page="usersPage"
                :page-size="10"
                :total="usersTotal"
                layout="prev, pager, next"
                style="margin-top:16px;justify-content:center"
                @current-change="fetchUsers"
              />
            </div>
          </el-tab-pane>
        </el-tabs>
      </div>

      <!-- 等级对话框 -->
      <el-dialog v-model="showLevelDialog" :title="editingLevel ? '编辑等级' : '添加等级'" width="420px" :close-on-click-modal="false">
        <el-form ref="levelFormRef" :model="levelForm" :rules="levelRules" label-width="100px">
          <el-form-item label="等级名称" prop="levelName">
            <el-input v-model="levelForm.levelName" placeholder="如：金卡会员" />
          </el-form-item>
          <el-form-item label="折扣率" prop="discountRate">
            <el-input-number v-model="levelForm.discountRate" :min="0.1" :max="1" :step="0.05" :precision="2" style="width:100%" />
            <div style="font-size:12px;color:var(--text-tertiary);margin-top:4px">
              享受原价 {{ (levelForm.discountRate * 100).toFixed(0) }}% 的折扣价格（0.8=8折，1.0=原价）
            </div>
          </el-form-item>
          <el-form-item label="最低消费" prop="minSpending">
            <el-input-number v-model="levelForm.minSpending" :min="0" :step="100" :precision="2" style="width:100%" />
          </el-form-item>
        </el-form>
        <template #footer>
          <el-button @click="showLevelDialog = false">取消</el-button>
          <el-button type="primary" :loading="levelSubmitting" @click="handleLevelSubmit">保存</el-button>
        </template>
      </el-dialog>

      <!-- 设置等级对话框 -->
      <el-dialog v-model="showSetLevel" title="设置会员等级" width="360px">
        <div style="margin-bottom:12px;color:var(--text-secondary);font-size:13px">
          用户：<b>{{ selectedUser?.username }}</b>，当前等级：<b>{{ selectedUser?.levelName || selectedUser?.level || '普通会员' }}</b>
        </div>
        <el-select v-model="selectedLevelId" placeholder="选择等级" style="width:100%">
          <el-option v-for="l in levels" :key="l.id" :label="l.levelName + ' (' + (l.discountRate * 100).toFixed(0) + '%折扣)'" :value="l.id" />
        </el-select>
        <template #footer>
          <el-button @click="showSetLevel = false">取消</el-button>
          <el-button type="primary" :loading="setLevelLoading" @click="handleSetLevel">确认</el-button>
        </template>
      </el-dialog>

      <!-- 调整积分对话框 -->
      <el-dialog v-model="showAdjustPoints" title="调整积分" width="360px">
        <div style="margin-bottom:12px;color:var(--text-secondary);font-size:13px">
          用户：<b>{{ selectedUser?.username }}</b>
        </div>
        <el-input-number v-model="pointsDelta" :min="-10000" :max="10000" style="width:100%" />
        <div style="margin-top:8px;padding:8px 12px;background:var(--bg-secondary);border-radius:var(--radius-sm);font-size:13px">
          当前积分：<b>{{ selectedUser?.points || 0 }}</b>
          <span v-if="pointsDelta !== 0" style="margin-left:8px;color:var(--color-primary)">
            → {{ (selectedUser?.points || 0) + pointsDelta }}
          </span>
        </div>
        <template #footer>
          <el-button @click="showAdjustPoints = false">取消</el-button>
          <el-button type="primary" :loading="adjustLoading" @click="handleAdjustPoints">确认</el-button>
        </template>
      </el-dialog>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { getMemberLevels, addMemberLevel, updateMemberLevel, deleteMemberLevel, getMemberUsers, setUserLevel, adjustUserPoints, deleteUser } from '@/api/member'
import { ElMessage } from 'element-plus'
import { Plus, Edit, Delete } from '@element-plus/icons-vue'

const activeTab = ref('levels')

// 等级管理
const levels = ref([])
const levelsLoading = ref(false)
const showLevelDialog = ref(false)
const editingLevel = ref(null)
const levelSubmitting = ref(false)
const levelFormRef = ref(null)
const levelForm = reactive({ levelName: '', discountRate: 0.9, minSpending: 0 })
const levelRules = {
  levelName: [{ required: true, message: '请输入等级名称', trigger: 'blur' }],
  discountRate: [{ required: true, message: '请输入折扣率', trigger: 'blur' }]
}

// 会员用户
const memberUsers = ref([])
const usersLoading = ref(false)
const usersPage = ref(1)
const usersTotal = ref(0)
const showSetLevel = ref(false)
const showAdjustPoints = ref(false)
const selectedUser = ref(null)
const selectedLevelId = ref(null)
const pointsDelta = ref(0)
const setLevelLoading = ref(false)
const adjustLoading = ref(false)

// === 等级 CRUD ===
async function fetchLevels() {
  levelsLoading.value = true
  try { const r = await getMemberLevels(); levels.value = r.data || [] } catch (e) { levels.value = [] }
  levelsLoading.value = false
}

async function fetchUsers() {
  usersLoading.value = true
  try {
    const r = await getMemberUsers({ page: usersPage.value, size: 10 })
    memberUsers.value = r.data?.records || r.data || []
    usersTotal.value = r.data?.total || 0
  } catch (e) { memberUsers.value = [] }
  usersLoading.value = false
}

function openLevelDialog(row) {
  editingLevel.value = row || null
  if (row) {
    levelForm.levelName = row.levelName || ''
    levelForm.discountRate = row.discountRate || 0.9
    levelForm.minSpending = row.minSpending || 0
  } else {
    levelForm.levelName = ''
    levelForm.discountRate = 0.9
    levelForm.minSpending = 0
  }
  showLevelDialog.value = true
}

async function handleLevelSubmit() {
  if (!levelFormRef.value) return
  const valid = await levelFormRef.value.validate().catch(() => false)
  if (!valid) return
  levelSubmitting.value = true
  try {
    const data = { levelName: levelForm.levelName, discountRate: levelForm.discountRate, minSpending: levelForm.minSpending }
    if (editingLevel.value) {
      await updateMemberLevel({ id: editingLevel.value.id, ...data })
      ElMessage.success('等级已更新')
    } else {
      await addMemberLevel(data)
      ElMessage.success('等级已添加')
    }
    showLevelDialog.value = false
    fetchLevels()
  } catch (e) { /* handled */ }
  levelSubmitting.value = false
}

async function handleLevelDelete(id) {
  try { await deleteMemberLevel(id); ElMessage.success('等级已删除'); fetchLevels() } catch (e) { /* handled */ }
}

// === 会员用户操作 ===
function openSetLevel(user) {
  selectedUser.value = user
  selectedLevelId.value = user.levelId || ''
  showSetLevel.value = true
}

async function handleSetLevel() {
  if (!selectedLevelId.value) {
    ElMessage.warning('请选择等级')
    return
  }
  setLevelLoading.value = true
  try {
    const uid = selectedUser.value.userId || selectedUser.value.id
    await setUserLevel(uid, selectedLevelId.value)
    ElMessage.success('等级设置成功')
    showSetLevel.value = false
    fetchUsers()
  } catch (e) { /* handled */ }
  setLevelLoading.value = false
}

function openAdjustPoints(user) {
  selectedUser.value = user
  pointsDelta.value = 0
  showAdjustPoints.value = true
}

async function handleAdjustPoints() {
  if (pointsDelta.value === 0) {
    ElMessage.warning('请输入积分变动值')
    return
  }
  adjustLoading.value = true
  try {
    const uid = selectedUser.value.userId || selectedUser.value.id
    await adjustUserPoints(uid, pointsDelta.value)
    ElMessage.success(`积分已${pointsDelta.value >= 0 ? '增加' : '减少'}${Math.abs(pointsDelta.value)}`)
    showAdjustPoints.value = false
    fetchUsers()
  } catch (e) { /* handled */ }
  adjustLoading.value = false
}

async function handleDeleteUser(user) {
  try {
    const uid = user.userId || user.id
    await deleteUser(uid)
    ElMessage.success('用户已删除')
    fetchUsers()
  } catch (e) { /* handled */ }
}

onMounted(() => {
  fetchLevels()
  fetchUsers()
})
</script>

<style scoped>
.admin-layout { min-height: 100vh; background: var(--bg-secondary); }
.admin-content { max-width: 1400px; margin: 0 auto; padding: 24px; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
.page-header h2 { font-size: 22px; font-weight: 700; color: var(--text-primary); }
.card { background: var(--bg-card); border-radius: var(--radius-md); box-shadow: var(--shadow-light); }
</style>
