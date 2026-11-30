<script setup>
import { ref, watch, onUnmounted } from 'vue'
import BaseButton from './BaseButton.vue'

const props = defineProps({ show: Boolean, game: Object })
const emit = defineEmits(['close', 'submit'])

const name = ref('')
const phone = ref('')
const date = ref('2026-12-02')
const errorMsg = ref('')

// 五秒送出倒數狀態
const isSubmitting = ref(false)
const isCompleted = ref(false)
const progressPercent = ref(0)
const remainingSeconds = ref(5)
const pendingFormData = ref(null)

let countdownTimer = null
let startTime = 0
const DURATION_MS = 5000

const clearTimers = () => {
  if (countdownTimer) {
    clearInterval(countdownTimer)
    countdownTimer = null
  }
}

const resetSubmissionState = () => {
  clearTimers()
  isSubmitting.value = false
  isCompleted.value = false
  progressPercent.value = 0
  remainingSeconds.value = 5
  pendingFormData.value = null
}

watch(() => props.show, val => {
  if (val) {
    name.value = ''
    phone.value = ''
    date.value = '2026-12-02'
    errorMsg.value = ''
    resetSubmissionState()
  } else {
    resetSubmissionState()
  }
})

const startFiveSecondSubmission = (payload) => {
  clearTimers()
  pendingFormData.value = { ...payload }
  isSubmitting.value = true
  isCompleted.value = false
  progressPercent.value = 0
  remainingSeconds.value = 5
  startTime = Date.now()

  countdownTimer = setInterval(() => {
    const elapsed = Date.now() - startTime
    const pct = Math.min(100, (elapsed / DURATION_MS) * 100)
    progressPercent.value = pct
    remainingSeconds.value = Math.max(0, Math.ceil((DURATION_MS - elapsed) / 1000))

    if (elapsed >= DURATION_MS) {
      clearTimers()
      progressPercent.value = 100
      remainingSeconds.value = 0
      isSubmitting.value = false
      isCompleted.value = true

      const finalPayload = { ...pendingFormData.value }
      emit('submit', finalPayload)
    }
  }, 50)
}

const handleSubmit = () => {
  if (isSubmitting.value || isCompleted.value) return
  if (!name.value.trim() || !phone.value.trim() || !date.value) {
    errorMsg.value = '請完整填寫所有預約資訊。'
    return
  }
  errorMsg.value = ''
  startFiveSecondSubmission({
    name: name.value.trim(),
    phone: phone.value.trim(),
    date: date.value
  })
}

const handleCancelPending = () => {
  resetSubmissionState()
}

const handleCloseModal = () => {
  resetSubmissionState()
  emit('close')
}

onUnmounted(() => {
  clearTimers()
})
</script>

<template>
  <div v-if="show" class="modal-backdrop" @click.self="handleCloseModal">
    <div class="modal reserve-modal animate-in">
      <div class="modal-header">
        <div>
          <span class="modal-eyebrow">RESERVATION // BOOKING</span>
          <h3>預約桌遊</h3>
        </div>
        <button type="button" class="close-btn" aria-label="關閉" @click="handleCloseModal">×</button>
      </div>

      <!-- 階段一：填寫預約資料表單 -->
      <form v-if="!isSubmitting && !isCompleted" @submit.prevent="handleSubmit" class="form-body">
        <div class="form-group">
          <label>桌遊名稱</label>
          <input type="text" :value="game?.name || ''" disabled class="disabled-input" />
        </div>
        <div class="form-group">
          <label>預約人姓名 *</label>
          <input type="text" v-model="name" placeholder="請輸入您的姓名" required />
        </div>
        <div class="form-group">
          <label>聯絡電話 *</label>
          <input type="tel" v-model="phone" placeholder="0912-345-678" required />
        </div>
        <div class="form-group">
          <label>預約日期 *</label>
          <input type="date" v-model="date" required />
        </div>

        <p class="error" v-if="errorMsg">{{ errorMsg }}</p>

        <div class="modal-actions">
          <BaseButton type="button" @click="handleCloseModal">取消</BaseButton>
          <BaseButton type="submit">確認送出預約</BaseButton>
        </div>
      </form>

      <!-- 階段二：五秒進度條與填入資料預覽、取消預約按鈕 -->
      <div v-else-if="isSubmitting && pendingFormData" class="pending-box">
        <div class="pending-title">預約資料處理中（{{ remainingSeconds }} 秒後送出）</div>

        <div class="summary-card">
          <div class="summary-row">
            <span>桌遊名稱：</span>
            <strong>{{ game?.name }}</strong>
          </div>
          <div class="summary-row">
            <span>預約人姓名：</span>
            <strong>{{ pendingFormData.name }}</strong>
          </div>
          <div class="summary-row">
            <span>聯絡電話：</span>
            <strong>{{ pendingFormData.phone }}</strong>
          </div>
          <div class="summary-row">
            <span>預約日期：</span>
            <strong>{{ pendingFormData.date }}</strong>
          </div>
        </div>

        <div class="progress-wrapper">
          <div class="progress-bar-bg">
            <div class="progress-bar-fill" :style="{ width: `${progressPercent}%` }"></div>
          </div>
          <div class="progress-text">{{ Math.round(progressPercent) }}%</div>
        </div>

        <div class="modal-actions">
          <button type="button" class="cancel-booking-btn" @click="handleCancelPending">
            取消預約
          </button>
        </div>
      </div>

      <!-- 階段三：五秒到了後顯示已送出預約提示 -->
      <div v-else-if="isCompleted" class="completed-box">
        <div class="completed-badge">已送出預約</div>
        <p class="completed-desc">您的桌遊預約已成功送出，祝您遊玩愉快！</p>

        <div v-if="pendingFormData" class="summary-card">
          <div class="summary-row">
            <span>桌遊名稱：</span>
            <strong>{{ game?.name }}</strong>
          </div>
          <div class="summary-row">
            <span>預約人姓名：</span>
            <strong>{{ pendingFormData.name }}</strong>
          </div>
          <div class="summary-row">
            <span>聯絡電話：</span>
            <strong>{{ pendingFormData.phone }}</strong>
          </div>
          <div class="summary-row">
            <span>預約日期：</span>
            <strong>{{ pendingFormData.date }}</strong>
          </div>
        </div>

        <div class="modal-actions">
          <BaseButton type="button" @click="handleCloseModal">完成</BaseButton>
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
  background: rgba(4, 6, 10, 0.75);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal.reserve-modal {
  background: rgba(30, 30, 30, 0.78) !important;
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.22) !important;
  color: #ffffff !important;
  padding: 28px 32px;
  width: 440px;
  max-width: 92vw;
  max-height: 86vh;
  overflow-y: auto;
  overflow-x: hidden;
  scrollbar-width: thin;
  scrollbar-color: rgba(255, 255, 255, 0.32) transparent;
  border-radius: 10px;
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.75);
  animation: modalScaleIn 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.modal.reserve-modal::-webkit-scrollbar,
