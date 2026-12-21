<script setup>
const ringkasan = {
  debit: '$7,560',
  credit: '$5,420',
}

const hari = [
  { label: 'Sat', debit: 58, credit: 93 },
  { label: 'Sun', debit: 49, credit: 78 },
  { label: 'Mon', debit: 45, credit: 60 },
  { label: 'Tue', debit: 86, credit: 53 },
  { label: 'Wed', debit: 62, credit: 100 },
  { label: 'Thu', debit: 55, credit: 35 },
  { label: 'Fri', debit: 75, credit: 91 },
]
</script>

<template>
  <section class="overview-section">
    <h2 class="section-title">Debit &amp; Credit Overview</h2>

    <div class="overview-card">
      <div class="overview-head">
        <p class="overview-summary">
          <strong>{{ ringkasan.debit }}</strong> Debited &amp;
          <strong>{{ ringkasan.credit }}</strong> Credited in this Week
        </p>

        <div class="legend">
          <span class="legend-item"><i class="legend-dot legend-dot--debit"></i>Debit</span>
          <span class="legend-item"><i class="legend-dot legend-dot--credit"></i>Credit</span>
        </div>
      </div>

      <div
        class="dc-chart"
        role="img"
        aria-label="Grafik debit dan kredit harian dari Sabtu sampai Jumat"
      >

        <div v-for="(item, index) in hari" :key="item.label" class="dc-day">
          <div class="dc-bars">
            <div
              class="dc-bar dc-bar--debit"
              :style="{ height: `${item.debit}%`, '--delay': `${index * 40}ms` }"
            ></div>
            <div
              class="dc-bar dc-bar--credit"
              :style="{ height: `${item.credit}%`, '--delay': `${index * 40 + 20}ms` }"
            ></div>
          </div>
          <span class="dc-label">{{ item.label }}</span>
        </div>
      </div>
    </div>
  </section>
</template>
