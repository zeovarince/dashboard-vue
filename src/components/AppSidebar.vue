<script setup>
import logoImg from '../assets/logo.png'

defineProps({
  open: { type: Boolean, default: false },
  halaman: { type: String, default: 'transactions' },
})

const emit = defineEmits(['close', 'toast', 'pilih-halaman'])

const menus = [
  { label: 'Dashboard', icon: 'bi-house-door' },
  { label: 'Transactions', icon: 'bi-arrow-left-right', key: 'transactions' },
  { label: 'Accounts', icon: 'bi-person', key: 'accounts' },
  { label: 'Investments', icon: 'bi-bar-chart' },
  { label: 'Credit Cards', icon: 'bi-credit-card-2-front' },
  { label: 'Loans', icon: 'bi-cash-coin' },
  { label: 'Services', icon: 'bi-tools' },
  { label: 'My Privileges', icon: 'bi-patch-check' },
  { label: 'Setting', icon: 'bi-gear', key: 'setting' },
]

function pilihMenu(menu) {
  emit('close')

  if (menu.key) {
    emit('pilih-halaman', menu.key)
    return
  }

  emit('toast', `Halaman ${menu.label} belum tersedia`)
}
</script>

<template>
  <transition name="fade">
    <div v-if="open" class="sidebar-backdrop d-md-none" @click="emit('close')"></div>
  </transition>

  <aside class="sidebar" :class="{ open }">
    <a href="#" class="brand" @click.prevent="emit('close')">
      <img :src="logoImg" alt="Logo BankDash" width="28" height="28" />
      <span>BankDash.</span>
    </a>

    <nav class="side-nav" aria-label="Menu utama">
      <a
        v-for="menu in menus"
        :key="menu.label"
        href="#"
        class="side-link"
        :class="{ active: menu.key === halaman }"
        :aria-current="menu.key === halaman ? 'page' : undefined"
        @click.prevent="pilihMenu(menu)"
      >

        <i class="bi" :class="menu.icon" aria-hidden="true"></i>
        <span>{{ menu.label }}</span>
      </a>
    </nav>
  </aside>
</template>
