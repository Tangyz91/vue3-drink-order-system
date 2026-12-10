<script setup>
import { ref, computed, watch, useTemplateRef } from 'vue'

// 1. 飲料菜單（含圖片與清爽標籤）
const menuItems = [
  {
    name: '招牌珍珠奶茶',
    price: 55,
    tag: '經典人氣',
    img: '/images/boba tea.jpg'
  },
  {
    name: '海鹽芝士青茶',
    price: 50,
    tag: '夏日推薦',
    img: '/images/cheese foam tea.jpg'
  },
  {
    name: '翡翠檸檬綠茶',
    price: 50,
    tag: '酸甜解膩',
    img: '/images/iced oolong tea.jpg'
  },
  {
    name: 'Oreo香濃奶昔',
    price: 65,
    tag: '濃醇鮮奶',
    img: '/images/Orec milkshake.jpg'
  },
  {
    name: '冰萃百香雙響',
    price: 60,
    tag: '果香滿分',
    img: '/images/fruit iced tea.jpg'
  },
  {
    name: '草莓波霸鮮奶',
    price: 70,
    tag: '鮮採莓果',
    img: '/images/berry boba tea.jpg'
  }
]

const sugarOptions = ['正常糖', '少糖', '半糖', '微糖', '無糖']
const iceOptions = ['正常冰', '少冰', '微冰', '去冰', '溫熱']
const toppingOptions = [
  { name: '珍珠', price: 10 },
  { name: '椰果', price: 10 },
  { name: '奶蓋', price: 20 }
]

// 2. 表單與購物車狀態
const customerName = ref('')
const selectedDrink = ref(menuItems[0].name)
const selectedSugar = ref('微糖')
const selectedIce = ref('微冰')
const selectedToppings = ref([])
const quantity = ref(1)

// Vue 3.5 useTemplateRef()
const nameInputRef = useTemplateRef('customer-input')
const cartBtnRef = useTemplateRef('cart-btn')

// 3. localStorage 自動存檔
const STORAGE_KEY = 'summer-drink-cart-v1'
const orders = ref(JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]'))

// 4. 篩選與動畫狀態
const searchKeyword = ref('')
const filterSugar = ref('全部')
const flyingItem = ref(null)
const cartBounce = ref(false)

const currentDrinkObj = computed(
  () => menuItems.find((item) => item.name === selectedDrink.value) || menuItems[0]
)

// 點選菜單卡片快速切換飲料
function selectDrinkCard(name) {
  selectedDrink.value = name
  nameInputRef.value?.focus()
}

// 觸發飛入購物車動畫
function triggerFlyAnimation(event) {
  const btnRect = event.currentTarget.getBoundingClientRect()
  const cartRect = cartBtnRef.value?.getBoundingClientRect()
  if (!cartRect) return

  flyingItem.value = {
    img: currentDrinkObj.value.img,
    startX: btnRect.left + btnRect.width / 2 - 24,
    startY: btnRect.top - 10,
    dx: cartRect.left + cartRect.width / 2 - (btnRect.left + btnRect.width / 2),
    dy: cartRect.top + cartRect.height / 2 - btnRect.top
  }

  setTimeout(() => {
    flyingItem.value = null
    cartBounce.value = true
    setTimeout(() => (cartBounce.value = false), 350)
  }, 550)
}

// 5. 加入購物車
function addOrder(event) {
  if (!customerName.value) {
    alert('請先輸入訂購人姓名！')
    nameInputRef.value?.focus()
    return
  }
  if (!quantity.value || quantity.value < 1) {
    quantity.value = 1
    return
  }

  const toppingsPrice = selectedToppings.value.reduce((sum, name) => {
    const found = toppingOptions.find((t) => t.name === name)
    return sum + (found ? found.price : 0)
  }, 0)

  const unitPrice = currentDrinkObj.value.price + toppingsPrice

  orders.value.push({
    id: Date.now(),
    customer: customerName.value,
    drink: currentDrinkObj.value.name,
    img: currentDrinkObj.value.img,
    sugar: selectedSugar.value,
    ice: selectedIce.value,
    toppings: [...selectedToppings.value],
    quantity: quantity.value,
    subtotal: unitPrice * quantity.value
  })

  triggerFlyAnimation(event)

  // 重置欄位並自動 Focus 回訂購人輸入框
  customerName.value = ''
  selectedToppings.value = []
  quantity.value = 1
  nameInputRef.value?.focus()
}

function removeOrder(id) {
  orders.value = orders.value.filter((order) => order.id !== id)
}

function clearAllOrders() {
  if (confirm('確定要清空購物車內所有飲品嗎？')) {
    orders.value = []
  }
}

// 結帳成功提示狀態與函式
const checkoutNotice = ref(null)

