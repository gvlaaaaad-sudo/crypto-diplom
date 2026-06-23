<template>
  <div class="page">
    <h1 class="title">Investment Portfolio</h1>

    <!-- ADD ASSET -->
    <div class="add-card">

      <select v-model="selectedCoin" class="select">
        <option value="bitcoin">Bitcoin</option>
        <option value="ethereum">Ethereum</option>
        <option value="solana">Solana</option>
        <option value="dogecoin">Dogecoin</option>
      </select>

      <input
        v-model="amount"
        type="number"
        placeholder="Amount"
        class="input"
      />

      <!-- PREVIEW VALUE -->
      <div
        v-if="amount && previewValue"
        class="preview-value"
      >
        ≈ ${{ previewValue.toFixed(2) }}
      </div>

      <input
        v-model="comment"
        type="text"
        placeholder="Comment (why you invest?)"
        class="input comment-input"
      />

      <button @click="addAsset" class="btn">
        Add Asset
      </button>

    </div>

    <!-- PORTFOLIO -->
    <div v-if="portfolio.length" class="portfolio">

      <div class="summary">

        <div class="summary-card">
          <span>Total Portfolio Value</span>
          <strong>${{ totalValue.toFixed(2) }}</strong>
        </div>

        <div class="summary-card">
          <span>Assets</span>
          <strong>{{ portfolio.length }}</strong>
        </div>

      </div>

      <!-- ASSET -->
      <div
        v-for="asset in portfolio"
        :key="asset.id"
        class="asset"
      >
        <div class="left">

          <div class="coin-name">
            {{ asset.name }}
          </div>

          <div class="coin-amount">
            {{ asset.amount }} coins
          </div>

          <div
            v-if="asset.comment"
            class="comment"
          >
            💬 {{ asset.comment }}
          </div>

        </div>

        <div class="right">

          <div class="value">
            ${{ asset.value.toFixed(2) }}
          </div>

          <button
            class="remove"
            @click="removeAsset(asset.id)"
          >
            Remove
          </button>

        </div>
      </div>
    </div>

    <div v-else class="empty">
      Portfolio is empty
    </div>

    <NuxtLink to="/market">
      <button class="back">
        Back
      </button>
    </NuxtLink>

  </div>
</template>

<script setup>
import {
  ref,
  computed,
  onMounted,
  watch
} from 'vue'

const selectedCoin = ref('bitcoin')
const amount = ref('')
const comment = ref('')
const currentPrice = ref(0)

const portfolio = ref([])

/**
 * GET LIVE PRICE
 */
const fetchCoinPrice = async () => {
  try {
    const res = await $fetch(
      `https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=${selectedCoin.value}`
    )

    currentPrice.value = res[0]?.current_price || 0

  } catch (err) {
    console.log(err)
  }
}

/**
 * PREVIEW VALUE
 */
const previewValue = computed(() => {
  if (!amount.value || !currentPrice.value) return 0

  return Number(amount.value) * currentPrice.value
})

/**
 * ADD ASSET
 */
const addAsset = async () => {
  if (!amount.value || amount.value <= 0) return

  const res = await $fetch(
    `https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=${selectedCoin.value}`
  )

  const coin = res[0]

  portfolio.value.push({
    id: Date.now(),
    coinId: coin.id,
    name: coin.name,
    amount: Number(amount.value),
    price: coin.current_price,
    value: Number(amount.value) * coin.current_price,
    comment: comment.value
  })

  savePortfolio()

  amount.value = ''
  comment.value = ''
}

/**
 * REMOVE
 */
const removeAsset = (id) => {
  portfolio.value = portfolio.value.filter(
    item => item.id !== id
  )

  savePortfolio()
}

/**
 * SAVE
 */
const savePortfolio = () => {
  localStorage.setItem(
    'portfolio',
    JSON.stringify(portfolio.value)
  )
}

/**
 * TOTAL
 */
const totalValue = computed(() => {
  return portfolio.value.reduce(
    (sum, asset) => sum + asset.value,
    0
  )
})

watch(selectedCoin, fetchCoinPrice)

onMounted(() => {
  fetchCoinPrice()

  const saved = localStorage.getItem('portfolio')

  if (saved) {
    portfolio.value = JSON.parse(saved)
  }
})
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #0b0f19;
  color: white;
  padding: 30px;
  font-family: Arial;
}

.title {
  text-align: center;
  margin-bottom: 30px;
}

.add-card {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 12px;
  margin-bottom: 30px;
}

.select,
.input {
  padding: 12px;
  border-radius: 10px;
  border: none;
  background: #111827;
  color: white;
}

.comment-input {
  min-width: 260px;
}

.preview-value {
  background: #111827;
  color: #22c55e;
  padding: 12px 18px;
  border-radius: 10px;
  font-weight: bold;
  display: flex;
  align-items: center;
}

.btn,
.back {
  background: #22c55e;
  color: black;
  border: none;
  padding: 12px 16px;
  border-radius: 10px;
  cursor: pointer;
  font-weight: bold;
}

.portfolio {
  max-width: 700px;
  margin: auto;
}

.asset {
  background: #111827;
  padding: 20px;
  border-radius: 14px;
  margin-bottom: 15px;
  display: flex;
  justify-content: space-between;
}

.coin-name {
  font-size: 18px;
  font-weight: bold;
}

.coin-amount {
  margin-top: 6px;
  color: #9ca3af;
}

.comment {
  margin-top: 8px;
  color: #9ca3af;
  font-style: italic;
  font-size: 13px;
}

.value {
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 10px;
}

.remove {
  background: #ef4444;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 10px;
  cursor: pointer;
}

.summary {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
  margin-bottom: 20px;
}

.summary-card {
  background: #111827;
  padding: 16px;
  border-radius: 12px;
  text-align: center;
}

.empty {
  text-align: center;
  color: #9ca3af;
}
</style>