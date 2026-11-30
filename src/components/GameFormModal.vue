<script setup>
import { ref, watch } from 'vue'
import BaseButton from './BaseButton.vue'

const props = defineProps({
  show: Boolean,
  game: Object,
  categories: { type: Array, default: () => [] }
})
const emit = defineEmits(['close', 'submit'])

const name = ref('')
const category = ref('策略')
const minPlayers = ref(2)
const maxPlayers = ref(4)
const imageUrl = ref('')
const description = ref('')
const featuresText = ref('')
const errorMsg = ref('')

watch(() => [props.show, props.game], () => {
  if (props.show) {
    if (props.game) {
      name.value = props.game.name || ''
      category.value = props.game.category || '策略'
      minPlayers.value = props.game.minPlayers || 2
      maxPlayers.value = props.game.maxPlayers || 4
      imageUrl.value = props.game.imageUrl || ''
      description.value = props.game.description || ''
      featuresText.value = (props.game.features || []).join('\n')
    } else {
      name.value = ''
      category.value = props.categories.includes('策略') ? '策略' : (props.categories[0] || '策略')
      minPlayers.value = 2
      maxPlayers.value = 4
      imageUrl.value = ''
      description.value = ''
      featuresText.value = ''
    }
    errorMsg.value = ''
  }
}, { immediate: true })

const handleImageFileChange = (event) => {
  const file = event.target.files?.[0]
  if (!file) return
  const reader = new FileReader()
  reader.onload = () => {
    if (typeof reader.result === 'string') {
      imageUrl.value = reader.result
    }
  }
  reader.readAsDataURL(file)
}

const handleSubmit = () => {
  if (!name.value.trim()) {
    errorMsg.value = '請填寫桌遊名稱。'
    return
  }
  if (Number(minPlayers.value) > Number(maxPlayers.value)) {
    errorMsg.value = '最少人數不能大於最多人數。'
    return
  }
  const features = featuresText.value
    .split('\n')
    .map(line => line.trim())
    .filter(line => line.length > 0)

  emit('submit', {
    name: name.value.trim(),
    category: category.value.trim() || '策略',
    minPlayers: Number(minPlayers.value),
    maxPlayers: Number(maxPlayers.value),
    imageUrl: imageUrl.value.trim(),
    description: description.value.trim(),
    features
  })
}
</script>

<template>
  <div v-if="show" class="modal-backdrop" @click.self="$emit('close')">
    <div class="modal game-form-modal animate-in">
      <div class="modal-header">
        <div>
          <span class="modal-eyebrow">{{ game ? 'ADMIN // UPDATE ARCHIVE' : 'ADMIN // NEW ARCHIVE' }}</span>
          <h3>{{ game ? '編輯桌遊資料' : '新增桌遊資料' }}</h3>
        </div>
        <button type="button" class="close-btn" aria-label="關閉" @click="$emit('close')">×</button>
      </div>
      <form @submit.prevent="handleSubmit" class="form-body">
        <div class="form-group">
          <label>桌遊名稱 *</label>
          <input type="text" v-model="name" placeholder="例如：卡卡頌 (Carcassonne)" required />
        </div>
        <div class="form-group">
          <label>所屬房間分類</label>
          <input type="text" v-model="category" list="shelf-category-options" placeholder="例如：策略、陣營、派對" />
          <datalist id="shelf-category-options">
            <option v-for="cat in categories" :key="cat" :value="cat"></option>
          </datalist>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label>最少人數 *</label>
            <input type="number" v-model.number="minPlayers" min="1" max="20" required />
          </div>
          <div class="form-group">
            <label>最多人數 *</label>
            <input type="number" v-model.number="maxPlayers" min="1" max="20" required />
          </div>
        </div>
        <div class="form-group">
          <label>桌遊圖片（網址或上傳圖片）</label>
          <input type="text" v-model="imageUrl" placeholder="輸入圖片網址或選擇下方檔案" />
          <input type="file" accept="image/*" @change="handleImageFileChange" />
          <div v-if="imageUrl" class="image-preview-box">
            <img :src="imageUrl" alt="桌遊圖片預覽" />
          </div>
        </div>
        <div class="form-group">
          <label>遊戲簡介</label>
          <textarea v-model="description" rows="3" placeholder="輸入桌遊簡介與玩法說明..."></textarea>
        </div>
        <div class="form-group">
          <label>核心特色 (每行一項)</label>
          <textarea v-model="featuresText" rows="2" placeholder="例如：板塊放置機制&#10;策略深度豐富"></textarea>
        </div>

        <p class="error" v-if="errorMsg">{{ errorMsg }}</p>

        <div class="modal-actions">
          <BaseButton type="button" @click="$emit('close')">取消</BaseButton>
          <BaseButton type="submit">儲存設定</BaseButton>
        </div>
      </form>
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

/* 編輯桌遊資料表單：深色半透明、白字、自訂捲軸（無白底） */
.modal.game-form-modal {
  background: rgba(38, 38, 38, 0.78) !important;
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.22) !important;
  color: #ffffff !important;
  padding: 28px 32px;
  width: 500px;
  max-width: 92vw;
  max-height: 86vh;
  overflow-y: auto;
  overflow-x: hidden;
  scrollbar-width: thin;
  scrollbar-color: rgba(255, 255, 255, 0.34) transparent;
  border-radius: 10px;
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.75);
  animation: modalScaleIn 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.modal.game-form-modal::-webkit-scrollbar,
.game-form-modal *::-webkit-scrollbar {
  width: 7px;
  height: 7px;
  background: transparent !important;
}

.modal.game-form-modal::-webkit-scrollbar-track,
.game-form-modal *::-webkit-scrollbar-track {
  background: transparent !important;
}

.modal.game-form-modal::-webkit-scrollbar-thumb,
.game-form-modal *::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.32);
  border-radius: 999px;
}

.modal.game-form-modal::-webkit-scrollbar-thumb:hover,
.game-form-modal *::-webkit-scrollbar-thumb:hover {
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
  gap: 14px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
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

.game-form-modal input,
.game-form-modal textarea,
.game-form-modal select {
  width: 100%;
  box-sizing: border-box;
  background: rgba(36, 36, 36, 0.65) !important;
  background-color: rgba(37, 37, 37, 0.65) !important;
  border: 1px solid rgba(255, 255, 255, 0.32) !important;
  color: #ffffff !important;
  padding: 9px 12px;
  border-radius: 6px;
  font-family: inherit;
  font-size: 0.88rem;
  resize: vertical;
  transition: border-color 0.2s, background 0.2s;
}

.game-form-modal textarea {
  max-height: 140px;
  overflow-y: auto;
}

.game-form-modal input::placeholder,
.game-form-modal textarea::placeholder {
  color: rgba(255, 255, 255, 0.65) !important;
}

.game-form-modal input:focus,
.game-form-modal textarea:focus {
  outline: none;
  border-color: #ffffff !important;
  background: rgba(33, 33, 33, 0.85) !important;
}

.image-preview-box {
  margin-top: 4px;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.24);
  background: rgba(0, 0, 0, 0.35);
  max-height: 160px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.image-preview-box img {
  width: 100%;
  max-height: 160px;
  object-fit: contain;
  display: block;
}

.error {
  color: #fda4af;
  font-size: 0.82rem;
  margin: 2px 0 0 0;
  font-weight: 600;
}

.modal-actions {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
  margin-top: 20px;
  border-top: 1px solid rgba(255, 255, 255, 0.16);
  padding-top: 16px;
}
</style>