<script setup>
import { ref, watchPostEffect } from 'vue'

const props = defineProps({
  label: { type: String, required: true },
  loading: { type: Boolean, default: false },
  hasMore: { type: Boolean, default: false },
})
const emit = defineEmits(['load-more'])
const viewport = ref(null)

function loadNearEnd() {
  const element = viewport.value
  if (props.loading || !props.hasMore || !element?.clientHeight) return
  const remaining = element.scrollHeight - element.scrollTop - element.clientHeight
  if (remaining < 120) emit('load-more')
}

function scrollToTop() {
  if (viewport.value) viewport.value.scrollTop = 0
}

watchPostEffect(loadNearEnd)
defineExpose({ scrollToTop })
</script>

<template>
  <div
    ref="viewport"
    role="region"
    :aria-label="label"
    :aria-busy="loading || undefined"
    tabindex="0"
    class="min-w-0 overflow-y-auto overscroll-contain rounded-control border border-line bg-surface"
    @scroll.passive="loadNearEnd"
  >
    <slot />
  </div>
</template>
