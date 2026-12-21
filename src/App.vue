<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import AppSidebar from './components/AppSidebar.vue'
import AppHeader from './components/AppHeader.vue'
import TransactionsPage from './pages/TransactionsPage.vue'
import AccountsPage from './pages/AccountsPage.vue'
import SettingPage from './pages/SettingPage.vue'
import avatarImg from './assets/avatar.png'

const sidebarOpen = ref(false)
const search = ref('')

const fotoProfil = ref(avatarImg)

const halaman = ref('transactions')

const daftarJudul = {
  transactions: 'Transactions',
  accounts: 'Accounts',
  setting: 'Setting',
}

const judulHalaman = computed(() => daftarJudul[halaman.value] ?? 'BankDash.')

const toast = ref('')
let toastTimer = null

function tampilkanToast(pesan) {
  toast.value = pesan
  clearTimeout(toastTimer)
  toastTimer = setTimeout(() => {
    toast.value = ''
  }, 2400)
}

function gantiHalaman(tujuan) {
  if (tujuan === halaman.value) return
  halaman.value = tujuan
  search.value = ''
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

onMounted(() => {
  console.info('aplikasi BankDash siap')
})

watch(sidebarOpen, (open) => {

  document.body.style.overflow = open ? 'hidden' : ''
})

onBeforeUnmount(() => {
  document.body.style.overflow = ''
  clearTimeout(toastTimer)
})
</script>

<template>
  <div class="app-shell">
    <AppSidebar
      :open="sidebarOpen"
      :halaman="halaman"
      @close="sidebarOpen = false"
      @toast="tampilkanToast"
      @pilih-halaman="gantiHalaman"
    />

    <div class="app-main">
      <AppHeader
        v-model:search="search"
        :judul="judulHalaman"
        :foto="fotoProfil"
        @toggle-sidebar="sidebarOpen = true"
      />

      <main class="app-content">
        <transition name="page" mode="out-in">
          <TransactionsPage
            v-if="halaman === 'transactions'"
            key="transactions"
            :search="search"
            @toast="tampilkanToast"
          />
          <AccountsPage
            v-else-if="halaman === 'accounts'"
            key="accounts"
            :search="search"
            @toast="tampilkanToast"
          />

          <SettingPage
            v-else-if="halaman === 'setting'"
            key="setting"
            :foto="fotoProfil"
            @ubah-foto="fotoProfil = $event"
            @toast="tampilkanToast"
          />
        </transition>
      </main>
    </div>

    <transition name="toast">
      <div v-if="toast" class="mini-toast" role="status">
        <i class="bi bi-info-circle"></i>
        {{ toast }}
      </div>
    </transition>
  </div>
</template>
