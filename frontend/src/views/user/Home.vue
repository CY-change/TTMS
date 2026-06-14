<template>
  <div class="home-page">

    <!-- ===== 电影轮播 Hero Carousel ===== -->
    <section class="carousel" v-if="hotMovies.length > 0">
      <div class="carousel-track" :style="{ transform: `translateX(-${currentIndex * 100}%)` }">
        <div
          v-for="movie in hotMovies"
          :key="movie.id"
          class="carousel-slide"
          @click="$router.push(`/movie/${movie.id}`)"
        >
          <img
            class="carousel-bg"
            :src="movie.poster || movie.posterUrl"
            :alt="movie.name || movie.movieName"
            @error="(e) => e.target.style.display='none'"
          />
          <div class="carousel-gradient"></div>
          <div class="carousel-content">
            <span class="carousel-badge">热映推荐</span>
            <h1 class="carousel-title font-display">{{ movie.name || movie.movieName }}</h1>
            <div class="carousel-meta">
              <span class="carousel-rating" v-if="movie.rating">
                <el-icon :size="16"><StarFilled /></el-icon>
                {{ movie.rating }}
              </span>
              <span class="carousel-genre" v-if="movie.genre">{{ movie.genre }}</span>
              <span class="carousel-duration" v-if="movie.duration">{{ movie.duration }}分钟</span>
            </div>
            <p class="carousel-desc" v-if="movie.description">{{ truncateText(movie.description, 120) }}</p>
            <el-button type="primary" size="large" round class="carousel-btn" @click.stop="$router.push(`/movie/${movie.id}`)">
              立即购票
            </el-button>
          </div>
        </div>
      </div>

      <!-- 箭头 -->
      <button class="carousel-arrow carousel-prev" @click.stop="prevSlide">
        <el-icon :size="24"><ArrowLeft /></el-icon>
      </button>
      <button class="carousel-arrow carousel-next" @click.stop="nextSlide">
        <el-icon :size="24"><ArrowRight /></el-icon>
      </button>

      <!-- 指示点 -->
      <div class="carousel-dots">
        <span
          v-for="(movie, idx) in hotMovies"
          :key="movie.id"
          class="carousel-dot"
          :class="{ active: idx === currentIndex }"
          @click.stop="goToSlide(idx)"
        ></span>
      </div>

      <!-- 搜索栏 -->
      <div class="carousel-search">
        <el-input
          v-model="searchKeyword"
          size="large"
          placeholder="搜索您想看的电影..."
          :prefix-icon="Search"
          class="search-input"
          @keyup.enter="handleSearch"
        >
          <template #append>
            <el-button :icon="Search" @click="handleSearch">搜索</el-button>
          </template>
        </el-input>
      </div>
    </section>

    <!-- 无热门影片时的默认Hero -->
    <section class="hero-banner" v-else>
      <div class="hero-content">
        <h1 class="hero-title">光影世界，由此开启</h1>
        <p class="hero-subtitle">最新大片、经典佳作，尽在TTMS</p>
        <div class="hero-search">
          <el-input
            v-model="searchKeyword"
            size="large"
            placeholder="搜索您想看的电影..."
            :prefix-icon="Search"
            class="hero-search-input"
            @keyup.enter="handleSearch"
          >
            <template #append>
              <el-button :icon="Search" @click="handleSearch">搜索</el-button>
            </template>
          </el-input>
        </div>
      </div>
      <div class="hero-overlay"></div>
    </section>

    <!-- ===== 卖品套餐 ===== -->
    <section class="combo-section" v-if="combos.length > 0">
      <div class="main-content">
        <div class="section-header">
          <div class="section-title-group">
            <h2 class="section-title">
              <el-icon :size="24" color="var(--color-accent)"><ShoppingBag /></el-icon>
              超值套餐
            </h2>
            <span class="section-count">{{ combos.length }}款套餐可选</span>
          </div>
        </div>
        <div class="combo-scroll">
          <div class="combo-card" v-for="combo in combos" :key="combo.id">
            <div class="combo-img-box">
              <img
                :src="combo.imageUrl || defaultComboImg"
                :alt="combo.name"
                class="combo-img"
                @error="(e) => e.target.src = defaultComboImg"
              />
              <div class="combo-badge" v-if="combo.originalPrice && combo.originalPrice > combo.price">
                省¥{{ (combo.originalPrice - combo.price).toFixed(0) }}
              </div>
            </div>
            <div class="combo-body">
              <h4 class="combo-name">{{ combo.name }}</h4>
              <p class="combo-desc" v-if="combo.description">{{ combo.description }}</p>
              <p class="combo-items" v-if="combo.snacks && combo.snacks.length">
                <template v-for="(sn, idx) in combo.snacks" :key="sn.id">
                  {{ sn.name }}<span v-if="idx < combo.snacks.length - 1"> + </span>
                </template>
              </p>
              <div class="combo-footer">
                <span class="combo-price">
                  <em>¥{{ combo.price }}</em>
                  <s v-if="combo.originalPrice && combo.originalPrice > combo.price">¥{{ combo.originalPrice }}</s>
                </span>
                <el-button size="small" type="danger" round @click.stop="buyCombo(combo)">购买</el-button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===== 正在热映 ===== -->
    <div class="main-content">
      <div class="section-header">
        <div class="section-title-group">
          <h2 class="section-title">
            <el-icon :size="24" color="var(--color-primary)"><VideoCameraFilled /></el-icon>
            正在热映
          </h2>
          <span class="section-count">共 {{ filteredMovies.length }} 部影片</span>
        </div>
        <div class="section-actions">
          <el-radio-group v-model="sortBy" size="small">
            <el-radio-button value="default">默认</el-radio-button>
            <el-radio-button value="rating">评分最高</el-radio-button>
            <el-radio-button value="price">价格最低</el-radio-button>
          </el-radio-group>
        </div>
      </div>

      <!-- Loading -->
      <div v-if="loading" class="loading-container">
        <el-skeleton :rows="3" animated />
        <div class="skeleton-grid">
          <el-skeleton v-for="i in 8" :key="i" animated>
            <template #template>
              <el-skeleton-item variant="image" style="height: 240px" />
              <el-skeleton-item variant="text" style="margin-top: 8px" />
              <el-skeleton-item variant="text" style="width: 60%" />
            </template>
          </el-skeleton>
        </div>
      </div>

      <!-- Empty -->
      <el-empty
        v-else-if="filteredMovies.length === 0"
        description="暂无影片数据"
        :image-size="200"
      />

      <!-- Movie grid -->
      <div v-else class="movie-grid">
        <MovieCard
          v-for="movie in filteredMovies"
          :key="movie.id"
          :movie="movie"
          @click="$router.push(`/movie/${movie.id}`)"
        />
      </div>
    </div>

    <!-- 套餐购买 Dialog -->
    <el-dialog v-model="comboDialogVisible" title="确认购买" width="400px" :close-on-click-modal="false" center>
      <div class="combo-buy-content" v-if="buyingCombo">
        <div class="combo-buy-name">{{ buyingCombo.name }}</div>
        <div class="combo-buy-items" v-if="buyingCombo.snacks && buyingCombo.snacks.length">
          <span v-for="sn in buyingCombo.snacks" :key="sn.id" class="combo-buy-tag">{{ sn.name }}</span>
        </div>
        <div class="combo-buy-price">
          <span class="combo-buy-label">应付金额</span>
          <em>¥{{ buyingCombo.price }}</em>
        </div>
      </div>
      <template #footer>
        <el-button @click="comboDialogVisible = false">取消</el-button>
        <el-button type="danger" :loading="comboBuying" @click="confirmBuyCombo">
          确认支付 ¥{{ buyingCombo?.price }}
        </el-button>
      </template>
    </el-dialog>

    <!-- Footer -->
    <footer class="home-footer">
      <p>TTMS 智能影院综合管理系统 &copy; 2024</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { getMovieList, searchMovies, getHotMovies } from '@/api/movie'
