<script setup>
defineProps({
  nama: { type: String, required: true },
})
</script>

<template>
  <svg
    v-if="nama === 'money-bag'"
    class="acc-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <rect x="6.9" y="2.7" width="10.2" height="3.2" rx="1.6" />
    <path
      d="M15.3 7.1c.9 0 1.6.45 2.1 1.2 1 1.5 1.8 3.4 1.8 5.6 0 4.5-2.9 7.6-7.2 7.6s-7.2-3.1-7.2-7.6c0-2.2.8-4.1 1.8-5.6.5-.75 1.2-1.2 2.1-1.2Z"
    />
    <path
      d="M13.85 12.95c-.35-.6-1-1-1.85-1-1.1 0-1.9.55-1.9 1.35 0 .85.75 1.25 1.95 1.52 1.2.27 2 .68 2 1.58 0 .9-.85 1.5-2.05 1.5-1.1 0-1.95-.45-2.3-1.2"
      fill="none"
      stroke="#fff"
      stroke-width="1.55"
      stroke-linecap="round"
    />
    <path d="M12 11.3v7.4" fill="none" stroke="#fff" stroke-width="1.55" stroke-linecap="round" />
  </svg>

  <svg
    v-else-if="nama === 'income'"
    class="acc-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <circle cx="13.3" cy="7.8" r="4.3" />
    <path
      d="M14.45 6.95c-.22-.42-.62-.68-1.12-.68-.68 0-1.18.32-1.18.8 0 .5.45.72 1.15.9.7.18 1.22.42 1.22.95 0 .54-.52.9-1.22.9-.62 0-1.1-.26-1.34-.72"
      fill="none"
      stroke="#fff"
      stroke-width="1.15"
      stroke-linecap="round"
    />
    <path d="M13.3 5.7v4.4" fill="none" stroke="#fff" stroke-width="1.15" stroke-linecap="round" />
    <rect x="8.5" y="13.6" width="8.8" height="4.1" rx="2.05" />
    <rect x="9.2" y="12.9" width="3.6" height="3.4" rx="1.7" />
    <path
      d="M15.9 16.3c1.7-.2 2.9-1 3.5-2.6"
      fill="none"
      stroke="currentColor"
      stroke-width="2.4"
      stroke-linecap="round"
    />
    <path
      d="M12.6 15.15h3.2"
      fill="none"
      stroke="#fff"
      stroke-width="1.15"
      stroke-linecap="round"
    />
    <rect
      x="2.7"
      y="13.85"
      width="4.4"
      height="6.8"
      rx="1.5"
      transform="rotate(-18 4.9 17.25)"
    />
  </svg>

  <svg
    v-else-if="nama === 'expense'"
    class="acc-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <rect x="4.1" y="2.7" width="11.6" height="18.9" rx="2.3" />
    <path
      d="M18 2.65h1.5c.85 0 1.5.65 1.5 1.5v5.45c0 .85-.65 1.5-1.5 1.5h-2.5c-.6 0-1.05-.45-1.05-1.05V3.9c0-.7.55-1.25 1.25-1.25Z"
    />
    <rect
      x="8.9"
      y="6.4"
      width="3"
      height="3"
      rx="0.8"
      transform="rotate(45 10.4 7.9)"
      fill="#fff"
    />
    <rect x="7.2" y="10.95" width="4.2" height="1.3" rx="0.65" fill="#fff" />
    <rect x="7.2" y="13.05" width="2.7" height="1.3" rx="0.65" fill="#fff" />
    <rect x="7.2" y="15.15" width="4.2" height="1.3" rx="0.65" fill="#fff" />
    <circle cx="16.3" cy="16.2" r="5.3" fill="#fff" />
    <circle cx="16.3" cy="16.2" r="4.35" />
    <path
      d="M17.5 15.1c-.2-.42-.62-.68-1.15-.68-.72 0-1.25.35-1.25.86 0 .55.5.8 1.28 1 .78.2 1.3.45 1.3 1.02 0 .58-.56.98-1.32.98-.72 0-1.25-.28-1.52-.8"
      fill="none"
      stroke="#fff"
      stroke-width="1.15"
      stroke-linecap="round"
    />
    <path d="M16.3 13.4v5.7" fill="none" stroke="#fff" stroke-width="1.15" stroke-linecap="round" />
  </svg>

  <svg
    v-else-if="nama === 'saving'"
    class="acc-icon"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
  >
    <path
      d="M5.6 12.6c-.9-.8-2-.9-2.9-.2"
      fill="none"
      stroke="currentColor"
      stroke-width="1.4"
      stroke-linecap="round"
    />
    <ellipse cx="12.3" cy="14.9" rx="7.3" ry="3.7" />
    <path
      d="M14.8 12c.1-1.9 1.2-3.5 2.9-4.2.7-.3 1.4 0 1.7.6l.3.9c.4 1 0 2.1-.8 2.8l-1.5 1.2Z"
    />
    <rect x="17" y="11.9" width="3.6" height="3.3" rx="1.65" />
    <rect x="7.3" y="16.7" width="2.5" height="4" rx="1.05" />
    <rect x="14.1" y="16.7" width="2.5" height="4" rx="1.05" />
    <circle cx="9.1" cy="8.4" r="4.25" fill="#fff" />
    <circle cx="9.1" cy="8.4" r="3.6" />
    <circle cx="9.1" cy="8.4" r="2.2" fill="#fff" />
    <path
      d="M9.95 7.35c-.18-.35-.5-.56-.92-.56-.56 0-.96.3-.96.7 0 .46.4.64 1 .8.6.15 1 .35 1 .78 0 .44-.42.76-1 .76-.52 0-.94-.22-1.12-.62"
      fill="none"
      stroke="currentColor"
      stroke-width="0.85"
      stroke-linecap="round"
    />
    <path
      d="M9.1 6.55v3.75"
      fill="none"
      stroke="currentColor"
      stroke-width="0.85"
      stroke-linecap="round"
    />
    <circle cx="16.4" cy="13" r="0.75" fill="#fff" />
  </svg>

  <svg
    v-else-if="nama === 'sync'"
    class="acc-icon"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="1.55"
    stroke-linecap="round"
    stroke-linejoin="round"
    aria-hidden="true"
  >
    <path d="M4.4 11.3A7.6 7.6 0 0 1 18.6 8.2" />
    <path d="M19.6 10.4 19.8 7.4 16.8 9Z" fill="currentColor" stroke-width="1.2" />
    <path d="M19.3 14A7.6 7.6 0 0 1 4.7 14" />
    <path d="M4.04 11.68 6.4 13.53 2.92 14.47Z" fill="currentColor" stroke-width="1.2" />
    <path d="M14.6 8.1 9.2 11.95 14.6 15.8Z" stroke-width="1.6" />
  </svg>

  <svg
    v-else-if="nama === 'tools'"
    class="acc-icon"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="1.55"
    stroke-linecap="round"
    stroke-linejoin="round"
    aria-hidden="true"
  >
    <path d="M19.02 5.36A3.2 3.2 0 1 0 19.49 8.03" />
    <rect
      x="7.8"
      y="7.8"
      width="3.2"
      height="12.6"
      rx="1.6"
      transform="rotate(41 9.4 14.1)"
    />
    <path d="M7.5 7.5 15.6 15.8" />
    <rect
      x="4.35"
      y="4.35"
      width="3.2"
      height="3.2"
      rx="1"
      transform="rotate(-45 5.95 5.95)"
      fill="currentColor"
    />
    <circle cx="5.95" cy="5.95" r="0.55" fill="#fff" stroke="none" />
    <rect
      x="15.4"
      y="14.7"
      width="3.8"
      height="6"
      rx="1.9"
      transform="rotate(-45 17.3 17.7)"
    />
  </svg>

  <svg
    v-else-if="nama === 'person'"
    class="acc-icon"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="1.6"
    stroke-linecap="round"
    stroke-linejoin="round"
    aria-hidden="true"
  >
    <circle cx="12" cy="7.6" r="3.6" />
    <path d="M4 20.1c0-4.3 3.5-7 8-7s8 2.7 8 7" />
  </svg>

  <svg
    v-else-if="nama === 'apple'"
    class="acc-icon"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="1.55"
    stroke-linecap="round"
    stroke-linejoin="round"
    aria-hidden="true"
  >
    <path
      d="M12.1 8.2c.9-.3 1.9-.4 2.9-.3 2.2.2 3.9 1.7 4.3 3.7.2.8-.5 1.4-1.4 1.7-.6.2-.7.9-.3 1.5.6.9 1.3 1.8 1.5 2.9.2 1.6-.9 2.8-2.5 3.1-1.2.2-2.4.1-3.4-.5-.6-.4-1.3-.4-1.9 0-1 .6-2.2.7-3.4.5-1.7-.3-2.8-1.5-3.3-3.1-.5-1.6-.6-3.2-.3-4.8.4-2.2 1.3-3.9 3.1-4.6.7-.3 1.2.2 1.9.1 1-.1 1.9-.4 2.8-.2Z"
    />
    <path d="M11.4 7.7c-.2-2.5 1-4.4 3.5-4.8.5 2.5-.7 4.3-3.5 4.8Z" />
  </svg>

  <svg
    v-else-if="nama === 'playstation'"
    class="acc-icon"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="1.5"
    stroke-linecap="round"
    stroke-linejoin="round"
    aria-hidden="true"
  >
    <defs>
      <mask id="acc-ps-s" maskUnits="userSpaceOnUse" x="0" y="0" width="24" height="24">
        <rect width="24" height="24" fill="#fff" />
        <path
          d="M9.8 13.6C7.4 13.1 5.2 14.1 5.2 15.9C5.2 17.9 7.9 19.1 12.3 19.1C16.6 19.1 19.2 17.8 19.2 16.2C19.2 14.6 17.2 13.7 14.8 13.7C14 13.7 13.3 13.9 12.8 14.2"
          fill="none"
          stroke="#000"
          stroke-width="0.95"
        />
      </mask>
    </defs>
    <path
      d="M9.8 13.6C7.4 13.1 5.2 14.1 5.2 15.9C5.2 17.9 7.9 19.1 12.3 19.1C16.6 19.1 19.2 17.8 19.2 16.2C19.2 14.6 17.2 13.7 14.8 13.7C14 13.7 13.3 13.9 12.8 14.2"
      stroke-width="3.3"
      mask="url(#acc-ps-s)"
    />
    <path
      d="M8.9 3.8c.7 0 1.7.1 2.6.4 2.6.7 4.7 2.2 4.7 4.1 0 1.8-1.9 3.1-4.9 3.7v7.3c0 .8-.6 1.3-1.3 1.3-.7 0-1.1-.5-1.1-1.3Z"
    />
  </svg>
</template>
