<script setup>
import { computed } from 'vue'
import UiBadge from './UiBadge.vue'

// SyncRun.status из sk-common, без локального состояния запроса.
const statuses = {
  running: { tone: 'warning', icon: 'refresh', label: 'идёт' },
  success: { tone: 'success', icon: 'circle-check', label: 'завершена' },
  failed: { tone: 'danger', icon: 'circle-alert', label: 'ошибка' },
}
const props = defineProps({ status: { type: String, required: true } })
const state = computed(() => Object.hasOwn(statuses, props.status) ? statuses[props.status] : null)
</script>

<template>
  <UiBadge :tone="state?.tone" :icon="state?.icon">{{ state?.label ?? status }}</UiBadge>
</template>