import { getPublicCombos, orderCombo } from '@/api/snack'
import { ElMessage } from 'element-plus'
import { Search, VideoCameraFilled, StarFilled, ArrowLeft, ArrowRight, ShoppingBag } from '@element-plus/icons-vue'
import MovieCard from '@/components/MovieCard.vue'

const route = useRoute()
const router = useRouter()

const movies = ref([])
const hotMovies = ref([])
const combos = ref([])
const buyingCombo = ref(null)
const comboDialogVisible = ref(false)
const comboBuying = ref(false)
const loading = ref(true)
const searchKeyword = ref('')
const sortBy = ref('default')
const currentIndex = ref(0)
let autoTimer = null

const defaultComboImg = 'data:image/svg+xml,' + encodeURIComponent(`
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="140" viewBox="0 0 200 140">
  <rect fill="#1a1a2e" width="200" height="140"/>
  <text fill="#7a8096" font-family="Arial" font-size="12" text-anchor="middle" x="100" y="75">套餐图片</text>
</svg>
`)

const filteredMovies = computed(() => {
  let list = [...movies.value]
  if (sortBy.value === 'rating') {
    list.sort((a, b) => (b.rating || 0) - (a.rating || 0))
  } else if (sortBy.value === 'price') {
    list.sort((a, b) => (a.price || 0) - (b.price || 0))
  }
  if (searchKeyword.value) {
    const kw = searchKeyword.value.toLowerCase()
    list = list.filter(m =>
      m.name?.toLowerCase().includes(kw) ||
      m.genre?.toLowerCase().includes(kw) ||
      m.director?.toLowerCase().includes(kw)
    )
  }
  return list
})

