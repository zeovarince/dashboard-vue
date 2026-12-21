<script setup>
import AccountIcon from './AccountIcon.vue'

const ringkasan = [
  { label: 'My Balance', value: '$12,750', ikon: 'money-bag', variant: 'yellow' },
  { label: 'Income', value: '$5,600', ikon: 'income', variant: 'blue' },
  { label: 'Expense', value: '$3,460', ikon: 'expense', variant: 'pink' },
  { label: 'Total Saving', value: '$7,920', ikon: 'saving', variant: 'teal' },
]
</script>

<template>
  <div class="row g-3 g-xl-4 stats-row">
    <div v-for="item in ringkasan" :key="item.label" class="col-6 col-lg-3">
      <article class="stat-card" :class="`stat-card--${item.variant}`">
        <span class="stat-icon" aria-hidden="true">
          <AccountIcon :nama="item.ikon" />
        </span>
        <div class="stat-text">
          <div class="stat-label">{{ item.label }}</div>
          <div class="stat-value">{{ item.value }}</div>
        </div>
      </article>
    </div>
  </div>
</template>
