<script setup>
import { ref } from 'vue'
import avatarImg from '../assets/avatar.png'

defineProps({
  foto: { type: String, default: avatarImg },
})

const emit = defineEmits(['ubah-foto', 'toast'])

const form = ref({
  nama: 'Charlene Reed',
  username: 'Charlene Reed',
  email: 'charlenereed@gmail.com',
  password: '**********',
  tanggalLahir: '25 January 1990',
  alamatSekarang: 'San Jose, California, USA',
  alamatTetap: 'San Jose, California, USA',
  kota: 'San Jose',
  kodePos: '45962',
  negara: 'USA',
})

const pilihanTanggalLahir = [
  '25 January 1990',
  '14 February 1988',
  '03 June 1992',
  '19 October 1995',
]

const inputFoto = ref(null)

let urlSebelumnya = null

function bukaPilihFoto() {
  inputFoto.value?.click()
}

function pilihFoto(event) {
  const file = event.target.files[0]
  event.target.value = ''
  if (!file) return

  if (!file.type.startsWith('image/')) {
    emit('toast', 'File harus berupa gambar')
    return
  }
  if (file.size > 2 * 1024 * 1024) {
    emit('toast', 'Ukuran foto maksimal 2 MB')
    return
  }

  if (urlSebelumnya) URL.revokeObjectURL(urlSebelumnya)
  const urlBaru = URL.createObjectURL(file)
  urlSebelumnya = urlBaru

  emit('ubah-foto', urlBaru)
  emit('toast', 'Foto profil berhasil diperbarui')
}

function simpan() {
  const nama = form.value.nama.trim()
  const email = form.value.email.trim()

  if (!nama || !email) {
    emit('toast', 'Nama dan email wajib diisi')
    return
  }
  if (!email.includes('@') || !email.includes('.')) {
    emit('toast', 'Format email belum benar')
    return
  }

  emit('toast', 'Profil berhasil disimpan')
}
</script>

<template>
  <form class="profile-form" novalidate @submit.prevent="simpan">
    <div class="profile-avatar-col">
      <div class="profile-avatar">
        <img :src="foto" alt="Foto profil" width="130" height="130" />
        <button
          type="button"
          class="profile-avatar-edit"
          aria-label="Ganti foto profil"
          @click="bukaPilihFoto"
        >
          <i class="bi bi-pencil-fill" aria-hidden="true"></i>
        </button>

        <input
          ref="inputFoto"
          class="visually-hidden"
          type="file"
          accept="image/*"
          aria-label="Pilih file foto profil"
          @change="pilihFoto"
        />
      </div>
    </div>

    <div class="profile-fields-col">
      <div class="profile-grid">
        <div class="profile-field">
          <label for="setting-nama">Your Name</label>
          <input id="setting-nama" v-model="form.nama" class="setting-input" type="text" name="nama" />
        </div>

        <div class="profile-field">
          <label for="setting-username">User Name</label>
          <input
            id="setting-username"
            v-model="form.username"
            class="setting-input"
            type="text"
            name="username"
          />
        </div>

        <div class="profile-field">
          <label for="setting-email">Email</label>
          <input
            id="setting-email"
            v-model="form.email"
            class="setting-input"
            type="email"
            name="email"
          />
        </div>

        <div class="profile-field">
          <label for="setting-password">Password</label>
          <input
            id="setting-password"
            v-model="form.password"
            class="setting-input setting-input--password"
            type="password"
            name="password"
            autocomplete="new-password"
          />
        </div>

        <div class="profile-field">
          <label for="setting-lahir">Date of Birth</label>
          <div class="select-wrap">
            <select id="setting-lahir" v-model="form.tanggalLahir" class="setting-input setting-select" name="tanggalLahir">
              <option v-for="tanggal in pilihanTanggalLahir" :key="tanggal" :value="tanggal">
                {{ tanggal }}
              </option>
            </select>
            <i class="bi bi-chevron-down" aria-hidden="true"></i>
          </div>
        </div>

        <div class="profile-field">
          <label for="setting-alamat-sekarang">Present Address</label>
          <input
            id="setting-alamat-sekarang"
            v-model="form.alamatSekarang"
            class="setting-input"
            type="text"
            name="alamatSekarang"
          />
        </div>

        <div class="profile-field">
          <label for="setting-alamat-tetap">Permanent Address</label>
          <input
            id="setting-alamat-tetap"
            v-model="form.alamatTetap"
            class="setting-input"
            type="text"
            name="alamatTetap"
          />
        </div>

        <div class="profile-field">
          <label for="setting-kota">City</label>
          <input id="setting-kota" v-model="form.kota" class="setting-input" type="text" name="kota" />
        </div>

        <div class="profile-field">
          <label for="setting-kodepos">Postal Code</label>
          <input
            id="setting-kodepos"
            v-model="form.kodePos"
            class="setting-input"
            type="text"
            inputmode="numeric"
            name="kodePos"
          />
        </div>

        <div class="profile-field">
          <label for="setting-negara">Country</label>
          <input
            id="setting-negara"
            v-model="form.negara"
            class="setting-input"
            type="text"
            name="negara"
          />
        </div>
      </div>

      <div class="profile-actions">
        <button type="submit" class="btn-save">Save</button>
      </div>
    </div>
  </form>
</template>
