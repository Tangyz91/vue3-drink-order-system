<script setup>
import { ref, computed, watch, useTemplateRef } from 'vue'

// 1. 菜單與選項定義
const menuItems = [
  { name: '招牌珍珠奶茶', price: 55 },
  { name: '四季春青茶', price: 35 },
  { name: '熟成紅茶拿鐵', price: 65 },
  { name: '翡翠檸檬綠茶', price: 50 },
  { name: '黑糖波霸鮮奶', price: 70 }
]

const sugarOptions = ['正常糖', '少糖', '半糖', '微糖', '無糖']
const iceOptions = ['正常冰', '少冰', '微冰', '去冰', '溫熱']
const toppingOptions = [
  { name: '珍珠', price: 10 },
  { name: '椰果', price: 10 },
  { name: '奶蓋', price: 20 }
]

// 2. 表單響應式狀態
const customerName = ref('')
const selectedDrink = ref(menuItems[0].name)
const selectedSugar = ref('微糖')
const selectedIce = ref('微冰')
const selectedToppings = ref([])
const quantity = ref(1)

// Vue 3.5 useTemplateRef() 取得輸入框真實 DOM
const nameInputRef = useTemplateRef('customer-input')

// 3. 訂單列表（從 localStorage 讀取初始資料，重整不遺失）
const STORAGE_KEY = 'smart-drink-orders-v1'
const savedOrders = localStorage.getItem(STORAGE_KEY)
const orders = ref(savedOrders ? JSON.parse(savedOrders) : [])

// 4. 搜尋與篩選狀態（加分項目）
const searchKeyword = ref('')
const filterSugar = ref('全部')

// 5. 新增訂單函式
function addOrder() {
  if (!customerName.value) {
    alert('請輸入訂購人姓名！')
    nameInputRef.value?.focus()
    return
  }
  if (!quantity.value || quantity.value < 1) {
    alert('杯數至少需為 1 杯！')
    quantity.value = 1
    return
  }

  // 計算單杯價格（飲料基價 + 加料總價）
  const drinkObj = menuItems.find((item) => item.name === selectedDrink.value)
  const basePrice = drinkObj ? drinkObj.price : 0
  const toppingsPrice = selectedToppings.value.reduce((sum, toppingName) => {
    const found = toppingOptions.find((t) => t.name === toppingName)
    return sum + (found ? found.price : 0)
  }, 0)

  const unitPrice = basePrice + toppingsPrice
  const subtotal = unitPrice * quantity.value

  // 推入訂單陣列（使用 timestamp 作為唯一 id）
  orders.value.push({
    id: Date.now(),
    customer: customerName.value,
    drink: selectedDrink.value,
    sugar: selectedSugar.value,
    ice: selectedIce.value,
    toppings: [...selectedToppings.value],
    quantity: quantity.value,
    unitPrice,
    subtotal
  })

  // 重置部分表單欄位
  customerName.value = ''
  selectedToppings.value = []
  quantity.value = 1

  // 加分項目：加入訂單後游標自動 Focus 回輸入框
  nameInputRef.value?.focus()
}

// 刪除單筆訂單
function removeOrder(id) {
  orders.value = orders.value.filter((order) => order.id !== id)
}

// 加分項目：一鍵清空訂單
function clearAllOrders() {
  if (confirm('確定要清空所有訂單嗎？')) {
    orders.value = []
  }
}

// 6. computed() 衍生計算屬性
// 篩選後的顯示清單
const filteredOrders = computed(() => {
  return orders.value.filter((order) => {
    const matchKeyword =
      order.customer.includes(searchKeyword.value) ||
      order.drink.includes(searchKeyword.value)
    const matchSugar =
      filterSugar.value === '全部' || order.sugar === filterSugar.value
    return matchKeyword && matchSugar
  })
})

// 總杯數（依全部訂單計算）
const totalCups = computed(() => {
  return orders.value.reduce((sum, order) => sum + order.quantity, 0)
})

// 總金額（依全部訂單計算）
const totalAmount = computed(() => {
  return orders.value.reduce((sum, order) => sum + order.subtotal, 0)
})

