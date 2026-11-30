<script setup>
import { ref, computed, watch, onMounted, onUnmounted, nextTick } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import BoardGameIsland3D from './components/BoardGameIsland3D.vue'
import GameCard from './components/GameCard.vue'
import GameFilterBar from './components/GameFilterBar.vue'
import ReserveModal from './components/ReserveModal.vue'
import GameDetailModal from './components/GameDetailModal.vue'
import ReservationList from './components/ReservationList.vue'
import GameFormModal from './components/GameFormModal.vue'

const ADMIN_ACCOUNT = 'admin'
const ADMIN_PASSWORD = String(123)

const FLOORPLAN_DIMS = {
  width: 28,
  depth: 22,
  height: 6.5,
  cornerRadius: 2.2
}

const imgPath = (num) => `${import.meta.env.BASE_URL}images/${String(num).padStart(2, '0')}.png`

const initialGames = [
  { id: 1, codeNo: '01', name: '#01 卡卡頌 (Carcassonne)', category: '策略', minPlayers: 2, maxPlayers: 5, status: 'available', imageUrl: imgPath(1), description: '經典拼版策略遊戲，建造道路、城堡、修道院與農地爭取高分。', features: ['板塊放置機制', '策略深度豐富', '適合 2-5 人'] },
  { id: 3, codeNo: '02', name: '#02 璀璨寶石 (Splendor)', category: '策略', minPlayers: 2, maxPlayers: 4, status: 'available', imageUrl: imgPath(3), description: '收集寶石籌碼購買礦脈、運輸途徑與工匠，吸引貴族造訪。', features: ['節奏明快', '籌碼手感佳', '入門首選'] },
  { id: 8, codeNo: '03', name: '#03 卡坦島 (Catan)', category: '策略', minPlayers: 3, maxPlayers: 4, status: 'available', imageUrl: imgPath(8), description: '探索新大陸並收集資源興建道路與城鎮，透過貿易擴展版圖。', features: ['資源自由交易', '地圖隨機組合', '經典拓荒遊戲'] },
  { id: 10, codeNo: '10', name: '#10 歷史巨輪 (Through the Ages)', category: '策略', minPlayers: 2, maxPlayers: 4, status: 'available', imageUrl: imgPath(10), description: '從遠古演進至現代的文明建設桌遊，管理內政、軍事與科技。', features: ['文明演進體驗', '行動點調度', '深度策略'] },
  { id: 11, codeNo: '11', name: '#11 農家樂 (Agricola)', category: '策略', minPlayers: 1, maxPlayers: 5, status: 'available', imageUrl: imgPath(11), description: '經營 17 世紀農莊，開墾農地、飼養家畜並擴建家庭成員。', features: ['行動格搶奪', '職業與發展卡', '高重玩度'] },
  { id: 17, codeNo: '12', name: '#12 富饒之城 (Citadels)', category: '策略', minPlayers: 2, maxPlayers: 8, status: 'available', imageUrl: imgPath(17), description: '每回合秘密挑選角色行動，興建華麗區域並干擾對手進度。', features: ['角色輪抽猜心', '建築組合多元', '互動性高'] },
  { id: 19, codeNo: '13', name: '#13 電力公司 (Power Grid)', category: '策略', minPlayers: 2, maxPlayers: 6, status: 'available', imageUrl: imgPath(19), description: '競標發電廠、購買燃料與連接城市電網，打造最有效率的供電網路。', features: ['競標與路線規劃', '精準成本控管', '策略性強'] },
  { id: 20, codeNo: '14', name: '#14 鐵道任務 (Ticket to Ride)', category: '策略', minPlayers: 2, maxPlayers: 5, status: 'available', imageUrl: imgPath(20), description: '收集列車卡牌連接地圖上的城市路線，完成車票目標取得分數。', features: ['路線連接策略', '規則易懂', '節奏流暢'] },

  { id: 2, codeNo: '04', name: '#04 阿瓦隆 (Avalon)', category: '陣營', minPlayers: 5, maxPlayers: 10, status: 'available', imageUrl: imgPath(2), description: '正邪陣營隱藏身份推理遊戲，亞瑟王與莫德雷德陣營在任務中較量。', features: ['無玩家淘汰', '語言推理與心理戰', '角色變化豐富'] },
  { id: 5, codeNo: '05', name: '#05 狼人殺 (Werewolf)', category: '陣營', minPlayers: 8, maxPlayers: 18, status: 'available', imageUrl: imgPath(5), description: '村民與神職需找出潛伏的狼人，狼人則在夜晚襲擊並隱藏身份。', features: ['支援多人同玩', '發言說服考驗', '多元板子配置'] },
  { id: 12, codeNo: '15', name: '#15 秘密希特勒 (Secret Hitler)', category: '陣營', minPlayers: 5, maxPlayers: 10, status: 'available', imageUrl: imgPath(12), description: '自由派與法西斯陣營在立法與投票中博弈，推舉或防堵秘密希特勒。', features: ['政治博弈', '節奏緊湊', '多人聚會推理'] },
  { id: 13, codeNo: '16', name: '#16 血染鐘樓 (Blood on the Clocktower)', category: '陣營', minPlayers: 6, maxPlayers: 20, status: 'available', imageUrl: imgPath(13), description: '出局玩家仍可參與討論與投票，搭配說書人引導，反轉不斷。', features: ['出局仍可推理', '技能互動多元', '沉浸式陣營對抗'] },
  { id: 14, codeNo: '17', name: '#17 印加寶藏 (Incan Gold)', category: '陣營', minPlayers: 3, maxPlayers: 8, status: 'available', imageUrl: imgPath(14), description: '深入遺跡探險，全體同步決定繼續前進或撤退回營地保存寶石。', features: ['同步決策無冷場', '風險評估', '氣氛熱烈'] },
  { id: 18, codeNo: '18', name: '#18 政變 (Coup)', category: '陣營', minPlayers: 2, maxPlayers: 6, status: 'available', imageUrl: imgPath(18), description: '手握兩張角色牌，誠實行使能力或虛張聲勢冒充他人淘汰對手。', features: ['快節奏心理博弈', '虛張聲勢樂趣高', '隨時可開桌'] },
  { id: 21, codeNo: '19', name: '#19 暗影獵人 (Shadow Hunters)', category: '陣營', minPlayers: 4, maxPlayers: 8, status: 'available', imageUrl: imgPath(21), description: '正氣獵人、邪惡暗影與中立角色各自隱藏身份，在場地探索並展開對決。', features: ['多陣營對抗', '探索與裝備收集', '緊張刺激'] },

  { id: 4, codeNo: '06', name: '#06 爆炸貓 (Exploding Kittens)', category: '派對', minPlayers: 2, maxPlayers: 5, status: 'available', imageUrl: imgPath(4), description: '輪流抽牌避免抽到爆炸貓，善用功能牌陷害或化解危機。', features: ['節奏極快', '幽默插畫', '派對破冰首選'] },
  { id: 6, codeNo: '07', name: '#07 德國心臟病 (Halli Galli)', category: '派對', minPlayers: 2, maxPlayers: 6, status: 'available', imageUrl: imgPath(6), description: '桌面出現剛好 5 個相同水果時，搶先按響中央鈴鐺。', features: ['考驗反應力', '規則極簡', '歡樂刺激'] },
  { id: 7, codeNo: '08', name: '#08 妙語說書人 (Dixit)', category: '派對', minPlayers: 3, maxPlayers: 6, status: 'available', imageUrl: imgPath(7), description: '透過聯想與提示猜測對應的夢幻插畫卡牌。', features: ['藝術畫作', '啟發聯想力', '輕鬆溫馨'] },
  { id: 9, codeNo: '09', name: '#09 閃靈快手 (Geistesblitz)', category: '派對', minPlayers: 2, maxPlayers: 8, status: 'available', imageUrl: imgPath(9), description: '翻開卡牌瞬間搶拿正確顏色的木質模型，考驗大腦轉彎。', features: ['反應極限挑戰', '木質配件', '老少咸宜'] },
  { id: 15, codeNo: '20', name: '#20 誰是牛頭王 (6 nimmt!)', category: '派對', minPlayers: 2, maxPlayers: 10, status: 'available', imageUrl: imgPath(15), description: '同時出牌接在數列後方，放上第 6 張牌者需收走整列扣分。', features: ['最多 10 人同樂', '出牌猜心', '輕快有趣'] },
  { id: 16, codeNo: '21', name: '#21 機密代號 (Codenames)', category: '派對', minPlayers: 4, maxPlayers: 8, status: 'available', imageUrl: imgPath(16), description: '隊長以詞彙與數字提示引導隊友找出己方特工並避開刺客。', features: ['詞彙聯想默契', '分組對抗', '快速投入'] },
  { id: 22, codeNo: '22', name: '#22 矮人礦坑 (Saboteur)', category: '派對', minPlayers: 3, maxPlayers: 10, status: 'available', imageUrl: imgPath(22), description: '礦工合力挖通往金礦的通道，破壞者則暗中阻撓路線。', features: ['路線拼接與猜疑', '多人同樂', '氣氛活絡'] },
  { id: 23, codeNo: '23', name: '#23 估估樂 (Wavelength)', category: '派對', minPlayers: 2, maxPlayers: 12, status: 'available', imageUrl: imgPath(23), description: '在兩個極端概念光譜之間給予提示，讓隊友猜測指針所在位置。', features: ['光譜聯想', '團隊默契', '笑聲不斷'] },

  { id: 24, codeNo: '24', name: '#24 瘟疫危機 (Pandemic)', category: '合作', minPlayers: 2, maxPlayers: 4, status: 'available', imageUrl: imgPath(24), description: '玩家扮演醫療與研究專家，分工合作控制全球疫情並研發解藥。', features: ['全體協力合作', '危機控管', '角色分工明確'] },
  { id: 25, codeNo: '25', name: '#25 禁止沙漠 (Forbidden Desert)', category: '合作', minPlayers: 2, maxPlayers: 5, status: 'available', imageUrl: imgPath(25), description: '在風沙肆虐的沙漠中挖掘零件、組合飛船並抵禦高溫缺水。', features: ['合作求生', '版圖挖掘機制', '緊張感十足'] },
  { id: 26, codeNo: '26', name: '#26 機密代號：雙重間諜 (Codenames Duet)', category: '合作', minPlayers: 2, maxPlayers: 4, status: 'available', imageUrl: imgPath(26), description: '兩人攜手合作在有限步數內完成特工聯絡任務。', features: ['雙人合作推理', '步數限制挑戰', '默契考驗'] },
  { id: 27, codeNo: '27', name: '#27 太空警戒 (Space Alert)', category: '合作', minPlayers: 1, maxPlayers: 5, status: 'available', imageUrl: imgPath(27), description: '星艦船員在限時廣播提示下規劃行動，共同抵禦外星威脅。', features: ['即時規劃合作', '臨場應變', '刺激有趣'] },
  { id: 28, codeNo: '28', name: '#28 魔戒：中土之旅 (Lord of the Rings: Journeys)', category: '合作', minPlayers: 1, maxPlayers: 5, status: 'available', imageUrl: imgPath(28), description: '英雄們組成隊伍深入中土世界完成劇情任務與探索。', features: ['劇情合作冒險', '英雄技能搭配', '沉浸感高'] },
  { id: 29, codeNo: '29', name: '#29 幽港迷城：獅子口 (Gloomhaven: Jaws of the Lion)', category: '合作', minPlayers: 1, maxPlayers: 4, status: 'available', imageUrl: imgPath(29), description: '傭兵小隊在地下城關卡中配合卡牌行動，擊退怪物完成目標。', features: ['戰術合作', '卡牌行動規劃', '關卡制冒險'] },
  { id: 30, codeNo: '30', name: '#30 魔法騎士 (Mage Knight)', category: '合作', minPlayers: 1, maxPlayers: 4, status: 'available', imageUrl: imgPath(30), description: '率領部隊探索地圖、攻克城市，可與夥伴協力迎戰強大挑戰。', features: ['深度牌組構築', '探索與攻城', '策略與合作兼備'] },

  { id: 31, codeNo: '31', name: '#31 妙探尋兇 (Cluedo)', category: '推理', minPlayers: 2, maxPlayers: 6, status: 'available', imageUrl: imgPath(31), description: '在豪宅線索與提問比對中，逐步排除嫌疑人、兇器與地點。', features: ['經典邏輯推理', '線索排除法', '懸疑氛圍'] },
  { id: 32, codeNo: '32', name: '#32 犯罪現場 (Crime Scene)', category: '推理', minPlayers: 3, maxPlayers: 7, status: 'available', imageUrl: imgPath(32), description: '鑑識人員透過現場證物與提示卡線索，推理出案件真兇與手法。', features: ['證物聯想推理', '角色扮演互動', '案件多元'] },
  { id: 33, codeNo: '33', name: '#33 台北大空襲：推理版', category: '推理', minPlayers: 2, maxPlayers: 5, status: 'available', imageUrl: imgPath(33), description: '依時間軸與目擊線索還原事件經過，拼湊完整真相。', features: ['線索拼圖推理', '時間序推敲', '代入感強'] },
  { id: 34, codeNo: '34', name: '#34 諜報風雲 (Decrypto)', category: '推理', minPlayers: 3, maxPlayers: 8, status: 'available', imageUrl: imgPath(34), description: '以暗號詞彙向隊友傳遞數字密碼，同時攔截並破解對手暗號。', features: ['密碼破解與推理', '攻防兼具', '耐玩度高'] },
  { id: 35, codeNo: '35', name: '#35 嫌疑人 (Suspects)', category: '推理', minPlayers: 1, maxPlayers: 5, status: 'available', imageUrl: imgPath(35), description: '查閱檔案、詢問目擊者並分析證詞，逐步鎖定真正兇手。', features: ['調查式推理', '線索分析', '沈浸式破案'] },
  { id: 36, codeNo: '36', name: '#36 暗號解碼師 (Turing Machine)', category: '推理', minPlayers: 1, maxPlayers: 4, status: 'available', imageUrl: imgPath(36), description: '透過提問與驗證機制的回饋結果，以最少步驟推導出隱藏密碼。', features: ['純粹邏輯推演', '單人與多人皆可', '燒腦挑戰'] },
  { id: 37, codeNo: '37', name: '#37 迷霧偵探社 (Chronicles of Crime)', category: '推理', minPlayers: 1, maxPlayers: 4, status: 'available', imageUrl: imgPath(37), description: '走訪場景蒐集線索、比對證據與人物關係，解開懸案謎團。', features: ['線索調查', '案件推理', '劇情豐富'] }
]

