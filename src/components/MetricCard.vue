<template>
  <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
    <div class="flex justify-between items-start mb-2">
      <h3 class="text-slate-500 text-xs uppercase font-bold">{{ title }}</h3>
      <span class="text-lg">{{ icon }}</span>
    </div>
    <div class="flex items-baseline gap-2">
      <p class="text-2xl font-bold text-slate-800">{{ value }}</p>
      <span class="text-[10px] font-bold" :class="trend.includes('+') ? 'text-green-500' : 'text-red-500'">
        {{ trend }}
      </span>
    </div>
  </div>
</template>

<script setup>
defineProps(['title', 'value', 'trend', 'icon']);
</script>