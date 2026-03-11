<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps({
  layout: {
    type: String,
    default: 'row' // 'row' for horizontal step cards, 'col' for vertical feature cards
  },
  color: {
    type: String,
    default: 'blue' // 'blue', 'green', 'orange', 'purple'
  },
  icon: {
    type: String,
    required: true
  },
  title: {
    type: String,
    required: true
  }
})

// Safely map unocss classes to avoid dynamic string interpolation misses at build time
const colorMapRow: Record<string, string> = {
  blue: 'bg-blue-500/15 border-blue-500/20',
  green: 'bg-green-500/15 border-green-500/20',
  orange: 'bg-orange-500/15 border-orange-500/20',
  purple: 'bg-purple-500/15 border-purple-500/20'
}

const colorMapCol: Record<string, string> = {
  blue: 'from-blue-500/20 to-blue-700/10 border-blue-500/30',
  green: 'from-green-500/20 to-green-700/10 border-green-500/30',
  orange: 'from-orange-500/20 to-orange-700/10 border-orange-500/30',
  purple: 'from-purple-500/20 to-purple-700/10 border-purple-500/30'
}

const outerClasses = computed(() => {
  if (props.layout === 'row') {
    return `border rounded-xl p-3 flex items-center gap-4 ${colorMapRow[props.color] || colorMapRow.blue}`
  } else {
    return `bg-gradient-to-br rounded-xl p-5 border ${colorMapCol[props.color] || colorMapCol.blue}`
  }
})
</script>

<template>
  <div :class="outerClasses">
    <template v-if="layout === 'row'">
      <div class="text-3xl">{{ icon }}</div>
      <div>
        <div class="font-bold text-sm">{{ title }}</div>
        <div class="text-xs leading-tight opacity-80 mt-1">
          <slot />
        </div>
      </div>
    </template>
    
    <template v-else>
      <div class="text-3xl mb-3">{{ icon }}</div>
      <div class="text-lg font-title font-bold mb-2">{{ title }}</div>
      <div class="text-sm opacity-90">
        <slot />
      </div>
    </template>
  </div>
</template>