// 7. watch() 深度監聽訂單變動，自動同步至 localStorage
watch(
  orders,
  (newOrders) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(newOrders))
  },
  { deep: true }
)
</script>

<template>
  <div class="container py-4">
    <!-- 標題區塊 -->
    <header class="text-center mb-4">
      <h1 class="fw-bold text-primary">🧋 智慧手搖飲點單系統</h1>
      <p class="text-muted mb-0">支援即時金額試算、加料客製化與自動存檔</p>
    </header>

    <div class="row g-4">
      <!-- 左側：點單表單區 -->
      <div class="col-lg-5">
        <div class="card shadow-sm border-0">
          <div class="card-header bg-primary text-white fw-bold">
            建立新訂單
          </div>
          <div class="card-body">
            <form @submit.prevent="addOrder">
              <!-- 訂購人 (.trim) -->
              <div class="mb-3">
                <label class="form-label fw-semibold">訂購人姓名</label>
                <input
                  ref="customer-input"
                  v-model.trim="customerName"
                  type="text"
                  class="form-control"
                  placeholder="請輸入姓名（自動去除前後空白）"
                />
              </div>

              <!-- 飲料品項 -->
              <div class="mb-3">
                <label class="form-label fw-semibold">飲料品項</label>
                <select v-model="selectedDrink" class="form-select">
                  <option
                    v-for="item in menuItems"
                    :key="item.name"
                    :value="item.name"
                  >
                    {{ item.name }}（${{ item.price }}）
                  </option>
                </select>
              </div>

              <!-- 甜度 (Radio) -->
              <div class="mb-3">
                <label class="form-label fw-semibold d-block">甜度調整</label>
                <div
                  v-for="sugar in sugarOptions"
                  :key="sugar"
                  class="form-check form-check-inline"
                >
                  <input
                    :id="'sugar-' + sugar"
                    v-model="selectedSugar"
                    class="form-check-input"
                    type="radio"
                    :value="sugar"
                  />
                  <label class="form-check-label" :for="'sugar-' + sugar">
                    {{ sugar }}
                  </label>
                </div>
              </div>

              <!-- 冰塊 (Radio) -->
              <div class="mb-3">
                <label class="form-label fw-semibold d-block">冰塊調整</label>
                <div
                  v-for="ice in iceOptions"
                  :key="ice"
                  class="form-check form-check-inline"
                >
                  <input
                    :id="'ice-' + ice"
                    v-model="selectedIce"
                    class="form-check-input"
                    type="radio"
                    :value="ice"
                  />
                  <label class="form-check-label" :for="'ice-' + ice">
                    {{ ice }}
                  </label>
                </div>
              </div>

              <!-- 加料多選 (Checkbox) -->
              <div class="mb-3">
                <label class="form-label fw-semibold d-block">加料選擇（可複選）</label>
                <div
                  v-for="topping in toppingOptions"
                  :key="topping.name"
                  class="form-check form-check-inline"
                >
                  <input
                    :id="'topping-' + topping.name"
                    v-model="selectedToppings"
                    class="form-check-input"
                    type="checkbox"
                    :value="topping.name"
                  />
                  <label
                    class="form-check-label"
                    :for="'topping-' + topping.name"
                  >
                    {{ topping.name }} (+${{ topping.price }})
                  </label>
                </div>
              </div>

              <!-- 杯數 (.number) -->
              <div class="mb-4">
                <label class="form-label fw-semibold">購買杯數</label>
                <input
                  v-model.number="quantity"
                  type="number"
                  min="1"
                  max="99"
                  class="form-control"
                />
              </div>

              <button type="submit" class="btn btn-primary w-100 fw-bold">
                ➕ 加入訂單
              </button>
            </form>
          </div>
        </div>
      </div>

      <!-- 右側：訂單明細與統計區 -->
      <div class="col-lg-7">
        <!-- 統計與免運狀態卡片 (:class 動態高亮) -->
        <div
          class="card shadow-sm mb-3 summary-card"
          :class="
            totalAmount >= 200
              ? 'border-success bg-success-subtle text-success-emphasis'
              : 'border-secondary-subtle bg-light'
          "
        >
          <div
            class="card-body d-flex flex-wrap justify-content-between align-items-center gap-2"
          >
            <div>
              <span class="me-3 fs-5">
                總杯數：<strong>{{ totalCups }}</strong> 杯
              </span>
              <span class="fs-5">
                總金額：<strong>${{ totalAmount }}</strong>
              </span>
            </div>
            <div>
              <span
                v-if="totalAmount >= 200"
                class="badge bg-success fs-6 px-3 py-2"
              >
                🎉 免運達標！
              </span>
              <span v-else class="badge bg-secondary fs-6 px-3 py-2">
                再買 ${{ 200 - totalAmount }} 元享免運
              </span>
            </div>
          </div>
        </div>

        <!-- 搜尋、篩選與一鍵清空工具列 -->
        <div class="card shadow-sm border-0 mb-3">
          <div class="card-body py-2">
            <div class="row g-2 align-items-center">
              <div class="col-sm-5">
                <input
                  v-model.trim="searchKeyword"
                  type="text"
                  class="form-control form-control-sm"
                  placeholder="🔍 搜尋訂購人或飲料..."
                />
              </div>
              <div class="col-sm-4">
                <select
                  v-model="filterSugar"
                  class="form-select form-select-sm"
                >
                  <option value="全部">甜度：全部</option>
                  <option
                    v-for="sugar in sugarOptions"
                    :key="sugar"
                    :value="sugar"
                  >
                    甜度：{{ sugar }}
                  </option>
                </select>
              </div>
              <div class="col-sm-3 text-end">
                <button
                  type="button"
                  class="btn btn-outline-danger btn-sm w-100"
                  :disabled="orders.length === 0"
                  @click="clearAllOrders"
                >
                  🗑️ 一鍵清空
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- 訂單列表區 -->
        <div class="card shadow-sm border-0">
          <div
            class="card-header bg-white fw-bold d-flex justify-content-between align-items-center"
          >
            <span>訂單明細清單</span>
            <small class="text-muted">資料已自動同步至瀏覽器</small>
          </div>
          <div class="card-body">
            <!-- 無訂單時的空狀態提示 (v-if) -->
            <div
              v-if="orders.length === 0"
              class="text-center text-muted py-5"
            >
              <p class="fs-5 mb-1">目前尚無任何訂單 🥤</p>
              <small>請從左側表單新增第一筆手搖飲訂單！</small>
            </div>

            <!-- 搜尋或篩選無結果提示 -->
            <div
              v-else-if="filteredOrders.length === 0"
              class="text-center text-muted py-4"
            >
              <p class="mb-0">找不到符合篩選條件的訂單</p>
            </div>

            <!-- 訂單列表渲染 (v-for + 唯一 :key) -->
            <div v-else class="list-group list-group-flush">
              <div
                v-for="order in filteredOrders"
                :key="order.id"
                class="list-group-item px-0 py-3 d-flex justify-content-between align-items-start gap-2"
              >
                <div>
                  <div class="d-flex align-items-center gap-2 mb-1">
                    <span class="badge bg-primary">{{ order.customer }}</span>
                    <strong class="fs-6">{{ order.drink }}</strong>
                    <span class="text-muted">x {{ order.quantity }} 杯</span>
                  </div>
                  <div class="small text-secondary">
                    規格：{{ order.sugar }} / {{ order.ice }}
                    <span v-if="order.toppings.length > 0">
                      ｜加料：{{ order.toppings.join('、') }}
                    </span>
                    <span v-else>｜無加料</span>
                  </div>
                </div>

                <div class="text-end">
                  <div class="fw-bold text-dark mb-1">
                    ${{ order.subtotal }}
                  </div>
                  <button
                    type="button"
                    class="btn btn-sm btn-outline-secondary"
                    @click="removeOrder(order.id)"
                  >
                    刪除
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.summary-card {
  transition: all 0.3s ease;
}
</style>