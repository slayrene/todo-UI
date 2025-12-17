<template>
  <div :class="[
    'bg-white rounded-lg shadow-md overflow-hidden transition-all duration-200',
    { 'hover:shadow-xl hover:-translate-y-0.5': hoverable }
  ]">
    <div v-if="$slots.header || title" class="px-6 py-4 border-b border-gray-200 bg-gray-50">
      <slot name="header">
        <h3 class="m-0 text-lg font-semibold text-gray-900">{{ title }}</h3>
      </slot>
    </div>
    <div class="p-6">
      <slot></slot>
    </div>
    <div v-if="$slots.footer" class="px-6 py-4 border-t border-gray-200 bg-gray-50">
      <slot name="footer"></slot>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from 'vue';

const props = defineProps({
  title: {
    type: String,
    default: ''
  },
  hoverable: {
    type: Boolean,
    default: false
  }
});
</script>
