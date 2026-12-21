<script setup>
import { ref } from 'vue'
import ProfileForm from '../components/ProfileForm.vue'
import PreferencesForm from '../components/PreferencesForm.vue'
import SecurityForm from '../components/SecurityForm.vue'
import avatarImg from '../assets/avatar.png'

defineProps({
  foto: { type: String, default: avatarImg },
})

const emit = defineEmits(['ubah-foto', 'toast'])

const tabAktif = ref('profile')

const daftarTab = [
  { key: 'profile', label: 'Edit Profile' },
  { key: 'preferences', label: 'Preferences' },
  { key: 'security', label: 'Security' },
]
</script>

<template>
  <div class="setting-page">
    <section class="setting-card">
      <div class="setting-tabs" role="tablist" aria-label="Menu pengaturan">
        <button
          v-for="tab in daftarTab"
          :key="tab.key"
          type="button"
          role="tab"
          class="setting-tab"
          :class="{ active: tabAktif === tab.key }"
          :aria-selected="tabAktif === tab.key"
          @click="tabAktif = tab.key"
        >
          {{ tab.label }}
        </button>
      </div>

      <ProfileForm
        v-show="tabAktif === 'profile'"
        :foto="foto"
        @ubah-foto="emit('ubah-foto', $event)"
        @toast="emit('toast', $event)"
      />

      <PreferencesForm
        v-show="tabAktif === 'preferences'"
        @toast="emit('toast', $event)"
      />

      <SecurityForm v-show="tabAktif === 'security'" @toast="emit('toast', $event)" />
    </section>
  </div>
</template>
