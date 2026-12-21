<script setup>
import { ref } from 'vue'

const emit = defineEmits(['toast'])

const duaFaktor = ref(true)
const passwordLama = ref('')
const passwordBaru = ref('')

function simpan() {
  if (!passwordLama.value && !passwordBaru.value) {
    emit('toast', 'Keamanan berhasil disimpan')
    return
  }
  if (!passwordLama.value || !passwordBaru.value) {
    emit('toast', 'Isi Current Password dan New Password')
    return
  }
  if (passwordBaru.value.length < 8) {
    emit('toast', 'Password baru minimal 8 karakter')
    return
  }

  passwordLama.value = ''
  passwordBaru.value = ''
  emit('toast', 'Password berhasil diubah')
}
</script>

<template>
  <form class="security-form" novalidate @submit.prevent="simpan">
    <h3 class="pref-title">Two-factor Authentication</h3>

    <div class="pref-list">
      <label class="pref-row">
        <input v-model="duaFaktor" class="pref-switch" type="checkbox" />
        <span class="pref-track" aria-hidden="true"></span>
        <span class="pref-text">Enable or disable two factor authentication</span>
      </label>
    </div>

    <h3 class="pref-title">Change Password</h3>

    <div class="security-fields">
      <div class="profile-field">
        <label for="security-password-lama">Current Password</label>
        <input
          id="security-password-lama"
          v-model="passwordLama"
          class="setting-input setting-input--password"
          type="password"
          name="currentPassword"
          placeholder="*********"
          autocomplete="current-password"
        />
      </div>

      <div class="profile-field">
        <label for="security-password-baru">New Password</label>
        <input
          id="security-password-baru"
          v-model="passwordBaru"
          class="setting-input setting-input--password"
          type="password"
          name="newPassword"
          placeholder="*********"
          autocomplete="new-password"
        />
      </div>
    </div>

    <div class="pref-actions security-actions">
      <button type="submit" class="btn-save">Save</button>
    </div>
  </form>
</template>
