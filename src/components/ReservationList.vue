<script setup>
import BaseButton from './BaseButton.vue'
defineProps({ 
  reservations: { type: Array, default: () => [] },
  currentRole: { type: String, default: 'user' }
})
defineEmits(['cancel'])
</script>

<template>
  <div class="reservation-list" :class="currentRole === 'admin' ? 'admin-list' : 'user-list'">
    <div v-if="reservations.length === 0" class="empty-msg">目前沒有任何預約管理記錄。</div>
    <div v-else class="cards-container">
      <div v-for="res in reservations" :key="res.id" class="reservation-card">
        <div class="res-info">
          <h4>{{ res.gameName }}</h4>
          <p class="res-detail"><strong>預約人：</strong> {{ res.name }} <span class="divider">|</span> <strong>電話：</strong> {{ res.phone }}</p>
          <p class="res-date"><strong>預約日期：</strong> [ {{ res.date }} ]</p>
        </div>
        <div class="res-action">
          <BaseButton 
            v-if="currentRole === 'admin'"
            class="cancel-res-btn"
            @click="$emit('cancel', res.id)"
          >
            取消預約
          </BaseButton>
          <span v-else class="confirmed-badge">已確認預約</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.reservation-list {
  display: flex;
  flex-direction: column;
}

.empty-msg {
  text-align: center;
  padding: 60px 24px;
  color: #000000;
  font-size: 0.92rem;
  background: #ffffff;
  border-radius: 8px;
  border: 1px dashed rgba(15, 23, 42, 0.25);
}

.cards-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(360px, 1fr));
  gap: 18px;
}

/* 預約管理卡片改白色、文字改黑色 */
.reservation-card {
  background: #ffffff !important;
  background-color: #ffffff !important;
  border: 1px solid rgba(15, 23, 42, 0.16);
  border-radius: 8px;
  padding: 20px 22px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 8px 20px rgba(15, 23, 42, 0.08);
  color: #000000 !important;
}

.res-info h4 {
  margin: 0 0 8px 0;
  font-size: 1.1rem;
  font-weight: 700;
  color: #000000 !important;
}

.res-detail {
  color: #000000 !important;
  font-size: 0.86rem;
  margin: 0 0 6px 0;
}

.res-detail strong {
  color: #000000 !important;
}

.divider {
  margin: 0 8px;
  color: #475569;
}

.res-date {
  color: #000000 !important;
  font-size: 0.82rem;
  font-family: monospace;
  margin: 0;
}

.res-date strong {
  color: #000000 !important;
}

.confirmed-badge {
  font-size: 0.78rem;
  color: #047857;
  font-weight: 700;
  padding: 5px 12px;
  background: #ecfdf5;
  border: 1px solid #a7f3d0;
  border-radius: 6px;
}

.cancel-res-btn,
.cancel-res-btn :deep(button) {
  background: #fff1f2 !important;
  background-image: none !important;
  color: #be123c !important;
  border: 1px solid #fda4af !important;
  padding: 7px 14px !important;
  border-radius: 6px !important;
  font-size: 0.8rem !important;
  font-weight: 700 !important;
  cursor: pointer;
  box-shadow: none !important;
  transition: background 0.2s ease, border-color 0.2s ease, color 0.2s ease;
}

.cancel-res-btn:hover,
.cancel-res-btn :deep(button:hover) {
  background: #ffe4e6 !important;
  border-color: #e11d48 !important;
  color: #9f1239 !important;
}
</style>