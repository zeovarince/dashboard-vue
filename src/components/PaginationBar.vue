<script setup>
const props = defineProps({
  page: { type: Number, required: true },
  total: { type: Number, required: true },
})

const emit = defineEmits(['update:page'])

function pindahHalaman(target) {

  if (target < 1 || target > props.total || target === props.page) return
  emit('update:page', target)
}
</script>

<template>
  <nav v-if="total > 1" class="pager" aria-label="Navigasi halaman">

    <button
      type="button"
      class="pager-arrow"
      :disabled="page === 1"
      @click="pindahHalaman(page - 1)"
    >
      <i class="bi bi-chevron-left" aria-hidden="true"></i>
      Previous
    </button>

    <button
      v-for="nomor in total"
      :key="nomor"
      type="button"
      class="pager-num"
      :class="{ active: nomor === page }"
      :aria-current="nomor === page ? 'page' : undefined"
      @click="pindahHalaman(nomor)"
    >
      {{ nomor }}
    </button>

    <button
      type="button"
      class="pager-arrow"
      :disabled="page === total"
      @click="pindahHalaman(page + 1)"
    >
      Next
      <i class="bi bi-chevron-right" aria-hidden="true"></i>
    </button>
  </nav>
</template>
