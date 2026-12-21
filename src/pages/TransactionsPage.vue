<script setup>
import MyCards from '../components/MyCards.vue'
import ExpenseChart from '../components/ExpenseChart.vue'
import RecentTransactions from '../components/RecentTransactions.vue'

defineProps({
  search: { type: String, default: '' },
})

const emit = defineEmits(['toast'])
</script>

<template>
  <div class="page-transactions">
    <div class="row g-3 g-xl-4">
      <div class="col-12 col-md-8">
        <MyCards @toast="emit('toast', $event)" />
      </div>
      <div class="col-12 col-md-4">
        <ExpenseChart />
      </div>
    </div>

    <RecentTransactions :search="search" />
  </div>
</template>
