<script setup>
import chipImg from '../assets/chip.png'

const emit = defineEmits(['toast'])

const cards = [
  {
    variant: 'blue',
    balance: '$5,756',
    holder: 'Eddy Cusuma',
    valid: '12/22',
    number: '3778 **** **** 1234',
  },
  {
    variant: 'white',
    balance: '$5,756',
    holder: 'Eddy Cusuma',
    valid: '12/22',
    number: '3778 **** **** 1234',
  },
]

function tambahKartu() {
  emit('toast', 'Fitur tambah kartu segera hadir')
}
</script>

<template>
  <section class="cards-section">
    <div class="cards-head">
      <h2 class="section-title">My Cards</h2>

      <button type="button" class="add-card" @click="tambahKartu">+ Add Card</button>
    </div>

    <div class="cards-track">
      <article
        v-for="card in cards"
        :key="card.variant"
        class="bank-card"
        :class="`bank-card--${card.variant}`"
      >
        <div class="d-flex align-items-start justify-content-between">
          <div>
            <span class="card-label">Balance</span>

            <div class="card-amount">{{ card.balance }}</div>
          </div>

          <img class="card-chip" :src="chipImg" alt="" width="34" height="34" />
        </div>

        <div class="card-meta">
          <div>
            <span class="card-label">CARD HOLDER</span>
            <strong>{{ card.holder }}</strong>
          </div>
          <div>
            <span class="card-label">VALID THRU</span>
            <strong>{{ card.valid }}</strong>
          </div>
        </div>

        <div class="card-bottom">
          <span class="card-number">{{ card.number }}</span>

          <div class="mc-logo mc-logo--sm" aria-hidden="true">
            <span></span>
            <span></span>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>
