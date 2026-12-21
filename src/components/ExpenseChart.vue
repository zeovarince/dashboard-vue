<script setup>
const bars = [
  { label: 'Aug', height: 52 },
  { label: 'Sep', height: 82 },
  { label: 'Oct', height: 48 },
  { label: 'Nov', height: 28 },
  { label: 'Dec', height: 90, highlight: true, value: '$12,500' },
  { label: 'Jan', height: 68 },
]
</script>

<template>
  <section class="expense-section">
    <h2 class="section-title">My Expense</h2>

    <div class="expense-card">
      <div class="chart" role="img" aria-label="Grafik pengeluaran Agustus sampai Januari, tertinggi di bulan Desember sebesar $12,500">
        <div v-for="(bar, index) in bars" :key="bar.label" class="chart-col">
          <div class="bar-wrap">
            <span
              v-if="bar.value"
              class="chart-value"
              :style="{ bottom: `calc(${bar.height}% + 4px)` }"
            >
              {{ bar.value }}
            </span>

            <div
              class="bar"
              :class="{ 'is-highlight': bar.highlight }"
              :style="{ height: `${bar.height}%`, '--delay': `${index * 70}ms` }"
            ></div>
          </div>
          <span class="chart-label">{{ bar.label }}</span>
        </div>
      </div>
    </div>
  </section>
</template>