const defaultReservations = [
  { id: 1001, gameId: 1, gameName: '#01 卡卡頌 (Carcassonne)', name: '林子軒', phone: '0912-345-678', date: '2026-12-02' },
  { id: 1002, gameId: 3, gameName: '#02 璀璨寶石 (Splendor)', name: '陳怡婷', phone: '0923-456-789', date: '2026-12-03' },
  { id: 1003, gameId: 2, gameName: '#04 阿瓦隆 (Avalon)', name: '張家豪', phone: '0934-567-890', date: '2026-12-04' },
  { id: 1004, gameId: 4, gameName: '#06 爆炸貓 (Exploding Kittens)', name: '黃詩涵', phone: '0945-678-901', date: '2026-12-05' },
  { id: 1005, gameId: 24, gameName: '#24 瘟疫危機 (Pandemic)', name: '吳冠宇', phone: '0956-789-012', date: '2026-12-06' }
]

const syncReservedGameStatuses = (gameList, reservationList) => {
  const reservedIds = new Set((reservationList || []).map(r => r.gameId))
  return (gameList || []).map(g => ({
    ...g,
    status: reservedIds.has(g.id) ? 'reserved' : 'available'
  }))
}

const games = ref(syncReservedGameStatuses(initialGames, defaultReservations))
const customCategories = ref([])
const deletedCategories = ref([])
const customRooms = ref([])

const introCanvasRef = ref(null)
const isIntroActive = ref(true)
const selectedIntroRole = ref(null)
const showAdminAuthModal = ref(false)
const isHeaderAdminAuth = ref(false)
const isLidOpening = ref(false)
const introFadingOut = ref(false)
const charactersReadyToWalk = ref(false)

const hoveredChar = ref(null)
const userLabelPos = ref({ x: 0, y: 0, visible: false })
const adminLabelPos = ref({ x: 0, y: 0, visible: false })

const hasEnteredRole = ref(false)
const pendingRole = ref('user')
const loginAccount = ref('')
const loginPassword = ref('')
const loginError = ref('')

const activeTab = ref('island')
const selectedCategory = ref('全部分類')
const searchQuery = ref('')
const currentPage = ref(1)
const pageSize = 8

const currentRole = ref('user')

const isReserveModalOpen = ref(false)
const isDetailModalOpen = ref(false)
const isGameFormModalOpen = ref(false)
const isCategoryModalOpen = ref(false)
const isDeleteRoomModalOpen = ref(false)
const roomToDelete = ref('')
const deleteRoomGamesMode = ref('move')
const fallbackRoomName = ref('策略')
const deleteRoomError = ref('')
const newCategoryName = ref('')
const categoryModalError = ref('')

const selectedGame = ref(null)
const editingGame = ref(null)
const reservations = ref([...defaultReservations])
const islandRef = ref(null)

let introScene = null
let introCamera = null
let introRenderer = null
let introControls = null
let introAnimId = null
let walkStartTimer = null
let lidPivotGroup = null
let userCharGroup = null
let adminCharGroup = null
let userHitMesh = null
let adminHitMesh = null
let lidOpenTargetAngle = 0
let lidOpenCurrentAngle = 0
let introClock = 0

const camTargetPos = new THREE.Vector3(0, 26, 48)
const camTargetLook = new THREE.Vector3(0, 3.2, 1.5)

const raycaster = new THREE.Raycaster()
const pointerNdc = new THREE.Vector2()
let pointerDownPos = { x: 0, y: 0 }

const activeThemeRole = computed(() => (hasEnteredRole.value ? currentRole.value : pendingRole.value))

const triggerMapEnterSequence = async () => {
  await nextTick()
  islandRef.value?.playBuildAnimation()
}

const createRoundedRectShape = (w, d, r) => {
  const radius = Math.min(r, w * 0.45, d * 0.45)
  const x = -w * 0.5
  const y = -d * 0.5
  const shape = new THREE.Shape()
  shape.moveTo(x + radius, y)
  shape.lineTo(x + w - radius, y)
  shape.quadraticCurveTo(x + w, y, x + w, y + radius)
  shape.lineTo(x + w, y + d - radius)
  shape.quadraticCurveTo(x + w, y + d, x + w - radius, y + d)
  shape.lineTo(x + radius, y + d)
  shape.quadraticCurveTo(x, y + d, x, y + d - radius)
  shape.lineTo(x, y + radius)
  shape.quadraticCurveTo(x, y, x + radius, y)
  return shape
}

const createRoundedShellGeometry = (outerW, outerD, wallThick, height, radius) => {
  const outerShape = createRoundedRectShape(outerW, outerD, radius)
  const innerW = Math.max(1, outerW - wallThick * 2)
  const innerD = Math.max(1, outerD - wallThick * 2)
  const innerR = Math.max(0.2, radius - wallThick * 0.6)
  const holePath = createRoundedRectShape(innerW, innerD, innerR)
  outerShape.holes.push(holePath)

  const geo = new THREE.ExtrudeGeometry(outerShape, {
    depth: height,
    bevelEnabled: false,
    curveSegments: 24
  })
  geo.rotateX(-Math.PI / 2)
  return geo
}

const createRoundedLidGeometry = (w, d, thickness, radius) => {
  const shape = createRoundedRectShape(w, d, radius)
  const geo = new THREE.ExtrudeGeometry(shape, {
    depth: thickness,
    bevelEnabled: false,
    curveSegments: 24
  })
  geo.rotateX(-Math.PI / 2)
  return geo
}