function truncateText(text, max) {
  if (!text) return ''
  return text.length > max ? text.slice(0, max) + '...' : text
}

function nextSlide() {
  if (hotMovies.value.length === 0) return
  currentIndex.value = (currentIndex.value + 1) % hotMovies.value.length
}

function prevSlide() {
  if (hotMovies.value.length === 0) return
  currentIndex.value = (currentIndex.value - 1 + hotMovies.value.length) % hotMovies.value.length
}

function goToSlide(idx) {
  currentIndex.value = idx
  resetAutoPlay()
}

function startAutoPlay() {
  stopAutoPlay()
  autoTimer = setInterval(nextSlide, 5000)
}

function stopAutoPlay() {
  if (autoTimer) { clearInterval(autoTimer); autoTimer = null }
}

function resetAutoPlay() {
  stopAutoPlay()
  startAutoPlay()
}

async function fetchHotMovies() {
  try {
    const res = await getHotMovies()
    hotMovies.value = res.data || []
    if (hotMovies.value.length > 0) {
      startAutoPlay()
    }
  } catch (err) {
    hotMovies.value = []
  }
}

async function fetchMovies(keyword) {
  loading.value = true
  try {
    if (keyword) {
      const res = await searchMovies(keyword)
      movies.value = res.data || []
    } else {
      const res = await getMovieList({ page: 1, size: 100 })
      movies.value = res.data?.records || res.data || []
    }
  } catch (err) {
    movies.value = []
  } finally {
    loading.value = false
  }
}

function handleSearch() {
  if (searchKeyword.value.trim()) {
    fetchMovies(searchKeyword.value.trim())
  }
}

watch(route, (to) => {
  if (to.query.keyword) {
    searchKeyword.value = to.query.keyword
    fetchMovies(to.query.keyword)
  }
})

async function fetchCombos() {
  try {
    const res = await getPublicCombos()
    combos.value = res.data || []
  } catch {
    combos.value = []
  }
}

function buyCombo(combo) {
  buyingCombo.value = combo
  comboDialogVisible.value = true
}

async function confirmBuyCombo() {
  if (!buyingCombo.value) return
  comboBuying.value = true
  try {
    await orderCombo(buyingCombo.value.id)
    ElMessage({ message: '购买成功！请至前台取餐', type: 'success', duration: 800 })
    comboDialogVisible.value = false
    buyingCombo.value = null
  } catch (err) {
    ElMessage({ message: err?.response?.data?.message || '购买失败', type: 'error', duration: 800 })
  } finally {
    comboBuying.value = false
  }
}

onMounted(() => {
  fetchHotMovies()
  fetchCombos()
  if (route.query.keyword) {
    searchKeyword.value = route.query.keyword
    fetchMovies(route.query.keyword)
  } else {
    fetchMovies()
  }
})

onUnmounted(() => {
  stopAutoPlay()
})
</script>

<style scoped>
.home-page {
  min-height: 100vh;
  background: var(--bg-secondary);
}

/* ===== 电影轮播 Carousel ===== */
.carousel {
  position: relative;
  width: 100%;
  height: 520px;
  overflow: hidden;
}

.carousel-track {
  display: flex;
  height: 100%;
  transition: transform 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}

.carousel-slide {
  position: relative;
  min-width: 100%;
  height: 100%;
  cursor: pointer;
}

.carousel-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 20%;
}