.reserve-modal *::-webkit-scrollbar {
  width: 7px;
  height: 7px;
  background: transparent !important;
}

.modal.reserve-modal::-webkit-scrollbar-track,
.reserve-modal *::-webkit-scrollbar-track {
  background: transparent !important;
}

.modal.reserve-modal::-webkit-scrollbar-thumb,
.reserve-modal *::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.32);
  border-radius: 999px;
}

.modal.reserve-modal::-webkit-scrollbar-thumb:hover,
.reserve-modal *::-webkit-scrollbar-thumb:hover {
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
  border-bottom: 1px solid rgba(255, 255, 255, 0.16);
  padding-bottom: 14px;
  margin-bottom: 18px;
}

.modal-eyebrow {
  display: block;
  font-family: monospace;
  font-size: 0.7rem;
  color: rgba(255, 255, 255, 0.72);
  margin-bottom: 4px;
  letter-spacing: 1px;
}

.modal-header h3 {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 700;
  color: #ffffff !important;
}

.close-btn {
  width: 30px;
  height: 30px;
  border: none;
  background: transparent;
  color: #ffffff !important;
  font-size: 1.35rem;
  line-height: 1;
  font-weight: 700;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.form-body {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-group label {
  font-size: 0.8rem;
  font-weight: 600;
  color: #ffffff !important;
}

/* 輸入框改深色半透明、文字改白色 */
.reserve-modal input {
  width: 100%;
  box-sizing: border-box;
  background: rgba(38, 38, 38, 0.62) !important;
  background-color: rgba(31, 31, 31, 0.5) !important;
  border: 1px solid rgba(255, 255, 255, 0.32) !important;
  color: #ffffff !important;
  padding: 10px 12px;
  border-radius: 6px;
  font-family: inherit;
  font-size: 0.9rem;
  transition: border-color 0.2s, background 0.2s;
}

.reserve-modal input::placeholder {
  color: rgba(255, 255, 255, 0.65) !important;
}

.reserve-modal input:focus {
  outline: none;
  border-color: #ffffff !important;
  background: rgba(15, 23, 42, 0.78) !important;
}

.disabled-input {
  opacity: 0.75;
  cursor: not-allowed;
}

.error {
  color: #fda4af;
  font-size: 0.82rem;
  margin: 0;
  font-weight: 600;
}

.pending-box,
.completed-box {
  display: flex;
  flex-direction: column;
  gap: 14px;
  color: #ffffff;
}

.pending-title {
  font-size: 0.96rem;
  font-weight: 700;
  color: #ffffff;
}

.summary-card {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 8px;
  padding: 12px 14px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  font-size: 0.88rem;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  color: #ffffff;
}

.summary-row span {
  color: rgba(255, 255, 255, 0.78);
}

.summary-row strong {
  color: #ffffff;
  font-weight: 700;
}

.progress-wrapper {
  display: flex;
  align-items: center;
  gap: 10px;
}

.progress-bar-bg {
  flex: 1;
  height: 10px;
  background: rgba(255, 255, 255, 0.16);
  border-radius: 999px;
  overflow: hidden;
}

.progress-bar-fill {
  height: 100%;
  background: #34d399;
  border-radius: 999px;
  transition: width 0.06s linear;
}

.progress-text {
  font-family: monospace;
  font-size: 0.82rem;
  font-weight: 700;
  color: #ffffff;
  min-width: 40px;
  text-align: right;
}

.cancel-booking-btn {
  background: rgba(244, 63, 94, 0.25);
  color: #ffffff;
  border: 1px solid rgba(253, 164, 175, 0.55);
  padding: 8px 16px;
  border-radius: 6px;
  font-size: 0.86rem;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.2s ease, border-color 0.2s ease;
}

.cancel-booking-btn:hover {
  background: rgba(244, 63, 94, 0.45);
  border-color: #ffffff;
}

.completed-badge {
  display: inline-block;
  align-self: flex-start;
  background: rgba(16, 185, 129, 0.25);
  border: 1px solid rgba(110, 231, 183, 0.55);
  color: #a7f3d0;
  font-size: 0.88rem;
  font-weight: 700;
  padding: 5px 12px;
  border-radius: 999px;
}

.completed-desc {
  margin: 0;
  font-size: 0.9rem;
  color: #ffffff;
}

.modal-actions {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
  margin-top: 16px;
  border-top: 1px solid rgba(255, 255, 255, 0.16);
  padding-top: 16px;
}
</style>