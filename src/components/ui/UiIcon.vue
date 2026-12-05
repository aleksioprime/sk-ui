<script setup>
import { computed } from 'vue'

const icons = {
  copy: 'M8 16H5a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1h10a1 1 0 0 1 1 1v3M9 8h10a1 1 0 0 1 1 1v10a1 1 0 0 1-1 1H9a1 1 0 0 1-1-1V9a1 1 0 0 1 1-1Z',
  check: 'm5 12 4.5 4.5L19 7',
  'external-link': 'M14 4h6v6m0-6-9 9m0-7H5a1 1 0 0 0-1 1v12a1 1 0 0 0 1 1h12a1 1 0 0 0 1-1v-6',
  search: 'M16 10a6 6 0 1 1-12 0 6 6 0 0 1 12 0Zm-1.75 4.25L20 20',
  x: 'M6 6l12 12M18 6 6 18',
  'chevron-down': 'm6 9 6 6 6-6',
  'chevron-right': 'm9 6 6 6-6 6',
  menu: 'M4 6h16M4 12h16M4 18h16',
  more: 'M5 12h.1M12 12h.1M19 12h.1',
  plus: 'M12 5v14M5 12h14',
  pencil: 'm15 5 4 4M4 20l1-5L16 4a2.8 2.8 0 0 1 4 4L9 19l-5 1Z',
  filter: 'M3 5h18l-7 8v6l-4 2v-8L3 5Z',
  sort: 'M8 19V5M4 9l4-4 4 4m4-4v14m-4-4 4 4 4-4',
  'arrow-up': 'M12 20V4m-6 6 6-6 6 6',
  'arrow-down': 'M12 4v16m-6-6 6 6 6-6',
  download: 'M12 4v11m-4-4 4 4 4-4M4 16v3a1 1 0 0 0 1 1h14a1 1 0 0 0 1-1v-3',
  'qr-code': 'M4 4h5v5H4zM15 4h5v5h-5zM4 15h5v5H4zM15 15h5v5m-5-2v2m-2-8h3m-4 4v4m8-8v.1',
  printer: 'M7 8V4h10v4M7 17H4v-7a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v7h-3M7 14h10v6H7zM16 11h1',
  refresh: 'M20 5v5h-5m5 0A8 8 0 0 0 5 7m-1 12v-5h5m-5 0a8 8 0 0 0 15 3',
  'circle-check': 'M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Zm-13 0 2.5 2.5L16 9',
  'circle-alert': 'M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Zm-9-4v5m0 3h.01',
  shield: 'M12 3c2.5 1.8 5.2 2.7 8 3v5c0 5.1-3 8.2-8 10-5-1.8-8-4.9-8-10V6c2.8-.3 5.5-1.2 8-3Zm-3 9 2 2 4-4',
  'user-plus': 'M13 7a4 4 0 1 1-8 0 4 4 0 0 1 8 0ZM3 20v-2a4 4 0 0 1 4-4h4a4 4 0 0 1 4 4v2m1-9h6m-3-3v6',
  'user-minus': 'M13 7a4 4 0 1 1-8 0 4 4 0 0 1 8 0ZM3 20v-2a4 4 0 0 1 4-4h4a4 4 0 0 1 4 4v2m1-9h6',
  mail: 'M5 5h14a1 1 0 0 1 1 1v12a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V6a1 1 0 0 1 1-1Zm-1 2 8 6 8-6',
  clock: 'M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Zm-9-5v5l3 2',
  history: 'M4 10a8 8 0 1 1 1.75 7.2M4 5v5h5m3-3v5l3 2',
  'log-in': 'M14 4h5a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1h-5M4 12h10m-4-4 4 4-4 4',
}

const props = defineProps({
  name: { type: String, required: true },
})
const path = computed(() => Object.hasOwn(icons, props.name) ? icons[props.name] : '')
</script>

<template>
  <svg
    v-if="path"
    aria-hidden="true"
    focusable="false"
    viewBox="0 0 24 24"
    width="16"
    height="16"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
    stroke-linecap="round"
    stroke-linejoin="round"
    class="shrink-0"
  >
    <path :d="path" />
  </svg>
</template>
