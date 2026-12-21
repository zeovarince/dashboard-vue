<script setup>
defineProps({
  nama: { type: String, required: true },
})
</script>

<template>
  <svg
    v-if="nama === 'dashboard'"
    class="side-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <path
      d="M12 .4c-.45 0-.9.16-1.26.5L.95 9.95c-.7.65-.65 1.8.1 2.41.27.22.61.34.95.34h.35c.27 0 .45.18.45.45v8.45c0 1.1.9 2 2 2h3.4c.8 0 1.5-.7 1.5-1.5v-4.6c0-1.2.8-2 2-2h.8c1.2 0 2 .8 2 2v4.6c0 .8.7 1.5 1.5 1.5h3.2c1.25 0 2.25-.95 2.25-2.2v-8.25c0-.27.18-.45.45-.45h.35c.35 0 .7-.13.97-.36.73-.62.78-1.76.08-2.41L13.26.9c-.36-.34-.81-.5-1.26-.5Z"
    />
  </svg>

  <svg
    v-else-if="nama === 'transactions'"
    class="side-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <rect x="4.8" y="0.4" width="14" height="23.2" rx="2.8" />
    <rect x="4.8" y="4.1" width="14" height="1.6" fill="#fff" opacity="0.38" />
    <rect x="4.8" y="20.2" width="14" height="1.6" fill="#fff" opacity="0.38" />
    <path d="M18.6 3.2 23.8 7 18.6 10.8Z" />
    <rect x="16.3" y="6.35" width="2.5" height="1.5" rx="0.2" fill="#fff" />
    <path d="M4.9 12.3 0.1 16.2 4.9 20.1Z" />
    <rect x="5.1" y="16.45" width="2.3" height="1.5" rx="0.2" fill="#fff" />
    <path d="M11.8 7.2v9.4" stroke="#fff" stroke-width="1.35" stroke-linecap="round" />
    <path
      d="M13.9 9.35c-.35-.9-1.15-1.4-2.15-1.4-1.4 0-2.35.75-2.35 1.85 0 1.1.95 1.6 2.45 1.9 1.5.3 2.55.85 2.55 2.05 0 1.2-1.05 1.95-2.55 1.95-1.4 0-2.4-.6-2.8-1.65"
      fill="none"
      stroke="#fff"
      stroke-width="1.7"
      stroke-linecap="round"
    />
  </svg>

  <svg
    v-else-if="nama === 'accounts'"
    class="side-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <circle cx="12" cy="5.9" r="5.8" />
    <path
      d="M12 14.2c-.8 0-1.3-.5-1.6-1.05-.4-.5-1.2-.65-1.9-.65C5.4 12.5 2.8 14.9 2.8 18.3v2.9c0 1.3 1.1 2.4 2.4 2.4h13.6c1.3 0 2.4-1.1 2.4-2.4v-2.9c0-3.4-2.6-5.8-5.7-5.8-.7 0-1.5.15-1.9.65-.3.55-.8 1.05-1.6 1.05Z"
    />
  </svg>

  <svg
    v-else-if="nama === 'investments'"
    class="side-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <circle cx="12" cy="7.6" r="5.7" />
    <path d="M12 3.8v7.6" stroke="#fff" stroke-width="1.25" stroke-linecap="round" />
    <path
      d="M13.5 5.55c-.25-.6-.85-.95-1.5-.95-.95 0-1.6.5-1.6 1.25 0 .75.65 1.1 1.65 1.35 1 .25 1.7.65 1.7 1.5 0 .85-.7 1.35-1.75 1.35-1 0-1.7-.4-2-1.15"
      fill="none"
      stroke="#fff"
      stroke-width="1.5"
      stroke-linecap="round"
    />
    <rect x="0.8" y="10.3" width="4.6" height="13.2" rx="1" />
    <rect x="6.75" y="14.7" width="4.6" height="8.8" rx="1" />
    <rect x="12.65" y="14.7" width="4.6" height="8.8" rx="1" />
    <rect x="18.6" y="10.3" width="4.6" height="13.2" rx="1" />
  </svg>

  <svg
    v-else-if="nama === 'credit-cards'"
    class="side-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <rect x="1" y="3" width="20" height="3.9" rx="1.8" />
    <rect x="0.2" y="8" width="21.3" height="2.7" rx="1.35" />
    <rect x="0.2" y="11.7" width="13.6" height="7.5" rx="1.8" />
    <rect x="3.1" y="13.3" width="4" height="1.8" rx="0.45" fill="#fff" />
    <rect x="8.2" y="13.3" width="3.2" height="1.8" rx="0.45" fill="#fff" />
    <circle cx="17.9" cy="15.1" r="5.5" fill="#fff" />
    <circle cx="17.9" cy="15.1" r="4.5" />
    <path d="M17.9 12.2v5.8" stroke="#fff" stroke-width="1.15" stroke-linecap="round" />
    <path
      d="M19.45 13.55c-.25-.55-.8-.85-1.45-.85-.85 0-1.45.45-1.45 1.15 0 .7.6 1 1.5 1.25.9.25 1.55.6 1.55 1.4 0 .75-.65 1.25-1.6 1.25-.95 0-1.5-.4-1.75-1"
      fill="none"
      stroke="#fff"
      stroke-width="1.35"
      stroke-linecap="round"
    />
  </svg>

  <svg
    v-else-if="nama === 'loans'"
    class="side-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <circle cx="14" cy="7.1" r="7" />
    <path d="M14 3v8.2" stroke="#fff" stroke-width="1.3" stroke-linecap="round" />
    <path
      d="M16 4.2c-.3-.7-.95-1.1-1.8-1.1-1.05 0-1.8.6-1.8 1.45 0 .9.7 1.27 1.8 1.55 1.1.28 2 .72 2 1.7 0 .98-.85 1.62-2.05 1.62-1.1 0-1.85-.52-2.17-1.32"
      fill="none"
      stroke="#fff"
      stroke-width="1.65"
      stroke-linecap="round"
    />
    <rect x="0.7" y="16.8" width="2" height="7.2" rx="1" />
    <rect x="4.8" y="14.9" width="11.8" height="8.7" rx="2.3" />
    <path d="M15.4 21 21 17.3" stroke="currentColor" stroke-width="4.5" stroke-linecap="round" />
    <path d="M11.3 19.9 16.4 19.1" stroke="#fff" stroke-width="1.6" stroke-linecap="round" />
  </svg>

  <svg
    v-else-if="nama === 'services'"
    class="side-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <path d="M6.4 7.2 16.3 16.5" stroke="currentColor" stroke-width="2.8" stroke-linecap="round" />
    <circle cx="5.6" cy="5.1" r="4.9" />
    <path d="M-0.4 0.4 4.3 4.3" stroke="#fff" stroke-width="2.4" stroke-linecap="round" />
    <circle cx="18.7" cy="18.4" r="5.2" />
    <path d="M24.4 21.6 19.2 20.3" stroke="#fff" stroke-width="2.5" stroke-linecap="round" />
    <path d="M5.2 19 19 5.2" stroke="currentColor" stroke-width="2.7" stroke-linecap="round" />
    <circle cx="3.8" cy="20.5" r="3.3" />
    <circle cx="4.6" cy="19.6" r="1.15" fill="#fff" />
    <path d="M18.9 5.3 21.3 2.6" stroke="currentColor" stroke-width="5.4" stroke-linecap="round" />
  </svg>

  <svg
    v-else-if="nama === 'privileges'"
    class="side-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <circle cx="8.2" cy="6.6" r="6.6" />
    <path
      d="M2.4 9.6c.2 1.9.6 3.6 1.2 4.8.4.9 1.1 1.4 2.1 1.4h1.8c1 0 1.7-.5 2.1-1.3.9-1.4 1.8-2.9 2.6-4.1Z"
    />
    <ellipse cx="12.2" cy="13" rx="2.5" ry="2.8" />
    <path
      d="M10.9 10.8c-.4 1.8-.9 3.4-1.1 5.2"
      fill="none"
      stroke="#fff"
      stroke-width="1.2"
      stroke-linecap="round"
    />
    <circle cx="16.7" cy="6.7" r="7" fill="#fff" />
    <circle cx="16.7" cy="6.7" r="5.9" />
    <path d="M16.7 2.8v7.9" stroke="#fff" stroke-width="1.2" stroke-linecap="round" />
    <path
      d="M18.45 4.15c-.3-.7-.95-1.1-1.75-1.1-1.05 0-1.8.57-1.8 1.45 0 .9.7 1.28 1.8 1.55 1.1.27 2.02.7 2.02 1.71 0 1-.86 1.64-2.04 1.64-1.13 0-1.86-.5-2.2-1.32"
      fill="none"
      stroke="#fff"
      stroke-width="1.55"
      stroke-linecap="round"
    />
    <rect x="5.9" y="18" width="6.6" height="2.2" rx="1.1" />
    <rect x="8" y="21" width="3.8" height="2.8" rx="1.1" />
  </svg>

  <svg
    v-else-if="nama === 'setting'"
    class="side-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <rect x="8.9" y="0.4" width="6.2" height="5.8" rx="1.7" />
    <rect x="8.9" y="0.4" width="6.2" height="5.8" rx="1.7" transform="rotate(45 12 12)" />
    <rect x="8.9" y="0.4" width="6.2" height="5.8" rx="1.7" transform="rotate(90 12 12)" />
    <rect x="8.9" y="0.4" width="6.2" height="5.8" rx="1.7" transform="rotate(135 12 12)" />
    <rect x="8.9" y="0.4" width="6.2" height="5.8" rx="1.7" transform="rotate(180 12 12)" />
    <rect x="8.9" y="0.4" width="6.2" height="5.8" rx="1.7" transform="rotate(225 12 12)" />
    <rect x="8.9" y="0.4" width="6.2" height="5.8" rx="1.7" transform="rotate(270 12 12)" />
    <rect x="8.9" y="0.4" width="6.2" height="5.8" rx="1.7" transform="rotate(315 12 12)" />
    <circle cx="12" cy="12" r="8.2" />
    <circle cx="12" cy="12" r="4.5" fill="#fff" />
  </svg>
</template>
