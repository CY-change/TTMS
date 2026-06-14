<template>
  <div class="profile-page">

    <div class="profile-container">
      <h2 class="page-title">个人中心</h2>

      <div class="profile-grid">
        <!-- User info card -->
        <div class="info-card">
          <div class="card-header">
            <h3>账户信息</h3>
          </div>
          <div class="user-avatar-section">
            <el-avatar :size="80" :icon="UserFilled" />
            <div class="user-text">
              <h4>{{ authStore.realName || authStore.username }}</h4>
              <p>{{ authStore.user?.roleName || '普通用户' }}</p>
            </div>
          </div>
          <el-descriptions :column="1" border size="default">
            <el-descriptions-item label="用户名">{{ authStore.username }}</el-descriptions-item>
            <el-descriptions-item label="昵称">{{ authStore.user?.nickname || '--' }}</el-descriptions-item>
            <el-descriptions-item label="手机号">{{ authStore.user?.phone || '--' }}</el-descriptions-item>
            <el-descriptions-item label="邮箱">{{ authStore.user?.email || '--' }}</el-descriptions-item>
            <el-descriptions-item label="角色">{{ authStore.user?.roleName || '--' }}</el-descriptions-item>
          </el-descriptions>
        </div>

        <!-- Membership Card -->
        <div class="info-card membership-card" v-loading="membershipLoading">
          <div class="card-header">
            <h3>我的会员</h3>
          </div>
          <div class="membership-body">
            <template v-if="membership">
              <div class="membership-badge" :class="{ 'is-vip': membership.levelName !== '普通用户' }">
                <div class="badge-circle">
                  <el-icon :size="32"><Medal /></el-icon>
                </div>
                <div class="badge-info">
                  <span class="badge-level">{{ membership.levelName }}</span>
                  <span class="badge-tag" v-if="membership.levelName !== '普通用户'">尊享会员</span>
                </div>
              </div>

              <div class="membership-stats">
                <div class="stat-row">
                  <span class="stat-label">当前折扣</span>
                  <span class="stat-value discount-value">
                    {{ ((1 - membership.discountRate) * 100).toFixed(0) }}% off
                  </span>
                </div>
                <div class="stat-row">
                  <span class="stat-label">可用积分</span>
                  <span class="stat-value points-value">{{ membership.points || 0 }}</span>
                </div>
                <div class="stat-row">
                  <span class="stat-label">储值余额</span>
                  <span class="stat-value balance-value">¥{{ membership.balance || 0 }}</span>
                </div>
                <div class="stat-row" v-if="membership.pointsRate > 1">
                  <span class="stat-label">积分加速</span>
                  <span class="stat-value">{{ membership.pointsRate }}x</span>
                </div>
              </div>

              <!-- Progress to next level -->
              <div class="level-progress" v-if="membership.nextLevelName && membership.nextLevelName !== '已是最高等级'">
                <div class="progress-header">
                  <span class="progress-label">距离 {{ membership.nextLevelName }}</span>
                  <span class="progress-num">{{ membership.pointsToNext }} 积分</span>
                </div>
                <div class="progress-bar-wrapper">
                  <div class="progress-bar-fill" :style="{ width: membership.progressPercent + '%' }"></div>
                </div>
                <span class="progress-tip">
                  再消费 ¥{{ membership.pointsToNext }} 即可升级为 {{ membership.nextLevelName }}
                </span>
              </div>
              <div class="level-progress" v-else>
                <div class="progress-header">
                  <span class="progress-label">🎉 已达最高会员等级</span>
                </div>
                <div class="progress-bar-wrapper">
                  <div class="progress-bar-fill max" style="width:100%"></div>
                </div>
              </div>
            </template>
            <el-empty v-else-if="!membershipLoading" description="加载失败" :image-size="60" />
          </div>
        </div>

        <!-- Right column -->
        <div class="right-column">
          <!-- Change password -->
          <div class="card">
            <div class="card-header">
              <h3>修改密码</h3>
            </div>
            <el-form
              ref="passwordFormRef"
              :model="passwordForm"
              :rules="passwordRules"
              label-width="100px"
              size="default"
            >
              <el-form-item label="原密码" prop="oldPassword">
                <el-input
                  v-model="passwordForm.oldPassword"
                  type="password"
                  placeholder="请输入原密码"
                  show-password
                />
              </el-form-item>
              <el-form-item label="新密码" prop="newPassword">
                <el-input
                  v-model="passwordForm.newPassword"
                  type="password"
                  placeholder="请输入新密码"
                  show-password
                />
              </el-form-item>
              <el-form-item label="确认密码" prop="confirmPassword">
                <el-input
                  v-model="passwordForm.confirmPassword"
                  type="password"
                  placeholder="请再次输入新密码"
                  show-password
                />
              </el-form-item>
              <el-form-item>
                <el-button type="primary" :loading="changingPwd" @click="handleChangePassword">
                  修改密码
                </el-button>
              </el-form-item>
            </el-form>
          </div>

          <!-- Theme switcher -->
          <div class="card">
            <div class="card-header">
              <h3>主题设置</h3>
            </div>
            <div class="theme-cards">
              <div
                class="theme-card"
                :class="{ active: themeStore.currentTheme === 'light' }"
                @click="themeStore.setTheme('light')"
              >
                <div class="theme-preview white-preview">
                  <div class="preview-bar"></div>
                  <div class="preview-content">
                    <div class="preview-sidebar"></div>
                    <div class="preview-main"></div>
                  </div>
                </div>
                <span>日间模式</span>
                <el-icon v-if="themeStore.currentTheme === 'light'" class="check-icon"><CircleCheckFilled /></el-icon>
              </div>
              <div
                class="theme-card"
                :class="{ active: themeStore.currentTheme === 'dark' }"
                @click="themeStore.setTheme('dark')"
              >
                <div class="theme-preview dark-preview">
                  <div class="preview-bar"></div>
                  <div class="preview-content">
                    <div class="preview-sidebar"></div>
                    <div class="preview-main"></div>
                  </div>
                </div>
                <span>夜间模式</span>
                <el-icon v-if="themeStore.currentTheme === 'dark'" class="check-icon"><CircleCheckFilled /></el-icon>
              </div>
            </div>
          </div>

          <!-- Logout button -->
          <el-button type="danger" class="logout-btn" @click="handleLogout">
            <el-icon><SwitchButton /></el-icon>
            退出登录
          </el-button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'
