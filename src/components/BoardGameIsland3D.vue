<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { RoundedBoxGeometry } from 'three/examples/jsm/geometries/RoundedBoxGeometry.js'

const props = defineProps({
  games: { type: Array, required: true },
  reservations: { type: Array, default: () => [] },
  selectedCategory: { type: String, default: '全部分類' },
  currentRole: { type: String, default: 'user' },
  customRooms: { type: Array, default: () => [] }
})

const emit = defineEmits([
  'select-category',
  'open-detail',
  'open-reservations',
  'reset-overview',
  'reserve-game',
  'edit-game',
  'delete-game',
  'room-created',
  'open-add-room',
  'open-delete-room'
])

const containerRef = ref(null)
const viewMode = ref('overview') // 'overview' | 'walk' | 'showcase'
const activeRoomId = ref('')
const menuOpen = ref(false)
const showcaseGame = ref(null)

let scene, camera, renderer, controls, animationId
let raycaster, mouse

const floorplanGroup = new THREE.Group()
const roomGroups = {}
const gameBoxMeshes = []
const roamingCharacters = []
const staticObstacles = []
const animatedProps = []
const outerTrains = []
const outerTrainTrackGroup = new THREE.Group()

let showcaseMeshGroup = null
let showcaseSourceItem = null
let showcaseTargetPos = new THREE.Vector3()
let showcaseReturnPos = null
let isReturningShowcase = false
let isDraggingShowcase = false
let prevPointer = { x: 0, y: 0 }
let pointerDownPos = { x: 0, y: 0 }
let modeBeforeShowcase = 'overview'

let draggedCharacter = null
let dragPlane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0)
let dragOffset = new THREE.Vector3()

let buildAnimActive = false
let buildAnimProgress = 1

const textureLoader = new THREE.TextureLoader()
const loadedTextures = new Map()
const dominantColorCache = new Map()

const COLS = 4
const ROWS = 3
const ROOM_W = 4.6
const ROOM_D = 4.2
const CORRIDOR_W = 2.4

const WALL_HEIGHT = 1.38

const OUTER_WALL_THICK = 0.22
const OUTER_CORNER_RADIUS = 1.25
const INNER_WALL_THICK = 0.12
const DOOR_WIDTH = 1.1
const DOOR_HEIGHT = 1.12

const SERVICE_ROOM_ID = '服務台'
const SERVICE_RED_HEX = 0xef4444

const SPECTRUM_ACCENTS = [
  0xf97316,
  0xeab308,
  0x22c55e,
  0x3b82f6,
  0x4f46e5,
  0xa855f7
]

const assignedRoomAccents = new Map()
const slotAssignmentByName = new Map()

const isGameReserved = game => {
  if (!game) return false
  if (game.status === 'reserved') return true
  return (props.reservations || []).some(r => r.gameId === game.id)
}

const shuffleArray = arr => {
  const copy = [...arr]
  for (let i = copy.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[copy[i], copy[j]] = [copy[j], copy[i]]
  }
  return copy
}

const isRedColor = hex => {
  const r = (hex >> 16) & 0xff
  const g = (hex >> 8) & 0xff
  const b = hex & 0xff
  return r > 185 && g < 115 && b < 115
}

const getRoomAccentColor = (roomKey, isService, poolCursor, preferredColor = null) => {
  if (isService) return SERVICE_RED_HEX
  if (assignedRoomAccents.has(roomKey)) {
    const existing = assignedRoomAccents.get(roomKey)
    if (!isRedColor(existing)) return existing
  }
  if (preferredColor && SPECTRUM_ACCENTS.includes(preferredColor)) {
    assignedRoomAccents.set(roomKey, preferredColor)
    return preferredColor
  }
  const color = SPECTRUM_ACCENTS[poolCursor % SPECTRUM_ACCENTS.length]
  assignedRoomAccents.set(roomKey, color)
  return color
}

const hashString = str => {
  let h = 2166136261
  for (let i = 0; i < str.length; i++) {
    h ^= str.charCodeAt(i)
    h = Math.imul(h, 16777619)
  }
  return h >>> 0
}

const getYawFacingRoomCenter = (localX, localZ) => {
  return Math.atan2(-localX, -localZ)
}

const buildTwelveRoomSlots = () => {
  const slots = []
  const leftCol1X = -(CORRIDOR_W / 2 + ROOM_W * 1.5)
  const leftCol2X = -(CORRIDOR_W / 2 + ROOM_W * 0.5)
  const rightCol1X = CORRIDOR_W / 2 + ROOM_W * 0.5
  const rightCol2X = CORRIDOR_W / 2 + ROOM_W * 1.5
  const colXs = [leftCol1X, leftCol2X, rightCol1X, rightCol2X]

  for (let r = 0; r < ROWS; r++) {
    const z = (r - (ROWS - 1) / 2) * ROOM_D
    for (let c = 0; c < COLS; c++) {
      const idx = r * COLS + c
      const x = colXs[c]
      const isCorner = (r === 0 || r === ROWS - 1) && (c === 0 || c === COLS - 1)

      let openLeftDoor = false
      let openRightDoor = false
      if (c === 0) {
        openRightDoor = true
      } else if (c === 1) {
        openLeftDoor = true
        openRightDoor = true
      } else if (c === 2) {
        openLeftDoor = true
        openRightDoor = true
      } else if (c === 3) {
        openLeftDoor = true
      }

      slots.push({
        slotIndex: idx,
        row: r,
        col: c,
        x,
        z,
        isCorner,
        openLeftDoor,
        openRightDoor
      })
    }
  }
  return slots
}

const roomSlots = buildTwelveRoomSlots()

const roomConfigs = computed(() => {
  const baseCategories = ['策略', '陣營', '派對', '合作', '推理']
  const gameCategories = (props.games || []).map(g => g.category).filter(Boolean)
  const customRoomNames = (props.customRooms || []).map(r => (typeof r === 'string' ? r : r.name)).filter(Boolean)
  const uniqueCategories = [...new Set([...baseCategories, ...customRoomNames, ...gameCategories])].filter(
    id => id !== SERVICE_ROOM_ID
  )

  const orderedTopics = [
    { id: SERVICE_ROOM_ID, name: '服務台', isService: true, isBlank: false, slotIndex: 0 },
    ...uniqueCategories.map((cat, idx) => {
      const customObj = (props.customRooms || []).find(r => (typeof r === 'string' ? r : r.name) === cat)
      return {
        id: cat,
        name: cat,
        isService: false,
        isBlank: false,
        preferredSlot: typeof customObj === 'object' ? customObj.slotIndex : undefined,
        preferredColor: typeof customObj === 'object' ? customObj.accent : undefined,
        orderIdx: idx
      }
    })
  ]

  const assignedBySlot = new Map()
  const usedSlotIndices = new Set()

  assignedBySlot.set(0, orderedTopics[0])
  usedSlotIndices.add(0)

  const unassignedTopics = []
  for (let i = 1; i < orderedTopics.length; i++) {
    const topic = orderedTopics[i]
    const savedSlot =
      typeof topic.preferredSlot === 'number'
        ? topic.preferredSlot
        : slotAssignmentByName.get(topic.id)

    if (
      typeof savedSlot === 'number' &&
      savedSlot >= 0 &&
      savedSlot < roomSlots.length &&
      !usedSlotIndices.has(savedSlot)
    ) {
      assignedBySlot.set(savedSlot, topic)
      usedSlotIndices.add(savedSlot)
      slotAssignmentByName.set(topic.id, savedSlot)
    } else {
      unassignedTopics.push(topic)
    }
  }

  for (const topic of unassignedTopics) {
    for (let s = 0; s < roomSlots.length; s++) {
      if (!usedSlotIndices.has(s)) {
        assignedBySlot.set(s, topic)
        usedSlotIndices.add(s)
        slotAssignmentByName.set(topic.id, s)
        break
      }
    }
  }

  const shuffledPool = shuffleArray(SPECTRUM_ACCENTS)
  let colorIdx = 0

  return roomSlots.map((slot, i) => {
    const topic = assignedBySlot.get(i)
    if (!topic) {
      return {
        ...slot,
        id: `__blank_${i + 1}`,
        name: '',
        code: String(i + 1).padStart(2, '0'),
        isService: false,
        isBlank: true,
        accent: 0xcbd5e1,
        pos: new THREE.Vector3(slot.x, 0, slot.z),
        width: ROOM_W,
        depth: ROOM_D
      }
    }

    const accent = getRoomAccentColor(topic.id, topic.isService, colorIdx, topic.preferredColor)
    if (!topic.isService) colorIdx++
    if (colorIdx > 0 && colorIdx % shuffledPool.length === 0) {
      shuffledPool.splice(0, shuffledPool.length, ...shuffleArray(SPECTRUM_ACCENTS))
    }

    return {
      ...slot,
      id: topic.id,
      name: topic.name,
      code: String(i + 1).padStart(2, '0'),
      isService: topic.isService,
      isBlank: false,
      accent,
      pos: new THREE.Vector3(slot.x, 0, slot.z),
      width: ROOM_W,
      depth: ROOM_D
    }
  })
})

const selectableRooms = computed(() => roomConfigs.value.filter(r => !r.isBlank))

const computeFloorplanBounds = () => {
  const totalWidth = ROOM_W * COLS + CORRIDOR_W + OUTER_WALL_THICK * 2
  const totalDepth = ROOM_D * ROWS + OUTER_WALL_THICK * 2
  const center = new THREE.Vector3(0, 0.5, 0)
  const radius = Math.max(totalWidth, totalDepth) * 0.62
  return { center, radius }
}

let targetCamPos = new THREE.Vector3(18.5, 17.5, 20.5)
let targetLookAt = new THREE.Vector3(0, 0.5, 0)
let isTransitioning = false

const pressedKeys = new Set()
const WALK_SPEED = 0.045
const PLAYER_RADIUS = 0.24
const WALK_EYE_HEIGHT = 0.76
const MAX_POLAR_ANGLE = Math.PI * 0.48

const palette = {
  bg: 0x090d16,
  outerWall: 0xffffff,
  innerWall: 0xffffff,
  corridorFloor: 0x3C3C3C,
  roomFloor: 0xffffff,
  trimBlack: 0x18181b
}

const registerPropDropAnimation = (obj, delay = 0, dropHeight = 0.9) => {
  const finalPos = obj.position.clone()
  const finalScale = obj.scale.clone()
  obj.position.set(finalPos.x, finalPos.y + dropHeight, finalPos.z)
  obj.scale.set(finalScale.x * 0.35, finalScale.y * 0.35, finalScale.z * 0.35)
  obj.visible = false

  animatedProps.push({
    obj,
    finalPos,
    finalScale,
    delay: delay * 1.35,
    elapsed: 0,
    duration: 0.72
  })
}

const createBlackGradientSkyTexture = () => {
  const canvas = document.createElement('canvas')
  canvas.width = 32
  canvas.height = 512
  const ctx = canvas.getContext('2d')

  const grad = ctx.createLinearGradient(0, 0, 0, canvas.height)
  grad.addColorStop(0.0, '#030407')
  grad.addColorStop(0.45, '#0b0f19')
  grad.addColorStop(0.8, '#141b2d')
  grad.addColorStop(1.0, '#1e293b')

  ctx.fillStyle = grad
  ctx.fillRect(0, 0, canvas.width, canvas.height)

  const tex = new THREE.CanvasTexture(canvas)
  tex.colorSpace = THREE.SRGBColorSpace
  tex.needsUpdate = true
  return tex
}

const createInfiniteLargeGridPlane = () => {
  const size = 256
  const canvas = document.createElement('canvas')
  canvas.width = size
  canvas.height = size
  const g = canvas.getContext('2d')

  g.fillStyle = '#e6ebf1'
  g.fillRect(0, 0, size, size)

  g.strokeStyle = 'rgba(148, 163, 184, 0.13)'
  g.lineWidth = 1
  for (let i = 0; i <= size; i += 32) {
    g.beginPath()
    g.moveTo(i + 0.5, 0)
    g.lineTo(i + 0.5, size)
    g.stroke()

    g.beginPath()
    g.moveTo(0, i + 0.5)
    g.lineTo(size, i + 0.5)
    g.stroke()
  }

  g.strokeStyle = 'rgba(148, 163, 184, 0.2)'
  g.lineWidth = 2
  for (let i = 0; i <= size; i += 128) {
    g.beginPath()
    g.moveTo(i + 0.5, 0)
    g.lineTo(i + 0.5, size)
    g.stroke()

    g.beginPath()
    g.moveTo(0, i + 0.5)
    g.lineTo(size, i + 0.5)
    g.stroke()
  }

  const tex = new THREE.CanvasTexture(canvas)
  tex.colorSpace = THREE.SRGBColorSpace
  tex.wrapS = THREE.RepeatWrapping
  tex.wrapT = THREE.RepeatWrapping
  tex.repeat.set(90, 90)
  tex.anisotropy = 8
  tex.needsUpdate = true

  const plane = new THREE.Mesh(
    new THREE.PlaneGeometry(720, 720),
    new THREE.MeshStandardMaterial({
      map: tex,
      roughness: 0.92,
      metalness: 0.02
    })
  )
  plane.rotation.x = -Math.PI / 2
  plane.position.y = -0.17
  plane.receiveShadow = true
  return plane
}

const getOuterTrainTrackMetrics = () => {
  const halfW = (ROOM_W * COLS + CORRIDOR_W) / 2 + OUTER_WALL_THICK + 1.55
  const halfD = (ROOM_D * ROWS) / 2 + OUTER_WALL_THICK + 1.55
  const perimeter = 4 * (halfW + halfD)
  return { halfW, halfD, perimeter }
}

