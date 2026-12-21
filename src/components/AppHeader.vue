<script setup>
import { ref } from 'vue'
import avatarImg from '../assets/avatar.png'

defineProps({
  search: { type: String, default: '' },
  judul: { type: String, default: 'Transactions' },
  foto: { type: String, default: avatarImg },
})

const emit = defineEmits(['update:search', 'toggle-sidebar'])

const menuOpen = ref(false)

const menuProfil = [
  { label: 'My Profile', icon: 'bi-person' },
  { label: 'Settings', icon: 'bi-gear' },
  { label: 'Logout', icon: 'bi-box-arrow-right' },
]
</script>

<template>
  <header class="app-header">
    <button
      type="button"
      class="icon-btn menu-btn d-md-none"
      aria-label="Buka menu"
      @click="emit('toggle-sidebar')"
    >
      <i class="bi bi-list"></i>
    </button>

    <h1 class="page-title">{{ judul }}</h1>

    <div class="header-tools">
      <div class="search-box d-none d-md-block">
        <i class="bi bi-search" aria-hidden="true"></i>

        <input
          type="search"
          placeholder="Search for something"
          aria-label="Cari"
          :value="search"
          @input="emit('update:search', $event.target.value)"
        />
      </div>

      <button type="button" class="icon-btn d-none d-md-inline-flex" aria-label="Pengaturan">
        <i class="bi bi-gear"></i>
      </button>

      <button type="button" class="icon-btn bell d-none d-md-inline-flex" aria-label="Notifikasi">
        <i class="bi bi-bell"></i>
        <span class="dot"></span>
      </button>

      <div class="avatar-wrap">
        <button
          type="button"
          class="avatar-btn"
          aria-label="Menu profil"
          :aria-expanded="menuOpen"
          @click="menuOpen = !menuOpen"
        >
          <img :src="foto" alt="Foto profil pengguna" width="44" height="44" />
        </button>

        <transition name="drop">
          <div v-if="menuOpen" class="avatar-menu">
            <button
              v-for="item in menuProfil"
              :key="item.label"
              type="button"
              @click="menuOpen = false"
            >
              <i class="bi" :class="item.icon"></i>
              {{ item.label }}
            </button>
          </div>
        </transition>
      </div>
    </div>

    <div class="search-box search-box--mobile">
      <i class="bi bi-search" aria-hidden="true"></i>
      <input
        type="search"
        placeholder="Search for something"
        aria-label="Cari"
        :value="search"
        @input="emit('update:search', $event.target.value)"
      />
    </div>
  </header>
</template>