const createSquareBodyRoundHeadCharacter = (shirtHex, accentHex, hitTag) => {
  const group = new THREE.Group()

  const bodyMat = new THREE.MeshStandardMaterial({
    color: shirtHex,
    roughness: 0.42,
    metalness: 0.08
  })
  const skinMat = new THREE.MeshStandardMaterial({
    color: 0xFFDAC8,
    roughness: 0.52,
    metalness: 0.02
  })
  const trimMat = new THREE.MeshStandardMaterial({
    color: accentHex,
    roughness: 0.4,
    metalness: 0.1
  })
  const eyeMat = new THREE.MeshBasicMaterial({ color: 0x111827 })

  const legGeo = new THREE.BoxGeometry(0.62, 0.85, 0.68)
  const leftLeg = new THREE.Mesh(legGeo, trimMat)
  leftLeg.position.set(-0.44, 0.5, 0)
  leftLeg.castShadow = true
  leftLeg.receiveShadow = true

  const rightLeg = new THREE.Mesh(legGeo, trimMat)
  rightLeg.position.set(0.44, 0.5, 0)
  rightLeg.castShadow = true
  rightLeg.receiveShadow = true
  group.add(leftLeg, rightLeg)

  const bodyGeo = new THREE.BoxGeometry(1.55, 2, 1.25)
  const bodyMesh = new THREE.Mesh(bodyGeo, bodyMat)
  bodyMesh.position.set(0, 2, 0)
  bodyMesh.castShadow = true
  bodyMesh.receiveShadow = true
  group.add(bodyMesh)

  const armGeo = new THREE.BoxGeometry(0.48, 1.32, 0.52)
  const leftArm = new THREE.Mesh(armGeo, bodyMat)
  leftArm.position.set(-1, 2, 0)
  leftArm.castShadow = true
  leftArm.receiveShadow = true

  const rightArm = new THREE.Mesh(armGeo, bodyMat)
  rightArm.position.set(1, 2, 0)
  rightArm.castShadow = true
  rightArm.receiveShadow = true
  group.add(leftArm, rightArm)

  const headGeo = new THREE.SphereGeometry(0.96, 32, 28)
  const headMesh = new THREE.Mesh(headGeo, skinMat)
  headMesh.position.set(0, 4, 0)
  headMesh.castShadow = true
  headMesh.receiveShadow = true
  group.add(headMesh)

  const eyeGeo = new THREE.SphereGeometry(0.11, 14, 14)
  const leftEye = new THREE.Mesh(eyeGeo, eyeMat)
  leftEye.position.set(-0.3, 4, 0.88)
  const rightEye = new THREE.Mesh(eyeGeo, eyeMat)
  rightEye.position.set(0.3, 4, 0.88)
  group.add(leftEye, rightEye)

  const hitGeo = new THREE.BoxGeometry(3.4, 4.7, 2.8)
  const hitMat = new THREE.MeshBasicMaterial({ visible: false })
  const hitMesh = new THREE.Mesh(hitGeo, hitMat)
  hitMesh.position.y = 2.25
  hitMesh.userData.roleChoice = hitTag
  group.add(hitMesh)

  const walkStartX = hitTag === 'user' ? -(FLOORPLAN_DIMS.width * 0.5 + 12.5) : (FLOORPLAN_DIMS.width * 0.5 + 12.5)
  const walkTargetX = hitTag === 'user' ? -(FLOORPLAN_DIMS.width * 0.5 + 4.4) : (FLOORPLAN_DIMS.width * 0.5 + 4.4)
  const walkStartZ = FLOORPLAN_DIMS.depth * 0.5 + 4.0
  const walkTargetZ = FLOORPLAN_DIMS.depth * 0.5 - 1.5

  group.userData = {
    roleChoice: hitTag,
    walkStartX,
    walkTargetX,
    walkStartZ,
    walkTargetZ,
    walkProgress: 0,
    leftLeg,
    rightLeg,
    leftArm,
    rightArm
  }

  return { group, hitMesh }
}

const initIntroBoxScene = () => {
  const container = introCanvasRef.value
  if (!container) return

  cleanupIntroBoxScene()
  charactersReadyToWalk.value = false

  const width = container.clientWidth || window.innerWidth
  const height = container.clientHeight || window.innerHeight

  introScene = new THREE.Scene()
  introScene.background = new THREE.Color(0x090d16)

  introCamera = new THREE.PerspectiveCamera(44, width / height, 0.1, 260)
  introCamera.position.set(0, 26, 48)
  camTargetPos.set(0, 26, 48)
  camTargetLook.set(0, 3.2, 1.5)

  introRenderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' })
  introRenderer.setSize(width, height)
  introRenderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2))
  introRenderer.shadowMap.enabled = true
  introRenderer.shadowMap.type = THREE.PCFSoftShadowMap
  introRenderer.toneMapping = THREE.ACESFilmicToneMapping
  introRenderer.toneMappingExposure = 1.05
  container.appendChild(introRenderer.domElement)

  introControls = new OrbitControls(introCamera, introRenderer.domElement)
  introControls.enableDamping = true
  introControls.dampingFactor = 0.06
  introControls.target.copy(camTargetLook)
  introControls.minDistance = 12
  introControls.maxDistance = 85
  introControls.maxPolarAngle = Math.PI * 0.48

  const ambientLight = new THREE.AmbientLight(0xffffff, 0.85)
  introScene.add(ambientLight)

  const dirLight = new THREE.DirectionalLight(0xffffff, 1.25)
  dirLight.position.set(22, 36, 28)
  dirLight.castShadow = true
  dirLight.shadow.mapSize.set(2048, 2048)
  dirLight.shadow.camera.near = 5
  dirLight.shadow.camera.far = 110
  const d = 34
  dirLight.shadow.camera.left = -d
  dirLight.shadow.camera.right = d
  dirLight.shadow.camera.top = d
  dirLight.shadow.camera.bottom = -d
  dirLight.shadow.bias = -0.0005
  introScene.add(dirLight)

  const rimLight = new THREE.DirectionalLight(0xe2e8f0, 0.45)
  rimLight.position.set(-24, 16, -20)
  introScene.add(rimLight)

  const floorGeo = new THREE.PlaneGeometry(160, 160)
  floorGeo.rotateX(-Math.PI / 2)
  const floorMat = new THREE.MeshBasicMaterial({ color: 0xffffff, roughness: 0.9 })
  const floorMesh = new THREE.Mesh(floorGeo, floorMat)
  floorMesh.position.y = -0.02
  floorMesh.receiveShadow = true
  introScene.add(floorMesh)

  const gridHelper = new THREE.GridHelper(84, 36, 0xF0F0F0, 0xF0F0F0)
  gridHelper.position.y = 0.01
  introScene.add(gridHelper)

  const boxW = FLOORPLAN_DIMS.width
  const boxD = FLOORPLAN_DIMS.depth
  const boxH = FLOORPLAN_DIMS.height
  const r = FLOORPLAN_DIMS.cornerRadius
  const wallThick = 0.55

  const whiteBoxGroup = new THREE.Group()
  const whiteMat = new THREE.MeshStandardMaterial({
    color: 0xffffff,
    roughness: 0.42,
    metalness: 0.04
  })
  const innerFloorMat = new THREE.MeshStandardMaterial({
    color: 0xffffff,
    roughness: 0.75
  })

  const baseGeo = createRoundedLidGeometry(boxW, boxD, 0.45, r)
  const baseMesh = new THREE.Mesh(baseGeo, whiteMat)
  baseMesh.position.y = 0
  baseMesh.castShadow = true
  baseMesh.receiveShadow = true
  whiteBoxGroup.add(baseMesh)

  const innerFloorShape = createRoundedRectShape(boxW - wallThick * 2, boxD - wallThick * 2, Math.max(0.2, r - 0.35))
  const innerFloorGeo = new THREE.ShapeGeometry(innerFloorShape, 24)
  innerFloorGeo.rotateX(-Math.PI / 2)
  const innerFloor = new THREE.Mesh(innerFloorGeo, innerFloorMat)
  innerFloor.position.y = 0.47
  innerFloor.receiveShadow = true
  whiteBoxGroup.add(innerFloor)

  const shellGeo = createRoundedShellGeometry(boxW, boxD, wallThick, boxH - 0.45, r)
  const shellMesh = new THREE.Mesh(shellGeo, whiteMat)
  shellMesh.position.y = 0.45
  shellMesh.castShadow = true
  shellMesh.receiveShadow = true
  whiteBoxGroup.add(shellMesh)

  introScene.add(whiteBoxGroup)

  const lidOverhang = 0.25
  const lidW = boxW + lidOverhang * 2
  const lidD = boxD + lidOverhang * 2
  const lidR = r + lidOverhang
  const lidThickness = 0.5
  const hingeZ = -lidD * 0.5

  lidPivotGroup = new THREE.Group()
  lidPivotGroup.position.set(0, boxH, hingeZ)

  const blackLidMat = new THREE.MeshStandardMaterial({
    color: 0x111318,
    roughness: 0.36,
    metalness: 0.18
  })

  const lidTopGeo = createRoundedLidGeometry(lidW, lidD, lidThickness, lidR)
  lidTopGeo.translate(0, 0, lidD * 0.5)
  const lidTop = new THREE.Mesh(lidTopGeo, blackLidMat)
  lidTop.castShadow = true
  lidTop.receiveShadow = true
  lidPivotGroup.add(lidTop)

  const skirtGeo = createRoundedShellGeometry(lidW, lidD, 0.22, 0.35, lidR)
  skirtGeo.translate(0, 0, lidD * 0.5)
  const skirtMesh = new THREE.Mesh(skirtGeo, blackLidMat)
  skirtMesh.position.y = -0.35
  skirtMesh.castShadow = true
  lidPivotGroup.add(skirtMesh)

  introScene.add(lidPivotGroup)

  const userChar = createSquareBodyRoundHeadCharacter(0x18181b, 0xFFDAC8, 'user')
  userCharGroup = userChar.group
  userHitMesh = userChar.hitMesh
  userCharGroup.position.set(userCharGroup.userData.walkStartX, 0, userCharGroup.userData.walkStartZ)
  userCharGroup.rotation.y = Math.PI * 0.28
  introScene.add(userCharGroup)

  const adminChar = createSquareBodyRoundHeadCharacter(0xdc2626, 0xFFDAC8, 'admin')
  adminCharGroup = adminChar.group
  adminHitMesh = adminChar.hitMesh
  adminCharGroup.position.set(adminCharGroup.userData.walkStartX, 0, adminCharGroup.userData.walkStartZ)
  adminCharGroup.rotation.y = -Math.PI * 0.28
  introScene.add(adminCharGroup)

  lidOpenCurrentAngle = 0
  lidOpenTargetAngle = 0
  introClock = 0

  walkStartTimer = setTimeout(() => {
    charactersReadyToWalk.value = true
  }, 750)

  const animateIntro = () => {
    introAnimId = requestAnimationFrame(animateIntro)
    const dt = 0.016
    introClock += dt

    ;[userCharGroup, adminCharGroup].forEach((charGroup, idx) => {
      if (!charGroup) return
      const u = charGroup.userData

      if (charactersReadyToWalk.value) {
        u.walkProgress = Math.min(1, u.walkProgress + dt * 0.2)
      }
      const ease = 1 - Math.pow(1 - u.walkProgress, 3)

      charGroup.position.x = u.walkStartX + (u.walkTargetX - u.walkStartX) * ease
      charGroup.position.z = u.walkStartZ + (u.walkTargetZ - u.walkStartZ) * ease

      const isWalking = charactersReadyToWalk.value && u.walkProgress < 0.98
      const swing = isWalking ? Math.sin(introClock * 9.5 + idx * 1.3) : Math.sin(introClock * 2.0 + idx) * 0.08
      const bob = isWalking ? Math.abs(Math.cos(introClock * 9.5 + idx * 1.3)) * 0.16 : 0

      const isHovered = hoveredChar.value === u.roleChoice
      const hoverScale = isHovered ? 1.06 : 1.0
      charGroup.scale.setScalar(THREE.MathUtils.lerp(charGroup.scale.x, hoverScale, 0.15))
      charGroup.position.y = bob

      u.leftLeg.rotation.x = swing * (isWalking ? 0.55 : 0.04)
      u.rightLeg.rotation.x = -swing * (isWalking ? 0.55 : 0.04)
      u.leftArm.rotation.x = -swing * (isWalking ? 0.45 : 0.04)
      u.rightArm.rotation.x = swing * (isWalking ? 0.45 : 0.04)
    })

    lidOpenCurrentAngle = THREE.MathUtils.lerp(lidOpenCurrentAngle, lidOpenTargetAngle, 0.065)
    if (lidPivotGroup) {
      lidPivotGroup.rotation.x = -lidOpenCurrentAngle
    }

    if (isLidOpening.value && introCamera && introControls) {
      introCamera.position.lerp(camTargetPos, 0.015)
      introControls.target.lerp(camTargetLook, 0.005)
    }

    introControls?.update()
    introRenderer?.render(introScene, introCamera)

    updateCharacterLabelPositions()
  }

  animateIntro()
}