const sampleOuterTrainTrackAt = (s, metrics) => {
  const { halfW, halfD, perimeter } = metrics
  const wrapped = ((s % perimeter) + perimeter) % perimeter
  const wLen = halfW * 2
  const dLen = halfD * 2
  const y = -0.155

  if (wrapped < wLen) {
    const t = wrapped / wLen
    return {
      x: THREE.MathUtils.lerp(-halfW, halfW, t),
      y,
      z: -halfD,
      yaw: Math.PI / 2
    }
  }
  if (wrapped < wLen + dLen) {
    const t = (wrapped - wLen) / dLen
    return {
      x: halfW,
      y,
      z: THREE.MathUtils.lerp(-halfD, halfD, t),
      yaw: 0
    }
  }
  if (wrapped < wLen * 2 + dLen) {
    const t = (wrapped - wLen - dLen) / wLen
    return {
      x: THREE.MathUtils.lerp(halfW, -halfW, t),
      y,
      z: halfD,
      yaw: -Math.PI / 2
    }
  }
  const t = (wrapped - wLen * 2 - dLen) / dLen
  return {
    x: -halfW,
    y,
    z: THREE.MathUtils.lerp(halfD, -halfD, t),
    yaw: Math.PI
  }
}

const createSingleTrainCar = (accentHex, isLocomotive = false) => {
  const car = new THREE.Group()

  const bodyMat = new THREE.MeshStandardMaterial({
    color: isLocomotive ? accentHex : 0xffffff,
    roughness: 0.42
  })
  const trimMat = new THREE.MeshStandardMaterial({
    color: isLocomotive ? 0x1e293b : accentHex,
    roughness: 0.45
  })
  const wheelMat = new THREE.MeshStandardMaterial({
    color: 0x0f172a,
    roughness: 0.6
  })
  const windowMat = new THREE.MeshStandardMaterial({
    color: 0xfef08a,
    emissive: 0xfacc15,
    emissiveIntensity: 0.35,
    roughness: 0.25
  })

  const chassis = new THREE.Mesh(
    new RoundedBoxGeometry(0.32, 0.22, 0.56, 2, 0.03),
    bodyMat
  )
  chassis.position.y = 0.17
  chassis.castShadow = true
  chassis.receiveShadow = true
  car.add(chassis)

  const roof = new THREE.Mesh(
    new RoundedBoxGeometry(0.34, 0.05, 0.58, 2, 0.015),
    trimMat
  )
  roof.position.y = 0.305
  roof.castShadow = true
  car.add(roof)

  if (isLocomotive) {
    const nose = new THREE.Mesh(
      new THREE.CylinderGeometry(0.11, 0.11, 0.22, 12),
      trimMat
    )
    nose.rotation.x = Math.PI / 2
    nose.position.set(0, 0.18, 0.33)
    nose.castShadow = true
    car.add(nose)

    const chimney = new THREE.Mesh(
      new THREE.CylinderGeometry(0.045, 0.055, 0.12, 10),
      wheelMat
    )
    chimney.position.set(0, 0.36, 0.24)
    chimney.castShadow = true
    car.add(chimney)

    const headlight = new THREE.Mesh(
      new THREE.SphereGeometry(0.035, 8, 8),
      windowMat
    )
    headlight.position.set(0, 0.2, 0.44)
    car.add(headlight)
  } else {
    ;[-0.165, 0.165].forEach(wx => {
      ;[-0.12, 0.12].forEach(wz => {
        const win = new THREE.Mesh(
          new THREE.BoxGeometry(0.015, 0.09, 0.14),
          windowMat
        )
        win.position.set(wx, 0.2, wz)
        car.add(win)
      })
    })
  }

  ;[
    [-0.15, -0.17],
    [0.15, -0.17],
    [-0.15, 0.17],
    [0.15, 0.17]
  ].forEach(([whX, whZ]) => {
    const wheel = new THREE.Mesh(
      new THREE.CylinderGeometry(0.055, 0.055, 0.04, 12),
      wheelMat
    )
    wheel.rotation.z = Math.PI / 2
    wheel.position.set(whX, 0.055, whZ)
    wheel.castShadow = true
    car.add(wheel)
  })

  return car
}

const buildOuterTrainsAroundFloorplan = () => {
  while (outerTrainTrackGroup.children.length > 0) {
    outerTrainTrackGroup.remove(outerTrainTrackGroup.children[0])
  }
  outerTrains.length = 0

  const metrics = getOuterTrainTrackMetrics()
  const { halfW, halfD, perimeter } = metrics

  const railPoints = [
    new THREE.Vector3(-halfW, -0.158, -halfD),
    new THREE.Vector3(halfW, -0.158, -halfD),
    new THREE.Vector3(halfW, -0.158, halfD),
    new THREE.Vector3(-halfW, -0.158, halfD),
    new THREE.Vector3(-halfW, -0.158, -halfD)
  ]
  const railGeo = new THREE.BufferGeometry().setFromPoints(railPoints)
  const railLine = new THREE.Line(
    railGeo,
    new THREE.LineBasicMaterial({ color: 0x64748b })
  )
  outerTrainTrackGroup.add(railLine)

  const trainSpecs = [
    { accent: 0x3b82f6, speed: 1.9, offsetRatio: 0.08, cars: 3 },
    { accent: 0xf97316, speed: 1.55, offsetRatio: 0.42, cars: 3 },
    { accent: 0x22c55e, speed: 1.75, offsetRatio: 0.75, cars: 2 }
  ]

  const carSpacing = 0.66

  trainSpecs.forEach(spec => {
    const cars = []
    for (let c = 0; c < spec.cars; c++) {
      const carMesh = createSingleTrainCar(spec.accent, c === 0)
      outerTrainTrackGroup.add(carMesh)
      cars.push({ mesh: carMesh, carIndex: c })
    }

    outerTrains.push({
      cars,
      speed: spec.speed,
      distance: perimeter * spec.offsetRatio,
      carSpacing,
      metrics
    })
  })

  scene.add(outerTrainTrackGroup)
}

const updateOuterTrains = (dt = 0.016) => {
  outerTrains.forEach(train => {
    train.distance = (train.distance + train.speed * dt) % train.metrics.perimeter
    train.cars.forEach(item => {
      const carDist = train.distance - item.carIndex * train.carSpacing
      const pose = sampleOuterTrainTrackAt(carDist, train.metrics)
      item.mesh.position.set(pose.x, pose.y, pose.z)
      item.mesh.rotation.y = pose.yaw
    })
  })
}

const registerObstacle = (centerX, centerZ, sizeX, sizeZ, pad = 0.08) => {
  staticObstacles.push({
    minX: centerX - sizeX / 2 - pad,
    maxX: centerX + sizeX / 2 + pad,
    minZ: centerZ - sizeZ / 2 - pad,
    maxZ: centerZ + sizeZ / 2 + pad
  })
}

const isPointBlocked = (worldX, worldZ, radius = 0.22) => {
  const maxBoundX = (ROOM_W * COLS + CORRIDOR_W) / 2 - radius - 0.2
  const maxBoundZ = (ROOM_D * ROWS) / 2 - radius - 0.2
  if (Math.abs(worldX) > maxBoundX || Math.abs(worldZ) > maxBoundZ) return true

  for (const box of staticObstacles) {
    const closestX = THREE.MathUtils.clamp(worldX, box.minX, box.maxX)
    const closestZ = THREE.MathUtils.clamp(worldZ, box.minZ, box.maxZ)
    const dx = worldX - closestX
    const dz = worldZ - closestZ
    if (dx * dx + dz * dz < (radius + 0.05) * (radius + 0.05)) {
      return true
    }
  }
  return false
}

const pickFreeRoamTarget = ch => {
  for (let attempt = 0; attempt < 18; attempt++) {
    const lx = THREE.MathUtils.randFloat(-ch.boundsX, ch.boundsX)
    const lz = THREE.MathUtils.randFloat(-ch.boundsZ, ch.boundsZ)
    if (!isPointBlocked(ch.roomCenterX + lx, ch.roomCenterZ + lz, ch.radius)) {
      return { x: lx, z: lz }
    }
  }
  return { x: 0, z: 0.65 }
}

const extractDominantColorFromImage = (img, cacheKey) => {
  if (dominantColorCache.has(cacheKey)) return dominantColorCache.get(cacheKey)
  try {
    const canvas = document.createElement('canvas')
    canvas.width = 24
    canvas.height = 24
    const ctx = canvas.getContext('2d')
    ctx.drawImage(img, 0, 0, 24, 24)
    const data = ctx.getImageData(0, 0, 24, 24).data
    let rSum = 0, gSum = 0, bSum = 0, count = 0
    for (let i = 0; i < data.length; i += 4) {
      if (data[i + 3] < 128) continue
      rSum += data[i]
      gSum += data[i + 1]
      bSum += data[i + 2]
      count++
    }
    if (count > 0) {
      const hex = (Math.round(rSum / count) << 16) | (Math.round(gSum / count) << 8) | Math.round(bSum / count)
      dominantColorCache.set(cacheKey, hex)
      return hex
    }
  } catch (e) {}
  return 0x334155
}

const getTextureForImageUrl = (url, onColorReady = null) => {
  if (!url) return null
  if (loadedTextures.has(url)) {
    const cached = loadedTextures.get(url)
    if (cached.image && cached.image.complete && onColorReady) {
      onColorReady(extractDominantColorFromImage(cached.image, url))
    }
    return cached
  }
  const tex = textureLoader.load(url, () => {
    tex.colorSpace = THREE.SRGBColorSpace
    tex.needsUpdate = true
    if (tex.image && onColorReady) {
      onColorReady(extractDominantColorFromImage(tex.image, url))
    }
  })
  tex.colorSpace = THREE.SRGBColorSpace
  loadedTextures.set(url, tex)
  return tex
}

const createLabelTexture = (titleText, accentHex) => {
  const canvas = document.createElement('canvas')
  canvas.width = 512
  canvas.height = 148
  const ctx = canvas.getContext('2d')
  ctx.clearRect(0, 0, 512, 148)

  ctx.font = '800 54px "Microsoft JhengHei", "Noto Sans TC", sans-serif'
  ctx.textAlign = 'center'
  ctx.textBaseline = 'middle'
  ctx.fillStyle = '#0f172a'
  ctx.fillText(titleText, 256, 56)

  const hexStr = '#' + accentHex.toString(16).padStart(6, '0')
  ctx.fillStyle = hexStr
  ctx.fillRect(126, 98, 260, 8)

  const tex = new THREE.CanvasTexture(canvas)
  tex.colorSpace = THREE.SRGBColorSpace
  tex.needsUpdate = true
  return tex
}

const createRoundedRectShape = (width, height, radius) => {
  const shape = new THREE.Shape()
  const x = -width / 2
  const y = -height / 2
  const r = Math.min(radius, width / 2, height / 2)

  shape.moveTo(x + r, y)
  shape.lineTo(x + width - r, y)
  shape.quadraticCurveTo(x + width, y, x + width, y + r)
  shape.lineTo(x + width, y + height - r)
  shape.quadraticCurveTo(x + width, y + height, x + width - r, y + height)
  shape.lineTo(x + r, y + height)
  shape.quadraticCurveTo(x, y + height, x, y + height - r)
  shape.lineTo(x, y + r)
  shape.quadraticCurveTo(x, y, x + r, y)
  return shape
}

const buildOuterRoundedPerimeter = () => {
  const innerW = ROOM_W * COLS + CORRIDOR_W
  const innerD = ROOM_D * ROWS
  const outerW = innerW + OUTER_WALL_THICK * 2
  const outerD = innerD + OUTER_WALL_THICK * 2

  const outerShape = createRoundedRectShape(outerW, outerD, OUTER_CORNER_RADIUS)
  const innerHole = createRoundedRectShape(
    innerW,
    innerD,
    Math.max(0.25, OUTER_CORNER_RADIUS - OUTER_WALL_THICK)
  )
  outerShape.holes.push(innerHole)

  const wallGeo = new THREE.ExtrudeGeometry(outerShape, {
    depth: WALL_HEIGHT,
    bevelEnabled: true,
    bevelSegments: 4,
    steps: 1,
    bevelSize: 0.025,
    bevelThickness: 0.025,
    curveSegments: 24
  })
  wallGeo.rotateX(-Math.PI / 2)

  const outerMat = new THREE.MeshStandardMaterial({
    color: palette.outerWall,
    roughness: 0.65
  })
  const outerPerimeterMesh = new THREE.Mesh(wallGeo, outerMat)
  outerPerimeterMesh.castShadow = true
  outerPerimeterMesh.receiveShadow = true
  floorplanGroup.add(outerPerimeterMesh)

  const trimMat = new THREE.MeshBasicMaterial({ color: palette.trimBlack })
  const topEdges = new THREE.EdgesGeometry(wallGeo, 28)
  const topLine = new THREE.LineSegments(topEdges, trimMat)
  floorplanGroup.add(topLine)

  const beltShape = createRoundedRectShape(outerW + 0.015, outerD + 0.015, OUTER_CORNER_RADIUS + 0.01)
  const beltHole = createRoundedRectShape(
    outerW - 0.015,
    outerD - 0.015,
    Math.max(0.2, OUTER_CORNER_RADIUS - 0.01)
  )
  beltShape.holes.push(beltHole)
  const beltGeo = new THREE.ExtrudeGeometry(beltShape, {
    depth: 0.025,
    bevelEnabled: false,
    curveSegments: 24
  })
  beltGeo.rotateX(-Math.PI / 2)
  const beltMesh = new THREE.Mesh(beltGeo, trimMat)
  beltMesh.position.y = WALL_HEIGHT * 0.55
  floorplanGroup.add(beltMesh)

  const baseShape = createRoundedRectShape(outerW, outerD, OUTER_CORNER_RADIUS)
  const baseGeo = new THREE.ExtrudeGeometry(baseShape, {
    depth: 0.14,
    bevelEnabled: false,
    curveSegments: 24
  })
  baseGeo.rotateX(-Math.PI / 2)
  const baseMesh = new THREE.Mesh(
    baseGeo,
    new THREE.MeshStandardMaterial({ color: palette.corridorFloor, roughness: 0.85 })
  )
  baseMesh.position.y = -0.155
  baseMesh.receiveShadow = true
  floorplanGroup.add(baseMesh)
}