.carousel-gradient {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to right,
    rgba(0, 0, 0, 0.75) 0%,
    rgba(0, 0, 0, 0.4) 50%,
    rgba(0, 0, 0, 0.2) 100%
  );
  background: linear-gradient(
    to top,
    rgba(0, 0, 0, 0.85) 0%,
    rgba(0, 0, 0, 0.2) 50%,
    rgba(0, 0, 0, 0.5) 100%
  );
}

.carousel-content {
  position: absolute;
  bottom: 80px;
  left: 80px;
  max-width: 560px;
  z-index: 2;
  animation: fadeInUp 0.6s ease;
}

@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

.carousel-badge {
  display: inline-block;
  background: var(--color-accent, #ff6b35);
  color: #fff;
  padding: 4px 14px;
  border-radius: 20px;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 1px;
  margin-bottom: 12px;
}

.carousel-title {
  font-size: 44px;
  font-weight: 800;
  color: #fff;
  margin-bottom: 12px;
  text-shadow: 0 2px 12px rgba(0,0,0,0.5);
  line-height: 1.25;
}

.carousel-meta {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 12px;
}

.carousel-rating {
  display: flex;
  align-items: center;
  gap: 4px;
  color: #f5a623;
  font-size: 16px;
  font-weight: 700;
}

.carousel-genre,
.carousel-duration {
  color: rgba(255,255,255,0.8);
  font-size: 14px;
}

.carousel-desc {
  color: rgba(255,255,255,0.7);
  font-size: 14px;
  line-height: 1.6;
  margin-bottom: 20px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.carousel-btn {
  font-size: 16px;
  padding: 12px 36px;
}

/* 箭头 */
.carousel-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: none;
  background: rgba(255,255,255,0.12);
  backdrop-filter: blur(6px);
  color: #fff;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 3;
  transition: background 0.3s;
}

.carousel-arrow:hover {
  background: rgba(255,255,255,0.25);
}

.carousel-prev { left: 20px; }
.carousel-next { right: 20px; }

/* 指示点 */
.carousel-dots {
  position: absolute;
  bottom: 28px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 10px;
  z-index: 3;
}

.carousel-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(255,255,255,0.4);
  cursor: pointer;
  transition: all 0.3s;
}

.carousel-dot.active {
  background: #fff;
  width: 28px;
  border-radius: 5px;
}

/* 搜索栏覆盖 */
.carousel-search {
  position: absolute;
  top: 24px;
  right: 24px;
  width: 300px;
  z-index: 3;
}

.search-input :deep(.el-input__wrapper) {
  background: rgba(255,255,255,0.12) !important;
  border: 1px solid rgba(255,255,255,0.2) !important;
  border-radius: 24px !important;
  box-shadow: none !important;
}

.search-input :deep(.el-input__inner) {
  color: #fff !important;
}

.search-input :deep(.el-input__inner::placeholder) {
  color: rgba(255,255,255,0.55) !important;
}

.search-input :deep(.el-input-group__append) {
  background: var(--color-primary);
  border: none;
  border-radius: 0 24px 24px 0;
  color: #fff;
}

/* ===== 默认Hero（无热门影片时）===== */
.hero-banner {
  position: relative;
  height: 380px;
  background: var(--bg-primary);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse at 20% 50%, var(--color-primary) 0%, transparent 50%),
    radial-gradient(ellipse at 80% 50%, var(--color-accent) 0%, transparent 40%);
  opacity: 0.04;
  pointer-events: none;
}

[data-theme='dark'] .hero-overlay {
  opacity: 0.08;
}

.hero-content {
  position: relative;
  z-index: 1;
  text-align: center;
  padding: 0 24px;
}

.hero-title {
  font-size: 42px;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 12px;
  letter-spacing: -0.022em;
}

.hero-subtitle {
  font-size: 18px;
  color: var(--text-secondary);
  margin-bottom: 36px;
}

.hero-search {
  max-width: 560px;
  margin: 0 auto;
}

.hero-search-input :deep(.el-input__wrapper) {
  background: var(--bg-card) !important;
  border: 1px solid var(--border-color) !important;
  border-radius: var(--radius-pill) !important;
  box-shadow: var(--shadow-light) !important;
  padding: 4px 16px;
}

.hero-search-input :deep(.el-input__inner) {
  color: var(--text-primary) !important;
}

.hero-search-input :deep(.el-input__inner::placeholder) {
  color: var(--text-secondary) !important;
}