const projectHeadScreenPos = (charGroup) => {
  const container = introCanvasRef.value
  if (!container || !charGroup || !introCamera) return { x: 0, y: 0, visible: false }

  const headWorld = new THREE.Vector3(0, 6, 0)
  charGroup.localToWorld(headWorld)
  headWorld.project(introCamera)

  if (headWorld.z > 1) return { x: 0, y: 0, visible: false }

  const rect = container.getBoundingClientRect()
  const x = (headWorld.x * 0.5 + 0.5) * rect.width
  const y = (-headWorld.y * 0.5 + 0.5) * rect.height
  return { x, y, visible: true }
}

const updateCharacterLabelPositions = () => {
  if (userCharGroup) {
    userLabelPos.value = projectHeadScreenPos(userCharGroup)
  }
  if (adminCharGroup) {
    adminLabelPos.value = projectHeadScreenPos(adminCharGroup)
  }
}

const cleanupIntroBoxScene = () => {
  if (walkStartTimer) {
    clearTimeout(walkStartTimer)
    walkStartTimer = null
  }
  if (introAnimId) {
    cancelAnimationFrame(introAnimId)
    introAnimId = null
  }
  if (introControls) {
    introControls.dispose()
    introControls = null
  }
  if (introRenderer) {
    introRenderer.dispose()
    if (introRenderer.domElement && introRenderer.domElement.parentNode) {
      introRenderer.domElement.parentNode.removeChild(introRenderer.domElement)
    }
    introRenderer = null
  }
  introScene = null
  introCamera = null
  lidPivotGroup = null
  userCharGroup = null
  adminCharGroup = null
  userHitMesh = null
  adminHitMesh = null
}

const openLidAndEnterMainApp = (role) => {
  if (isLidOpening.value) return
  currentRole.value = role
  pendingRole.value = role
  selectedIntroRole.value = role
  showAdminAuthModal.value = false
  isHeaderAdminAuth.value = false
  isLidOpening.value = true

  lidOpenTargetAngle = Math.PI * 0.62
  camTargetPos.set(0, 14.5, 19.5)
  camTargetLook.set(0, 0.8, 0)

  setTimeout(() => {
    introFadingOut.value = true
  }, 850)

  setTimeout(async () => {
    hasEnteredRole.value = true
    isIntroActive.value = false
    cleanupIntroBoxScene()
    await triggerMapEnterSequence()
  }, 1350)
}

const handleSelectCharacterRole = (role) => {
  if (isLidOpening.value) return
  selectedIntroRole.value = role
  if (role === 'user') {
    openLidAndEnterMainApp('user')
  } else if (role === 'admin') {
    isHeaderAdminAuth.value = false
    loginAccount.value = ''
    loginPassword.value = ''
    loginError.value = ''
    showAdminAuthModal.value = true
  }
}

const updatePointerNdc = (clientX, clientY) => {
  const el = introRenderer?.domElement
  if (!el) return
  const rect = el.getBoundingClientRect()
  pointerNdc.x = ((clientX - rect.left) / rect.width) * 2 - 1
  pointerNdc.y = -((clientY - rect.top) / rect.height) * 2 + 1
}

const pickCharacterAtClientPos = (clientX, clientY) => {
  if (!introCamera || !userHitMesh || !adminHitMesh) return null
  updatePointerNdc(clientX, clientY)
  raycaster.setFromCamera(pointerNdc, introCamera)
  const hits = raycaster.intersectObjects([userHitMesh, adminHitMesh], false)
  if (hits.length > 0) {
    return hits[0].object.userData.roleChoice || null
  }
  return null
}

const handleIntroPointerMove = (e) => {
  if (showAdminAuthModal.value || isLidOpening.value) {
    hoveredChar.value = null
    return
  }
  const hitRole = pickCharacterAtClientPos(e.clientX, e.clientY)
  hoveredChar.value = hitRole
  if (introRenderer?.domElement) {
    introRenderer.domElement.style.cursor = hitRole ? 'pointer' : 'grab'
  }
}

const handleIntroPointerDown = (e) => {
  pointerDownPos = { x: e.clientX, y: e.clientY }
}

const handleIntroPointerUp = (e) => {
  if (showAdminAuthModal.value || isLidOpening.value) return
  const moveDist = Math.hypot(e.clientX - pointerDownPos.x, e.clientY - pointerDownPos.y)
  if (moveDist > 6) return
  const hitRole = pickCharacterAtClientPos(e.clientX, e.clientY)
  if (hitRole) {
    handleSelectCharacterRole(hitRole)
  }
}

const handleIntroResize = () => {
  const container = introCanvasRef.value
  if (!container || !introCamera || !introRenderer) return
  const w = container.clientWidth || window.innerWidth
  const h = container.clientHeight || window.innerHeight
  introCamera.aspect = w / h
  introCamera.updateProjectionMatrix()
  introRenderer.setSize(w, h)
  updateCharacterLabelPositions()
}

onMounted(() => {
  let loadedReservations = [...defaultReservations]
  const savedRes = localStorage.getItem('my_boardgame_reservations_v2')
  if (savedRes) {
    try {
      const parsedRes = JSON.parse(savedRes)
      if (Array.isArray(parsedRes)) {
        loadedReservations = parsedRes
      }
    } catch (e) {
      console.error(e)
    }
  } else {
    localStorage.setItem('my_boardgame_reservations_v2', JSON.stringify(defaultReservations))
  }
  reservations.value = loadedReservations

  let loadedGames = [...initialGames]
  const savedGames = localStorage.getItem('my_boardgame_custom_list_v4')
  if (savedGames) {
    try {
      const parsed = JSON.parse(savedGames)
      if (Array.isArray(parsed) && parsed.length > 0) {
        loadedGames = parsed
      }
    } catch (e) {
      console.error(e)
    }
  }
  games.value = syncReservedGameStatuses(loadedGames, reservations.value)

  const savedCats = localStorage.getItem('my_boardgame_custom_categories')
  if (savedCats) {
    try {
      customCategories.value = JSON.parse(savedCats)
    } catch (e) {
      console.error(e)
    }
  }
  const savedDeletedCats = localStorage.getItem('my_boardgame_deleted_categories_v1')
  if (savedDeletedCats) {
    try {
      deletedCategories.value = JSON.parse(savedDeletedCats)
    } catch (e) {
      console.error(e)
    }
  }
  const savedRooms = localStorage.getItem('my_boardgame_custom_rooms_v1')
  if (savedRooms) {
    try {
      customRooms.value = JSON.parse(savedRooms)
    } catch (e) {
      console.error(e)
    }
  }

  nextTick(() => {
    initIntroBoxScene()
    window.addEventListener('resize', handleIntroResize)
  })
})

onUnmounted(() => {
  window.removeEventListener('resize', handleIntroResize)
  cleanupIntroBoxScene()
})

const saveReservationsToStorage = () => {
  localStorage.setItem('my_boardgame_reservations_v2', JSON.stringify(reservations.value))
}

const saveGamesToStorage = () => {
  try {
    localStorage.setItem('my_boardgame_custom_list_v4', JSON.stringify(games.value))
  } catch (e) {
    const slimGames = games.value.map(({ imageUrl, ...rest }) => rest)
    localStorage.setItem('my_boardgame_custom_list_v4', JSON.stringify(slimGames))
  }
}

const saveCategoriesToStorage = () => {
  localStorage.setItem('my_boardgame_custom_categories', JSON.stringify(customCategories.value))
}

const saveDeletedCategoriesToStorage = () => {
  localStorage.setItem('my_boardgame_deleted_categories_v1', JSON.stringify(deletedCategories.value))
}

const saveRoomsToStorage = () => {
  localStorage.setItem('my_boardgame_custom_rooms_v1', JSON.stringify(customRooms.value))
}

const handleAdminLogin = async () => {
  if (loginAccount.value.trim() === ADMIN_ACCOUNT && loginPassword.value === ADMIN_PASSWORD) {
    loginPassword.value = ''
    loginError.value = ''
    if (isHeaderAdminAuth.value) {
      showAdminAuthModal.value = false
      isHeaderAdminAuth.value = false
      currentRole.value = 'admin'
      pendingRole.value = 'admin'
      selectedIntroRole.value = 'admin'
      isReserveModalOpen.value = false
      await triggerMapEnterSequence()
    } else {
      openLidAndEnterMainApp('admin')
    }
  } else {
    loginError.value = '帳號或密碼錯誤，請重新輸入。'
  }
}

const cancelAdminIntroAuth = () => {
  showAdminAuthModal.value = false
  isHeaderAdminAuth.value = false
  selectedIntroRole.value = currentRole.value
  loginError.value = ''
}

const handleSwitchRoleFromHeader = (targetRole) => {
  if (targetRole === 'user') {
    pendingRole.value = 'user'
    currentRole.value = 'user'
    hasEnteredRole.value = true
    isIntroActive.value = false
    loginError.value = ''
    showAdminAuthModal.value = false
    isHeaderAdminAuth.value = false
    isReserveModalOpen.value = false
    if (activeTab.value === 'reservations') {
      activeTab.value = 'island'
    }
    triggerMapEnterSequence()
  } else {
    isLidOpening.value = false
    isHeaderAdminAuth.value = true
    loginAccount.value = ''
    loginPassword.value = ''
    loginError.value = ''
    showAdminAuthModal.value = true
  }
}

const availableCategories = computed(() => {
  const base = ['策略', '陣營', '派對', '合作', '推理']
  const fromGames = games.value.map(g => g.category).filter(Boolean)
  const fromRooms = customRooms.value.map(r => (typeof r === 'string' ? r : r.name)).filter(Boolean)
  const deletedSet = new Set(deletedCategories.value)
  return [...new Set([...base, ...customCategories.value, ...fromRooms, ...fromGames])].filter(
    cat => !deletedSet.has(cat)
  )
})

const availableCount = computed(() => games.value.filter(g => g.status === 'available').length)

const filteredGames = computed(() => {
  const keyword = searchQuery.value.trim().toLowerCase()
  return games.value.filter(game => {
    const matchCategory = selectedCategory.value === '全部分類' || game.category === selectedCategory.value
    const matchSearch = !keyword || game.name.toLowerCase().includes(keyword)
    return matchCategory && matchSearch
  })
})

const totalPages = computed(() => Math.ceil(filteredGames.value.length / pageSize) || 1)
const paginatedGames = computed(() => {
  const start = (currentPage.value - 1) * pageSize
  return filteredGames.value.slice(start, start + pageSize)
})

watch(totalPages, (newTotal) => {
  if (currentPage.value > newTotal) {
    currentPage.value = newTotal
  }
})

