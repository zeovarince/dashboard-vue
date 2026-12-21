<script setup>
import { computed, ref, watch } from 'vue'
import { transactions } from '../data/transactions'
import PaginationBar from './PaginationBar.vue'

const props = defineProps({
  search: { type: String, default: '' },
})

const tabs = [
  { key: 'all', label: 'All Transactions' },
  { key: 'income', label: 'Income' },
  { key: 'expense', label: 'Expense' },
]

const activeTab = ref('all')
const page = ref(1)
const perPage = 5
const sectionRef = ref(null)

const filtered = computed(() => {
  const keyword = props.search.trim().toLowerCase()

  return transactions.filter((item) => {

    const cocokTab =
      activeTab.value === 'all' ||
      (activeTab.value === 'income' && item.amount > 0) ||
      (activeTab.value === 'expense' && item.amount < 0)

    const cocokCari =
      !keyword ||
      item.name.toLowerCase().includes(keyword) ||
      item.trxId.toLowerCase().includes(keyword) ||
      item.type.toLowerCase().includes(keyword)

    return cocokTab && cocokCari
  })
})

const totalPages = computed(() => Math.max(1, Math.ceil(filtered.value.length / perPage)))

const paged = computed(() => {
  const mulai = (page.value - 1) * perPage
  return filtered.value.slice(mulai, mulai + perPage)
})

watch([activeTab, () => props.search], () => {
  page.value = 1
})

watch(totalPages, (total) => {
  if (page.value > total) page.value = total
})

function formatAmount(nilai) {
  const tanda = nilai > 0 ? '+' : '-'
  return `${tanda}$${Math.abs(nilai).toLocaleString('en-US')}`
}

function kelasAmount(nilai) {
  return nilai > 0 ? 'amount-in' : 'amount-out'
}

function gantiHalaman(nomor) {
  page.value = nomor

  sectionRef.value?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

function downloadReceipt(item) {
  const isi = [
    'BankDash. — Bukti Transaksi',
    '------------------------------',
    `Deskripsi      : ${item.name}`,
    `Transaction ID : ${item.trxId}`,
    `Tipe           : ${item.type}`,
    `Kartu          : ${item.card}`,
    `Tanggal        : ${item.date}`,
    `Jumlah         : ${formatAmount(item.amount)}`,
    '',
    'Terima kasih telah menggunakan BankDash.',
  ]

  const blob = new Blob([isi.join('\n')], { type: 'text/plain;charset=utf-8' })
  const url = URL.createObjectURL(blob)

  const link = document.createElement('a')
  link.href = url
  link.download = `receipt-${item.trxId.replace('#', '')}.txt`
  document.body.appendChild(link)
  link.click()
  link.remove()
  URL.revokeObjectURL(url)
}
</script>

<template>
  <section ref="sectionRef" class="transactions-section">
    <h2 class="section-title">Recent Transactions</h2>

    <div class="tabs" role="tablist" aria-label="Filter transaksi">
      <button
        v-for="tab in tabs"
        :key="tab.key"
        type="button"
        class="tab"
        :class="{ active: activeTab === tab.key }"
        role="tab"
        :aria-selected="activeTab === tab.key"
        @click="activeTab = tab.key"
      >
        {{ tab.label }}
      </button>
    </div>

    <div class="trx-card">
      <template v-if="paged.length">
        <div class="table-responsive d-none d-md-block">
          <table class="table trx-table align-middle">
            <thead>
              <tr>
                <th scope="col">Description</th>
                <th scope="col">Transaction ID</th>
                <th scope="col">Type</th>
                <th scope="col">Card</th>
                <th scope="col">Date</th>
                <th scope="col">Amount</th>
                <th scope="col">Receipt</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in paged" :key="item.id">
                <td>
                  <span class="trx-name">
                    <span class="trx-icon" aria-hidden="true">
                      <i class="bi" :class="item.amount > 0 ? 'bi-arrow-down' : 'bi-arrow-up'"></i>
                    </span>
                    {{ item.name }}
                  </span>
                </td>
                <td>{{ item.trxId }}</td>
                <td>{{ item.type }}</td>
                <td>{{ item.card }}</td>
                <td>{{ item.date }}</td>

                <td :class="kelasAmount(item.amount)">{{ formatAmount(item.amount) }}</td>
                <td class="text-end">
                  <button type="button" class="btn-download" @click="downloadReceipt(item)">
                    Download
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <ul class="trx-list d-md-none">
          <li v-for="item in paged" :key="item.id" class="trx-item">
            <span class="trx-icon" aria-hidden="true">
              <i class="bi" :class="item.amount > 0 ? 'bi-arrow-down' : 'bi-arrow-up'"></i>
            </span>
            <div class="trx-item-main">
              <strong>{{ item.name }}</strong>
              <small>{{ item.date }}</small>
            </div>
            <span class="amount" :class="kelasAmount(item.amount)">
              {{ formatAmount(item.amount) }}
            </span>
          </li>
        </ul>
      </template>

      <div v-else class="trx-empty">
        <i class="bi bi-inbox"></i>
        <p>Transaksi tidak ditemukan</p>
      </div>
    </div>

    <PaginationBar :page="page" :total="totalPages" @update:page="gantiHalaman" />
  </section>
</template>
