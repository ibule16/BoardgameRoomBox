<script setup>
import BaseButton from './BaseButton.vue'
defineProps({ 
  game: { type: Object, required: true },
  currentRole: { type: String, default: 'user' }
})
defineEmits(['reserve', 'open-detail', 'edit', 'delete'])
</script>

<template>
  <div class="game-card" v-if="game" @click="$emit('open-detail', game)">
    <div class="card-top">
      <span class="category-tag">{{ game.category }}</span>
      <span :class="['status-badge', game?.status]">
        <i class="status-dot"></i>
        {{ game?.status === 'available' ? '可預約' : '已預約' }}
      </span>
    </div>
    <div class="card-body">
      <h3>{{ game?.name }}</h3>
      <p class="players">建議人數：[ {{ game?.minPlayers }} - {{ game?.maxPlayers }} 人 ]</p>
      <p class="desc-preview">{{ game?.description }}</p>
    </div>
    <div class="card-footer" @click.stop>
      <BaseButton
        v-if="currentRole === 'user'"
        class="card-reserve-btn"
        :disabled="game?.status === 'reserved'"
        @click.stop="$emit('reserve', game)"
      >
        {{ game?.status === 'available' ? '立即預約' : '不可預約' }}
      </BaseButton>

      <div v-else class="admin-card-actions">
        <button type="button" class="card-edit-btn" @click.stop="$emit('edit', game)">編輯</button>
        <button type="button" class="card-delete-btn" @click.stop="$emit('delete', game.id)">刪除</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.game-card { 
  background: #ffffff;
  border: 1px solid rgba(15, 23, 42, 0.16);
  border-radius: 8px;
  padding: 22px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  box-shadow: 0 8px 24px rgba(15, 23, 42, 0.08);
  transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  color: #000000;
}

.game-card:hover {
  transform: translateY(-4px);
  border-color: rgba(15, 23, 42, 0.34);
  box-shadow: 0 14px 30px rgba(15, 23, 42, 0.14);
}

.card-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 14px;
}

.category-tag {
  border: 1px solid rgba(15, 23, 42, 0.2);
  font-size: 0.72rem;
  padding: 4px 10px;
  font-weight: 600;
  border-radius: 6px;
  background: #f8fafc;
  color: #000000;
  letter-spacing: 0.5px;
}

.status-badge {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.75rem;
  font-weight: 700;
  padding: 4px 10px;
  border-radius: 6px;
}

.status-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  display: inline-block;
}

.status-badge.available {
  color: #047857;
  background: #ecfdf5;
  border: 1px solid #a7f3d0;
}

.status-badge.available .status-dot {
  background: #10b981;
}

.status-badge.reserved {
  color: #be123c;
  background: #fff1f2;
  border: 1px solid #fecdd3;
}

.status-badge.reserved .status-dot {
  background: #f43f5e;
}

.card-body h3 {
  margin: 0 0 8px 0;
  font-size: 1.18rem;
  font-weight: 700;
  color: #000000;
  letter-spacing: 0.3px;
}

.players {
  color: #000000;
  font-size: 0.82rem;
  font-family: monospace;
  margin: 0 0 12px 0;
}

.desc-preview {
  color: #000000;
  font-size: 0.88rem;
  line-height: 1.65;
  margin: 0 0 18px 0;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.card-footer {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  border-top: 1px solid rgba(15, 23, 42, 0.12);
  padding-top: 14px;
}

.card-reserve-btn,
.card-reserve-btn :deep(button) {
  background: #0f172a !important;
  background-image: none !important;
  color: #ffffff !important;
  border: 1px solid #0f172a !important;
  padding: 7px 14px !important;
  border-radius: 6px !important;
  cursor: pointer;
  font-weight: 700 !important;
  font-size: 0.8rem !important;
  box-shadow: none !important;
  transition: background 0.2s ease, border-color 0.2s ease, color 0.2s ease;
}

.card-reserve-btn:hover:not(:disabled),
.card-reserve-btn :deep(button:hover:not(:disabled)) {
  background: #1e293b !important;
  border-color: #1e293b !important;
  color: #ffffff !important;
}

.card-reserve-btn:disabled,
.card-reserve-btn :deep(button:disabled) {
  opacity: 0.55;
  cursor: not-allowed;
}

.admin-card-actions {
  display: flex;
  gap: 8px;
}

.card-edit-btn {
  background: #f1f5f9;
  color: #000000;
  border: 1px solid rgba(15, 23, 42, 0.22);
  padding: 7px 14px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 700;
  font-size: 0.8rem;
  transition: all 0.2s ease;
}

.card-edit-btn:hover {
  background: #e2e8f0;
  color: #000000;
}

.card-delete-btn {
  background: #fff1f2;
  color: #be123c;
  border: 1px solid #fda4af;
  padding: 7px 14px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 700;
  font-size: 0.8rem;
  transition: all 0.2s ease;
}

.card-delete-btn:hover {
  background: #ffe4e6;
  border-color: #e11d48;
  color: #9f1239;
}
</style>