const buildWallWithOptionalDoor = ({
  length,
  height,
  thickness,
  material,
  accentColor,
  hasDoor,
  doorPosAlongLength = 0,
  doorWidth = DOOR_WIDTH,
  doorHeight = DOOR_HEIGHT,
  orientation = 'x',
  worldCenter = new THREE.Vector3(),
  userData = null
}) => {
  const group = new THREE.Group()
  if (length <= 0.06) return group

  const addSolidSegment = (segLen, offsetAlong) => {
    if (segLen <= 0.05) return
    const segMesh = new THREE.Mesh(new THREE.BoxGeometry(segLen, height, thickness), material)
    segMesh.position.x = offsetAlong
    segMesh.castShadow = true
    segMesh.receiveShadow = true
    if (userData) segMesh.userData = userData
    group.add(segMesh)

    if (orientation === 'x') {
      registerObstacle(
        worldCenter.x + offsetAlong,
        worldCenter.z,
        segLen,
        thickness,
        0.08
      )
    } else {
      registerObstacle(
        worldCenter.x,
        worldCenter.z - offsetAlong,
        thickness,
        segLen,
        0.08
      )
    }
  }

  if (!hasDoor) {
    addSolidSegment(length, 0)
    return group
  }

  const halfLen = length / 2
  const doorLeft = THREE.MathUtils.clamp(
    doorPosAlongLength - doorWidth / 2,
    -halfLen + 0.12,
    halfLen - 0.12 - doorWidth
  )
  const doorRight = doorLeft + doorWidth
  const doorCenterX = (doorLeft + doorRight) / 2

  const leftSegLen = doorLeft - -halfLen
  const rightSegLen = halfLen - doorRight

  addSolidSegment(leftSegLen, -halfLen + leftSegLen / 2)
  addSolidSegment(rightSegLen, doorRight + rightSegLen / 2)

  const lintelH = Math.max(0.08, height - doorHeight)
  if (lintelH > 0.06) {
    const lintel = new THREE.Mesh(new THREE.BoxGeometry(doorWidth, lintelH, thickness), material)
    lintel.position.set(doorCenterX, doorHeight + lintelH / 2 - height / 2, 0)
    lintel.castShadow = true
    lintel.receiveShadow = true
    if (userData) lintel.userData = userData
    group.add(lintel)
  }

  const frameMat = new THREE.MeshStandardMaterial({
    color: accentColor,
    roughness: 0.42
  })
  const barThick = 0.055
  const frameDepth = thickness + 0.035

  const leftPost = new THREE.Mesh(
    new THREE.BoxGeometry(barThick, doorHeight, frameDepth),
    frameMat
  )
  leftPost.position.set(doorCenterX - doorWidth / 2, doorHeight / 2 - height / 2, 0)
  leftPost.castShadow = true
  if (userData) leftPost.userData = userData
  group.add(leftPost)

  const rightPost = new THREE.Mesh(
    new THREE.BoxGeometry(barThick, doorHeight, frameDepth),
    frameMat
  )
  rightPost.position.set(doorCenterX + doorWidth / 2, doorHeight / 2 - height / 2, 0)
  rightPost.castShadow = true
  if (userData) rightPost.userData = userData
  group.add(rightPost)

  const topHeader = new THREE.Mesh(
    new THREE.BoxGeometry(doorWidth + barThick, barThick, frameDepth),
    frameMat
  )
  topHeader.position.set(doorCenterX, doorHeight - height / 2, 0)
  topHeader.castShadow = true
  if (userData) topHeader.userData = userData
  group.add(topHeader)

  return group
}

const createStaffCharacter = (accentColor, isService = false) => {
  const staff = new THREE.Group()

  const blackShirtMat = new THREE.MeshStandardMaterial({
    color: 0x18181b,
    roughness: 0.55
  })
  const pantsMat = new THREE.MeshStandardMaterial({
    color: 0x27272a,
    roughness: 0.65
  })
  const skinMat = new THREE.MeshStandardMaterial({
    color: 0xFFDAC8,
    roughness: 0.6
  })
  const hatMat = new THREE.MeshStandardMaterial({
    color: isService ? accentColor : 0x18181b,
    roughness: 0.45
  })

  const torso = new THREE.Mesh(
    new RoundedBoxGeometry(0.21, 0.25, 0.14, 2, 0.03),
    blackShirtMat
  )
  torso.position.y = 0.27
  torso.castShadow = true

  const leftLeg = new THREE.Mesh(
    new THREE.BoxGeometry(0.065, 0.15, 0.07),
    pantsMat
  )
  leftLeg.position.set(-0.05, 0.075, 0)
  leftLeg.castShadow = true

  const rightLeg = new THREE.Mesh(
    new THREE.BoxGeometry(0.065, 0.15, 0.07),
    pantsMat
  )
  rightLeg.position.set(0.05, 0.075, 0)
  rightLeg.castShadow = true

  const head = new THREE.Mesh(
    new THREE.SphereGeometry(0.095, 12, 12),
    skinMat
  )
  head.position.y = 0.48
  head.castShadow = true

  const hatCrown = new THREE.Mesh(
    new THREE.CylinderGeometry(0.095, 0.105, 0.065, 14),
    hatMat
  )
  hatCrown.position.y = 0.57
  hatCrown.castShadow = true

  const hatBrim = new THREE.Mesh(
    new THREE.CylinderGeometry(0.145, 0.145, 0.018, 16),
    hatMat
  )
  hatBrim.position.y = 0.545
  hatBrim.castShadow = true

  staff.add(torso, leftLeg, rightLeg, head, hatCrown, hatBrim)
  return staff
}

const createFloorLamp = accentColor => {
  const lamp = new THREE.Group()

  const baseMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.4 })
  const poleMat = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.35 })
  const shadeMat = new THREE.MeshStandardMaterial({
    color: 0xffedd5,
    emissive: 0xffb703,
    emissiveIntensity: 1.15,
    roughness: 0.35
  })

  const base = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.13, 0.03, 14), baseMat)
  base.position.y = 0.015
  base.castShadow = true

  const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.016, 0.018, 0.78, 10), poleMat)
  pole.position.y = 0.405
  pole.castShadow = true

  const shade = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.19, 0.22, 16, 1, true), shadeMat)
  shade.position.y = 0.86
  shade.castShadow = true

  const bulb = new THREE.Mesh(
    new THREE.SphereGeometry(0.055, 10, 10),
    new THREE.MeshBasicMaterial({ color: 0xfff3b0 })
  )
  bulb.position.y = 0.84

  const lampLight = new THREE.PointLight(0xffb703, 1.35, 3.8, 1.7)
  lampLight.position.set(0, 0.85, 0)

  lamp.add(base, pole, shade, bulb, lampLight)
  return lamp
}

const createSingleSofa = sofaColor => {
  const sofa = new THREE.Group()
  const fabricMat = new THREE.MeshStandardMaterial({ color: sofaColor, roughness: 0.72 })
  const legMat = new THREE.MeshStandardMaterial({ color: 0x27272a, roughness: 0.6 })

  const seat = new THREE.Mesh(new RoundedBoxGeometry(0.5, 0.14, 0.48, 2, 0.03), fabricMat)
  seat.position.set(0, 0.12, 0.02)
  seat.castShadow = true
  seat.receiveShadow = true

  const back = new THREE.Mesh(new RoundedBoxGeometry(0.5, 0.28, 0.12, 2, 0.03), fabricMat)
  back.position.set(0, 0.24, -0.18)
  back.castShadow = true

  const leftArm = new THREE.Mesh(new RoundedBoxGeometry(0.09, 0.2, 0.48, 2, 0.025), fabricMat)
  leftArm.position.set(-0.22, 0.18, 0.02)
  leftArm.castShadow = true

  const rightArm = new THREE.Mesh(new RoundedBoxGeometry(0.09, 0.2, 0.48, 2, 0.025), fabricMat)
  rightArm.position.set(0.22, 0.18, 0.02)
  rightArm.castShadow = true

  ;[
    [-0.19, -0.16],
    [0.19, -0.16],
    [-0.19, 0.18],
    [0.19, 0.18]
  ].forEach(([lx, lz]) => {
    const leg = new THREE.Mesh(new THREE.BoxGeometry(0.04, 0.05, 0.04), legMat)
    leg.position.set(lx, 0.025, lz)
    sofa.add(leg)
  })

  sofa.add(seat, back, leftArm, rightArm)
  return sofa
}

const createDoubleSofa = sofaColor => {
  const sofa = new THREE.Group()
  const fabricMat = new THREE.MeshStandardMaterial({ color: sofaColor, roughness: 0.72 })
  const cushionMat = new THREE.MeshStandardMaterial({ color: sofaColor, roughness: 0.65 })
  const legMat = new THREE.MeshStandardMaterial({ color: 0x27272a, roughness: 0.6 })

  const baseSeat = new THREE.Mesh(new RoundedBoxGeometry(0.92, 0.14, 0.5, 2, 0.03), fabricMat)
  baseSeat.position.set(0, 0.12, 0.02)
  baseSeat.castShadow = true
  baseSeat.receiveShadow = true

  const cushionL = new THREE.Mesh(new RoundedBoxGeometry(0.41, 0.05, 0.42, 2, 0.02), cushionMat)
  cushionL.position.set(-0.21, 0.2, 0.04)
  cushionL.castShadow = true

  const cushionR = new THREE.Mesh(new RoundedBoxGeometry(0.41, 0.05, 0.42, 2, 0.02), cushionMat)
  cushionR.position.set(0.21, 0.2, 0.04)
  cushionR.castShadow = true

  const back = new THREE.Mesh(new RoundedBoxGeometry(0.92, 0.3, 0.12, 2, 0.03), fabricMat)
  back.position.set(0, 0.25, -0.19)
  back.castShadow = true

  const leftArm = new THREE.Mesh(new RoundedBoxGeometry(0.1, 0.21, 0.5, 2, 0.025), fabricMat)
  leftArm.position.set(-0.42, 0.185, 0.02)
  leftArm.castShadow = true

  const rightArm = new THREE.Mesh(new RoundedBoxGeometry(0.1, 0.21, 0.5, 2, 0.025), fabricMat)
  rightArm.position.set(0.42, 0.185, 0.02)
  rightArm.castShadow = true

  ;[
    [-0.4, -0.16],
    [0.4, -0.16],
    [-0.4, 0.18],
    [0.4, 0.18]
  ].forEach(([lx, lz]) => {
    const leg = new THREE.Mesh(new THREE.BoxGeometry(0.04, 0.05, 0.04), legMat)
    leg.position.set(lx, 0.025, lz)
    sofa.add(leg)
  })

  sofa.add(baseSeat, cushionL, cushionR, back, leftArm, rightArm)
  return sofa
}

const createRoomRug = (accentColor, width = 1.45, depth = 1.05) => {
  const rugGroup = new THREE.Group()
  const baseMat = new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.9 })
  const borderMat = new THREE.MeshStandardMaterial({ color: accentColor, roughness: 0.85 })

  const rug = new THREE.Mesh(new RoundedBoxGeometry(width, 0.015, depth, 2, 0.006), baseMat)
  rug.position.y = 0.018
  rug.receiveShadow = true

  const border = new THREE.Mesh(
    new RoundedBoxGeometry(width - 0.18, 0.018, depth - 0.18, 2, 0.006),
    borderMat
  )
  border.position.y = 0.019
  border.receiveShadow = true

  rugGroup.add(rug, border)
  return rugGroup
}

