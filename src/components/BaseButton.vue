<script setup>
defineProps({ disabled: { type: Boolean, default: false } })
</script>

<template>
  <button :disabled="disabled" class="base-btn"><slot></slot></button>
</template>

<style scoped>
.base-btn {
  background: rgba(255, 255, 255, 0.08);
  color: #f1f5f9;
  border: 1px solid rgba(183, 183, 183, 0.3);
  padding: 9px 18px;
  font-size: 0.85rem;
  font-weight: 700;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.2s ease;
}
.base-btn:hover:not(:disabled) {
  background: rgba(255, 255, 255, 0.16);
  border-color: rgba(248, 250, 252, 0.55);
  color: #ffffff;
}
.base-btn:disabled {
  background: rgba(53, 53, 53, 0.65);
  color: #848484;
  border: 1px solid rgba(100, 116, 139, 0.25);
  cursor: not-allowed;
}
</style>