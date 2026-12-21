<script setup>
import AccountStats from '../components/AccountStats.vue'
import LastTransactions from '../components/LastTransactions.vue'
import AccountCard from '../components/AccountCard.vue'
import DebitCreditChart from '../components/DebitCreditChart.vue'
import InvoicesSent from '../components/InvoicesSent.vue'

defineProps({
  search: { type: String, default: '' },
})

const emit = defineEmits(['toast'])
</script>

<template>
  <div class="accounts-page">
    <AccountStats />
    <div class="row g-3 g-xl-4 accounts-row">
      <div class="col-12 col-lg-8">
        <LastTransactions :search="search" />
      </div>
      <div class="col-12 col-lg-4">
        <AccountCard @toast="emit('toast', $event)" />
      </div>
      <div class="col-12 col-lg-8">
        <DebitCreditChart />
      </div>
      <div class="col-12 col-lg-4">
        <InvoicesSent :search="search" />
      </div>
    </div>
  </div>
</template>