.hero-search-input :deep(.el-input-group__append) {
  background: var(--color-primary);
  border: none;
  border-radius: 0 var(--radius-pill) var(--radius-pill) 0;
  color: #fff;
}

/* ===== Main Content ===== */
.main-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 32px 24px;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 24px;
  flex-wrap: wrap;
  gap: 12px;
}

.section-title-group {
  display: flex;
  align-items: center;
  gap: 12px;
}

.section-title {
  font-size: 22px;
  font-weight: 700;
  color: var(--text-primary);
  display: flex;
  align-items: center;
  gap: 8px;
}

.section-count {
  font-size: 13px;
  color: var(--text-muted);
}

/* Movie grid */
.movie-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 20px;
}

.loading-container { padding: 16px 0; }

.skeleton-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 20px;
  margin-top: 24px;
}

/* ===== Combo Section ===== */
.combo-section {
  background: var(--bg-primary);
  border-top: 1px solid var(--border-light);
  border-bottom: 1px solid var(--border-light);
  padding: 16px 0;
}

.combo-scroll {
  display: flex;
  gap: 16px;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: thin;
  padding-bottom: 8px;
  padding-left: 2px;
}

.combo-scroll::-webkit-scrollbar {
  height: 4px;
}

.combo-scroll::-webkit-scrollbar-thumb {
  background: var(--border-color);
  border-radius: 2px;
}

.combo-card {
  flex: 0 0 200px;
  scroll-snap-align: start;
  background: var(--bg-card);
  border-radius: var(--radius-lg);
  overflow: hidden;
  border: 1px solid var(--border-light);
  box-shadow: var(--shadow-light);
  transition: all 0.2s ease;
  cursor: pointer;
}

.combo-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-card-hover);
  border-color: var(--color-accent);
}

.combo-img-box {
  position: relative;
  height: 130px;
  overflow: hidden;
  background: var(--bg-secondary);
}

.combo-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.combo-card:hover .combo-img {
  transform: scale(1.05);
}

.combo-badge {
  position: absolute;
  top: 8px;
  right: 8px;
  background: var(--color-danger);
  color: #fff;
  font-size: 11px;
  font-weight: 700;
  padding: 3px 8px;
  border-radius: 12px;
  line-height: 1;
}

.combo-body {
  padding: 12px;
}

.combo-name {
  font-size: 14px;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 4px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.combo-desc {
  font-size: 12px;
  color: var(--text-muted);
  margin-bottom: 6px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  line-height: 1.4;
}

.combo-items {
  font-size: 11px;
  color: var(--text-secondary);
  margin-bottom: 8px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.combo-footer {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
}

.combo-price em {
  font-size: 18px;
  font-weight: 800;
  font-style: normal;
  color: var(--color-accent);
}

.combo-price s {
  font-size: 11px;
  color: var(--text-muted);
  margin-left: 6px;
}

/* ===== Combo Buy Dialog ===== */
.combo-buy-content {
  text-align: center;
  padding: 8px 0;
}

.combo-buy-name {
  font-size: 18px;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 12px;
}

.combo-buy-items {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 6px;
  margin-bottom: 16px;
}

.combo-buy-tag {
  display: inline-block;
  padding: 4px 12px;
  background: var(--bg-secondary);
  border-radius: var(--radius-pill);
  font-size: 12px;
  color: var(--text-secondary);
}

.combo-buy-price {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  padding: 12px 16px;
  background: var(--bg-secondary);
  border-radius: var(--radius-md);
}

.combo-buy-label {
  font-size: 14px;
  color: var(--text-muted);
}

.combo-buy-price em {
  font-size: 24px;
  font-weight: 800;
  font-style: normal;
  color: var(--color-accent);
}

/* Footer */
.home-footer {
  text-align: center;
  padding: 32px 24px;
  color: var(--text-muted);
  font-size: 13px;
  border-top: 1px solid var(--border-light);
  margin-top: 24px;
}

@media (max-width: 768px) {
  .carousel { height: 360px; }
  .carousel-content { left: 24px; right: 24px; bottom: 60px; max-width: none; }
  .carousel-title { font-size: 28px; }
  .carousel-search { display: none; }
  .carousel-arrow { display: none; }
  .hero-banner { height: 260px; }
  .hero-title { font-size: 28px; }
  .section-header { flex-direction: column; align-items: flex-start; }
}
</style>