function checkoutOrders() {
  if (orders.value.length === 0) return

  const summary = {
    cups: totalCups.value,
    amount: totalAmount.value,
    isFreeShipping: totalAmount.value >= 200
  }

  // 清空購物車並顯示結帳成功提示
  orders.value = []
  checkoutNotice.value = summary

  // 4 秒後自動隱藏提示（也可手動按關閉）
  setTimeout(() => {
    checkoutNotice.value = null
  }, 4000)
}

// 6. computed() 計算篩選清單、總杯數、總金額
const filteredOrders = computed(() =>
  orders.value.filter((o) => {
    const matchText =
      o.customer.includes(searchKeyword.value) || o.drink.includes(searchKeyword.value)
    const matchSugar = filterSugar.value === '全部' || o.sugar === filterSugar.value
    return matchText && matchSugar
  })
)

const totalCups = computed(() => orders.value.reduce((sum, o) => sum + o.quantity, 0))
const totalAmount = computed(() => orders.value.reduce((sum, o) => sum + o.subtotal, 0))

// 7. watch() 深度監聽自動存入 localStorage
watch(
  orders,
  (newVal) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(newVal))
  },
  { deep: true }
)
</script>

<template>
  <div class="summer-bg min-vh-100 pb-5">
    <!-- 飛入購物車動畫小圖 -->
    <img
      v-if="flyingItem"
      :src="flyingItem.img"
      class="fly-ball"
      :style="{
        left: flyingItem.startX + 'px',
        top: flyingItem.startY + 'px',
        '--dx': flyingItem.dx + 'px',
        '--dy': flyingItem.dy + 'px'
      }"
    />

    <!-- 頂部導覽列（Uber Eats 風格） -->
    <nav class="navbar sticky-top bg-white/90 shadow-sm px-3 px-md-5 py-3 mb-4 nav-blur">
      <div class="container-xl d-flex justify-content-between align-items-center">
        <div class="d-flex align-items-center gap-2">
          <span class="fs-3">🧊</span>
          <div>
            <h1 class="h5 fw-bold mb-0 text-sky-dark">Breeze Tea 蔚藍手搖飲</h1>
            <small class="text-muted">夏日限定・線上客製點單系統</small>
          </div>
        </div>

        <!-- 右上角購物車狀態膠囊 -->
        <a
          ref="cart-btn"
          href="#cart-section"
          class="btn btn-sky rounded-pill px-3 py-2 d-flex align-items-center gap-2 shadow-sm text-decoration-none"
          :class="{ 'cart-pop': cartBounce }"
        >
          <span>🛒 購物車</span>
          <span class="badge bg-white text-sky-dark rounded-pill">{{ totalCups }} 杯</span>
          <span class="fw-bold">${{ totalAmount }}</span>
        </a>
      </div>
    </nav>

    <div class="container-xl">
      <div class="row g-4">
        <!-- 左側：飲料照片牆 + 客製化選項 -->
        <div class="col-lg-7">
          <h2 class="h6 fw-bold text-sky-dark mb-3">1. 點選飲品（點擊卡片快速選擇）</h2>
          <div class="row g-3 mb-4">
            <div v-for="item in menuItems" :key="item.name" class="col-6 col-md-4">
              <div
                class="card h-100 border-0 shadow-sm drink-card"
                :class="{ 'selected-card': selectedDrink === item.name }"
                @click="selectDrinkCard(item.name)"
              >
                <div class="position-relative">
                  <img :src="item.img" :alt="item.name" class="card-img-top drink-img" />
                  <span class="badge bg-sky-light text-sky-dark position-absolute top-0 start-0 m-2">
                    {{ item.tag }}
                  </span>
                </div>
                <div class="card-body p-2 text-center">
                  <div class="fw-bold text-dark small">{{ item.name }}</div>
                  <div class="text-sky-primary fw-bold">${{ item.price }}</div>
                </div>
              </div>
            </div>
          </div>

          <!-- 客製化表單卡片 -->
          <div class="card border-0 shadow-sm rounded-4">
            <div class="card-body p-4">
              <div class="d-flex align-items-center gap-3 mb-3 pb-3 border-bottom">
                <img :src="currentDrinkObj.img" class="preview-thumb rounded-3" />
                <div>
                  <span class="badge bg-sky-light text-sky-dark mb-1">目前選擇</span>
                  <h3 class="h5 fw-bold mb-0">
                    {{ currentDrinkObj.name }}
                    <span class="text-sky-primary fs-6">(${{ currentDrinkObj.price }})</span>
                  </h3>
                </div>
              </div>

              <div class="row g-3">
                <div class="col-md-7">
                  <label class="form-label small fw-bold text-secondary">訂購人姓名</label>
                  <input
                    ref="customer-input"
                    v-model.trim="customerName"
                    type="text"
                    class="form-control bg-light border-0"
                    placeholder="輸入名字（自動去空白）"
                  />
                </div>
                <div class="col-md-5">
                  <label class="form-label small fw-bold text-secondary">購買杯數</label>
                  <input
                    v-model.number="quantity"
                    type="number"
                    min="1"
                    max="99"
                    class="form-control bg-light border-0"
                  />
                </div>

                <!-- 甜度 Radio -->
                <div class="col-12">
                  <label class="form-label small fw-bold text-secondary d-block">甜度選擇</label>
                  <div
                    v-for="sugar in sugarOptions"
                    :key="sugar"
                    class="form-check form-check-inline"
                  >
                    <input
                      :id="'s-' + sugar"
                      v-model="selectedSugar"
                      class="form-check-input"
                      type="radio"
                      :value="sugar"
                    />
                    <label class="form-check-label small" :for="'s-' + sugar">{{ sugar }}</label>
                  </div>
                </div>

                <!-- 冰塊 Radio -->
                <div class="col-12">
                  <label class="form-label small fw-bold text-secondary d-block">冰塊選擇</label>
                  <div v-for="ice in iceOptions" :key="ice" class="form-check form-check-inline">
                    <input
                      :id="'i-' + ice"
                      v-model="selectedIce"
                      class="form-check-input"
                      type="radio"
                      :value="ice"
                    />
                    <label class="form-check-label small" :for="'i-' + ice">{{ ice }}</label>
                  </div>
                </div>

                <!-- 加料 Checkbox -->
                <div class="col-12">
                  <label class="form-label small fw-bold text-secondary d-block">加料配料</label>
                  <div
                    v-for="top in toppingOptions"
                    :key="top.name"
                    class="form-check form-check-inline"
                  >
                    <input
                      :id="'t-' + top.name"
                      v-model="selectedToppings"
                      class="form-check-input"
                      type="checkbox"
                      :value="top.name"
                    />
                    <label class="form-check-label small" :for="'t-' + top.name">
                      {{ top.name }} (+${{ top.price }})
                    </label>
                  </div>
                </div>

                <div class="col-12 pt-2">
                  <button
                    type="button"
                    class="btn btn-sky w-100 py-2 rounded-pill fw-bold shadow-sm"
                    @click="addOrder"
                  >
                    ＋ 加入購物車
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- 右側：Uber Eats 風格購物車清單 -->
        <div id="cart-section" class="col-lg-5">
        <!-- 結帳成功提示框 -->
          <div
            v-if="checkoutNotice"
            class="alert alert-success alert-dismissible fade show rounded-4 shadow-sm mb-3"
            role="alert"
          >
            <div class="fw-bold">🎉 結帳成功！感謝您的訂購</div>
            <div class="small mt-1">
              本次共結帳 <strong>{{ checkoutNotice.cups }}</strong> 杯，總金額
              <strong>NT$ {{ checkoutNotice.amount }}</strong>
              <span v-if="checkoutNotice.isFreeShipping">（已享免運優惠）</span>
            </div>
            <button
              type="button"
              class="btn-close"
              @click="checkoutNotice = null"
            ></button>
          </div>
          <!-- 滿 200 免運進度卡 (:class 動態高亮) -->
          <div
            class="card border-0 shadow-sm rounded-4 mb-3 p-3 transition-all"
            :class="totalAmount >= 200 ? 'bg-success-subtle border border-success' : 'bg-white'"
          >
            <div class="d-flex justify-content-between align-items-center">
              <div>
                <div class="small text-muted">購物車總計（{{ totalCups }} 杯）</div>
                <div class="fs-4 fw-bold text-dark">NT$ {{ totalAmount }}</div>
              </div>
              <span v-if="totalAmount >= 200" class="badge bg-success px-3 py-2 rounded-pill">
                🎉 免運達標！
              </span>
              <span v-else class="badge bg-sky-light text-sky-dark px-3 py-2 rounded-pill">
                差 ${{ 200 - totalAmount }} 免運
              </span>
            </div>
          </div>

          <!-- 購物車明細卡片 -->
          <div class="card border-0 shadow-sm rounded-4">
            <div class="card-body p-3">
              <div class="d-flex justify-content-between align-items-center mb-3">
                <h2 class="h6 fw-bold mb-0 text-sky-dark">🛒 您的購物車明細</h2>
                <button
                  type="button"
                  class="btn btn-sm btn-outline-danger rounded-pill px-3"
                  :disabled="orders.length === 0"
                  @click="clearAllOrders"
                >
                  清空
                </button>
              </div>

              <!-- 搜尋與甜度篩選 -->
              <div class="row g-2 mb-3">
                <div class="col-7">
                  <input
                    v-model.trim="searchKeyword"
                    type="text"
                    class="form-control form-control-sm bg-light border-0"
                    placeholder="🔍 搜尋訂購人或飲料..."
                  />
                </div>
                <div class="col-5">
                  <select
                    v-model="filterSugar"
                    class="form-select form-select-sm bg-light border-0"
                  >
                    <option value="全部">全部甜度</option>
                    <option v-for="s in sugarOptions" :key="s" :value="s">{{ s }}</option>
                  </select>
                </div>
              </div>

              <!-- 空狀態提示 (v-if) -->
              <div v-if="orders.length === 0" class="text-center py-5 text-muted">
                <div class="fs-1 mb-2">🥤</div>
                <p class="mb-0 fw-semibold">購物車還是空的喔</p>
                <small>快從左邊選一杯消暑手搖飲吧！</small>
              </div>

              <div v-else-if="filteredOrders.length === 0" class="text-center py-4 text-muted small">
                找不到符合條件的飲品
              </div>

              <!-- 購物車列表 (v-for + :key) -->
              <div v-else class="d-flex flex-column gap-2">
                <div
                  v-for="order in filteredOrders"
                  :key="order.id"
                  class="d-flex align-items-center gap-3 p-2 rounded-3 bg-light"
                >
                  <img :src="order.img" class="cart-item-img rounded-3" />
                  <div class="flex-grow-1 min-w-0">
                    <div class="d-flex align-items-center gap-1">
                      <span class="badge bg-sky-primary">{{ order.customer }}</span>
                      <strong class="text-truncate small">{{ order.drink }}</strong>
                    </div>
                    <div class="text-muted" style="font-size: 0.78rem">
                      {{ order.sugar }}・{{ order.ice }}
                      <span v-if="order.toppings.length">・+{{ order.toppings.join('/') }}</span>
                    </div>
                    <div class="fw-bold text-sky-dark small">
                      ${{ order.subtotal }} <span class="text-muted fw-normal">({{ order.quantity }}杯)</span>
                    </div>
                  </div>
                  <button
                    type="button"
                    class="btn btn-sm btn-light text-danger border"
                    @click="removeOrder(order.id)"
                  >
                    ✕
                  </button>
                </div>
              </div>
              <!-- 結帳按鈕區（有商品時才顯示） -->
              <div v-if="orders.length > 0" class="mt-3 pt-3 border-top">
                <button
                  type="button"
                  class="btn btn-sky w-100 py-2 rounded-pill fw-bold shadow-sm d-flex justify-content-between align-items-center px-4"
                  @click="checkoutOrders"
                >
                  <span>💳 立即結帳</span>
                  <span>NT$ {{ totalAmount }}</span>
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 夏日清爽淺藍色系 */
.summer-bg {
  background: linear-gradient(135deg, #e0f4ff 0%, #f4fbff 55%, #dff2fc 100%);
}
.nav-blur {
  backdrop-filter: blur(8px);
}
.text-sky-dark {
  color: #0369a1;
}
.text-sky-primary {
  color: #0284c7;
}
.bg-sky-light {
  background-color: #e0f2fe;
}
.bg-sky-primary {
  background-color: #0ea5e9;
}
.btn-sky {
  background-color: #0ea5e9;
  color: #fff;
  border: none;
}
.btn-sky:hover {
  background-color: #0284c7;
  color: #fff;
}

/* 飲料卡片與圖片 */
.drink-card {
  cursor: pointer;
  border-radius: 1rem;
  overflow: hidden;
  transition: transform 0.2s, box-shadow 0.2s;
}
.drink-card:hover {
  transform: translateY(-4px);
}
.selected-card {
  outline: 3px solid #0ea5e9;
  background-color: #f0f9ff;
}
.drink-img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
}
.preview-thumb {
  width: 56px;
  height: 56px;
  object-fit: cover;
}
.cart-item-img {
  width: 52px;
  height: 52px;
  object-fit: cover;
}

/* 飛入購物車拋物線動畫 */
.fly-ball {
  position: fixed;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  object-fit: cover;
  border: 2px solid #0ea5e9;
  z-index: 9999;
  pointer-events: none;
  animation: flyToCart 0.55s cubic-bezier(0.25, 0.8, 0.25, 1) forwards;
}
@keyframes flyToCart {
  0% {
    transform: translate(0, 0) scale(1);
    opacity: 1;
  }
  100% {
    transform: translate(var(--dx), var(--dy)) scale(0.2);
    opacity: 0.2;
  }
}

/* 購物車收到商品時的彈跳效果 */
.cart-pop {
  animation: pop 0.35s ease;
}
@keyframes pop {
  50% {
    transform: scale(1.12);
  }
}
</style>