watch(currentRole, (newRole) => {
  if (newRole === 'admin') {
    isReserveModalOpen.value = false
  } else if (newRole === 'user' && activeTab.value === 'reservations') {
    activeTab.value = 'island'
  }
})

const handleFilterChange = () => {
  currentPage.value = 1
}

const resetOverview = () => {
  selectedCategory.value = '全部分類'
  islandRef.value?.focusIsland('全部分類')
}

const openDetailModal = (game) => {
  selectedGame.value = game
  isDetailModalOpen.value = true
}

const openReserveModal = (game) => {
  if (currentRole.value === 'admin') return
  const alreadyReserved = reservations.value.some(r => r.gameId === game.id) || game.status === 'reserved'
  if (alreadyReserved) return
  selectedGame.value = game
  isDetailModalOpen.value = false
  isReserveModalOpen.value = true
}

const handleConfirmReservation = (formData) => {
  if (!selectedGame.value) return
  const alreadyReserved =
    reservations.value.some(r => r.gameId === selectedGame.value.id) ||
    selectedGame.value.status === 'reserved'
  if (alreadyReserved) {
    isReserveModalOpen.value = false
    return
  }

  reservations.value.push({
    id: Date.now(),
    gameId: selectedGame.value.id,
    gameName: selectedGame.value.name,
    name: formData.name,
    phone: formData.phone,
    date: formData.date
  })
  saveReservationsToStorage()
  const targetGame = games.value.find(g => g.id === selectedGame.value.id)
  if (targetGame) targetGame.status = 'reserved'
  saveGamesToStorage()
  isReserveModalOpen.value = false
}

const handleCancelReservation = (reservationId) => {
  const idx = reservations.value.findIndex(r => r.id === reservationId)
  if (idx !== -1) {
    const targetGame = games.value.find(g => g.id === reservations.value[idx].gameId)
    if (targetGame) targetGame.status = 'available'
    reservations.value.splice(idx, 1)
    saveReservationsToStorage()
    saveGamesToStorage()
  }
}

const openAddRoomModal = () => {
  newCategoryName.value = ''
  categoryModalError.value = ''
  isCategoryModalOpen.value = true
}

const remainingRoomsForDelete = computed(() =>
  availableCategories.value.filter(cat => cat !== roomToDelete.value)
)

const affectedGamesCountInRoom = computed(() =>
  games.value.filter(g => g.category === roomToDelete.value).length
)

const openDeleteRoomModal = (presetCategory = '') => {
  const candidates = availableCategories.value
  const initialTarget =
    presetCategory && candidates.includes(presetCategory)
      ? presetCategory
      : (candidates[0] || '')
  roomToDelete.value = initialTarget
  deleteRoomGamesMode.value = 'move'
  const others = candidates.filter(c => c !== initialTarget)
  fallbackRoomName.value = others[0] || ''
  deleteRoomError.value = ''
  isDeleteRoomModalOpen.value = true
}

watch(roomToDelete, (newTarget) => {
  const others = availableCategories.value.filter(c => c !== newTarget)
  if (!others.includes(fallbackRoomName.value)) {
    fallbackRoomName.value = others[0] || ''
  }
  if (others.length === 0 && deleteRoomGamesMode.value === 'move') {
    deleteRoomGamesMode.value = 'delete'
  }
})

const handleConfirmDeleteRoom = () => {
  const targetRoom = roomToDelete.value
  if (!targetRoom) {
    deleteRoomError.value = '請選擇要刪除的房間分類。'
    return
  }
  if (availableCategories.value.length <= 1) {
    deleteRoomError.value = '至少需保留一個房間分類，無法刪除最後一間。'
    return
  }

  const others = availableCategories.value.filter(c => c !== targetRoom)
  if (deleteRoomGamesMode.value === 'move') {
    const destRoom = fallbackRoomName.value || others[0]
    if (!destRoom) {
      deleteRoomError.value = '請選擇要轉移桌遊的目標房間。'
      return
    }
    games.value = games.value.map(g =>
      g.category === targetRoom ? { ...g, category: destRoom } : g
    )
  } else {
    const removedGameIds = new Set(
      games.value.filter(g => g.category === targetRoom).map(g => g.id)
    )
    games.value = games.value.filter(g => g.category !== targetRoom)
    reservations.value = reservations.value.filter(r => !removedGameIds.has(r.gameId))
    saveReservationsToStorage()
  }

  customCategories.value = customCategories.value.filter(c => c !== targetRoom)
  customRooms.value = customRooms.value.filter(
    r => (typeof r === 'string' ? r : r.name) !== targetRoom
  )
  if (!deletedCategories.value.includes(targetRoom)) {
    deletedCategories.value.push(targetRoom)
  }

  if (selectedCategory.value === targetRoom) {
    selectedCategory.value = '全部分類'
    islandRef.value?.focusIsland('全部分類')
  }

  saveGamesToStorage()
  saveCategoriesToStorage()
  saveRoomsToStorage()
  saveDeletedCategoriesToStorage()
  isDeleteRoomModalOpen.value = false
  deleteRoomError.value = ''
}

const handleRoomCreatedFrom3D = roomMeta => {
  if (!roomMeta?.name) return
  deletedCategories.value = deletedCategories.value.filter(c => c !== roomMeta.name)
  saveDeletedCategoriesToStorage()
  if (!customRooms.value.some(r => (typeof r === 'string' ? r : r.name) === roomMeta.name)) {
    customRooms.value.push(roomMeta)
    saveRoomsToStorage()
  }
  if (!customCategories.value.includes(roomMeta.name)) {
    customCategories.value.push(roomMeta.name)
    saveCategoriesToStorage()
  }
}

const handleConfirmAddRoom = () => {
  const trimmed = newCategoryName.value.trim()
  if (!trimmed) {
    categoryModalError.value = '請輸入新房間的分類名稱。'
    return
  }

  const baseCategories = ['策略', '陣營', '派對', '合作', '推理']
  const existingRoomNames = [
    ...baseCategories,
    ...customCategories.value,
    ...customRooms.value.map(r => (typeof r === 'string' ? r : r.name)).filter(Boolean)
  ].filter(name => !deletedCategories.value.includes(name))

  if (existingRoomNames.includes(trimmed)) {
    categoryModalError.value = '此房間分類已存在。'
    return
  }

  const result = islandRef.value?.createRoomInRandomBlankSlot(trimmed)
  if (result && !result.ok) {
    categoryModalError.value = result.message || '無法建立新房間。'
    return
  }

  deletedCategories.value = deletedCategories.value.filter(c => c !== trimmed)
  saveDeletedCategoriesToStorage()

  if (!customCategories.value.includes(trimmed)) {
    customCategories.value.push(trimmed)
    saveCategoriesToStorage()
  }
  if (!customRooms.value.some(r => (typeof r === 'string' ? r : r.name) === trimmed)) {
    customRooms.value.push({ name: trimmed })
    saveRoomsToStorage()
  }

  isCategoryModalOpen.value = false
  newCategoryName.value = ''
  categoryModalError.value = ''
}

const openAddGameModal = () => {
  editingGame.value = null
  isGameFormModalOpen.value = true
}

const openEditGameModal = (game) => {
  isDetailModalOpen.value = false
  editingGame.value = game
  isGameFormModalOpen.value = true
}

