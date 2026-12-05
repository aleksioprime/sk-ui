<script setup>
import { inject } from 'vue'
import UiIcon from './UiIcon.vue'
import { disclosureKey } from './disclosureContext.js'

const { open, panelId } = inject(disclosureKey)
</script>

<template>
  <button
    type="button"
    class="inline-flex min-h-8 max-w-full items-center gap-1.5 rounded-control px-2 text-start text-sm font-medium text-brand-700 no-underline hover:bg-brand-50 hover:text-brand-800"
    :aria-expanded="open"
    :aria-controls="panelId"
    @click="open = !open"
  >
    <UiIcon
      name="chevron-right"
      class="motion-safe:transition-transform motion-safe:duration-200"
      :class="open ? 'rotate-90' : 'rtl:rotate-180'"
    />
    <span class="min-w-0"><slot /></span>
  </button>
</template>
