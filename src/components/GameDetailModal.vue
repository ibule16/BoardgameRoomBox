<script setup>
import BaseButton from './BaseButton.vue'
defineProps({ 
  show: Boolean, 
  game: Object,
  currentRole: { type: String, default: 'user' }
})
defineEmits(['close', 'reserve', 'edit', 'delete'])
</script>

<template>
  <div v-if="show && game" class="modal-backdrop" @click.self="$emit('close')">
    <div class="modal animate-in">
      <div class="modal-header">
        <div>
          <span class="modal-eyebrow">BOOKSHELF ARCHIVE // #0{{ game.id }}</span>
          <h3>{{ game.name }}</h3>
        </div>
        <span class="category-tag">{{ game.category }}</span>
      </div>
      <div class="modal-body">
        <div class="meta-info">
          <p><strong>建議人數：</strong> [ {{ game.minPlayers }} - {{ game.maxPlayers }} 人 ]</p>
          <p><strong>目前狀態：</strong> <span :class="game.status">{{ game.status === 'available' ? '可預約' : '已預約' }}</span></p>
        </div>
        <div class="detail-section no-bg-section">
          <h4>遊戲簡介</h4>
          <p class="description">{{ game.description || '暫無詳細介紹。' }}</p>
        </div>
        <div class="detail-section no-bg-section" v-if="game.features && game.features.length">
          <h4>核心特色</h4>
          <ul class="features-list">
            <li v-for="(feat, idx) in game.features" :key="idx">{{ feat }}</li>
          </ul>
        </div>
      </div>
      <div class="modal-actions">
        <button type="button" class="btn-cancel" @click="$emit('close')">關閉</button>
        
        <BaseButton
          v-if="currentRole === 'user'"
          class="btn-reserve-plain"
          :disabled="game.status === 'reserved'"
          @click.stop="$emit('reserve', game)"
        >
          {{ game.status === 'available' ? '立即預約' : '已預約' }}
        </BaseButton>

        <div v-else class="admin-modal-actions">
          <button type="button" class="modal-edit-btn" @click="$emit('edit', game)">編輯</button>
          <button type="button" class="modal-delete-btn" @click="$emit('delete', game.id)">刪除</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.modal-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(6, 6, 6, 0.75);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal {
  background: rgba(20, 20, 20, 0.78);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border: 1px solid rgba(170, 170, 170, 0.22);
  color: #f1f5f9;
  padding: 32px;
  width: 520px;
  max-width: 90vw;
  max-height: 86vh;
  overflow-y: auto;
  overflow-x: hidden;
  scrollbar-width: thin;
  scrollbar-color: rgba(255, 255, 255, 0.32) transparent;
  border-radius: 8px;
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.75);
  animation: modalScaleIn 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.modal::-webkit-scrollbar,
.modal *::-webkit-scrollbar {
  width: 7px;
  height: 7px;
  background: transparent !important;
}

.modal::-webkit-scrollbar-track,
.modal *::-webkit-scrollbar-track {
  background: transparent !important;
}

.modal::-webkit-scrollbar-thumb,
.modal *::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.32);
  border-radius: 999px;
}

.modal::-webkit-scrollbar-thumb:hover,
.modal *::-webkit-scrollbar-thumb:hover {
  background: rgba(255, 255, 255, 0.52);
}

@keyframes modalScaleIn {
  from {
    opacity: 0;
    transform: scale(0.95) translateY(10px);
  }
  to {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  border-bottom: 1px solid rgba(148, 163, 184, 0.16);
  padding-bottom: 16px;
  margin-bottom: 20px;
}

.modal-eyebrow {
  display: block;
  font-family: monospace;
  font-size: 0.7rem;
  color: #bcbcbc;
  margin-bottom: 6px;
  letter-spacing: 1px;
}

.modal-header h3 {
  margin: 0;
  font-size: 1.3rem;
  font-weight: 700;
  color: #ffffff;
}

.category-tag {
  font-size: 0.76rem;
  padding: 4px 10px;
  font-weight: 600;
  border-radius: 6px;
  background: rgba(255, 255, 255, 0.06);
  color: #f4f4f4;
}

.modal-body,
.modal-body[class*="modal-body"] {
  display: flex;
  flex-direction: column;
  gap: 18px;
  background: transparent !important;
  background-color: transparent !important;
  backdrop-filter: none !important;
  -webkit-backdrop-filter: none !important;
  box-shadow: none !important;
}

.meta-info {
  display: flex;
  gap: 40px;
  flex-wrap: wrap;
  font-size: 0.86rem;
  color: #e0e0e0;
  background: transparent !important;
  background-color: transparent !important;
  padding: 12px 16px;
  border-radius: 6px;
  border: 1px solid rgba(183, 183, 183, 0.14);
}

.meta-info p {
  margin: 0;
}

.meta-info span.available {
  color: #34d399;
  font-weight: 700;
}

.meta-info span.reserved {
  color: #fb7185;
  font-weight: 700;
}

/* 遊戲簡介與核心特色不需有背景色 */
.detail-section,
.detail-section.no-bg-section,
.detail-section h4,
.detail-section .description,
.detail-section .features-list,
.detail-section .features-list li {
  background: transparent !important;
  background-color: transparent !important;
  box-shadow: none !important;
  border: none !important;
}

.detail-section h4 {
  margin: 1px 0 8px 0;
  padding-left: 18px;
  font-size: 0.84rem;
  font-weight: 700;
  color: #eeeeee;
  font-family: monospace;
  letter-spacing: 0.5px;
  margin-top: 10px;
}

.description {
  margin: 0;
  padding-left: 45px;
  font-size: 0.92rem;
  line-height: 1.65;
  color: #e0e0e0;
}

.features-list {
  margin: 0;
  padding-left: 45px;
  font-size: 0.88rem;
  color: #e2e2e2;
  line-height: 1.6;
}

.features-list li {
  padding-bottom: 15px;;
}

.modal-actions {
  display: flex;
  gap: 14px;
  justify-content: flex-end;
  align-items: center;
  margin-top: 26px;
  border-top: 1px solid rgba(221, 19, 19, 0);
  padding-top: 18px;
}

.btn-cancel,
.btn-reserve-plain,
.modal-edit-btn,
.modal-delete-btn {
  background: transparent;
  border: none;
  box-shadow: none;
  padding: 6px 10px;
  font-weight: 600;
  font-size: 0.9rem;
  cursor: pointer;
  transition: color 0.18s ease, opacity 0.18s ease;
}

.btn-cancel {
  color: #ffffff;
}

.btn-cancel:hover {
  color: #ffffff;
  background: rgba(255, 255, 255, 0.08);
}

.btn-reserve-plain {
  color: #ffffff;
}

.btn-reserve-plain:hover:not(:disabled) {
  color: #ffffff;
}

.btn-reserve-plain:disabled {
  color: #a5a5a5;
  cursor: not-allowed;
  background: transparent;
}

.admin-modal-actions {
  display: flex;
  gap: 10px;
  align-items: center;
}

.modal-edit-btn {
  color: #efefef;
}

.modal-edit-btn:hover {
  color: #000000;
}

.modal-delete-btn {
  color: #fda4af;
}

.modal-delete-btn:hover {
  color: #e11d48;
}
</style>
