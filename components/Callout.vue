<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps({
  type: {
    type: String,
    default: 'default', // 'info', 'success', 'warning', 'default'
  },
  mt: {
    type: [String, Number],
    default: '4' // Margin top value in unocss units
  }
})

const classes = computed(() => {
  const marginClass = `mt-${props.mt}`
  
  switch (props.type) {
    case 'success':
      return `${marginClass} text-sm opacity-80 border-l-4 border-green-500 pl-4 py-2 bg-green-50`
    case 'warning':
      return `${marginClass} text-[13px] opacity-80 border-l-4 border-yellow-500 pl-4 py-2 bg-yellow-50`
    case 'info':
      return `${marginClass} text-[13px] opacity-80 border-l-4 border-blue-500 pl-4 py-2 bg-blue-50`
    case 'default':
    default:
      return `${marginClass} text-[10px] opacity-60 bg-gray-100 p-2 rounded`
  }
})
</script>

<template>
  <div :class="classes">
    <slot />
  </div>
</template>
