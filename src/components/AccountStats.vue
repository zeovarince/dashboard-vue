<script setup>
const ringkasan = [
  { label: 'My Balance', value: '$12,750', icon: 'bi-wallet2', variant: 'yellow' },
  { label: 'Income', value: '$5,600', icon: 'bi-cash-coin', variant: 'blue' },
  { label: 'Expense', value: '$3,460', icon: 'bi-cash-stack', variant: 'pink' },
  { label: 'Total Saving', value: '$7,920', icon: 'bi-piggy-bank', variant: 'teal' },
]
</script>

<template>
  <div class="row g-3 g-xl-4 stats-row">
    <div v-for="item in ringkasan" :key="item.label" class="col-6 col-lg-3">
      <article class="stat-card" :class="`stat-card--${item.variant}`">
        <span class="stat-icon" aria-hidden="true">
          <i class="bi" :class="item.icon"></i>
        </span>
        <div class="stat-text">
          <div class="stat-label">{{ item.label }}</div>
          <div class="stat-value">{{ item.value }}</div>
        </div>
      </article>
    </div>
  </div>
</template>