import { useThemeStore } from '@/stores/theme'
import { changePassword } from '@/api/auth'
import { getMyMembership } from '@/api/member'
import { ElMessage, ElMessageBox } from 'element-plus'
import { UserFilled, CircleCheckFilled, SwitchButton, Medal } from '@element-plus/icons-vue'

const router = useRouter()
const authStore = useAuthStore()
const themeStore = useThemeStore()

const changingPwd = ref(false)
const membership = ref(null)
const membershipLoading = ref(true)
const passwordFormRef = ref(null)

const passwordForm = reactive({
  oldPassword: '',
  newPassword: '',
  confirmPassword: ''
})

const validateConfirmPwd = (_rule, value, callback) => {
  if (value !== passwordForm.newPassword) {
    callback(new Error('两次输入的密码不一致'))
  } else {
    callback()
  }
}

const passwordRules = {
  oldPassword: [
    { required: true, message: '请输入原密码', trigger: 'blur' }
  ],
  newPassword: [
    { required: true, message: '请输入新密码', trigger: 'blur' },
    { min: 6, max: 30, message: '密码长度在6到30个字符之间', trigger: 'blur' }
  ],
  confirmPassword: [
    { required: true, message: '请确认新密码', trigger: 'blur' },
    { validator: validateConfirmPwd, trigger: 'blur' }
  ]
}

async function handleChangePassword() {
  if (!passwordFormRef.value) return
  const valid = await passwordFormRef.value.validate().catch(() => false)
  if (!valid) return

  changingPwd.value = true
  try {
    await changePassword({
      oldPassword: passwordForm.oldPassword,
      newPassword: passwordForm.newPassword
    })
    ElMessage.success('密码修改成功，请重新登录')
    authStore.logout()
    router.push('/login')
  } catch (err) { /* handled */ }
  finally {
    changingPwd.value = false
  }
}

function handleLogout() {
  ElMessageBox.confirm('确定要退出登录吗？', '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {
    authStore.logout()
    ElMessage.success('已退出登录')
    router.push('/home')
  }).catch(() => {})
}

async function fetchMembership() {
  membershipLoading.value = true
  try {
    const r = await getMyMembership()
    membership.value = r.data
  } catch {
    membership.value = null
  } finally {
    membershipLoading.value = false
  }
}

onMounted(fetchMembership)
</script>

<style scoped>
.profile-page {
  min-height: 100vh;
  background: var(--bg-secondary);
}

.profile-container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 24px;
}

.page-title {
  font-size: 22px;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 24px;
}

.profile-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  align-items: start;
}

.info-card, .card {
  background: var(--bg-card);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-light);
  overflow: hidden;
}

