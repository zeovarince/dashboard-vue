<script setup>
import chipImg from '../assets/chip.png'

const emit = defineEmits(['toast'])

const kartu = {
  balance: '$5,756',
  holder: 'Eddy Cusuma',
  valid: '12/22',
  number: '3778 **** **** 1234',
}

function lihatSemua() {
  emit('toast', 'Halaman Credit Cards belum tersedia')
}
</script>

<template>
  <section class="account-card-section">
    <div class="account-section-head">
      <h2 class="section-title">My Card</h2>
      <button type="button" class="link-more" @click="lihatSemua">See All</button>
    </div>

    <article class="bank-card bank-card--blue account-bank-card">
      <div class="d-flex align-items-start justify-content-between">
        <div>
          <span class="card-label">Balance</span>

          <div class="card-amount">{{ kartu.balance }}</div>
        </div>

        <img class="card-chip" :src="chipImg" alt="" width="34" height="34" />
      </div>

      <div class="card-meta">
        <div>
          <span class="card-label">CARD HOLDER</span>
          <strong>{{ kartu.holder }}</strong>
        </div>
        <div>
          <span class="card-label">VALID THRU</span>
          <strong>{{ kartu.valid }}</strong>
        </div>
      </div>

      <div class="card-bottom">
        <span class="card-number">{{ kartu.number }}</span>

        <div class="mc-logo mc-logo--sm" aria-hidden="true">
          <span></span>
          <span></span>
        </div>
      </div>
    </article>
  </section>
</template>
