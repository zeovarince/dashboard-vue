<script setup>
import { computed } from 'vue'
import AccountIcon from './AccountIcon.vue'

const props = defineProps({
  search: { type: String, default: '' },
})

const transaksi = [
  {
    id: 1,
    nama: 'Spotify Subscription',
    tanggal: '25 Jan 2021',
    tipe: 'Shopping',
    kartu: '1234 ****',
    status: 'Pending',
    jumlah: -150,
    ikon: 'sync',
    warna: 'teal',
  },
  {
    id: 2,
    nama: 'Mobile Service',
    tanggal: '25 Jan 2021',
    tipe: 'Service',
    kartu: '1234 ****',
    status: 'Completed',
    jumlah: -340,
    ikon: 'tools',
    warna: 'blue',
  },
  {
    id: 3,
    nama: 'Emily Wilson',
    tanggal: '25 Jan 2021',
    tipe: 'Transfer',
    kartu: '1234 ****',
    status: 'Completed',
    jumlah: 780,
    ikon: 'person',
    warna: 'pink',
  },
]

const daftarTampil = computed(() => {
  const kata = props.search.trim().toLowerCase()
  if (!kata) return transaksi

  return transaksi.filter(
    (item) =>
      item.nama.toLowerCase().includes(kata) ||
      item.tipe.toLowerCase().includes(kata) ||
      item.status.toLowerCase().includes(kata),
  )
})

function formatAmount(nilai) {
  const tanda = nilai > 0 ? '+' : '-'
  return `${tanda}$${Math.abs(nilai).toLocaleString('en-US')}`
}
</script>

<template>
  <section class="last-trx-section">
    <h2 class="section-title">Last Transaction</h2>

    <div class="last-trx-card">
      <template v-if="daftarTampil.length">
        <div v-for="item in daftarTampil" :key="item.id" class="last-trx-row">
          <span class="icon-badge" :class="`icon-badge--${item.warna}`" aria-hidden="true">
            <AccountIcon :nama="item.ikon" />
          </span>

          <div class="last-trx-main">
            <strong>{{ item.nama }}</strong>
            <small>{{ item.tanggal }}</small>
          </div>

          <span class="last-trx-meta d-none d-md-block">{{ item.tipe }}</span>
          <span class="last-trx-meta d-none d-md-block">{{ item.kartu }}</span>
          <span class="last-trx-meta d-none d-md-block">{{ item.status }}</span>

          <span
            class="last-trx-amount"
            :class="item.jumlah > 0 ? 'amount-in' : 'amount-out'"
          >
            {{ formatAmount(item.jumlah) }}
          </span>
        </div>
      </template>

      <div v-else class="trx-empty">
        <i class="bi bi-inbox"></i>
        <p>Transaksi tidak ditemukan</p>
      </div>
    </div>
  </section>
</template>