.card-header {
  padding: 16px 20px;
  border-bottom: 1px solid var(--border-light);
}

.card-header h3 {
  font-size: 16px;
  font-weight: 600;
  color: var(--text-primary);
}

.user-avatar-section {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 20px;
}

.user-text h4 {
  font-size: 18px;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 4px;
}

.user-text p {
  font-size: 13px;
  color: var(--text-muted);
}

.card {
  margin-bottom: 20px;
}

.card .el-form {
  padding: 20px;
}

/* Theme cards */
.theme-cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  padding: 16px;
}

.theme-card {
  text-align: center;
  cursor: pointer;
  padding: 12px;
  border-radius: var(--radius-md);
  border: 2px solid var(--border-color);
  transition: all 0.2s;
  position: relative;
}

.theme-card.active {
  border-color: var(--color-primary);
}

.theme-card span {
  font-size: 13px;
  color: var(--text-secondary);
  display: block;
  margin-top: 8px;
}

.check-icon {
  position: absolute;
  top: 6px;
  right: 6px;
  color: var(--color-primary);
  font-size: 16px;
}

.theme-preview {
  height: 60px;
  border-radius: 4px;
  overflow: hidden;
}

.preview-bar {
  height: 6px;
}

.preview-content {
  display: flex;
  height: 54px;
}

.preview-sidebar {
  width: 20px;
}

.preview-main {
  flex: 1;
}

/* White theme preview */
.white-preview { background: #f5f7fa; }
.white-preview .preview-bar { background: #fff; }
.white-preview .preview-sidebar { background: #e4e7ed; }
.white-preview .preview-main { background: #fff; }

/* Dark theme preview */
.dark-preview { background: #16213e; }
.dark-preview .preview-bar { background: #1a1a2e; }
.dark-preview .preview-sidebar { background: #0f0f23; }
.dark-preview .preview-main { background: #1e2a4a; }

.logout-btn {
  width: 100%;
  height: 44px;
}

.right-column {
  display: flex;
  flex-direction: column;
}

/* ===== Membership Card ===== */
.membership-card {
  margin-top: 0;
}

.membership-body {
  padding: 20px;
}

.membership-badge {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px;
  background: var(--bg-secondary);
  border-radius: var(--radius-md);
  margin-bottom: 16px;
}

.membership-badge.is-vip {
  background: linear-gradient(135deg, #1a1a2e, #16213e);
  border: 1px solid rgba(255, 215, 0, 0.3);
}

.badge-circle {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: var(--color-gold);
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fff;
  flex-shrink: 0;
}

.badge-info {
  display: flex;
  flex-direction: column;
}

.badge-level {
  font-size: 20px;
  font-weight: 700;
  color: var(--text-primary);
}

.membership-badge.is-vip .badge-level {
  color: #f5c842;
}

.badge-tag {
  font-size: 12px;
  color: var(--text-muted);
  margin-top: 2px;
}

.membership-badge.is-vip .badge-tag {
  color: rgba(255, 255, 255, 0.7);
}

.membership-stats {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-bottom: 16px;
}

.stat-row {
  display: flex;
  flex-direction: column;
  gap: 2px;
  padding: 10px 12px;
  background: var(--bg-secondary);
  border-radius: var(--radius-sm);
}

.stat-label {
  font-size: 11px;
  color: var(--text-muted);
  text-transform: uppercase;
}

.stat-value {
  font-size: 18px;
  font-weight: 700;
  color: var(--text-primary);
}

.discount-value { color: var(--color-success); }
.points-value { color: var(--color-accent); }
.balance-value { color: var(--color-primary); }

.level-progress {
  padding: 12px 0;
}

.progress-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.progress-label {
  font-size: 13px;
  font-weight: 500;
  color: var(--text-primary);
}

.progress-num {
  font-size: 13px;
  color: var(--color-accent);
  font-weight: 600;
}

.progress-bar-wrapper {
  height: 8px;
  background: var(--bg-hover);
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 6px;
}

.progress-bar-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--color-accent), var(--color-gold));
  border-radius: 4px;
  transition: width 0.6s cubic-bezier(0.25, 0.1, 0.25, 1);
}

.progress-bar-fill.max {
  background: linear-gradient(90deg, var(--color-success), #85ce61);
}

.progress-tip {
  font-size: 12px;
  color: var(--text-muted);
}

@media (max-width: 768px) {
  .profile-grid {
    grid-template-columns: 1fr;
  }
  .theme-cards {
    grid-template-columns: 1fr;
  }
}
</style>