const createRoomDollOrOrnament = (variantIndex, accentColor) => {
  const item = new THREE.Group()
  const typeMod = variantIndex % 4

  if (typeMod === 0) {
    const furMat = new THREE.MeshStandardMaterial({ color: 0xd97706, roughness: 0.78 })
    const bellyMat = new THREE.MeshStandardMaterial({ color: 0xfef3c7, roughness: 0.75 })
    const earMat = new THREE.MeshStandardMaterial({ color: 0x92400e, roughness: 0.75 })

    const body = new THREE.Mesh(new THREE.SphereGeometry(0.11, 14, 14), furMat)
    body.scale.set(1.05, 1.15, 0.95)
    body.position.y = 0.12
    body.castShadow = true

    const belly = new THREE.Mesh(new THREE.SphereGeometry(0.068, 12, 12), bellyMat)
    belly.scale.set(0.9, 1.0, 0.45)
    belly.position.set(0, 0.11, 0.085)

    const head = new THREE.Mesh(new THREE.SphereGeometry(0.085, 14, 14), furMat)
    head.position.y = 0.27
    head.castShadow = true

    ;[-0.065, 0.065].forEach(ex => {
      const ear = new THREE.Mesh(new THREE.SphereGeometry(0.034, 10, 10), earMat)
      ear.position.set(ex, 0.34, 0)
      ear.castShadow = true
      item.add(ear)
    })

    item.add(body, belly, head)
  } else if (typeMod === 1) {
    const bunnyMat = new THREE.MeshStandardMaterial({ color: 0xf1f5f9, roughness: 0.7 })
    const ribbonMat = new THREE.MeshStandardMaterial({ color: accentColor, roughness: 0.45 })

    const body = new THREE.Mesh(new THREE.SphereGeometry(0.095, 14, 14), bunnyMat)
    body.scale.set(1, 1.2, 0.95)
    body.position.y = 0.11
    body.castShadow = true

    const head = new THREE.Mesh(new THREE.SphereGeometry(0.075, 14, 14), bunnyMat)
    head.position.y = 0.24
    head.castShadow = true

    ;[-0.032, 0.032].forEach((ux, idx) => {
      const ear = new THREE.Mesh(new RoundedBoxGeometry(0.026, 0.11, 0.022, 2, 0.008), bunnyMat)
      ear.position.set(ux, 0.34, 0)
      ear.rotation.z = idx === 0 ? 0.12 : -0.12
      ear.castShadow = true
      item.add(ear)
    })

    const bow = new THREE.Mesh(new RoundedBoxGeometry(0.09, 0.028, 0.03, 2, 0.008), ribbonMat)
    bow.position.set(0, 0.175, 0.075)

    item.add(body, head, bow)
  } else if (typeMod === 2) {
    const diceMat = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.35 })
    const pipMat = new THREE.MeshStandardMaterial({ color: accentColor, roughness: 0.4 })

    const dice = new THREE.Mesh(new RoundedBoxGeometry(0.18, 0.18, 0.18, 3, 0.025), diceMat)
    dice.position.y = 0.09
    dice.castShadow = true
    dice.receiveShadow = true

    const pip1 = new THREE.Mesh(new THREE.SphereGeometry(0.022, 8, 8), pipMat)
    pip1.position.set(0, 0.09, 0.092)

    const pip2 = new THREE.Mesh(new THREE.SphereGeometry(0.02, 8, 8), pipMat)
    pip2.position.set(-0.045, 0.135, 0.092)

    const pip3 = new THREE.Mesh(new THREE.SphereGeometry(0.02, 8, 8), pipMat)
    pip3.position.set(0.045, 0.045, 0.092)

    item.add(dice, pip1, pip2, pip3)
  } else {
    const boxMat = new THREE.MeshStandardMaterial({ color: accentColor, roughness: 0.45 })
    const strapMat = new THREE.MeshStandardMaterial({ color: 0xfef08a, roughness: 0.4 })

    const gift = new THREE.Mesh(new RoundedBoxGeometry(0.18, 0.15, 0.18, 2, 0.015), boxMat)
    gift.position.y = 0.075
    gift.castShadow = true

    const strapX = new THREE.Mesh(new THREE.BoxGeometry(0.188, 0.156, 0.032), strapMat)
    strapX.position.y = 0.075

    const star = new THREE.Mesh(new THREE.OctahedronGeometry(0.055, 0), strapMat)
    star.position.y = 0.21
    star.castShadow = true

    item.add(gift, strapX, star)
  }

  return item
}

const buildEmptyShelfRackForRoom = (group, cfg) => {
  const maxColsPerRow = 5
  const boxW = 0.28
  const colStep = 0.38
  const startX = -0.76
  const rowShelfBottomYs = [WALL_HEIGHT - 0.47, WALL_HEIGHT - 0.89]
  const shelfThick = 0.035
  const shelfDepth = 0.16
  const shelfWidth = (maxColsPerRow - 1) * colStep + boxW + 0.16
  const shelfCenterX = startX + ((maxColsPerRow - 1) * colStep) / 2
  const wallInnerZ = -ROOM_D / 2 + INNER_WALL_THICK
  const shelfZ = wallInnerZ + shelfDepth / 2

  const shelfMat = new THREE.MeshStandardMaterial({ color: 0x78350f, roughness: 0.6 })
  const bracketMat = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.4 })
  const roomData = { type: 'room', category: cfg.id }

  rowShelfBottomYs.forEach((bottomY, sIdx) => {
    const shelfGroup = new THREE.Group()
    const plank = new THREE.Mesh(
      new RoundedBoxGeometry(shelfWidth, shelfThick, shelfDepth, 2, 0.008),
      shelfMat
    )
    plank.position.set(shelfCenterX, bottomY - shelfThick / 2, shelfZ)
    plank.castShadow = true
    plank.receiveShadow = true
    shelfGroup.add(plank)

    ;[-0.65, 0.65].forEach(offsetFromCenter => {
      const bracket = new THREE.Mesh(
        new THREE.BoxGeometry(0.03, 0.08, 0.1),
        bracketMat
      )
      bracket.position.set(
        shelfCenterX + offsetFromCenter,
        bottomY - shelfThick - 0.04,
        wallInnerZ + 0.05
      )
      bracket.castShadow = true
      shelfGroup.add(bracket)
    })

    shelfGroup.traverse(obj => {
      obj.userData = roomData
    })
    group.add(shelfGroup)
    registerPropDropAnimation(shelfGroup, 0.25 + sIdx * 0.06, 0.5)
  })
}

const addRoomDecorations = (group, cfg) => {
  const accent = cfg.accent
  const userData = { type: 'room', category: cfg.id }
  const seed = hashString(`${cfg.id}_${cfg.slotIndex}`)

  if (cfg.isService) {
    const deskGroup = new THREE.Group()
    const deskHeight = 0.38
    const base = new THREE.Mesh(
      new RoundedBoxGeometry(1.75, deskHeight, 0.62, 3, 0.035),
      new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.5 })
    )
    base.position.y = deskHeight / 2
    base.castShadow = true
    base.receiveShadow = true

    const trim = new THREE.Mesh(
      new RoundedBoxGeometry(1.82, 0.055, 0.68, 3, 0.02),
      new THREE.MeshStandardMaterial({ color: accent, roughness: 0.4 })
    )
    trim.position.y = deskHeight + 0.025
    trim.castShadow = true

    const staff = createStaffCharacter(accent, true)
    staff.position.set(0, 0, 0.52)

    deskGroup.add(base, trim, staff)
    deskGroup.position.set(0, 0, -0.1)
    group.add(deskGroup)

    registerPropDropAnimation(deskGroup, 0.08 + cfg.slotIndex * 0.03, 0.7)
    registerObstacle(cfg.pos.x, cfg.pos.z - 0.1, 1.8, 0.7, 0.08)
    registerObstacle(cfg.pos.x, cfg.pos.z + 0.42, 0.34, 0.34, 0.06)
  } else {
    const stationGroup = new THREE.Group()

    const smallTable = new THREE.Mesh(
      new RoundedBoxGeometry(0.95, 0.36, 0.65, 3, 0.03),
      new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.55 })
    )
    smallTable.position.set(0, 0.18, 0.05)
    smallTable.castShadow = true
    smallTable.receiveShadow = true

    const tableAccent = new THREE.Mesh(
      new RoundedBoxGeometry(0.22, 0.09, 0.18, 2, 0.02),
      new THREE.MeshStandardMaterial({ color: accent, roughness: 0.45 })
    )
    tableAccent.position.set(-0.2, 0.405, 0.05)
    tableAccent.castShadow = true

    const staff = createStaffCharacter(accent, false)
    staff.position.set(0, 0, 0.52)

    stationGroup.add(smallTable, tableAccent, staff)
    stationGroup.position.set(0.1, 0, 0.8)
    group.add(stationGroup)

    registerPropDropAnimation(stationGroup, 0.12 + cfg.slotIndex * 0.03, 0.75)
    registerObstacle(cfg.pos.x + 0.1, cfg.pos.z + 0.85, 1.0, 0.7, 0.08)
    registerObstacle(cfg.pos.x + 0.1, cfg.pos.z + 1.32, 0.34, 0.34, 0.06)
  }

  const lampOnRight = cfg.slotIndex % 2 === 1
  const lampX = lampOnRight ? 1.82 : -1.82
  const lampZ = -1.72
  const floorLamp = createFloorLamp(accent)
  floorLamp.position.set(lampX, 0, lampZ)
  group.add(floorLamp)
  registerPropDropAnimation(floorLamp, 0.16 + cfg.slotIndex * 0.03, 0.85)
  registerObstacle(cfg.pos.x + lampX, cfg.pos.z + lampZ, 0.28, 0.28, 0.06)

  const rugX = -0.35
  const rugZ = 0.45
  const rug = createRoomRug(accent, 1.32, 0.92)
  rug.position.set(rugX, 0, rugZ)
  group.add(rug)
  registerPropDropAnimation(rug, 0.05 + cfg.slotIndex * 0.025, 0.35)

  const sofaCorners = [
    { x: -1.52, z: 1.25 },
    { x: 1.48, z: 1.22 },
    { x: -1.54, z: -0.95 },
    { x: 1.52, z: -0.92 }
  ]
  const cornerChoice = sofaCorners[(seed + cfg.slotIndex) % sofaCorners.length]
  const useDoubleSofa = (seed % 2) === 0
  const sofa = useDoubleSofa ? createDoubleSofa(accent) : createSingleSofa(accent)
  sofa.position.set(cornerChoice.x, 0, cornerChoice.z)
  sofa.rotation.y = getYawFacingRoomCenter(cornerChoice.x, cornerChoice.z)
  group.add(sofa)
  registerPropDropAnimation(sofa, 0.18 + cfg.slotIndex * 0.03, 0.8)
  registerObstacle(
    cfg.pos.x + cornerChoice.x,
    cfg.pos.z + cornerChoice.z,
    useDoubleSofa ? 0.98 : 0.6,
    0.6,
    0.08
  )

  const plantGroup = new THREE.Group()
  const pot = new THREE.Mesh(
    new THREE.CylinderGeometry(0.13, 0.1, 0.18, 12),
    new THREE.MeshStandardMaterial({ color: accent, roughness: 0.5 })
  )
  pot.position.y = 0.09
  pot.castShadow = true

  const foliage = new THREE.Mesh(
    new THREE.DodecahedronGeometry(0.15, 0),
    new THREE.MeshStandardMaterial({ color: 0x16a34a, roughness: 0.65 })
  )
  foliage.position.y = 0.24
  foliage.castShadow = true

  plantGroup.add(pot, foliage)
  const plantX = cornerChoice.x > 0 ? -1.62 : 1.62
  const plantZ = cornerChoice.z > 0 ? -1.15 : 1.15
  plantGroup.position.set(plantX, 0, plantZ)
  group.add(plantGroup)
  registerPropDropAnimation(plantGroup, 0.22 + cfg.slotIndex * 0.03, 0.7)
  registerObstacle(cfg.pos.x + plantX, cfg.pos.z + plantZ, 0.34, 0.34, 0.07)

  const dollSpots = [
    { x: -0.95, z: -0.78 },
    { x: 0.96, z: -0.75 },
    { x: -0.88, z: 1.28 },
    { x: 0.92, z: 1.26 },
    { x: 0.12, z: -1.12 }
  ]

  for (let d = 0; d < 2; d++) {
    const spot = dollSpots[(seed + d * 2) % dollSpots.length]
    const doll = createRoomDollOrOrnament(seed + d + cfg.slotIndex, accent)
    doll.position.set(spot.x, 0, spot.z)
    doll.rotation.y = getYawFacingRoomCenter(spot.x, spot.z)
    group.add(doll)
    registerPropDropAnimation(doll, 0.26 + cfg.slotIndex * 0.03 + d * 0.07, 0.65)
    registerObstacle(cfg.pos.x + spot.x, cfg.pos.z + spot.z, 0.26, 0.26, 0.06)
  }

  group.traverse(obj => {
    obj.userData = userData
  })
}

const spawnRoamingCharactersForRoom = (group, cfg) => {
  const count = 2
  const boundsX = cfg.width * 0.22
  const boundsZ = cfg.depth * 0.22

  const shirtColors = cfg.isBlank
    ? [0x94a3b8, 0x64748b]
    : [cfg.accent, 0x475569]

  for (let i = 0; i < count; i++) {
    const charGroup = new THREE.Group()

    const bodyMat = new THREE.MeshStandardMaterial({
      color: shirtColors[i % shirtColors.length],
      roughness: 0.5
    })
    const skinMat = new THREE.MeshStandardMaterial({
      color: 0xFFDAC8,
      roughness: 0.6
    })
    const pantsMat = new THREE.MeshStandardMaterial({
      color: 0x1e293b,
      roughness: 0.65
    })

    const torso = new THREE.Mesh(
      new RoundedBoxGeometry(0.18, 0.23, 0.12, 2, 0.03),
      bodyMat
    )
    torso.position.y = 0.25
    torso.castShadow = true

    const head = new THREE.Mesh(
      new THREE.SphereGeometry(0.09, 12, 12),
      skinMat
    )
    head.position.y = 0.46
    head.castShadow = true

    const leftLeg = new THREE.Mesh(
      new THREE.BoxGeometry(0.058, 0.14, 0.06),
      pantsMat
    )
    leftLeg.position.set(-0.045, 0.07, 0)
    leftLeg.castShadow = true

    const rightLeg = new THREE.Mesh(
      new THREE.BoxGeometry(0.058, 0.14, 0.06),
      pantsMat
    )
    rightLeg.position.set(0.045, 0.07, 0)
    rightLeg.castShadow = true

    charGroup.add(torso, head, leftLeg, rightLeg)

    const startX = -0.35 + i * 0.55
    const startZ = 0.85
    charGroup.position.set(startX, 0, startZ)

    const charItem = {
      id: `${cfg.id}_char_${i}`,
      mesh: charGroup,
      roomCenterX: cfg.pos.x,
      roomCenterZ: cfg.pos.z,
      category: cfg.isBlank ? '' : cfg.id,
      leftLeg,
      rightLeg,
      boundsX,
      boundsZ,
      targetX: startX,
      targetZ: startZ,
      speed: THREE.MathUtils.randFloat(0.012, 0.019),
      pauseTimer: THREE.MathUtils.randFloat(0, 0.8),
      stuckTimer: 0,
      walkPhase: THREE.MathUtils.randFloat(0, Math.PI * 2),
      radius: 0.15,
      isGrabbed: false
    }

    charGroup.traverse(c => {
      c.userData = {
        type: 'character',
        charItem,
        category: cfg.isBlank ? '' : cfg.id
      }
    })

    group.add(charGroup)
    registerPropDropAnimation(charGroup, 0.3 + cfg.slotIndex * 0.03 + i * 0.06, 0.65)

    const initialTarget = pickFreeRoamTarget(charItem)
    charItem.targetX = initialTarget.x
    charItem.targetZ = initialTarget.z
    roamingCharacters.push(charItem)
  }
}

