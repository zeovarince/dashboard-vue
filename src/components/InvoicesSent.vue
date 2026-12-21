<script setup>
import { computed } from 'vue'
import AccountIcon from './AccountIcon.vue'

const props = defineProps({
  search: { type: String, default: '' },
})

const invoices = [
  { id: 1, nama: 'Apple Store', waktu: '5h ago', jumlah: '$450', ikon: 'apple', warna: 'teal' },
  { id: 2, nama: 'Michael', waktu: '2 days ago', jumlah: '$160', ikon: 'person', warna: 'yellow' },
  {
    id: 3,
    nama: 'Playstation',
    waktu: '5 days ago',
    jumlah: '$1085',
    ikon: 'playstation',
    warna: 'blue',
  },
  { id: 4, nama: 'William', waktu: '10 days ago', jumlah: '$90', ikon: 'person', warna: 'pink' },
]

const daftarTampil = computed(() => {
  const kata = props.search.trim().toLowerCase()
  if (!kata) return invoices

  return invoices.filter((item) => item.nama.toLowerCase().includes(kata))
})
</script>

<template>
  <section class="invoices-section">
    <h2 class="section-title">Invoices Sent</h2>

    <div class="invoices-card">
      <template v-if="daftarTampil.length">
        <div v-for="item in daftarTampil" :key="item.id" class="invoice-row">
          <span
            class="icon-badge icon-badge--lg"
            :class="`icon-badge--${item.warna}`"
            aria-hidden="true"
          >
            <AccountIcon :nama="item.ikon" />
          </span>

          <div class="invoice-main">
            <strong>{{ item.nama }}</strong>
            <small>{{ item.waktu }}</small>
          </div>

          <span class="invoice-amount">{{ item.jumlah }}</span>
        </div>
      </template>

      <div v-else class="trx-empty">
        <i class="bi bi-inbox"></i>
        <p>Invoice tidak ditemukan</p>
      </div>
    </div>
  </section>
</template>
