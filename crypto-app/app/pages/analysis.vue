<template>
  <div class="page">

    <h1 class="title">Advanced Crypto Analysis</h1>

    <div class="card">

      <select v-model="coin" class="select">
        <option value="bitcoin">Bitcoin</option>
        <option value="ethereum">Ethereum</option>
        <option value="solana">Solana</option>
        <option value="dogecoin">Dogecoin</option>
      </select>

      <button @click="analyze" class="btn">
        Run Analysis
      </button>

    </div>

    <div v-if="loading" class="loading">
      Processing market data...
    </div>

    <div v-if="result" class="result">

      <h2 class="name">{{ result.name }}</h2>

      <!-- SCORE -->
      <div class="block">
        <div class="label">Market Strength</div>

        <div class="bar">
          <div class="fill" :style="{ width: result.score + '%' }"></div>
        </div>

        <div class="value">{{ result.score }}/100</div>
      </div>

      <!-- SIGNAL -->
      <div class="signal" :class="result.signal">
        {{ result.signal }}
      </div>

      <!-- TREND -->
      <div class="row">
        <span>Trend:</span>
        <strong>{{ result.trend }}</strong>
      </div>

      <!-- VOLATILITY -->
      <div class="row">
        <span>Volatility:</span>
        <strong>{{ result.volatility }}%</strong>
      </div>

      <!-- VOLUME -->
      <div class="row">
        <span>Volume Strength:</span>
        <strong>{{ result.volumeLevel }}</strong>
      </div>

      <!-- RSI -->
      <div class="row">
        <span>RSI:</span>
        <strong>{{ result.rsi }}</strong>
      </div>

      <!-- Z-SCORE -->
      <div class="row">
        <span>Z-Score:</span>
        <strong>{{ result.zscore }}</strong>
      </div>

      <div class="desc">
        {{ result.description }}
      </div>

    </div>

    <NuxtLink to="/market">
      <button class="back">Back</button>
    </NuxtLink>

  </div>
</template>

<script setup>
import { ref } from 'vue'

const coin = ref('bitcoin')
const loading = ref(false)
const result = ref(null)

/**
 * RSI CALC
 */
const calcRSI = (prices) => {
  let gains = 0
  let losses = 0

  for (let i = 1; i < prices.length; i++) {
    const diff = prices[i] - prices[i - 1]

    if (diff >= 0) gains += diff
    else losses += Math.abs(diff)
  }

  const avgGain = gains / prices.length
  const avgLoss = losses / prices.length

  const rs = avgLoss === 0 ? 100 : avgGain / avgLoss

  return 100 - (100 / (1 + rs))
}

/**
 * Z-SCORE
 */
const calcZScore = (prices) => {
  const mean = prices.reduce((a, b) => a + b, 0) / prices.length

  const variance =
    prices.reduce((sum, p) => sum + Math.pow(p - mean, 2), 0) / prices.length

  const std = Math.sqrt(variance)

  const last = prices[prices.length - 1]

  return (last - mean) / std
}

/**
 * MAIN ANALYSIS
 */
const analyze = async () => {
  loading.value = true
  result.value = null

  try {
    const market = await $fetch(
      `https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&ids=${coin.value}`
    )

    const m = market[0]

    const history = await $fetch(
      `https://api.coingecko.com/api/v3/coins/${coin.value}/market_chart?vs_currency=usd&days=30`
    )

    const prices = history.prices.map(p => p[1])

    const avgPrice = prices.reduce((a, b) => a + b, 0) / prices.length

    // TREND
    let change = 0
    for (let i = 1; i < prices.length; i++) {
      change += prices[i] - prices[i - 1]
    }

    const trendScore = change / prices.length

    // VOLATILITY
    let volatility = 0
    for (let i = 1; i < prices.length; i++) {
      volatility += Math.abs(prices[i] - prices[i - 1])
    }

    const volatilityPercent =
      (volatility / prices.length / avgPrice) * 100

    // VOLUME
    const volume = m.total_volume

    let volumeLevel = 'Low'
    if (volume > 50e9) volumeLevel = 'High'
    else if (volume > 10e9) volumeLevel = 'Medium'

    // RSI
    const rsi = calcRSI(prices)

    // Z-SCORE
    const zscore = calcZScore(prices)

    // SCORE (UPDATED MODEL)
    const rawScore =
      (trendScore * 0.4) +
      (volume / 1e10) * 0.25 -
      volatilityPercent * 0.2 +
      (rsi / 100) * 0.1 +
      (1 - Math.abs(zscore) / 3) * 0.05

    const score = Math.min(100, Math.max(0, 50 + rawScore))

    // SIGNAL
    let signal = 'HOLD'
    if (score > 65) signal = 'BUY'
    if (score < 40) signal = 'SELL'

    result.value = {
      name: m.name,
      trend: trendScore > 0 ? 'Bullish 📈' : 'Bearish 📉',
      score: score.toFixed(0),
      signal,
      volatility: volatilityPercent.toFixed(2),
      volumeLevel,
      rsi: rsi.toFixed(2),
      zscore: zscore.toFixed(2),
      description:
        'Advanced multi-factor model using Trend, Volume, Volatility, RSI and Z-Score anomaly detection.'
    }

  } catch (e) {
    console.log(e)
  }

  loading.value = false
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

.card {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 30px;
}

.select {
  padding: 10px;
  border-radius: 10px;
  background: #111827;
  color: white;
}

.btn, .back {
  padding: 10px 15px;
  border: none;
  border-radius: 10px;
  background: #22c55e;
  color: black;
  cursor: pointer;
}

.result {
  max-width: 650px;
  margin: auto;
  background: #111827;
  padding: 25px;
  border-radius: 15px;
}

.name {
  text-align: center;
  margin-bottom: 15px;
}

.block {
  margin: 20px 0;
}

.label {
  margin-bottom: 5px;
  opacity: 0.7;
}

.bar {
  height: 10px;
  background: #1f2937;
  border-radius: 10px;
  overflow: hidden;
}

.fill {
  height: 100%;
  background: linear-gradient(90deg, #22c55e, #facc15, #ef4444);
}

.value {
  margin-top: 5px;
}

.signal {
  text-align: center;
  font-size: 22px;
  font-weight: bold;
  margin: 15px 0;
}

.signal.BUY { color: #22c55e; }
.signal.HOLD { color: #facc15; }
.signal.SELL { color: #ef4444; }

.row {
  display: flex;
  justify-content: space-between;
  margin: 10px 0;
}

.desc {
  margin-top: 20px;
  color: #9ca3af;
}

.loading {
  text-align: center;
}
</style>