<template>
  <label :class="[
    'inline-flex items-center cursor-pointer relative select-none',
    { 'opacity-50 cursor-not-allowed': disabled }
  ]">
    <input
      type="checkbox"
      :checked="modelValue"
      :disabled="disabled"
      @change="handleChange"
      class="peer absolute opacity-0 h-0 w-0 cursor-pointer"
    />
    <span class="relative h-5 w-5 bg-white border-2 border-gray-300 rounded transition-all duration-200 flex-shrink-0 peer-hover:border-blue-500 peer-checked:bg-blue-500 peer-checked:border-blue-500 peer-focus-visible:outline peer-focus-visible:outline-2 peer-focus-visible:outline-blue-500 peer-focus-visible:outline-offset-2 after:content-[''] after:absolute after:hidden after:left-1.5 after:top-0.5 after:w-1.5 after:h-2.5 after:border-white after:border-r-2 after:border-b-2 after:rotate-45 peer-checked:after:block"></span>
    <span v-if="$slots.default || label" class="ml-2 text-sm text-gray-700">
      <slot>{{ label }}</slot>
    </span>
  </label>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue';

const props = defineProps({
  modelValue: {
    type: Boolean,
    default: false
  },
  label: {
    type: String,
    default: ''
  },
  disabled: {
    type: Boolean,
    default: false
  }
});

const emit = defineEmits(['update:modelValue', 'change']);

const handleChange = (event) => {
  if (!props.disabled) {
    emit('update:modelValue', event.target.checked);
    emit('change', event.target.checked);
  }
};
</script>