const buildSharedInternalWalls = innerWallMat => {
  const halfTotalInnerW = (ROOM_W * COLS + CORRIDOR_W) / 2
  const totalInnerD = ROOM_D * ROWS
  const halfInnerThick = INNER_WALL_THICK / 2

  for (let r = 1; r < ROWS; r++) {
    const wallZ = (r - ROWS / 2) * ROOM_D
    for (let c = 0; c < COLS; c++) {
      const slot = roomSlots[r * COLS + c]
      const cfg = roomConfigs.value[r * COLS + c]
      const roomClickData = cfg.isBlank ? null : { type: 'room', category: cfg.id }

      const roomLeft = slot.x - ROOM_W / 2
      const roomRight = slot.x + ROOM_W / 2

      const segLeft =
        c === 0
          ? -halfTotalInnerW
          : c === 2
            ? CORRIDOR_W / 2
            : roomLeft - halfInnerThick
      const segRight =
        c === COLS - 1
          ? halfTotalInnerW
          : c === 1
            ? -CORRIDOR_W / 2
            : roomRight + halfInnerThick

      const segLen = Math.max(0.4, segRight - segLeft)
      const worldX = (segLeft + segRight) / 2

      const hWall = buildWallWithOptionalDoor({
        length: segLen,
        height: WALL_HEIGHT,
        thickness: INNER_WALL_THICK,
        material: innerWallMat,
        accentColor: cfg.accent,
        hasDoor: false,
        orientation: 'x',
        worldCenter: new THREE.Vector3(worldX, 0, wallZ),
        userData: roomClickData
      })
      hWall.position.set(worldX, WALL_HEIGHT / 2, wallZ)
      floorplanGroup.add(hWall)
    }
  }

  const vWallXs = [
    -(CORRIDOR_W / 2 + ROOM_W),
    -CORRIDOR_W / 2,
    CORRIDOR_W / 2,
    CORRIDOR_W / 2 + ROOM_W
  ]

  vWallXs.forEach((wallX, vIdx) => {
    const isCorridorWall = vIdx === 1 || vIdx === 2

    const resolveOwnerCfgForRow = r => {
      let targetCol = 1
      if (vIdx === 0) targetCol = 0
      else if (vIdx === 1) targetCol = 1
      else if (vIdx === 2) targetCol = 2
      else if (vIdx === 3) targetCol = 3
      return roomConfigs.value[r * COLS + targetCol]
    }

    if (isCorridorWall) {
      for (let r = 0; r < ROWS; r++) {
        const slotZ = (r - (ROWS - 1) / 2) * ROOM_D
        const ownerCfg = resolveOwnerCfgForRow(r)
        const roomClickData = ownerCfg.isBlank ? null : { type: 'room', category: ownerCfg.id }

        const vWall = buildWallWithOptionalDoor({
          length: ROOM_D,
          height: WALL_HEIGHT,
          thickness: INNER_WALL_THICK,
          material: innerWallMat,
          accentColor: ownerCfg.accent,
          hasDoor: true,
          doorPosAlongLength: 0,
          orientation: 'z',
          worldCenter: new THREE.Vector3(wallX, 0, slotZ),
          userData: roomClickData
        })
        vWall.rotation.y = Math.PI / 2
        vWall.position.set(wallX, WALL_HEIGHT / 2, slotZ)
        floorplanGroup.add(vWall)
      }
      return
    }

    for (let r = 0; r < ROWS; r++) {
      const slotZ = (r - (ROWS - 1) / 2) * ROOM_D
      const segBottom =
        r === 0 ? -totalInnerD / 2 : slotZ - ROOM_D / 2 - halfInnerThick
      const segTop =
        r === ROWS - 1 ? totalInnerD / 2 : slotZ + ROOM_D / 2 + halfInnerThick

      const segLen = Math.max(0.4, segTop - segBottom)
      const worldZ = (segBottom + segTop) / 2

      const ownerCfg = resolveOwnerCfgForRow(r)
      const roomClickData = ownerCfg.isBlank ? null : { type: 'room', category: ownerCfg.id }

      const vWall = buildWallWithOptionalDoor({
        length: segLen,
        height: WALL_HEIGHT,
        thickness: INNER_WALL_THICK,
        material: innerWallMat,
        accentColor: ownerCfg.accent,
        hasDoor: true,
        doorPosAlongLength: 0,
        orientation: 'z',
        worldCenter: new THREE.Vector3(wallX, 0, worldZ),
        userData: roomClickData
      })
      vWall.rotation.y = Math.PI / 2
      vWall.position.set(wallX, WALL_HEIGHT / 2, worldZ)
      floorplanGroup.add(vWall)
    }
  })
}

const rebuildFloorplan = () => {
  while (floorplanGroup.children.length > 0) {
    floorplanGroup.remove(floorplanGroup.children[0])
  }
  Object.keys(roomGroups).forEach(k => delete roomGroups[k])
  roamingCharacters.length = 0
  staticObstacles.length = 0
  animatedProps.length = 0

  buildOuterRoundedPerimeter()

  const innerWallMat = new THREE.MeshStandardMaterial({
    color: palette.innerWall,
    roughness: 0.65
  })

  const cornerFloorInset = OUTER_CORNER_RADIUS * 0.25

  roomConfigs.value.forEach(cfg => {
    const group = new THREE.Group()
    group.position.copy(cfg.pos)

    const halfW = cfg.width / 2
    const roomClickData = cfg.isBlank ? null : { type: 'room', category: cfg.id }

    const insetX = cfg.col === 0 || cfg.col === COLS - 1 ? cornerFloorInset : 0
    const insetZ = cfg.row === 0 || cfg.row === ROWS - 1 ? cornerFloorInset : 0
    const floorW = Math.max(1.2, cfg.width - insetX)
    const floorD = Math.max(1.2, cfg.depth - insetZ)
    const floorOffsetX = cfg.col === 0 ? insetX / 2 : cfg.col === COLS - 1 ? -insetX / 2 : 0
    const floorOffsetZ = cfg.row === 0 ? insetZ / 2 : cfg.row === ROWS - 1 ? -insetZ / 2 : 0

    const floorMat = new THREE.MeshStandardMaterial({
      color: cfg.isBlank ? 0xe2e8f0 : palette.roomFloor,
      roughness: 0.78
    })
    const floor = new THREE.Mesh(
      new THREE.BoxGeometry(floorW, 0.14, floorD),
      floorMat
    )
    floor.position.set(floorOffsetX, -0.07, floorOffsetZ)
    floor.receiveShadow = true
    if (roomClickData) floor.userData = roomClickData
    group.add(floor)

    if (!cfg.isBlank) {
      const stripe = new THREE.Mesh(
        new THREE.BoxGeometry(
          Math.max(1.0, floorW - INNER_WALL_THICK * 2),
          0.02,
          Math.max(1.0, floorD - INNER_WALL_THICK * 2)
        ),
        new THREE.MeshStandardMaterial({
          color: cfg.accent,
          roughness: 0.58
        })
      )
      stripe.position.set(floorOffsetX, 0.005, floorOffsetZ)
      stripe.receiveShadow = true
      stripe.userData = roomClickData
      group.add(stripe)
    }

    if (!cfg.isBlank) {
      const signTex = createLabelTexture(`${cfg.code} ${cfg.name}`, cfg.accent)
      const signMesh = new THREE.Mesh(
        new THREE.PlaneGeometry(1.5, 0.42),
        new THREE.MeshBasicMaterial({ map: signTex, transparent: true })
      )
      signMesh.rotation.y = Math.PI / 2
      signMesh.position.set(-halfW + INNER_WALL_THICK + 0.025, WALL_HEIGHT - 0.25, 1.15)
      signMesh.userData = roomClickData
      group.add(signMesh)
      registerPropDropAnimation(signMesh, 0.2 + cfg.slotIndex * 0.03, 0.6)

      addRoomDecorations(group, cfg)
      if (!cfg.isService) {
        buildEmptyShelfRackForRoom(group, cfg)
      }
    }

    spawnRoamingCharactersForRoom(group, cfg)

    floorplanGroup.add(group)
    if (!cfg.isBlank) {
      roomGroups[cfg.id] = group
    }
  })

  buildSharedInternalWalls(innerWallMat)
  scene.add(floorplanGroup)
}

const createBoxVisual = (game, width = 0.28, height = 0.34, depth = 0.09) => {
  const reserved = isGameReserved(game)
  const statusColor = reserved ? 0xff002b : 0x10b981

  const grp = new THREE.Group()
  const bodyMat = new THREE.MeshStandardMaterial({
    color: 0x334155,
    roughness: 0.45
  })

  const boxMesh = new THREE.Mesh(
    new RoundedBoxGeometry(width, height, depth, 3, 0.02),
    bodyMat
  )
  boxMesh.castShadow = true
  boxMesh.receiveShadow = true
  boxMesh.userData = { type: 'game', gameData: game }
  grp.add(boxMesh)

  const tex = getTextureForImageUrl(game.imageUrl, hex => {
    bodyMat.color.setHex(hex)
    bodyMat.needsUpdate = true
  })

  if (tex) {
    const art = new THREE.Mesh(
      new THREE.PlaneGeometry(width * 0.85, height * 0.74),
      new THREE.MeshBasicMaterial({ map: tex })
    )
    art.position.set(0, height * 0.03, depth / 2 + 0.004)
    art.userData = { type: 'game', gameData: game }
    grp.add(art)
  }

  const badge = new THREE.Mesh(
    new THREE.SphereGeometry(0.028, 10, 10),
    new THREE.MeshStandardMaterial({
      color: statusColor,
      emissive: statusColor,
      emissiveIntensity: reserved ? 0.85 : 0.4
    })
  )
  badge.position.set(width * 0.34, -height * 0.34, depth / 2 + 0.014)
  badge.userData = { type: 'game', gameData: game }
  grp.add(badge)

  return grp
}

const buildGameBoxes = () => {
  gameBoxMeshes.forEach(item => item.group.parent?.remove(item.group))
  gameBoxMeshes.length = 0

  const maxColsPerRow = 5
  const maxRows = 2
  const boxW = 0.28
  const boxH = 0.34
  const boxD = 0.09

  const startX = -0.76
  const colStep = 0.38
  const rowShelfBottomYs = [WALL_HEIGHT - 0.47, WALL_HEIGHT - 0.89]
  const wallInnerZ = -ROOM_D / 2 + INNER_WALL_THICK
  const boxZ = wallInnerZ + boxD / 2 + 0.02

  const counters = {}

  ;(props.games || []).forEach(game => {
    if (game.category === SERVICE_ROOM_ID) return
    const roomGroup = roomGroups[game.category]
    if (!roomGroup) return

    const idx = counters[game.category] ?? 0
    counters[game.category] = idx + 1

    const col = idx % maxColsPerRow
    const row = Math.min(Math.floor(idx / maxColsPerRow), maxRows - 1)

    const x = startX + col * colStep
    const shelfTopY = rowShelfBottomYs[row]
    const y = shelfTopY + boxH / 2

    const boxGroup = new THREE.Group()
    boxGroup.position.set(x, y, boxZ)
    boxGroup.userData = { type: 'game', gameData: game }

    const visual = createBoxVisual(game, boxW, boxH, boxD)
    boxGroup.add(visual)
    roomGroup.add(boxGroup)
    registerPropDropAnimation(boxGroup, 0.36 + idx * 0.045, 0.55)

    gameBoxMeshes.push({ gameId: game.id, group: boxGroup, baseY: y })
  })
}

const triggerBuildAndPopulateSequence = () => {
  buildAnimActive = true
  buildAnimProgress = 0
  floorplanGroup.position.y = -1.6
  floorplanGroup.scale.set(0.95, 0.15, 0.95)
}

const updateBuildAndPopulateAnimation = (dt = 0.016) => {
  if (buildAnimActive) {
    buildAnimProgress = Math.min(1, buildAnimProgress + dt * 0.85)
    const eased = 1 - Math.pow(1 - buildAnimProgress, 3)
    floorplanGroup.position.y = THREE.MathUtils.lerp(-1.6, 0, eased)
    floorplanGroup.scale.set(
      THREE.MathUtils.lerp(0.95, 1, eased),
      THREE.MathUtils.lerp(0.15, 1, eased),
      THREE.MathUtils.lerp(0.95, 1, eased)
    )
    if (buildAnimProgress >= 1) {
      buildAnimActive = false
      floorplanGroup.position.y = 0
      floorplanGroup.scale.set(1, 1, 1)
    }
  }

  for (let i = animatedProps.length - 1; i >= 0; i--) {
    const item = animatedProps[i]
    if (buildAnimActive && buildAnimProgress < 0.35) continue

    item.elapsed += dt
    if (item.elapsed < item.delay) continue

    const t = Math.min(1, (item.elapsed - item.delay) / item.duration)
    item.obj.visible = true
    const bounce =
      t < 1
        ? 1 - Math.pow(1 - t, 3) + Math.sin(t * Math.PI) * 0.08 * (1 - t)
        : 1

    item.obj.position.lerpVectors(
      new THREE.Vector3(item.finalPos.x, item.finalPos.y + 0.75, item.finalPos.z),
      item.finalPos,
      Math.min(1, bounce)
    )
    item.obj.scale.lerpVectors(
      new THREE.Vector3(item.finalScale.x * 0.4, item.finalScale.y * 0.4, item.finalScale.z * 0.4),
      item.finalScale,
      Math.min(1, bounce)
    )

    if (t >= 1) {
      item.obj.position.copy(item.finalPos)
      item.obj.scale.copy(item.finalScale)
      animatedProps.splice(i, 1)
    }
  }
}

