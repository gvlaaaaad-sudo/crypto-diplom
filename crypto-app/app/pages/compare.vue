<template>
  <div class="page">

    <h1 class="title">Compare Cryptocurrencies</h1>

    <!-- SELECTS -->
    <div class="selectors">

      <select v-model="coin1" class="select">
        <option value="bitcoin">Bitcoin</option>
        <option value="ethereum">Ethereum</option>
        <option value="solana">Solana</option>
        <option value="dogecoin">Dogecoin</option>
      </select>

      <span class="vs">VS</span>

      <select v-model="coin2" class="select">
        <option value="ethereum">Ethereum</option>
        <option value="bitcoin">Bitcoin</option>
        <option value="solana">Solana</option>
        <option value="dogecoin">Dogecoin</option>
      </select>

      <button @click="compareCoins" class="btn">
        Compare
      </button>

    </div>

    <!-- LOADING -->
    <div v-if="loading" class="loading">
      Loading comparison...
    </div>

    <!-- RESULT -->
    <div v-if="data1 && data2" class="comparison">

      <!-- HEADERS -->
      <div class="header-row">
        <div></div>
        <div class="coin-name">{{ data1.name }}</div>
        <div class="coin-name">{{ data2.name }}</div>
      </div>

      <!-- PRICE -->
      <div class="row">
        <div class="label">Price</div>
        <div>${{ data1.current_price }}</div>
        <div>${{ data2.current_price }}</div>
      </div>

      <!-- MARKET CAP -->
      <div class="row">
        <div class="label">Market Cap</div>
        <div>${{ formatNumber(data1.market_cap) }}</div>
        <div>${{ formatNumber(data2.market_cap) }}</div>
      </div>

      <!-- VOLUME -->
      <div class="row">
        <div class="label">Volume</div>
        <div>${{ formatNumber(data1.total_volume) }}</div>
        <div>${{ formatNumber(data2.total_volume) }}</div>
      </div>

      <!-- 24H CHANGE -->
      <div class="row">
        <div class="label">24H Change</div>

        <div
          :class="data1.price_change_percentage_24h > 0 ? 'green' : 'red'"
        >
          {{ data1.price_change_percentage_24h.toFixed(2) }}%
        </div>

        <div
          :class="data2.price_change_percentage_24h > 0 ? 'green' : 'red'"
        >
          {{ data2.price_change_percentage_24h.toFixed(2) }}%
        </div>
      </div>

      <!-- RANK -->
      <div class="row">
        <div class="label">Market Rank</div>
        <div>#{{ data1.market_cap_rank }}</div>
        <div>#{{ data2.market_cap_rank }}</div>
      </div>

      <!-- WINNER -->
      <div class="winner">

        <h2>
          Stronger Asset:
          {{
            data1.market_cap > data2.market_cap
              ? data1.name
              : data2.name
          }}
        </h2>

      </div>

    </div>

    <NuxtLink to="/market">
      <button class="back">Back</button>
    </NuxtLink>

  </div>
</template>

<script setup>
import { ref } from 'vue'

const coin1 = ref('bitcoin')
const coin2 = ref('ethereum')

const data1 = ref(null)
const data2 = ref(null)

const loading = ref(false)

const compareCoins = async () => {
  loading.value = true

  try {
    const res = await $fetch(
      `https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=${coin1.value},${coin2.value}`
    )

    data1.value = res[0]
    data2.value = res[1]

  } catch (e) {
    console.log(e)
  }

  loading.value = false
}

const formatNumber = (num) => {
  return new Intl.NumberFormat().format(num)
}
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

/* SELECTORS */
.selectors {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 15px;
  margin-bottom: 30px;
}

.select {
  padding: 10px;
  border-radius: 10px;
  background: #111827;
  color: white;
  border: none;
}

.vs {
  font-size: 22px;
  font-weight: bold;
}

.btn,
.back {
  padding: 10px 18px;
  border: none;
  border-radius: 10px;
  background: #22c55e;
  color: black;
  cursor: pointer;
}

/* TABLE */
.comparison {
  max-width: 900px;
  margin: auto;
  background: #111827;
  border-radius: 15px;
  overflow: hidden;
}

.header-row,
.row {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  padding: 15px;
  border-bottom: 1px solid #1f2937;
}

.header-row {
  background: #1f2937;
  font-weight: bold;
}

.coin-name {
  text-align: center;
}

.label {
  font-weight: bold;
}

.green {
  color: #22c55e;
}

.red {
  color: #ef4444;
}

.winner {
  padding: 20px;
  text-align: center;
}

.loading {
  text-align: center;
  margin-bottom: 20px;
}
</style>