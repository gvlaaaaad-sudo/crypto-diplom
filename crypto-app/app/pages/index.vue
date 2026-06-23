<template>
  <div class="container">
    <h1>Crypto Tracker</h1>
    <p>Мониторинг криптовалют в реальном времени</p>

    <NuxtLink to="/market">
      <button>Открыть рынок</button>
    </NuxtLink>
  </div>
</template>

<style scoped>
.container {
  text-align: center;
  padding-top: 100px;
}

h1 {
  font-size: 42px;
  margin-bottom: 15px;
}

p {
  font-size: 20px;
  color: gray;
  margin-bottom: 30px;
}

button {
  padding: 12px 25px;
  font-size: 18px;
  border: none;
  background: #16a34a;
  color: white;
  border-radius: 10px;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  background: #15803d;
  transform: scale(1.05);
}
</style>