<script setup>
import { computed } from 'vue'

const props = defineProps({
  category: { type: String, required: true },
  search: { type: String, required: true },
  categories: {
    type: Array,
    default: () => ['策略', '陣營', '派對']
  }
})

defineEmits(['update:category', 'update:search'])

const displayCategories = computed(() => {
  const list = Array.isArray(props.categories) ? props.categories : ['策略', '陣營', '派對']
  const unique = [...new Set(list.filter(Boolean))]
  return ['全部分類', ...unique]
})
</script>

<template>
  <div class="filter-bar">
    <div class="category-tabs">
      <button
        v-for="cat in displayCategories"
        :key="cat"
        type="button"
        :class="['cat-btn', { active: category === cat }]"
        @click="$emit('update:category', cat)"
      >
        {{ cat }}
      </button>
    </div>

    <div class="search-box">
      <input
        type="text"
        :value="search"
        @input="$emit('update:search', $event.target.value)"
        placeholder="搜尋桌遊名稱..."
      />
    </div>
  </div>
</template>

<style scoped>
.filter-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
  width: 100%;
}

.category-tabs {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  flex: 1;
}

.cat-btn {
  position: relative;
  background: transparent !important;
  background-color: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #64748b;
  padding: 8px 12px;
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  transition: color 0.24s cubic-bezier(0.22, 1, 0.36, 1),
    transform 0.24s cubic-bezier(0.22, 1, 0.36, 1);
}

.cat-btn::after {
  content: '';
  position: absolute;
  left: 10px;
  right: 10px;
  bottom: 2px;
  height: 2px;
  background: #0f172a;
  border-radius: 2px;
  transform: scaleX(0);
  transform-origin: center;
  transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
}

.cat-btn:hover,
.cat-btn.active {
  background: transparent !important;
  background-color: transparent !important;
  border: none !important;
  color: #0f172a;
  font-weight: 700;
  transform: translateY(-1px);
}

.cat-btn.active::after {
  transform: scaleX(1);
}

.search-box {
  position: relative;
  display: flex;
  align-items: center;
  width: 260px;
  max-width: 100%;
  margin-left: auto;
  flex-shrink: 0;
}

.search-box input {
  width: 100%;
  background: rgba(8, 10, 15, 0.84);
  border: 1px solid rgba(148, 163, 184, 0.28);
  padding: 9px 14px;
  border-radius: 6px;
  color: #f8fafc;
  font-size: 0.88rem;
  outline: none;
  transition: border-color 0.2s ease;
}

.search-box input:focus {
  border-color: rgba(248, 250, 252, 0.55);
}
</style>