const createRoomInRandomBlankSlot = categoryName => {
  const trimmed = String(categoryName || '').trim()
  if (!trimmed) return { ok: false, message: '請輸入房間分類名稱。' }

  const exists = selectableRooms.value.some(r => r.id === trimmed || r.name === trimmed)
  if (exists) {
    return { ok: false, message: '此房間分類已存在。' }
  }

  const occupiedSlots = new Set(selectableRooms.value.map(r => r.slotIndex))
  const blankSlots = roomSlots.filter(s => !occupiedSlots.has(s.slotIndex))
  if (!blankSlots.length) {
    return { ok: false, message: '目前沒有空白房間可建立新房間。' }
  }

  const chosenSlot = blankSlots[Math.floor(Math.random() * blankSlots.length)]
  const chosenAccent = SPECTRUM_ACCENTS[Math.floor(Math.random() * SPECTRUM_ACCENTS.length)]

  slotAssignmentByName.set(trimmed, chosenSlot.slotIndex)
  assignedRoomAccents.set(trimmed, chosenAccent)

  const newRoomMeta = {
    name: trimmed,
    slotIndex: chosenSlot.slotIndex,
    accent: chosenAccent
  }

  emit('room-created', newRoomMeta)

  watch(
    () => props.customRooms,
    () => {
      rebuildFloorplan()
      buildGameBoxes()
      triggerBuildAndPopulateSequence()
    },
    { once: true, deep: true }
  )

  return { ok: true, room: newRoomMeta }
}

const initThree = () => {
  const container = containerRef.value
  if (!container) return

  const bounds = computeFloorplanBounds()
  targetLookAt.copy(bounds.center)
  targetCamPos.set(bounds.center.x + 18.5, bounds.center.y + 17.5, bounds.center.z + 20.5)

  scene = new THREE.Scene()
  scene.background = createBlackGradientSkyTexture()

  camera = new THREE.PerspectiveCamera(
    35,
    container.clientWidth / container.clientHeight,
    0.1,
    1000
  )
  camera.position.copy(targetCamPos)

  renderer = new THREE.WebGLRenderer({
    antialias: true,
    powerPreference: 'high-performance'
  })
  renderer.setClearColor(palette.bg, 1)
  renderer.setSize(container.clientWidth, container.clientHeight)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type = THREE.PCFShadowMap
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 1.0

  container.appendChild(renderer.domElement)

  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.065
  controls.rotateSpeed = 0.72
  controls.zoomSpeed = 0.95
  controls.target.copy(targetLookAt)
  controls.minPolarAngle = 0.2
  controls.maxPolarAngle = MAX_POLAR_ANGLE
  controls.minDistance = 0.1
  controls.maxDistance = 85

  controls.addEventListener('start', () => {
    isTransitioning = false
  })

  scene.add(createInfiniteLargeGridPlane())

  const hemiLight = new THREE.HemisphereLight(0x94a3b8, 0x334155, 5)
  hemiLight.position.set(0, 30, 0)
  scene.add(hemiLight)

  const dirLight = new THREE.DirectionalLight(0xe2e8f0, 0.78)
  dirLight.position.set(16, 26, 20)
  dirLight.castShadow = true
  dirLight.shadow.mapSize.width = 2048
  dirLight.shadow.mapSize.height = 2048
  dirLight.shadow.bias = -0.0004
  const d = 24
  dirLight.shadow.camera.left = -d
  dirLight.shadow.camera.right = d
  dirLight.shadow.camera.top = d
  dirLight.shadow.camera.bottom = -d
  scene.add(dirLight)

  rebuildFloorplan()
  buildGameBoxes()
  buildOuterTrainsAroundFloorplan()
  triggerBuildAndPopulateSequence()

  raycaster = new THREE.Raycaster()
  mouse = new THREE.Vector2()

  window.addEventListener('resize', onWindowResize)
  window.addEventListener('keydown', onKeyDown)
  window.addEventListener('keyup', onKeyUp)
  window.addEventListener('pointermove', onPointerMove)
  window.addEventListener('pointerup', onPointerUp)
  renderer.domElement.addEventListener('pointerdown', onPointerDown)

  animate()
}

const resolveCircleObstacles = (posVec, radius = PLAYER_RADIUS) => {
  const maxBoundX = (ROOM_W * COLS + CORRIDOR_W) / 2 - radius - 0.15
  const maxBoundZ = (ROOM_D * ROWS) / 2 - radius - 0.15

  posVec.x = THREE.MathUtils.clamp(posVec.x, -maxBoundX, maxBoundX)
  posVec.z = THREE.MathUtils.clamp(posVec.z, -maxBoundZ, maxBoundZ)

  for (const box of staticObstacles) {
    const closestX = THREE.MathUtils.clamp(posVec.x, box.minX, box.maxX)
    const closestZ = THREE.MathUtils.clamp(posVec.z, box.minZ, box.maxZ)
    const dx = posVec.x - closestX
    const dz = posVec.z - closestZ
    const distSq = dx * dx + dz * dz

    if (distSq < radius * radius) {
      const dist = Math.sqrt(distSq)
      if (dist > 0.0001) {
        const push = radius - dist + 0.015
        posVec.x += (dx / dist) * push
        posVec.z += (dz / dist) * push
      } else {
        const penLeft = Math.abs(posVec.x - box.minX)
        const penRight = Math.abs(box.maxX - posVec.x)
        const penTop = Math.abs(posVec.z - box.minZ)
        const penBottom = Math.abs(box.maxZ - posVec.z)
        const minPen = Math.min(penLeft, penRight, penTop, penBottom)
        if (minPen === penLeft) posVec.x = box.minX - radius - 0.015
        else if (minPen === penRight) posVec.x = box.maxX + radius + 0.015
        else if (minPen === penTop) posVec.z = box.minZ - radius - 0.015
        else posVec.z = box.maxZ + radius + 0.015
      }
    }
  }
}

const enforceAbovePlaneCameraConstraint = () => {
  if (!camera || !controls) return

  if (viewMode.value === 'walk') {
    controls.minPolarAngle = 0.001
    controls.maxPolarAngle = Math.PI - 0.001
    return
  }

  controls.minPolarAngle = 0.2
  controls.maxPolarAngle = MAX_POLAR_ANGLE

  if (camera.position.y < 0.5) {
    camera.position.y = 0.5
  }
  if (controls.target.y < 0.0) {
    controls.target.y = 0.0
  }
}

const updateRoamingCharacters = () => {
  roamingCharacters.forEach(ch => {
    if (ch.isGrabbed) {
      ch.mesh.position.y = THREE.MathUtils.lerp(ch.mesh.position.y, 0.28, 0.25)
      ch.leftLeg.rotation.x = 0.35
      ch.rightLeg.rotation.x = -0.35
      return
    }

    if (ch.mesh.position.y > 0.001) {
      ch.mesh.position.y = THREE.MathUtils.lerp(ch.mesh.position.y, 0, 0.28)
      if (ch.mesh.position.y < 0.005) ch.mesh.position.y = 0
    }

    if (ch.pauseTimer > 0) {
      ch.pauseTimer -= 0.016
      ch.leftLeg.rotation.x = THREE.MathUtils.lerp(ch.leftLeg.rotation.x, 0, 0.2)
      ch.rightLeg.rotation.x = THREE.MathUtils.lerp(ch.rightLeg.rotation.x, 0, 0.2)
      return
    }

    const dx = ch.targetX - ch.mesh.position.x
    const dz = ch.targetZ - ch.mesh.position.z
    const dist = Math.hypot(dx, dz)

    if (dist < 0.1) {
      const nextPt = pickFreeRoamTarget(ch)
      ch.targetX = nextPt.x
      ch.targetZ = nextPt.z
      ch.pauseTimer = THREE.MathUtils.randFloat(0.2, 0.65)
      ch.stuckTimer = 0
      return
    }

    const dirX = dx / dist
    const dirZ = dz / dist

    const prevWorld = new THREE.Vector3(
      ch.roomCenterX + ch.mesh.position.x,
      0,
      ch.roomCenterZ + ch.mesh.position.z
    )

    const candidates = [
      { x: dirX * ch.speed, z: dirZ * ch.speed },
      { x: -dirZ * ch.speed, z: dirX * ch.speed },
      { x: dirZ * ch.speed, z: -dirX * ch.speed },
      { x: (dirX - dirZ * 0.7) * ch.speed, z: (dirZ + dirX * 0.7) * ch.speed },
      { x: (dirX + dirZ * 0.7) * ch.speed, z: (dirZ - dirX * 0.7) * ch.speed }
    ]

    let bestMove = null
    let bestScore = -Infinity

    for (const cand of candidates) {
      const testWorld = new THREE.Vector3(prevWorld.x + cand.x, 0, prevWorld.z + cand.z)
      resolveCircleObstacles(testWorld, ch.radius)
      const moveX = testWorld.x - prevWorld.x
      const moveZ = testWorld.z - prevWorld.z
      const moveLen = Math.hypot(moveX, moveZ)
      if (moveLen > ch.speed * 0.2) {
        const alignScore = (moveX * dirX + moveZ * dirZ) + moveLen * 0.5
        if (alignScore > bestScore) {
          bestScore = alignScore
          bestMove = { x: moveX, z: moveZ, len: moveLen }
        }
      }
    }

    if (!bestMove) {
      ch.stuckTimer += 0.016
      if (ch.stuckTimer > 0.22) {
        const nextPt = pickFreeRoamTarget(ch)
        ch.targetX = nextPt.x
        ch.targetZ = nextPt.z
        ch.stuckTimer = 0
      }
      ch.leftLeg.rotation.x = THREE.MathUtils.lerp(ch.leftLeg.rotation.x, 0, 0.2)
      ch.rightLeg.rotation.x = THREE.MathUtils.lerp(ch.rightLeg.rotation.x, 0, 0.2)
      return
    }

    ch.stuckTimer = 0
    ch.mesh.position.x = THREE.MathUtils.clamp(
      ch.mesh.position.x + bestMove.x,
      -ROOM_W / 2 + 0.35,
      ROOM_W / 2 - 0.35
    )
    ch.mesh.position.z = THREE.MathUtils.clamp(
      ch.mesh.position.z + bestMove.z,
      -ROOM_D / 2 + 0.35,
      ROOM_D / 2 - 0.35
    )
    ch.mesh.rotation.y = Math.atan2(bestMove.x, bestMove.z)

    ch.walkPhase += 0.22
    const swing = Math.sin(ch.walkPhase) * 0.55
    ch.leftLeg.rotation.x = swing
    ch.rightLeg.rotation.x = -swing
  })
}

const playBuildAnimation = () => {
  triggerBuildAndPopulateSequence()
}

const shuffleOuterRooms = () => {
  assignedRoomAccents.clear()
  rebuildFloorplan()
  buildGameBoxes()
  buildOuterTrainsAroundFloorplan()
  triggerBuildAndPopulateSequence()
}

const clearShowcaseImmediately = () => {
  if (showcaseMeshGroup && scene) {
    scene.remove(showcaseMeshGroup)
    showcaseMeshGroup = null
  }
  if (showcaseSourceItem) {
    showcaseSourceItem.group.visible = true
    showcaseSourceItem = null
  }
  showcaseReturnPos = null
  isReturningShowcase = false
  isDraggingShowcase = false
  showcaseGame.value = null
  if (controls) controls.enabled = true
  if (viewMode.value === 'showcase') viewMode.value = modeBeforeShowcase
}

const animateReturnShowcase = () => {
  if (!showcaseMeshGroup) {
    clearShowcaseImmediately()
    return
  }
  showcaseGame.value = null
  isDraggingShowcase = false
  isReturningShowcase = true
  if (showcaseSourceItem) {
    const pos = new THREE.Vector3()
    showcaseSourceItem.group.getWorldPosition(pos)
    showcaseReturnPos = pos.add(new THREE.Vector3(0, 0.2, 0))
  } else {
    showcaseReturnPos = showcaseMeshGroup.position.clone()
  }
  if (controls) controls.enabled = true
  viewMode.value = modeBeforeShowcase
}

const computeSafeShowcaseTargetPos = () => {
  const camDir = new THREE.Vector3()
  camera.getWorldDirection(camDir)
  const camRight = new THREE.Vector3().crossVectors(camDir, camera.up).normalize()

  const candidate = camera.position
    .clone()
    .addScaledVector(camDir, 1.35)
    .addScaledVector(camRight, -0.18)

  candidate.y = THREE.MathUtils.clamp(candidate.y, 0.45, WALL_HEIGHT - 0.32)

  const maxX = (ROOM_W * COLS + CORRIDOR_W) / 2 - 0.5
  const maxZ = (ROOM_D * ROWS) / 2 - 0.5
  candidate.x = THREE.MathUtils.clamp(candidate.x, -maxX, maxX)
  candidate.z = THREE.MathUtils.clamp(candidate.z, -maxZ, maxZ)

  const currentRoom = selectableRooms.value.find(
    r =>
      Math.abs(camera.position.x - r.pos.x) <= ROOM_W / 2 + 0.3 &&
      Math.abs(camera.position.z - r.pos.z) <= ROOM_D / 2 + 0.3
  )
  if (currentRoom) {
    const roomPadX = ROOM_W / 2 - 0.42
    const roomPadZ = ROOM_D / 2 - 0.42
    candidate.x = THREE.MathUtils.clamp(
      candidate.x,
      currentRoom.pos.x - roomPadX,
      currentRoom.pos.x + roomPadX
    )
    candidate.z = THREE.MathUtils.clamp(
      candidate.z,
      currentRoom.pos.z - roomPadZ,
      currentRoom.pos.z + roomPadZ
    )
  }

  return candidate
}

