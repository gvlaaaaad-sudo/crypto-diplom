<template>
  <div class="page">

    <h1 class="title">Crypto Analytics</h1>

    <div v-if="pending" class="loading">
      Загрузка...
    </div>

    <div v-else class="layout">

      <!-- LEFT -->
      <div class="sidebar">

        <!-- SEARCH -->
        <input
          v-model="search"
          class="search"
          placeholder="Search coin..."
        />

        <!-- COINS -->
        <div
          v-for="coin in filteredCoins"
          :key="coin.id"
          class="coin-item"
          :class="{ active: selectedCoin?.id === coin.id }"
          @click="selectCoin(coin)"
        >

          <div class="coin-top">
            <div class="name">{{ coin.name }}</div>

            <button
              class="star"
              @click.stop="toggleFavorite(coin.id)"
            >
              ⭐
            </button>
          </div>

          <div class="coin-info">
            <div class="price">
              ${{ coin.current_price }}
            </div>

            <div
              class="change"
              :class="coin.price_change_percentage_24h >= 0 ? 'green' : 'red'"
            >
              {{ coin.price_change_percentage_24h.toFixed(2) }}%
            </div>
          </div>

        </div>

      </div>

      <!-- RIGHT -->
      <div class="chart-area">

        <!-- TOP BAR -->
        <div class="top-bar">

          <div class="controls" v-if="selectedCoin">
            <button @click="setRange(7)">7D</button>
            <button @click="setRange(30)">30D</button>
            <button @click="setRange(365)">1Y</button>
          </div>

          <div class="nav-buttons">

            <NuxtLink to="/predict">
              <button>AI</button>
            </NuxtLink>

            <NuxtLink to="/analysis">
              <button>Analysis</button>
            </NuxtLink>

            <NuxtLink to="/compare">
              <button>Compare</button>
            </NuxtLink>

            <NuxtLink to="/portfolio">
              <button>Portfolio</button>
            </NuxtLink>

          </div>

        </div>

        <!-- SELECTED INFO -->
        <div v-if="selectedCoin" class="coin-stats">

          <div class="stat-card">
            <span>Price</span>
            <strong>${{ selectedCoin.current_price }}</strong>
          </div>

          <div class="stat-card">
            <span>Market Cap</span>
            <strong>${{ formatNumber(selectedCoin.market_cap) }}</strong>
          </div>

          <div class="stat-card">
            <span>Volume</span>
            <strong>${{ formatNumber(selectedCoin.total_volume) }}</strong>
          </div>

          <div class="stat-card">
            <span>Rank</span>
            <strong>#{{ selectedCoin.market_cap_rank }}</strong>
          </div>

        </div>

        <!-- CHART -->
        <ClientOnly>
          <Line
            v-if="chartData"
            :data="chartData"
            :options="chartOptions"
          />
        </ClientOnly>

      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted, computed } from 'vue'
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Tooltip,
  Legend
} from 'chart.js'
import { Line } from 'vue-chartjs'

ChartJS.register(
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Tooltip,
  Legend
)

/**
 * 📊 coins
 */
const { data: coins, pending } = await useFetch(
  'https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=bitcoin,ethereum,solana,dogecoin'
)

const selectedCoin = ref(null)
const range = ref(30)
const chartData = ref(null)
const search = ref('')
const favorites = ref([])

/**
 * 🔍 filter coins
 */
const filteredCoins = computed(() => {
  if (!coins.value) return []
  return coins.value.filter(c =>
    c.name.toLowerCase().includes(search.value.toLowerCase())
  )
})

/**
 * ⭐ favorites
 */
const toggleFavorite = (id) => {
  if (favorites.value.includes(id)) {
    favorites.value = favorites.value.filter(f => f !== id)
  } else {
    favorites.value.push(id)
  }

  localStorage.setItem('favorites', JSON.stringify(favorites.value))
}

/**
 * 📈 chart options
 */
const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false }
  }
}

/**
 * 📈 history
 */
const getHistory = async (coinId, days) => {
  const res = await $fetch(
    `https://api.coingecko.com/api/v3/coins/${coinId}/market_chart?vs_currency=usd&days=${days}`
  )

  return res.prices
}

/**
 * 👆 select coin
 */
const selectCoin = (coin) => {
  selectedCoin.value = coin
}

/**
 * ⏱ range
 */
const setRange = (days) => {
  range.value = days
}

/**
 * 📊 chart
 */
const loadChart = async () => {
  if (!selectedCoin.value) return

  const history = await getHistory(selectedCoin.value.id, range.value)

  chartData.value = {
    labels: history.map(p => new Date(p[0]).toLocaleDateString()),
    datasets: [
      {
        data: history.map(p => p[1]),
        borderColor: '#22c55e',
        backgroundColor: 'rgba(34,197,94,0.1)',
        tension: 0.3,
        pointRadius: 0,
        fill: true
      }
    ]
  }
}

/**
 * 🔢 format
 */
const formatNumber = (num) =>
  new Intl.NumberFormat().format(num)

/**
 * 🔄 watchers
 */
watch([selectedCoin, range], loadChart)

/**
 * 🚀 init
 */
onMounted(() => {
  if (coins.value?.length) {
    selectedCoin.value = coins.value[0]
  }

  const saved = localStorage.getItem('favorites')
  if (saved) favorites.value = JSON.parse(saved)
})
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #0b0f19;
  color: white;
  padding: 20px;
  font-family: Arial;
}

.title {
  text-align: center;
  margin-bottom: 20px;
}

/* LAYOUT */
.layout {
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 20px;
}

/* SIDEBAR */
.sidebar {
  background: #111827;
  padding: 10px;
  border-radius: 14px;
}

.search {
  width: 100%;
  padding: 10px;
  margin-bottom: 10px;
  border-radius: 10px;
  border: none;
  background: #1f2937;
  color: white;
}

/* COIN */
.coin-item {
  padding: 12px;
  margin-bottom: 10px;
  border-radius: 12px;
  cursor: pointer;
  background: #1a2234;
}

.coin-item:hover {
  background: #263247;
}

.coin-item.active {
  background: #22c55e;
  color: black;
}

.coin-top {
  display: flex;
  justify-content: space-between;
}

.star {
  background: transparent;
  border: none;
  cursor: pointer;
}

/* INFO */
.coin-info {
  display: flex;
  justify-content: space-between;
  margin-top: 8px;
}

.green { color: #22c55e; }
.red { color: #ef4444; }

/* RIGHT */
.chart-area {
  background: #111827;
  border-radius: 14px;
  padding: 20px;
  height: 700px;
}

/* TOP */
.top-bar {
  display: flex;
  justify-content: space-between;
  margin-bottom: 20px;
}

.controls, .nav-buttons {
  display: flex;
  gap: 10px;
}

/* BUTTONS */
button {
  padding: 8px 12px;
  border-radius: 10px;
  border: none;
  cursor: pointer;
  background: #22c55e;
  color: black;
}

/* STATS */
.coin-stats {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  margin-bottom: 20px;
}

.stat-card {
  background: #1a2234;
  padding: 12px;
  border-radius: 12px;
}
</style>