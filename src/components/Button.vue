<template>
  <button
    :class="[
      'px-4 py-2 rounded-md text-sm font-medium transition-all duration-200 focus-visible:outline focus-visible:outline-2 focus-visible:outline-blue-500 focus-visible:outline-offset-2',
      {
        'bg-blue-500 text-white hover:bg-blue-600': variant === 'primary' && !disabled,
        'bg-gray-500 text-white hover:bg-gray-600': variant === 'secondary' && !disabled,
        'bg-red-500 text-white hover:bg-red-600': variant === 'danger' && !disabled,
        'bg-green-500 text-white hover:bg-green-600': variant === 'success' && !disabled,
        'opacity-50 cursor-not-allowed': disabled
      }
    ]"
    :disabled="disabled"
    @click="handleClick"
  >
    <slot>{{ label }}</slot>
  </button>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue';

const props = defineProps({
  label: {
    type: String,
    default: ''
  },
  variant: {
    type: String,
    default: 'primary',
    validator: (value) => ['primary', 'secondary', 'danger', 'success'].includes(value)
  },
  disabled: {
    type: Boolean,
    default: false
  }
});

const emit = defineEmits(['click']);

const handleClick = (event) => {
  if (!props.disabled) {
    emit('click', event);
  }
};
</script>