const triggerGameShowcase = (game, clickedObj) => {
  if (viewMode.value !== 'showcase') modeBeforeShowcase = viewMode.value
  clearShowcaseImmediately()

  showcaseGame.value = game
  viewMode.value = 'showcase'

  const sourceItem = gameBoxMeshes.find(m => m.gameId === game.id)
  const startPos = new THREE.Vector3()
  if (sourceItem) {
    showcaseSourceItem = sourceItem
    sourceItem.group.getWorldPosition(startPos)
    startPos.y += 0.15
    sourceItem.group.visible = false
  } else if (clickedObj) {
    clickedObj.getWorldPosition(startPos)
  }

  showcaseMeshGroup = createBoxVisual(game, 0.42, 0.5, 0.14)
  showcaseMeshGroup.position.copy(startPos)
  showcaseMeshGroup.scale.set(0.45, 0.45, 0.45)

  showcaseTargetPos.copy(computeSafeShowcaseTargetPos())

  const lookMatrix = new THREE.Matrix4().lookAt(camera.position, showcaseTargetPos, camera.up)
  showcaseMeshGroup.quaternion.setFromRotationMatrix(lookMatrix)

  scene.add(showcaseMeshGroup)
  controls.enabled = false
}

const applyOverviewCamera = () => {
  modeBeforeShowcase = 'overview'
  clearShowcaseImmediately()
  viewMode.value = 'overview'
  menuOpen.value = false
  isTransitioning = true

  if (controls) {
    controls.minDistance = 4
    controls.maxDistance = 85
    controls.minPolarAngle = 0.2
    controls.maxPolarAngle = MAX_POLAR_ANGLE
  }

  const bounds = computeFloorplanBounds()
  targetLookAt.copy(bounds.center)
  targetCamPos.set(bounds.center.x + 18.5, bounds.center.y + 17.5, bounds.center.z + 20.5)
}

const returnToOverview = () => {
  activeRoomId.value = ''
  applyOverviewCamera()
  emit('reset-overview')
}

const focusTopDownOnRoom = category => {
  const cfg = selectableRooms.value.find(r => r.id === category)
  if (!cfg) return

  clearShowcaseImmediately()
  activeRoomId.value = cfg.id
  menuOpen.value = false
  isTransitioning = true

  if (controls) {
    controls.minPolarAngle = 0.2
    controls.maxPolarAngle = MAX_POLAR_ANGLE
  }

  targetLookAt.set(cfg.pos.x, 0.2, cfg.pos.z)
  targetCamPos.set(cfg.pos.x, 9.2, cfg.pos.z + 2.2)
}

const enterWalkIntoRoom = category => {
  const list = selectableRooms.value
  if (!list.length) return

  const targetRoom =
    list.find(r => r.id === category) ||
    list.find(r => r.id === activeRoomId.value) ||
    list[0]

  clearShowcaseImmediately()
  viewMode.value = 'walk'
  activeRoomId.value = targetRoom.id
  menuOpen.value = false
  isTransitioning = true

  if (controls) {
    controls.minDistance = 0.2
    controls.maxDistance = 2.5
    controls.minPolarAngle = 0.001
    controls.maxPolarAngle = Math.PI - 0.001
  }

  const startPos = new THREE.Vector3(targetRoom.pos.x - 0.65, WALK_EYE_HEIGHT, targetRoom.pos.z + 1.05)
  const lookTarget = new THREE.Vector3(targetRoom.pos.x - 0.45, WALK_EYE_HEIGHT * 0.92, targetRoom.pos.z - 0.45)

  targetCamPos.copy(startPos)
  targetLookAt.copy(lookTarget)

  if (props.selectedCategory !== targetRoom.id) {
    emit('select-category', targetRoom.id)
  }
}

const handleSelectRoomFromMenu = roomId => {
  menuOpen.value = false
  enterWalkIntoRoom(roomId)
}

const focusIsland = category => {
  if (!category || category === '全部分類') {
    applyOverviewCamera()
    return
  }
  if (viewMode.value === 'walk') {
    enterWalkIntoRoom(category)
  } else {
    focusTopDownOnRoom(category)
  }
}

watch(
  () => props.selectedCategory,
  cat => {
    if (viewMode.value !== 'showcase') focusIsland(cat)
  }
)

watch(
  () => [props.games, props.reservations, props.customRooms],
  () => {
    rebuildFloorplan()
    buildGameBoxes()
    buildOuterTrainsAroundFloorplan()
    triggerBuildAndPopulateSequence()
    if (showcaseGame.value) {
      const found = (props.games || []).find(g => g.id === showcaseGame.value.id)
      if (found) showcaseGame.value = found
      else clearShowcaseImmediately()
    }
  },
  { deep: true }
)

const canClickGameBoxForDetail = () => {
  return viewMode.value === 'walk' && Boolean(activeRoomId.value)
}

const updateMouseNDC = event => {
  const rect = renderer.domElement.getBoundingClientRect()
  mouse.x = ((event.clientX - rect.left) / rect.width) * 2 - 1
  mouse.y = -((event.clientY - rect.top) / rect.height) * 2 + 1
}

const onPointerDown = event => {
  if (!renderer || !camera) return
  pointerDownPos = { x: event.clientX, y: event.clientY }
  updateMouseNDC(event)
  raycaster.setFromCamera(mouse, camera)

  if (viewMode.value === 'showcase' && showcaseMeshGroup) {
    const hits = raycaster.intersectObjects(showcaseMeshGroup.children, true)
    if (hits.length > 0) {
      isDraggingShowcase = true
      prevPointer = { x: event.clientX, y: event.clientY }
    } else {
      animateReturnShowcase()
    }
    return
  }

  const charMeshes = roamingCharacters.map(c => c.mesh)
  const charHits = raycaster.intersectObjects(charMeshes, true)
  if (charHits.length > 0) {
    let obj = charHits[0].object
    while (obj && !obj.userData?.charItem) obj = obj.parent
    const charItem = obj?.userData?.charItem
    if (charItem) {
      draggedCharacter = charItem
      charItem.isGrabbed = true
      charItem.pauseTimer = 0
      charItem.stuckTimer = 0
      if (controls) controls.enabled = false

      const worldPos = new THREE.Vector3()
      charItem.mesh.getWorldPosition(worldPos)
      dragPlane.set(new THREE.Vector3(0, 1, 0), -worldPos.y)
      const hitPt = new THREE.Vector3()
      if (raycaster.ray.intersectPlane(dragPlane, hitPt)) {
        dragOffset.subVectors(worldPos, hitPt)
      } else {
        dragOffset.set(0, 0, 0)
      }
      return
    }
  }
}

const onPointerMove = event => {
  if (draggedCharacter && renderer && camera) {
    updateMouseNDC(event)
    raycaster.setFromCamera(mouse, camera)
    const hitPt = new THREE.Vector3()
    if (raycaster.ray.intersectPlane(dragPlane, hitPt)) {
      const nextWorld = hitPt.add(dragOffset)
      resolveCircleObstacles(nextWorld, draggedCharacter.radius)
      const localX = THREE.MathUtils.clamp(
        nextWorld.x - draggedCharacter.roomCenterX,
        -ROOM_W / 2 + 0.35,
        ROOM_W / 2 - 0.35
      )
      const localZ = THREE.MathUtils.clamp(
        nextWorld.z - draggedCharacter.roomCenterZ,
        -ROOM_D / 2 + 0.35,
        ROOM_D / 2 - 0.35
      )
      draggedCharacter.mesh.position.x = localX
      draggedCharacter.mesh.position.z = localZ
    }
    return
  }

  if (!isDraggingShowcase || !showcaseMeshGroup) return
  const dx = event.clientX - prevPointer.x
  const dy = event.clientY - prevPointer.y
  prevPointer = { x: event.clientX, y: event.clientY }
  showcaseMeshGroup.rotation.y += dx * 0.012
  showcaseMeshGroup.rotation.x += dy * 0.012
}

const onPointerUp = event => {
  if (draggedCharacter) {
    const releasedChar = draggedCharacter
    releasedChar.isGrabbed = false
    releasedChar.pauseTimer = 0.15
    releasedChar.stuckTimer = 0
    const nextPt = pickFreeRoamTarget(releasedChar)
    releasedChar.targetX = nextPt.x
    releasedChar.targetZ = nextPt.z
    draggedCharacter = null
    if (controls && viewMode.value !== 'showcase') {
      controls.enabled = true
    }
    return
  }

  const moved = Math.hypot(event.clientX - pointerDownPos.x, event.clientY - pointerDownPos.y)
  isDraggingShowcase = false
  if (moved > 6 || viewMode.value === 'showcase' || !renderer || !camera) return

  updateMouseNDC(event)
  raycaster.setFromCamera(mouse, camera)

  if (canClickGameBoxForDetail()) {
    const boxHits = raycaster.intersectObjects(gameBoxMeshes.map(i => i.group), true)
    if (boxHits.length > 0) {
      let obj = boxHits[0].object
      while (obj && !obj.userData?.type) obj = obj.parent
      if (obj?.userData?.type === 'game') {
        triggerGameShowcase(obj.userData.gameData, obj)
        return
      }
    }
  }

  const roomHits = raycaster.intersectObjects(Object.values(roomGroups).flatMap(g => g.children), true)
  if (roomHits.length > 0) {
    let obj = roomHits[0].object
    while (obj && !obj.userData?.category) obj = obj.parent
    if (obj?.userData?.category) {
      const cat = obj.userData.category
      emit('select-category', cat)
      if (viewMode.value === 'overview') {
        focusTopDownOnRoom(cat)
      } else if (viewMode.value === 'walk') {
        enterWalkIntoRoom(cat)
      }
    }
  }
}

const onKeyDown = e => {
  if (e.key === 'Escape') {
    if (viewMode.value === 'showcase') {
      animateReturnShowcase()
      return
    }
    if (menuOpen.value) {
      menuOpen.value = false
    }
  }
  pressedKeys.add(e.key.toLowerCase())
}

const onKeyUp = e => {
  pressedKeys.delete(e.key.toLowerCase())
}

const updateWalkInRoomControls = () => {
  if (viewMode.value !== 'walk' || !camera || !controls) return

  const forward = new THREE.Vector3()
  camera.getWorldDirection(forward)
  forward.y = 0
  if (forward.lengthSq() > 0.0001) forward.normalize()

  const right = new THREE.Vector3().crossVectors(forward, camera.up).normalize()
  const move = new THREE.Vector3()

  if (pressedKeys.has('w') || pressedKeys.has('arrowup')) move.add(forward)
  if (pressedKeys.has('s') || pressedKeys.has('arrowdown')) move.sub(forward)
  if (pressedKeys.has('d') || pressedKeys.has('arrowright')) move.add(right)
  if (pressedKeys.has('a') || pressedKeys.has('arrowleft')) move.sub(right)

  const beforeCam = camera.position.clone()

  if (move.lengthSq() > 0) {
    isTransitioning = false
    move.normalize().multiplyScalar(WALK_SPEED)
    camera.position.x += move.x
    camera.position.z += move.z
  }

  resolveCircleObstacles(camera.position, PLAYER_RADIUS)

  const deltaX = camera.position.x - beforeCam.x
  const deltaZ = camera.position.z - beforeCam.z
  controls.target.x += deltaX
  controls.target.z += deltaZ
}

const animate = () => {
  animationId = requestAnimationFrame(animate)

  updateBuildAndPopulateAnimation(0.016)
  updateRoamingCharacters()
  updateOuterTrains(0.016)

  if (showcaseMeshGroup) {
    if (isReturningShowcase && showcaseReturnPos) {
      showcaseMeshGroup.position.lerp(showcaseReturnPos, 0.15)
      showcaseMeshGroup.scale.lerp(new THREE.Vector3(0.45, 0.45, 0.45), 0.15)
      if (showcaseMeshGroup.position.distanceTo(showcaseReturnPos) < 0.08) {
        clearShowcaseImmediately()
      }
    } else {
      showcaseTargetPos.copy(computeSafeShowcaseTargetPos())
      showcaseMeshGroup.position.lerp(showcaseTargetPos, 0.14)
      showcaseMeshGroup.scale.lerp(new THREE.Vector3(0.82, 0.82, 0.82), 0.14)
      if (!isDraggingShowcase) showcaseMeshGroup.rotation.y += 0.006
    }
  }

  updateWalkInRoomControls()

  if (isTransitioning) {
    camera.position.lerp(targetCamPos, 0.075)
    controls.target.lerp(targetLookAt, 0.075)
    if (camera.position.distanceTo(targetCamPos) < 0.04) {
      isTransitioning = false
    }
  }

  controls.update()
  enforceAbovePlaneCameraConstraint()
  if (viewMode.value === 'walk') {
    resolveCircleObstacles(camera.position, PLAYER_RADIUS)
  }
  renderer.render(scene, camera)
}

const onWindowResize = () => {
  if (!containerRef.value) return
  camera.aspect = containerRef.value.clientWidth / containerRef.value.clientHeight
  camera.updateProjectionMatrix()
  renderer.setSize(containerRef.value.clientWidth, containerRef.value.clientHeight)
}

onMounted(() => {
  initThree()
})

onUnmounted(() => {
  cancelAnimationFrame(animationId)
  clearShowcaseImmediately()
  window.removeEventListener('resize', onWindowResize)
  window.removeEventListener('keydown', onKeyDown)
  window.removeEventListener('keyup', onKeyUp)
  window.removeEventListener('pointermove', onPointerMove)
  window.removeEventListener('pointerup', onPointerUp)
  renderer?.dispose()
})