const getNextGameNumber = () => {
  const maxNum = games.value.reduce((max, g) => {
    const matchCode = String(g.codeNo || '').match(/\d+/)
    const matchName = String(g.name || '').match(/^#?(\d+)/)
    const n1 = matchCode ? parseInt(matchCode[0], 10) : 0
    const n2 = matchName ? parseInt(matchName[1], 10) : 0
    return Math.max(max, n1, n2, Number(g.id) < 1000 ? Number(g.id) : 0)
  }, 0)
  return String(maxNum + 1).padStart(2, '0')
}

const handleSaveGame = (gameData) => {
  if (editingGame.value) {
    const idx = games.value.findIndex(g => g.id === editingGame.value.id)
    if (idx !== -1) {
      games.value[idx] = {
        ...games.value[idx],
        ...gameData,
        imageUrl: gameData.imageUrl || games.value[idx].imageUrl || ''
      }
    }
  } else {
    const nextCode = getNextGameNumber()
    const cleanName = gameData.name.replace(/^#\d+\s*/, '').trim()
    const newGame = {
      id: Date.now(),
      codeNo: nextCode,
      name: `#${nextCode} ${cleanName}`,
      status: 'available',
      ...gameData
    }
    newGame.name = `#${nextCode} ${cleanName}`
    games.value.push(newGame)
  }
  saveGamesToStorage()
  isGameFormModalOpen.value = false
}

const handleDeleteGame = (gameId) => {
  if (confirm('確定要從資料庫中刪除這款桌遊嗎？')) {
    isDetailModalOpen.value = false
    games.value = games.value.filter(g => g.id !== gameId)
    reservations.value = reservations.value.filter(r => r.gameId !== gameId)
    if (
      selectedCategory.value !== '全部分類' &&
      !availableCategories.value.includes(selectedCategory.value)
    ) {
      selectedCategory.value = '全部分類'
    }
    saveGamesToStorage()
    saveReservationsToStorage()
  }
}
</script>

<template>
  <div
    class="theme-root"
    :class="activeThemeRole === 'admin' ? 'theme-admin' : 'theme-user'"
  >
    <div
      v-if="isIntroActive || !hasEnteredRole"
      class="box-intro-overlay"
      :class="{ 'intro-fade-out': introFadingOut }"
    >
      <div
        ref="introCanvasRef"
        class="box-intro-canvas-wrap"
        @pointermove="handleIntroPointerMove"
        @pointerdown="handleIntroPointerDown"
        @pointerup="handleIntroPointerUp"
      ></div>

      <div class="intro-top-hud">
        <span class="intro-badge">BOARDGAME ROOM BOX</span>
        <p class="intro-hint">
          {{ isLidOpening ? '" 蓋子開啟中，往盒內移動並組裝房間... "' : '" 請先選擇身分 "' }}
        </p>
      </div>

      <button
        v-if="userLabelPos.visible && charactersReadyToWalk && !isLidOpening"
        type="button"
        class="char-floating-tag user-tag"
        :class="{ hovered: hoveredChar === 'user', active: selectedIntroRole === 'user' }"
        :style="{ left: `${userLabelPos.x}px`, top: `${userLabelPos.y}px` }"
        @click="handleSelectCharacterRole('user')"
      >
        使用者
      </button>

      <button
        v-if="adminLabelPos.visible && charactersReadyToWalk && !isLidOpening"
        type="button"
        class="char-floating-tag admin-tag"
        :class="{ hovered: hoveredChar === 'admin', active: selectedIntroRole === 'admin' }"
        :style="{ left: `${adminLabelPos.x}px`, top: `${adminLabelPos.y}px` }"
        @click="handleSelectCharacterRole('admin')"
      >
        管理者
      </button>
    </div>

    <div v-else class="app-container">
      <header class="header">
        <div class="logo-area">
          <div class="title-status-group">
            <h1>桌遊預約與管理系統</h1>

            <div class="hud-status">
              <div class="status-top">
                <span class="status-label">館藏狀態</span>
                <span class="status-count">{{ availableCount }} / {{ games.length }} 可預約</span>
              </div>
              <div class="progress-track">
                <div
                  class="progress-fill"
                  :style="{ width: (games.length ? (availableCount / games.length) * 100 : 0) + '%' }"
                ></div>
              </div>
            </div>
          </div>
        </div>

        <div class="header-right-group">
          <nav class="nav-tabs">
            <button :class="['tab-btn', { active: activeTab === 'island' }]" @click="activeTab = 'island'">
              書櫃地圖
            </button>

            <button :class="['tab-btn', { active: activeTab === 'games' }]" @click="activeTab = 'games'">
              桌遊清單
            </button>

            <button
              v-if="currentRole === 'admin'"
              :class="['tab-btn', { active: activeTab === 'reservations' }]"
              @click="activeTab = 'reservations'"
            >
              預約管理
              <span class="badge" v-if="reservations.length">{{ reservations.length }}</span>
            </button>
          </nav>

          <div class="role-switcher">
            <button
              type="button"
              :class="['role-btn user-btn', { active: currentRole === 'user' }]"
              @click="handleSwitchRoleFromHeader('user')"
            >
              使用者
            </button>
            <button
              type="button"
              :class="['role-btn admin-btn', { active: currentRole === 'admin' }]"
              @click="handleSwitchRoleFromHeader('admin')"
            >
              管理者
            </button>
          </div>
        </div>
      </header>

      <main class="main-content">
        <Transition name="tab-smooth" mode="out-in">
          <section v-if="activeTab === 'island'" key="island" class="island-section">
            <BoardGameIsland3D
              ref="islandRef"
              :games="games"
              :reservations="reservations"
              :custom-rooms="customRooms"
              :selected-category="selectedCategory"
              :current-role="currentRole"
              @select-category="cat => { selectedCategory = cat; if (cat === 'reservations' && currentRole === 'admin') activeTab = 'reservations'; }"
              @open-detail="openDetailModal"
              @open-reservations="() => { if (currentRole === 'admin') activeTab = 'reservations' }"
              @reset-overview="resetOverview"
              @reserve-game="openReserveModal"
              @edit-game="openEditGameModal"
              @delete-game="handleDeleteGame"
              @room-created="handleRoomCreatedFrom3D"
              @open-add-room="openAddRoomModal"
              @open-delete-room="cat => openDeleteRoomModal(cat)"
            />
          </section>

          <section v-else-if="activeTab === 'games'" key="games">
            <div class="filter-and-add-bar">
              <GameFilterBar
                v-model:category="selectedCategory"
                v-model:search="searchQuery"
                :categories="availableCategories"
                @update:category="handleFilterChange"
                @update:search="handleFilterChange"
              />
              <div v-if="currentRole === 'admin'" class="admin-toolbar-actions">
                <button class="add-game-btn" @click="openAddGameModal">
                  新增桌遊
                </button>
              </div>
            </div>

            <Transition name="category-fade" mode="out-in">
              <div :key="`${selectedCategory}-${currentPage}`">
                <div class="games-grid" v-if="paginatedGames.length > 0">
                  <GameCard
                    v-for="game in paginatedGames"
                    :key="game.id"
                    :game="game"
                    :current-role="currentRole"
                    @open-detail="openDetailModal"
                    @reserve="openReserveModal"
                    @edit="openEditGameModal"
                    @delete="handleDeleteGame"
                  />
                </div>
                <div v-else class="empty-list">未在當前書櫃地圖搜尋到符合條件的桌遊項目。</div>
              </div>
            </Transition>

            <div class="pagination" v-if="totalPages > 1">
              <button :disabled="currentPage === 1" @click="currentPage--">上一頁</button>
              <span>第 {{ currentPage }} 頁 / 共 {{ totalPages }} 頁</span>
              <button :disabled="currentPage === totalPages" @click="currentPage++">下一頁</button>
            </div>
          </section>

          <section v-else-if="activeTab === 'reservations' && currentRole === 'admin'" key="reservations">
            <ReservationList
              :reservations="reservations"
              :current-role="currentRole"
              @cancel="handleCancelReservation"
            />
          </section>
        </Transition>
      </main>

      <!-- 新增房間彈窗 -->
      <div v-if="isCategoryModalOpen" class="modal-overlay" @click.self="isCategoryModalOpen = false">
        <div class="category-modal-card">
          <div class="category-modal-header">
            <h3>新增房間</h3>
            <button
              type="button"
              class="close-btn"
              aria-label="關閉"
              @click="isCategoryModalOpen = false"
            >
              ×
            </button>
          </div>
          <form class="category-modal-form" @submit.prevent="handleConfirmAddRoom">
            <div class="form-field">
              <input
                id="new-shelf-category"
                v-model="newCategoryName"
                type="text"
                placeholder="例如：親子、卡牌、冒險"
                required
              />
            </div>
            <p v-if="categoryModalError" class="login-error">{{ categoryModalError }}</p>
            <div class="category-modal-actions">
              <button type="button" class="room-modal-cancel-btn" @click="isCategoryModalOpen = false">取消</button>
              <button type="submit" class="room-modal-submit-btn">建立房間</button>
            </div>
          </form>
        </div>
      </div>

      <!-- 刪除房間（分類）彈窗 -->
      <div v-if="isDeleteRoomModalOpen" class="modal-overlay" @click.self="isDeleteRoomModalOpen = false">
        <div class="category-modal-card">
          <div class="category-modal-header">
            <h3>刪除房間（分類）</h3>
            <button
              type="button"
              class="close-btn"
              aria-label="關閉"
              @click="isDeleteRoomModalOpen = false"
            >
              ×
            </button>
          </div>
          <form class="category-modal-form" @submit.prevent="handleConfirmDeleteRoom">
            <div class="form-field">
              <label for="delete-room-select">選擇要刪除的房間分類</label>
              <select id="delete-room-select" v-model="roomToDelete">
                <option v-for="cat in availableCategories" :key="cat" :value="cat">
                  {{ cat }}（{{ games.filter(g => g.category === cat).length }} 款桌遊）
                </option>
              </select>
            </div>

            <div class="form-field" v-if="affectedGamesCountInRoom > 0">
              <label>該房間現有 {{ affectedGamesCountInRoom }} 款桌遊的處理方式</label>
              <label class="radio-option">
                <input
                  type="radio"
                  value="move"
                  v-model="deleteRoomGamesMode"
                  :disabled="remainingRoomsForDelete.length === 0"
                />
                轉移至其他房間
              </label>
              <select
                v-if="deleteRoomGamesMode === 'move' && remainingRoomsForDelete.length > 0"
                v-model="fallbackRoomName"
              >
                <option v-for="cat in remainingRoomsForDelete" :key="cat" :value="cat">
                  {{ cat }}
                </option>
              </select>
              <label class="radio-option">
                <input type="radio" value="delete" v-model="deleteRoomGamesMode" />
                一併移除該房間的桌遊與預約紀錄
              </label>
            </div>

            <p v-if="deleteRoomError" class="login-error">{{ deleteRoomError }}</p>
            <div class="category-modal-actions">
              <button type="button" class="room-modal-cancel-btn" @click="isDeleteRoomModalOpen = false">取消</button>
              <button type="submit" class="room-modal-submit-btn">確認刪除</button>
            </div>
          </form>
        </div>
      </div>

      <GameDetailModal
        :show="isDetailModalOpen"
        :game="selectedGame"
        :current-role="currentRole"
        @close="isDetailModalOpen = false"
        @reserve="openReserveModal"
        @edit="openEditGameModal"
        @delete="handleDeleteGame"
      />
      <ReserveModal
        :show="isReserveModalOpen"
        :game="selectedGame"
        @close="isReserveModalOpen = false"
        @submit="handleConfirmReservation"
      />
      <GameFormModal
        :show="isGameFormModalOpen"
        :game="editingGame"
        :categories="availableCategories"
        @close="isGameFormModalOpen = false"
        @submit="handleSaveGame"
      />
    </div>

    <div v-if="showAdminAuthModal && !isLidOpening" class="admin-auth-backdrop" @click.self="cancelAdminIntroAuth">
      <div class="admin-auth-card">
        <div class="admin-auth-header">
          <h2>管理者身分驗證</h2>
          <button type="button" class="auth-close-btn" aria-label="關閉" @click="cancelAdminIntroAuth">×</button>
        </div>
        <p class="admin-auth-desc"> </p>

        <form class="admin-login-form" @submit.prevent="handleAdminLogin">
          <div class="form-field">
            <label for="intro-admin-account">帳號</label>
            <input
              id="intro-admin-account"
              v-model="loginAccount"
              type="text"
              placeholder="請輸入管理者帳號"
              autocomplete="username"
              required
            />
          </div>

          <div class="form-field">
            <label for="intro-admin-password">密碼</label>
            <input
              id="intro-admin-password"
              v-model="loginPassword"
              type="password"
              placeholder="請輸入管理者密碼"
              autocomplete="current-password"
              required
            />
          </div>

          <p v-if="loginError" class="login-error">{{ loginError }}</p>

          <div class="admin-auth-actions">
            <button type="button" class="auth-cancel-btn" @click="cancelAdminIntroAuth">返回</button>
            <button type="submit" class="login-submit-btn">確認</button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<style>
.theme-user {
  --c-bg-base: #ffffff;
  --c-bg-elevated: #f8fafc;
  --c-surface: rgba(15, 23, 42, 0.45);
  --c-surface-soft: rgba(15, 23, 42, 0.38);
  --c-modal-bg: rgba(15, 23, 42, 0.48);
  --c-accent: #334155;
  --c-accent-soft: rgba(51, 65, 85, 0.12);
  --c-light: #e2e8f0;
  --c-text-on-dark: #0f172a;
  --c-text-muted: #1269e4;
  --c-border: rgba(15, 23, 42, 0.16);
}

.theme-admin {
  --c-bg-base: #ffffff;
  --c-bg-elevated: #f8fafc;
  --c-surface: rgba(15, 23, 42, 0.45);
  --c-surface-soft: rgba(15, 23, 42, 0.38);
  --c-modal-bg: rgba(15, 23, 42, 0.48);
  --c-accent: #be123c;
  --c-accent-soft: rgba(190, 18, 60, 0.12);
  --c-light: #be123c;
  --c-text-on-dark: #0f172a;
  --c-text-muted: #475569;
  --c-border: rgba(15, 23, 42, 0.16);
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Inter', 'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif;
  background-color: #ffffff;
  color: #0f172a;
  min-height: 100vh;
  -webkit-font-smoothing: antialiased;
  scrollbar-width: thin;
  scrollbar-color: rgba(15, 23, 42, 0.35) transparent;
}

body::-webkit-scrollbar,
*::-webkit-scrollbar {
  width: 7px;
  height: 7px;
  background: transparent;
}

body::-webkit-scrollbar-track,
*::-webkit-scrollbar-track {
  background: transparent !important;
}

body::-webkit-scrollbar-thumb,
*::-webkit-scrollbar-thumb {
  background: rgba(15, 23, 42, 0.32);
  border-radius: 999px;
}

body::-webkit-scrollbar-thumb:hover,
*::-webkit-scrollbar-thumb:hover {
  background: rgba(15, 23, 42, 0.52);
}

.theme-root {
  min-height: 100vh;
  background: var(--c-bg-base);
  color: var(--c-text-on-dark);
  transition: color 0.2s ease;
}

.box-intro-overlay {
  position: fixed;
  inset: 0;
  z-index: 100;
  background: #f1f5f9;
  overflow: hidden;
  transition: opacity 0.45s ease;
}

.box-intro-overlay.intro-fade-out {
  opacity: 0;
  pointer-events: none;
}

.box-intro-canvas-wrap {
  width: 100%;
  height: 100%;
}

.intro-top-hud {
  position: fixed;
  top: 24px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 102;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  pointer-events: none;
  text-align: center;
}

.intro-badge {
  font-family: monospace;
  font-size: 0.72rem;
  letter-spacing: 2.2px;
  color: #f8fafc;
  background: rgba(15, 23, 42, 0.72);
  backdrop-filter: blur(6px);
  padding: 4px 12px;
  border-radius: 999px;
}

.intro-hint {
  margin: 0;
  font-size: 0.94rem;
  font-weight: 700;
  color: #ffffff;
  background: rgba(15, 23, 42, 0.68);
  backdrop-filter: blur(8px);
  padding: 6px 16px;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0);
  box-shadow: 0 8px 20px rgba(15, 23, 42, 0.18);
}

.char-floating-tag {
  position: fixed;
  transform: translate(-50%, -100%);
  z-index: 103;
  padding: 7px 16px;
  border-radius: 999px;
  font-size: 0.92rem;
  font-weight: 800;
  letter-spacing: 1px;
  cursor: pointer;
  color: #ffffff;
  background: rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(2px);
  border: 1px solid rgba(255, 255, 255, 0.24);
  box-shadow: 0 8px 22px rgba(15, 23, 42, 0.25);
  transition: transform 0.16s ease, background 0.16s ease, border-color 0.16s ease, box-shadow 0.16s ease;
  white-space: nowrap;
}

.char-floating-tag.user-tag:hover,
.char-floating-tag.user-tag.hovered,
.char-floating-tag.user-tag.active {
  background: rgba(15, 23, 42, 0.88);
  border-color: rgba(255, 255, 255, 0.55);
  transform: translate(-50%, -112%) scale(1.06);
  box-shadow: 0 12px 28px rgba(15, 23, 42, 0.35);
}

.char-floating-tag.admin-tag:hover,
.char-floating-tag.admin-tag.hovered,
.char-floating-tag.admin-tag.active {
  background: rgba(127, 29, 29, 0.84);
  border-color: rgba(254, 202, 202, 0.55);
  transform: translate(-50%, -112%) scale(1.06);
  box-shadow: 0 12px 28px rgba(127, 29, 29, 0.35);
}

.admin-auth-backdrop {
  position: fixed;
  inset: 0;
  z-index: 200;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: rgba(34, 34, 34, 0.45);
  backdrop-filter: blur(5px);
}

.admin-auth-card {
  width: 100%;
  max-width: 420px;
  max-height: 86vh;
  overflow-y: auto;
  background: rgba(30, 30, 30, 0.78) !important;
  background-color: rgba(30, 30, 30, 0.78) !important;
  backdrop-filter: blur(8px);
  color: #ffffff !important;
  border-radius: 10px;
  padding: 24px 22px;
  border: 1px solid rgba(255, 255, 255, 0.25) !important;
  box-shadow: 0 20px 44px rgba(38, 38, 38, 0.35);
  scrollbar-width: thin;
  scrollbar-color: rgba(255, 255, 255, 0.32) transparent;
}

.admin-auth-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.admin-auth-header h2 {
  margin: 0;
  font-size: 1.15rem;
  font-weight: 800;
  color: #ffffff;
}

.auth-close-btn {
  width: 30px;
  height: 30px;
  border: none !important;
  background: transparent !important;
  background-color: transparent !important;
  box-shadow: none !important;
  color: #ffffff !important;
  font-size: 1.4rem;
  line-height: 1;
  font-weight: 700;
  cursor: pointer;
  border-radius: 6px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.auth-close-btn:hover {
  background: transparent !important;
  background-color: transparent !important;
  color: #ffffff !important;
  opacity: 0.75;
}

.admin-auth-desc {
  margin: 0 0 16px;
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.88);
}

.admin-login-form {
  display: flex;
  flex-direction: column;
  gap: 14px;
  text-align: left;
}

.form-field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-field label {
  font-size: 0.82rem;
  font-weight: 700;
  color: #ffffff;
}

.radio-option {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.84rem;
  font-weight: 600;
  color: #ffffff;
  cursor: pointer;
  margin-top: 2px;
}

.radio-option input[type="radio"] {
  width: auto !important;
  margin: 0;
  cursor: pointer;
}

.admin-auth-card .form-field input {
  width: 100%;
  padding: 10px 12px;
  border-radius: 6px;
  border: 1px solid rgba(255, 255, 255, 0.65) !important;
  background: rgba(255, 255, 255, 0.14) !important;
  background-color: rgba(255, 255, 255, 0.14) !important;
  color: #ffffff !important;
  font-size: 0.9rem;
  outline: none;
}

.admin-auth-card .form-field input::placeholder {
  color: rgba(255, 255, 255, 0.72) !important;
}

.admin-auth-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 6px;
}

