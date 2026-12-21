<script setup>
import { ref } from 'vue'

const emit = defineEmits(['toast'])

const mataUang = ref('USD')
const zonaWaktu = ref('(GMT-12:00) International Date Line West')

const pilihanMataUang = ['USD', 'EUR', 'GBP', 'IDR', 'SGD', 'JPY']
const pilihanZonaWaktu = [
  '(GMT-12:00) International Date Line West',
  '(GMT-08:00) Pacific Time',
  '(GMT-05:00) Eastern Time',
  '(GMT+00:00) London',
  '(GMT+07:00) Jakarta',
  '(GMT+09:00) Tokyo',
]

const preferensi = ref({
  notifDigital: true,
  notifMerchant: false,
  notifRekomendasi: true,
})

const daftarNotifikasi = [
  { key: 'notifDigital', label: 'I send or receive digita currency' },
  { key: 'notifMerchant', label: 'I receive merchant order' },
  { key: 'notifRekomendasi', label: 'There are recommendation for my account' },
]

function simpan() {
  emit('toast', 'Preferensi berhasil disimpan')
}
</script>

<template>
  <form class="preferences-form" novalidate @submit.prevent="simpan">
    <div class="profile-grid">
      <div class="profile-field">
        <label for="pref-currency">Currency</label>
        <select id="pref-currency" v-model="mataUang" class="setting-input setting-select">
          <option v-for="uang in pilihanMataUang" :key="uang" :value="uang">{{ uang }}</option>
        </select>
      </div>

      <div class="profile-field">
        <label for="pref-timezone">Time Zone</label>
        <select id="pref-timezone" v-model="zonaWaktu" class="setting-input setting-select">
          <option v-for="zona in pilihanZonaWaktu" :key="zona" :value="zona">{{ zona }}</option>
        </select>
      </div>
    </div>

    <h3 class="pref-title">Notification</h3>

    <div class="pref-list">
      <label v-for="item in daftarNotifikasi" :key="item.key" class="pref-row">
        <input v-model="preferensi[item.key]" class="pref-switch" type="checkbox" />
        <span class="pref-track" aria-hidden="true"></span>
        <span class="pref-text">{{ item.label }}</span>
      </label>
    </div>

    <div class="pref-actions">
      <button type="submit" class="btn-save">Save</button>
    </div>
  </form>
</template>