defineExpose({
  focusIsland,
  enterWalkMode: enterWalkIntoRoom,
  returnToOverview,
  playBuildAnimation,
  shuffleOuterRooms,
  createRoomInRandomBlankSlot
})
</script>

<template>
  <div
    class="island-wrapper"
    :class="currentRole === 'admin' ? 'role-admin-ui' : 'role-user-ui'"
  >
    <div ref="containerRef" class="three-canvas"></div>

    <div class="top-left-controls">
      <button
        type="button"
        class="hamburger-btn"
        :class="{ active: menuOpen }"
        aria-label="開啟分類選單"
        @click="menuOpen = !menuOpen"
      >
        <span class="bar"></span>
        <span class="bar"></span>
        <span class="bar"></span>
      </button>

      <button
        type="button"
        class="overview-btn"
        :class="{ active: viewMode === 'overview' }"
        @click="returnToOverview"
      >
        全景
      </button>

      <button
        type="button"
        class="overview-btn"
        :class="{ active: viewMode === 'walk' }"
        @click="enterWalkIntoRoom(activeRoomId)"
      >
        走進房間
      </button>

      <button
        v-if="currentRole === 'admin'"
        type="button"
        class="map-add-room-btn"
        @click="emit('open-add-room')"
      >
        新增房間
      </button>

      <button
        v-if="currentRole === 'admin'"
        type="button"
        class="map-delete-room-btn"
        @click="emit('open-delete-room', activeRoomId)"
      >
        刪除房間
      </button>

      <Transition name="menu-pop">
        <div v-if="menuOpen" class="floating-category-menu">
          <div class="menu-header">
            <span>快速切換房間</span>
            <button type="button" class="menu-close" @click="menuOpen = false">×</button>
          </div>
          <div class="menu-list">
            <button
              v-for="room in selectableRooms"
              :key="room.id"
              type="button"
              class="menu-item-btn"
              :class="{ selected: activeRoomId === room.id && viewMode === 'walk' }"
              @click="handleSelectRoomFromMenu(room.id)"
            >
              <span
                class="room-swatch"
                :style="{ backgroundColor: '#' + room.accent.toString(16).padStart(6, '0') }"
              ></span>
              <span class="room-label">{{ room.code }} {{ room.name }}</span>
            </button>
          </div>
        </div>
      </Transition>
    </div>

    <div class="legend-box">
      <span class="legend-item">
        <i class="dot avail"></i>
        可預約
      </span>
      <span class="legend-item">
        <i class="dot resv"></i>
        已預約
      </span>
    </div>

    <!-- 走進房間視角中，點擊桌遊盒子的詳細資料彈窗：深色半透明 -->
    <aside v-if="showcaseGame" class="showcase-detail-drawer">
      <div class="drawer-header">
        <span class="drawer-category">{{ showcaseGame.category }}</span>
        <button type="button" class="drawer-close" @click="animateReturnShowcase">×</button>
      </div>

      <h3 class="drawer-title">{{ showcaseGame.name }}</h3>

      <div class="drawer-meta">
        <span :class="['status-pill', isGameReserved(showcaseGame) ? 'reserved' : 'available']">
          {{ isGameReserved(showcaseGame) ? '已預約' : '可預約' }}
        </span>
        <span class="player-pill">{{ showcaseGame.minPlayers }} - {{ showcaseGame.maxPlayers }} 人</span>
      </div>

      <p class="drawer-desc">{{ showcaseGame.description || '暫無桌遊簡介。' }}</p>

      <div v-if="showcaseGame.features?.length" class="drawer-features">
        <div class="features-label">遊戲亮點</div>
        <ul>
          <li v-for="(feat, idx) in showcaseGame.features" :key="idx">{{ feat }}</li>
        </ul>
      </div>

      <div class="drawer-actions">
        <template v-if="currentRole === 'admin'">
          <button
            type="button"
            class="btn-edit"
            @click="() => {
              const g = showcaseGame
              clearShowcaseImmediately()
              $emit('edit-game', g)
            }"
          >
            編輯
          </button>
          <button
            type="button"
            class="btn-delete"
            @click="() => {
              const id = showcaseGame.id
              clearShowcaseImmediately()
              $emit('delete-game', id)
            }"
          >
            刪除
          </button>
        </template>

        <template v-else>
          <button
            type="button"
            class="btn-reserve"
            :disabled="isGameReserved(showcaseGame)"
            @click="() => {
              const g = showcaseGame
              clearShowcaseImmediately()
              $emit('reserve-game', g)
            }"
          >
            {{ isGameReserved(showcaseGame) ? '不可預約' : '立即預約' }}
          </button>
        </template>
      </div>
    </aside>

    <div v-if="!showcaseGame" class="hint-box">
      <strong v-if="viewMode === 'walk'">
        走進房間視角
      </strong>
      <strong v-else>
        全景視角{{ activeRoomId ? `（上帝聚焦：${activeRoomId}）` : '' }}
      </strong>
      <p v-if="viewMode === 'walk'">
        使用 WASD 或方向鍵走動，小人可拖曳自由擺放，點擊桌遊可查看詳情。
      </p>
      <p v-else>
        點擊以聚焦該房間，小人可拖曳自由擺放。
      </p>
    </div>
  </div>
</template>

<style scoped>
.role-user-ui {
  --ui-accent: #000000a0;
  --ui-light: rgba(255, 255, 255, 0.24);
}

.role-admin-ui {
  --ui-accent: #e11d48;
  --ui-light: rgba(225, 29, 72, 0.24);
}

.island-wrapper {
  position: relative;
  width: 100%;
  height: calc(100vh - 170px);
  min-height: 560px;
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 24px;
  overflow: hidden;
  background: linear-gradient(180deg, #030407 0%, #0b0f19 55%, #1e293b 100%);
  box-shadow: 0 16px 36px rgba(15, 23, 42, 0.24);
  user-select: none;
}

.three-canvas {
  position: relative;
  z-index: 1;
  width: 100%;
  height: 100%;
  cursor: grab;
}

.three-canvas:active {
  cursor: grabbing;
}

.top-left-controls {
  position: absolute;
  top: 16px;
  left: 16px;
  z-index: 25;
  display: flex;
  align-items: center;
  gap: 8px;
}

.hamburger-btn {
  width: 38px;
  height: 36px;
  border-radius: 12px;
  background: rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(2px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  display: inline-flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 4px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.hamburger-btn:hover,
.hamburger-btn.active {
  background: var(--ui-accent);
  border-color: rgba(255, 255, 255, 0.2);
}

.hamburger-btn .bar {
  width: 16px;
  height: 2px;
  background: #ffffff;
  border-radius: 2px;
}

.overview-btn {
  background: rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(2px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: #ffffff;
  padding: 8px 16px;
  border-radius: 999px;
  font-size: 0.82rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.2s ease;
}

.overview-btn:hover,
.overview-btn.active {
  background: var(--ui-accent);
  border-color: rgb(255, 255, 255);
  color: #ffffff;
}

.map-add-room-btn,
.map-delete-room-btn {
  background: rgba(190, 18, 60, 0.82);
  backdrop-filter: blur(2px);
  border: 1px solid #fda4af;
  color: #ffffff;
  padding: 8px 16px;
  border-radius: 999px;
  font-size: 0.82rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.2s ease;
}

.map-add-room-btn:hover,
.map-delete-room-btn:hover {
  background: #be123c;
  border-color: #ffffff;
}

.floating-category-menu {
  position: absolute;
  top: 46px;
  left: 0;
  width: 216px;
  background: rgba(29, 29, 29, 0.5);
  backdrop-filter: blur(2px);
  border: 1px solid rgba(255, 255, 255, 0.22);
  border-radius: 16px;
  padding: 10px;
  box-shadow: 0 14px 28px rgba(0, 0, 0, 0.45);
  color: #ffffff;
  z-index: 40;
  transform-origin: top left;
}

.menu-pop-enter-active,
.menu-pop-leave-active {
  transition: opacity 0.24s cubic-bezier(0.22, 1, 0.36, 1),
    transform 0.24s cubic-bezier(0.22, 1, 0.36, 1);
}

.menu-pop-enter-from,
.menu-pop-leave-to {
  opacity: 0;
  transform: translateY(-8px) scale(0.96);
}

.menu-pop-enter-to,
.menu-pop-leave-from {
  opacity: 1;
  transform: translateY(0) scale(1);
}

.menu-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.78rem;
  font-weight: 800;
  color: #ffffff;
  padding: 2px 6px 8px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.18);
  margin-bottom: 6px;
}

.menu-close {
  border: none;
  background: transparent;
  font-size: 1.05rem;
  color: #ffffff;
  cursor: pointer;
  line-height: 1;
}

.menu-close:hover {
  color: #ffffff;
}

/* 快速選擇菜單不顯示卷軸 */
.menu-list {
  display: flex;
  flex-direction: column;
  gap: 4px;
  max-height: none;
  overflow: visible;
  scrollbar-width: none;
  -ms-overflow-style: none;
}

.menu-list::-webkit-scrollbar {
  display: none;
}

.menu-item-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  width: 100%;
  text-align: left;
  padding: 7px 10px;
  border-radius: 10px;
  border: 1px solid transparent;
  background: rgba(0, 0, 0, 0);
  color: #ffffff;
  font-size: 0.8rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.18s ease;
}

.menu-item-btn:hover,
.menu-item-btn.selected {
  background: var(--ui-light);
  color: #ffffff;
}

.room-label {
  color: #ffffff;
}

.room-swatch {
  width: 10px;
  height: 10px;
  border-radius: 999px;
  flex-shrink: 0;
}

.legend-box {
  position: absolute;
  top: 16px;
  right: 16px;
  z-index: 20;
  display: flex;
  gap: 12px;
  background: rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(2px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  padding: 8px 16px;
  border-radius: 999px;
  font-size: 0.78rem;
  font-weight: 700;
  color: #ffffff;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 6px;
}

.dot {
  width: 9px;
  height: 9px;
  border-radius: 999px;
  display: inline-block;
}

.dot.avail {
  background: #34d399;
}

.dot.resv {
  background: #fb7185;
}

/* 走進房間視角點擊桌遊盒子的詳細資料彈窗：深色半透明 */
.showcase-detail-drawer {
  position: absolute;
  top: 62px;
  right: 18px;
  bottom: 18px;
  z-index: 30;
  width: 345px;
  max-width: calc(100vw - 36px);
  overflow-y: auto;
  background: rgba(37, 37, 37, 0.6);
  backdrop-filter: blur(2px);
  -webkit-backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.22);
  border-radius: 20px;
  padding: 18px;
  box-shadow: 0 14px 32px rgba(0, 0, 0, 0.45);
  display: flex;
  flex-direction: column;
  gap: 11px;
  color: #ffffff;
}

.drawer-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.drawer-category {
  font-size: 0.75rem;
  font-weight: 700;
  color: #ffffff;
  background: rgba(255, 255, 255, 0.16);
  padding: 4px 11px;
  border-radius: 999px;
}

.drawer-close {
  width: 30px;
  height: 30px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.25);
  background: rgba(0, 0, 0, 0.35);
  color: #ffffff;
  font-size: 1.15rem;
  cursor: pointer;
}

.drawer-title {
  margin: 0;
  font-size: 1.2rem;
  font-weight: 800;
  color: #ffffff;
}

.drawer-meta {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.status-pill {
  font-size: 0.74rem;
  font-weight: 700;
  padding: 3px 10px;
  border-radius: 999px;
}

.status-pill.available {
  background: rgba(16, 185, 129, 0.25);
  color: #6ee7b7;
}

.status-pill.reserved {
  background: rgba(244, 63, 94, 0.25);
  color: #fda4af;
}

.player-pill {
  font-size: 0.76rem;
  font-weight: 600;
  color: #f8fafc;
  background: rgba(255, 255, 255, 0.14);
  padding: 3px 10px;
  border-radius: 999px;
}

.drawer-desc {
  margin: 0;
  font-size: 0.86rem;
  line-height: 1.55;
  color: rgba(255, 255, 255, 0.9);
}

.drawer-features {
  background: rgba(0, 0, 0, 0.28);
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 14px;
  padding: 10px 12px;
}

.features-label {
  font-size: 0.74rem;
  font-weight: 700;
  color: rgba(255, 255, 255, 0.8);
  margin-bottom: 5px;
}

.drawer-features ul {
  margin: 0;
  padding-left: 16px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 0.8rem;
  color: #ffffff;
}

.drawer-actions {
  margin-top: auto;
  display: flex;
  gap: 8px;
  padding-top: 6px;
}

.btn-reserve,
.btn-edit,
.btn-delete {
  flex: 1;
  padding: 9px 14px;
  border-radius: 999px;
  font-size: 0.84rem;
  font-weight: 700;
  cursor: pointer;
}

.btn-reserve {
  background: var(--ui-accent);
  color: #ffffff;
  border: 1px solid rgba(255, 255, 255, 0.25);
}

.btn-reserve:disabled {
  background: rgba(100, 116, 139, 0.45);
  color: rgba(255, 255, 255, 0.55);
  cursor: not-allowed;
}

.btn-edit {
  background: rgba(255, 255, 255, 0.16);
  color: #ffffff;
  border: 1px solid rgba(255, 255, 255, 0.28);
}

.btn-delete {
  background: rgba(225, 29, 72, 0.45);
  color: #ffffff;
  border: 1px solid rgba(253, 164, 175, 0.45);
}

.hint-box {
  position: absolute;
  bottom: 16px;
  left: 16px;
  z-index: 20;
  background: rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(2px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  padding: 10px 16px;
  border-radius: 16px;
  font-size: 0.78rem;
  max-width: 460px;
  color: #ffffff;
}

.hint-box strong {
  display: block;
  margin-bottom: 2px;
  color: #ffffff;
}

.hint-box p {
  margin: 0;
  color: #ffffff;
}
</style>