.admin-auth-card .auth-cancel-btn,
.admin-auth-card .auth-cancel-btn:hover,
.admin-auth-card .login-submit-btn,
.admin-auth-card .login-submit-btn:hover {
  padding: 8px 14px;
  border-radius: 6px;
  border: none !important;
  background: transparent !important;
  background-color: transparent !important;
  box-shadow: none !important;
  color: #ffffff !important;
  font-weight: 700;
  font-size: 0.9rem;
  cursor: pointer;
}

.admin-auth-card .auth-cancel-btn:hover,
.admin-auth-card .login-submit-btn:hover {
  opacity: 0.78;
}

.login-error {
  margin: 0;
  color: #fecaca;
  font-size: 0.82rem;
  font-weight: 700;
}

.app-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 20px 24px;
}

.header {
  position: relative;
  z-index: 30;
  background: rgb(15, 15, 15);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(15, 23, 42, 0.16);
  border-radius: 8px;
  padding: 16px 22px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 18px;
  box-shadow: 0 6px 20px rgba(15, 23, 42, 0.08);
  flex-wrap: wrap;
  gap: 16px;
  color: #f8fafc;
}

/* 1. 地圖區塊：圓角同導覽列（8px），且無黑色邊框 */
.island-section,
.island-section > *,
.island-section canvas {
  border-radius: 8px !important;
  border: none !important;
  outline: none !important;
}

.island-section {
  overflow: hidden;
  border-radius: 8px !important;
  border: none !important;
  box-shadow: none !important;
}

.logo-area {
  display: flex;
  align-items: center;
  gap: 14px;
}

.title-status-group {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.logo-area h1 {
  margin: 0;
  font-size: 1.28rem;
  font-weight: 700;
  color: #ffffff;
}

.hud-status {
  display: flex;
  flex-direction: column;
  gap: 5px;
  width: 230px;
  margin-top: 2px;
}

.status-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: monospace;
  font-size: 0.72rem;
}

.status-label {
  color: #e2e8f0;
  font-weight: 600;
}

.status-count {
  color: #ffffff;
  font-weight: 700;
}

.progress-track {
  width: 100%;
  height: 5px;
  border-radius: 3px;
  background: rgba(255, 255, 255, 0.2);
  overflow: hidden;
}

.theme-user .progress-fill {
  height: 100%;
  background: #e2e8f0;
  transition: width 0.35s ease;
}

.theme-admin .progress-fill {
  height: 100%;
  background: #fb7185;
  transition: width 0.35s ease;
}

.header-right-group {
  display: flex;
  align-items: center;
  gap: 14px;
  flex-wrap: wrap;
}

.nav-tabs {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}

.tab-btn {
  position: relative;
  display: flex;
  align-items: center;
  gap: 6px;
  background: transparent;
  border: none;
  outline: none;
  color: #e2e8f0;
  padding: 8px 14px 10px;
  border-radius: 0;
  font-size: 0.86rem;
  font-weight: 600;
  cursor: pointer;
  transition: color 0.24s cubic-bezier(0.22, 1, 0.36, 1), transform 0.24s cubic-bezier(0.22, 1, 0.36, 1);
}

.tab-btn:hover {
  color: #ffffff;
  transform: translateY(-1px);
}

.tab-btn::after {
  content: '';
  position: absolute;
  left: 10px;
  right: 10px;
  bottom: 2px;
  height: 2px;
  border-radius: 2px;
  transform: scaleX(0);
  transform-origin: center;
  transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
}

.tab-btn.active {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #ffffff !important;
}

.theme-user .tab-btn::after {
  background: #e2e8f0;
}

.theme-admin .tab-btn::after {
  background: #fb7185;
}

.tab-btn.active::after {
  transform: scaleX(1);
}

.theme-user .badge {
  background: #e2e8f0;
  color: #0f172a;
  padding: 1px 7px;
  border-radius: 4px;
  font-size: 0.72rem;
  font-weight: 700;
}

.theme-admin .badge {
  background: #be123c;
  color: #ffffff;
  padding: 1px 7px;
  border-radius: 4px;
  font-size: 0.72rem;
  font-weight: 700;
}

.role-switcher {
  display: flex;
  background: rgba(15, 23, 42, 0.45);
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 6px;
  padding: 3px;
  gap: 4px;
}

.role-btn {
  background: transparent;
  border: 1px solid transparent;
  color: #e2e8f0;
  padding: 6px 12px;
  font-size: 0.82rem;
  font-weight: 700;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.role-btn.user-btn.active {
  background: #e2e8f0;
  color: #0f172a;
}

.role-btn.admin-btn.active {
  background: #be123c;
  color: #ffffff;
}

.tab-smooth-enter-active,
.tab-smooth-leave-active {
  transition: opacity 0.26s cubic-bezier(0.22, 1, 0.36, 1),
    transform 0.26s cubic-bezier(0.22, 1, 0.36, 1);
}

.tab-smooth-enter-from {
  opacity: 0;
  transform: translateY(8px);
}

.tab-smooth-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}

.category-fade-enter-active,
.category-fade-leave-active {
  transition: opacity 0.24s cubic-bezier(0.22, 1, 0.36, 1),
    transform 0.24s cubic-bezier(0.22, 1, 0.36, 1);
}

.category-fade-enter-from {
  opacity: 0;
  transform: translateY(6px);
}

