<template>
  <div class="page-wrapper">
    <div class="page-container">
      <div class="page-header">
        <h2>我的优惠券</h2>
        <router-link to="/home" class="back-link">
          <el-icon><ArrowLeft /></el-icon>
          返回首页
        </router-link>
      </div>

      <!-- 可领取的优惠券 -->
      <el-card shadow="never" class="main-card" v-if="availableCoupons.length > 0">
        <template #header><b>可领取优惠券</b></template>
        <div class="coupon-list">
          <div v-for="c in availableCoupons" :key="c.id" class="coupon-item coupon-claimable">
            <div class="coupon-left">
              <span class="coupon-value">{{ formatCouponValue(c) }}</span>
              <span class="coupon-type-label">{{ formatCouponType(c) }}</span>
            </div>
            <div class="coupon-center">
              <div class="coupon-name">{{ c.name || '优惠券' }}</div>
              <div class="coupon-condition">
              <template v-if="c.type === 'FIXED'">满¥{{ c.minOrderAmount || 0 }}减¥{{ c.value }}</template>
              <template v-else>{{ ((1 - c.value) * 10).toFixed(1).replace(/\.0$/, '') }}折</template>
              <template v-if="c.expireDays"> · {{ c.expireDays }}天有效</template>
              <span class="stock-info"> · 剩余{{ c.remainingQty || 0 }}张</span>
            </div>
            </div>
            <div class="coupon-right">
              <el-button type="primary" size="small" :loading="claimingId === c.id" @click="claimCoupon(c)">
                立即领取
              </el-button>
            </div>
          </div>
        </div>
      </el-card>

      <!-- 已拥有的优惠券 -->
      <el-card shadow="never" class="main-card">
        <template #header><b>已拥有优惠券</b></template>
        <div v-loading="loading" style="min-height:120px">
          <el-empty v-if="!loading && coupons.length === 0" description="还没有优惠券，快领取上面的福利！">
            <el-button type="primary" @click="$router.push('/home')">去购票</el-button>
          </el-empty>

          <div v-else class="coupon-list">
            <div v-for="c in coupons" :key="c.id" class="coupon-item" :class="{ 'coupon-used': c.status === 1, 'coupon-expired': c.status === 2 }">
              <div class="coupon-left">
                <span class="coupon-value">{{ formatCouponValue(c) }}</span>
                <span class="coupon-type-label">{{ formatCouponType(c) }}</span>
              </div>
              <div class="coupon-center">
                <div class="coupon-name">{{ c.name || '优惠券' }}</div>
                <div class="coupon-condition">
                <template v-if="c.type === 'FIXED'">满¥{{ c.minOrderAmount || 0 }}减¥{{ c.value }}</template>
                <template v-else>{{ ((1 - c.value) * 10).toFixed(1).replace(/\.0$/, '') }}折</template>
                <template v-if="c.expireTime"> · 有效期至 {{ c.expireTime?.substring(0, 10) }}</template>
              </div>
              </div>
              <div class="coupon-right">
                <el-tag :type="couponStatusTag(c)" size="small">{{ couponStatusLabel(c) }}</el-tag>
              </div>
            </div>
          </div>
        </div>
      </el-card>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { getMyCoupons, getAvailableCoupons, obtainCoupon } from '@/api/coupon'
import { ElMessage } from 'element-plus'
import { ArrowLeft } from '@element-plus/icons-vue'

const coupons = ref([])
const availableCoupons = ref([])
const loading = ref(true)
const claimingId = ref(null)

function formatCouponValue(coupon) {
  const type = coupon.type || coupon.couponType || 'FIXED'
  const value = parseFloat(coupon.value || coupon.couponValue || 0)
  if (type === 'FIXED') return `¥${value}`
  if (type === 'PERCENT') return `${((1 - value) * 10).toFixed(1).replace(/\.0$/, '')}折`
  return String(value)
}

function formatCouponType(coupon) {
  const type = coupon.type || coupon.couponType || 'FIXED'
  const min = coupon.minOrderAmount || 0
  if (type === 'FIXED') return min > 0 ? `满${min}减` : '立减'
  if (type === 'PERCENT') return '折扣'
  return ''
}

function couponStatusTag(coupon) {
  if (coupon.status === 1) return 'primary'
  if (coupon.status === 2) return 'info'
  return 'success'
}

function couponStatusLabel(coupon) {
  if (coupon.status === 1) return '已使用'
  if (coupon.status === 2) return '已过期'
  return '可用'
}

async function claimCoupon(coupon) {
  claimingId.value = coupon.id
  try {
    await obtainCoupon(coupon.id)
    ElMessage.success('领取成功！')
    await loadAll()
  } catch (err) {
    ElMessage.error(err?.response?.data?.message || '领取失败')
  } finally {
    claimingId.value = null
  }
}

async function loadAll() {
  loading.value = true
  try {
    const [myRes, availRes] = await Promise.all([
      getMyCoupons(),
      getAvailableCoupons()
    ])
    coupons.value = myRes.data || []
    // 过滤掉已领取的优惠券
    const myCouponIds = new Set(coupons.value.map(c => c.couponId).filter(Boolean))
    availableCoupons.value = (availRes.data || []).filter(c => !myCouponIds.has(c.id) && c.remainingQty > 0)
  } catch {
    coupons.value = []
    availableCoupons.value = []
  } finally {
    loading.value = false
  }
}

onMounted(loadAll)
</script>

<style scoped>
.page-wrapper {
  min-height: 100vh;
  background: var(--bg-secondary);
}

.page-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 24px;
}

.page-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

.page-header h2 {
  font-size: 22px;
  font-weight: 700;
  color: var(--text-primary);
}

.back-link {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 13px;
  color: var(--text-muted);
  transition: color 0.2s;
}

.back-link:hover {
  color: var(--color-primary);
}

.main-card {
  max-width: 700px;
}

.coupon-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.coupon-item {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px 20px;
  border-radius: var(--radius-md);
  background: var(--bg-secondary);
  border: 1px solid var(--border-light);
  transition: all 0.2s;
}

.coupon-item:hover {
  border-color: var(--color-primary);
  box-shadow: var(--shadow-light);
}

.coupon-left {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-width: 80px;
  padding: 8px;
  background: var(--color-primary);
  color: #fff;
  border-radius: var(--radius-md);
}

.coupon-value {
  font-size: 18px;
  font-weight: 700;
}

.coupon-type-label {
  font-size: 11px;
  opacity: 0.85;
  margin-top: 2px;
}

.coupon-center {
  flex: 1;
  min-width: 0;
}

.coupon-name {
  font-size: 15px;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 4px;
}

.coupon-condition {
  font-size: 12px;
  color: var(--text-muted);
}

.coupon-right {
  flex-shrink: 0;
}

.coupon-used {
  opacity: 0.55;
}

.coupon-expired {
  opacity: 0.4;
}

.coupon-claimable {
  border-color: var(--color-primary);
  background: linear-gradient(135deg, rgba(64,158,255,0.04), rgba(64,158,255,0.01));
}

.stock-info {
  color: var(--color-danger);
}

@media (max-width: 768px) {
  .page-container {
    padding: 16px;
  }
  .coupon-item {
    flex-wrap: wrap;
    gap: 12px;
  }
}
</style>
