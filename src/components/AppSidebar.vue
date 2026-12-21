<script setup>
import logoImg from '../assets/logo.png'
import SidebarIcon from './SidebarIcon.vue'

defineProps({
  open: { type: Boolean, default: false },
  halaman: { type: String, default: 'transactions' },
})

const emit = defineEmits(['close', 'toast', 'pilih-halaman'])

const menus = [
  { label: 'Dashboard', ikon: 'dashboard' },
  { label: 'Transactions', ikon: 'transactions', key: 'transactions' },
  { label: 'Accounts', ikon: 'accounts', key: 'accounts' },
  { label: 'Investments', ikon: 'investments' },
  { label: 'Credit Cards', ikon: 'credit-cards' },
  { label: 'Loans', ikon: 'loans' },
  { label: 'Services', ikon: 'services' },
  { label: 'My Privileges', ikon: 'privileges' },
  { label: 'Setting', ikon: 'setting', key: 'setting' },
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

        <SidebarIcon :nama="menu.ikon" />
        <span>{{ menu.label }}</span>
      </a>
    </nav>
  </aside>
</template>