.category-fade-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}

.filter-and-add-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  gap: 16px;
  width: 100%;
}

.filter-and-add-bar > *:first-child {
  flex: 1;
}

.admin-toolbar-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}

.add-game-btn {
  background: rgba(190, 18, 60, 0.72);
  color: #ffffff;
  border: 1px solid #be123c;
  padding: 9px 16px;
  font-size: 0.84rem;
  font-weight: 700;
  border-radius: 6px;
  cursor: pointer;
  white-space: nowrap;
  flex-shrink: 0;
  transition: all 0.2s ease;
}

.add-game-btn:hover {
  background: #be123c;
  color: #ffffff;
}

.games-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(310px, 1fr));
  gap: 18px;
}

.empty-list {
  text-align: center;
  padding: 64px 24px;
  color: #0f172a;
  font-size: 0.92rem;
  background: #ffffff;
  border-radius: 8px;
  border: 1px dashed rgba(15, 23, 42, 0.24);
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
  margin-top: 28px;
}

.pagination button {
  background: #ffffff;
  border: 1px solid rgba(15, 23, 42, 0.18);
  color: #0f172a;
  padding: 8px 14px;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.pagination button:hover:not(:disabled) {
  background: #f1f5f9;
}

.pagination button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.pagination span {
  font-size: 0.84rem;
  color: #334155;
  font-weight: 600;
}

.modal-overlay {
  position: fixed;
  inset: 0;
  z-index: 80;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: rgba(15, 23, 42, 0.28);
  backdrop-filter: blur(4px);
}

.category-modal-card {
  width: 100%;
  max-width: 400px;
  max-height: 86vh;
  overflow-y: auto;
  padding: 20px 22px;
  border: 1px solid rgba(15, 23, 42, 0.16);
  border-radius: 8px;
  background: rgba(15, 23, 42, 0.72);
  box-shadow: 0 16px 36px rgba(15, 23, 42, 0.22);
  scrollbar-width: thin;
  scrollbar-color: rgba(255, 255, 255, 0.32) transparent;
}

.category-modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 14px;
}

.category-modal-header h3 {
  margin: 0;
  font-size: 1.08rem;
  font-weight: 700;
  color: #ffffff !important;
}

.category-modal-card .form-field label {
  color: #ffffff !important;
}

.category-modal-card .form-field input,
.category-modal-card .form-field select {
  height: 44px;
  padding: 10px 12px;
  background: rgba(15, 23, 42, 0.55) !important;
  background-color: rgba(15, 23, 42, 0.55) !important;
  color: #ffffff !important;
  border-color: rgba(255, 255, 255, 0.28) !important;
}

.category-modal-card .form-field input::placeholder {
  color: rgba(255, 255, 255, 0.65) !important;
}

.category-modal-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.category-modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 4px;
}

.room-modal-cancel-btn,
.room-modal-submit-btn {
  padding: 7px 14px;
  border-radius: 6px;
  font-size: 0.85rem;
  font-weight: 700;
  cursor: pointer;
}

.theme-root .modal-content,
.theme-root .modal-card,
.theme-root .modal-box,
.theme-root .modal-dialog,
.theme-root .form-modal,
.theme-root .category-modal-card,
.theme-root [class*="detail-modal"],
.theme-root [class*="modal-body"],
.theme-root [class*="modal-panel"],
.theme-root [class*="form-container"] {
  background: rgba(33, 33, 33, 0.72) !important;
  background-color: rgba(27, 27, 27, 0.72) !important;
  backdrop-filter: blur(6px);
  color: #ffffff !important;
  border-color: rgba(255, 255, 255, 0.18) !important;
  border-radius: 8px !important;
}

.theme-root .modal-overlay,
.theme-root .modal-backdrop,
.theme-root .form-modal-overlay,
.theme-root [class*="modal-backdrop"],
.theme-root [class*="modal-mask"] {
  background: rgba(37, 37, 37, 0.35) !important;
  backdrop-filter: blur(4px);
}

.theme-root .admin-auth-card {
  background: rgba(30, 30, 30, 0.78) !important;
  background-color: rgba(30, 30, 30, 0.78) !important;
  color: #ffffff !important;
  border-color: rgba(255, 255, 255, 0.25) !important;
}

.theme-root .admin-auth-card input {
  background: rgba(255, 255, 255, 0.14) !important;
  background-color: rgba(255, 255, 255, 0.14) !important;
  color: #ffffff !important;
  border-color: rgba(255, 255, 255, 0.65) !important;
}

.theme-root .admin-auth-card button,
.theme-root .admin-auth-card button:hover {
  background: transparent !important;
  background-color: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #ffffff !important;
}

.theme-root input,
.theme-root select,
.theme-root textarea,
.theme-root input[type="file"],
.theme-root [class*="upload"],
.theme-root [class*="file-input"],
.theme-root [class*="dropzone"] {
  background-color: rgba(255, 255, 255, 0.78) !important;
  color: #0f172a !important;
  border-color: rgba(15, 23, 42, 0.2) !important;
  border-radius: 6px !important;
}

.theme-root input[type="file"]::file-selector-button,
.theme-root input[type="file"]::-webkit-file-upload-button {
  background-color: rgba(253, 253, 253, 0.88) !important;
  color: #1f1f1f !important;
  border: 1px solid rgba(15, 23, 42, 0.2) !important;
  border-radius: 5px !important;
  padding: 5px 10px !important;
  margin-right: 10px !important;
  cursor: pointer;
}

.theme-root input::placeholder,
.theme-root textarea::placeholder {
  color: #666666 !important;
}

.theme-root input:focus,
.theme-root select:focus,
.theme-root textarea:focus {
  border-color: #303030 !important;
  outline: none;
}

.theme-admin input:focus,
.theme-admin select:focus,
.theme-admin textarea:focus {
  border-color: #be123c !important;
}

.theme-root [class*="modal"] .close-btn,
.theme-root [class*="modal"] [class*="close"] {
  position: relative;
  font-size: 0 !important;
  color: transparent !important;
  width: 28px;
  height: 28px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  cursor: pointer;
}

.theme-root [class*="modal"] .close-btn::before,
.theme-root [class*="modal"] [class*="close"]::before {
  content: '×';
  font-size: 1.25rem;
  line-height: 1;
  color: #2a2a2a;
  font-weight: 700;
}

.theme-root [class*="modal"] .close-btn:hover::before,
.theme-root [class*="modal"] [class*="close"]:hover::before {
  color: #be123c;
}

.theme-root .game-form-modal,
.theme-root .game-form-modal h3,
.theme-root .game-form-modal label {
  color: #ffffff !important;
}

.theme-root .game-form-modal input,
.theme-root .game-form-modal select,
.theme-root .game-form-modal textarea,
.theme-root .game-form-modal input[type="file"] {
  background: rgba(38, 38, 38, 0.65) !important;
  background-color: rgba(42, 42, 42, 0.65) !important;
  color: #ffffff !important;
  border: 1px solid rgba(255, 255, 255, 0.35) !important;
}

.theme-root .game-form-modal input::placeholder,
.theme-root .game-form-modal textarea::placeholder {
  color: rgba(255, 255, 255, 0.68) !important;
}

.theme-root .game-form-modal .close-btn::before,
.theme-root .game-form-modal [class*="close"]::before {
  color: #ffffff !important;
}

.theme-root .modal-content button:not([class*="reserve"]):not(.close-btn):not([class*="close"]),
.theme-root .modal-card button:not([class*="reserve"]):not(.close-btn):not([class*="close"]),
.theme-root .modal-box button:not([class*="reserve"]):not(.close-btn):not([class*="close"]),
.theme-root .modal-dialog button:not([class*="reserve"]):not(.close-btn):not([class*="close"]),
.theme-root .form-modal button:not([class*="reserve"]):not(.close-btn):not([class*="close"]),
.theme-root .game-form-modal button:not([class*="reserve"]):not(.close-btn):not([class*="close"]),
.theme-root .category-modal-card button:not(.close-btn),
.theme-root [class*="modal"] form button:not(.close-btn):not([class*="close"]),
.theme-root [class*="modal"] [class*="cancel"],
.theme-root [class*="modal"] [class*="submit"] {
  background: rgba(255, 255, 255, 0) !important;
  border: 1px solid rgba(37, 37, 37, 0) !important;
  box-shadow: none !important;
  color: #ffffff !important;
  padding: 7px 14px;
  border-radius: 6px !important;
  font-weight: 700;
  cursor: pointer;
  transition: color 0.18s ease, background 0.18s ease;
}

.theme-root .modal-content button:not([class*="reserve"]):not(.close-btn):not([class*="close"]):hover,
.theme-root .modal-card button:not([class*="reserve"]):not(.close-btn):not([class*="close"]):hover,
.theme-root .modal-box button:not([class*="reserve"]):not(.close-btn):not([class*="close"]):hover,
.theme-root .modal-dialog button:not([class*="reserve"]):not(.close-btn):not([class*="close"]):hover,
.theme-root .form-modal button:not([class*="reserve"]):not(.close-btn):not([class*="close"]):hover,
.theme-root .game-form-modal button:not([class*="reserve"]):not(.close-btn):not([class*="close"]):hover,
.theme-root .category-modal-card button:not(.close-btn):hover,
.theme-root [class*="modal"] form button:not(.close-btn):not([class*="close"]):hover,
.theme-root [class*="modal"] [class*="cancel"]:hover,
.theme-root [class*="modal"] [class*="submit"]:hover {
  background: #ffffff00 !important;
  border-color: rgba(29, 29, 29, 0) !important;
  color: #e2e8f0 !important;
}

.theme-admin .modal-content button[type="submit"],
.theme-admin .modal-card button[type="submit"],
.theme-admin .modal-box button[type="submit"],
.theme-admin .form-modal button[type="submit"],
.theme-admin .game-form-modal button[type="submit"],
.theme-admin .category-modal-card button[type="submit"],
.theme-admin [class*="modal"] form button[type="submit"] {
  background: #be123c !important;
  border-color: #be123c !important;
  color: #ffffff !important;
  font-weight: 700 !important;
}

.theme-root.theme-user .category-modal-card .room-modal-cancel-btn,
.theme-root.theme-user .category-modal-card .room-modal-submit-btn,
.theme-root.theme-user .category-modal-card .room-modal-cancel-btn:hover,
.theme-root.theme-user .category-modal-card .room-modal-submit-btn:hover,
.theme-root.theme-admin .category-modal-card .room-modal-cancel-btn,
.theme-root.theme-admin .category-modal-card .room-modal-submit-btn,
.theme-root.theme-admin .category-modal-card .room-modal-cancel-btn:hover,
.theme-root.theme-admin .category-modal-card .room-modal-submit-btn:hover {
  background: none !important;
  background-color: transparent !important;
  box-shadow: none !important;
  border-color: rgba(255, 255, 255, 0.35) !important;
  color: #ffffff !important;
  font-weight: 700 !important;
}
</style>
