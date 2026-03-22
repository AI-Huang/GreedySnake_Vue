<template>
  <div class="wrap">
    <header class="toolbar">
      <h1>GreedySnake_Vue</h1>
      <div class="controls">
        <button @click="onStart" :disabled="running">开始</button>
        <button @click="onPause" :disabled="!running">暂停</button>
        <button @click="onReset">重开</button>
        <label class="speed">
          速度：
          <select v-model.number="speedMs" :disabled="running">
            <option :value="220">慢</option>
            <option :value="140">正常</option>
            <option :value="90">快</option>
            <option :value="60">疾速</option>
          </select>
        </label>
        <div class="score">分数：{{ score }}</div>
      </div>
    </header>

    <main class="board">
      <canvas
        ref="canvasRef"
        :width="canvasWidth"
        :height="canvasHeight"
        tabindex="0"
        @click="focusCanvas"
      />
      <div v-if="gameOver" class="overlay">
        <div class="panel">
          <h2>游戏结束</h2>
          <p>分数：{{ score }}</p>
          <button @click="onReset">再来一局</button>
        </div>
      </div>
      <div v-else-if="!running" class="overlay hint">
        <div class="panel">
          <p>按 WASD / 方向键移动，空格键开始/暂停</p>
          <button @click="onStart">开始游戏</button>
        </div>
      </div>
    </main>

    <footer class="tips">
      • 键位：W/A/S/D 或 ↑/←/↓/→，空格：开始/暂停
    </footer>
  </div>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'

// 棋盘配置
const tile = 20 // 单元格像素
const cols = 25
const rows = 25
const canvasWidth = cols * tile
const canvasHeight = rows * tile

// 速度（毫秒/步）
const speedMs = ref(140)

// 游戏状态
const canvasRef = ref(null)
let ctx = null
const running = ref(false)
const gameOver = ref(false)
const score = ref(0)

// 蛇状态：数组从头到尾
let snake = [] // [{x, y}]
let dir = { x: 1, y: 0 } // 初始向右
let nextDir = { x: 1, y: 0 }
let food = { x: 10, y: 10 }
let timer = null

function initGame() {
  score.value = 0
  running.value = false
  gameOver.value = false
  dir = { x: 1, y: 0 }
  nextDir = { x: 1, y: 0 }
  // 初始三节蛇
  const startX = Math.floor(cols / 3)
  const startY = Math.floor(rows / 2)
  snake = [
    { x: startX + 2, y: startY },
    { x: startX + 1, y: startY },
    { x: startX + 0, y: startY },
  ]
  spawnFood()
  draw()
}

function spawnFood() {
  while (true) {
    const fx = Math.floor(Math.random() * cols)
    const fy = Math.floor(Math.random() * rows)
    const onSnake = snake.some((s) => s.x === fx && s.y === fy)
    if (!onSnake) {
      food = { x: fx, y: fy }
      break
    }
  }
}

function startLoop() {
  stopLoop()
  timer = setInterval(tick, speedMs.value)
  running.value = true
}

function stopLoop() {
  if (timer) {
    clearInterval(timer)
    timer = null
  }
  running.value = false
}

function onStart() {
  if (gameOver.value) initGame()
  startLoop()
  focusCanvas()
}

function onPause() {
  stopLoop()
}

function onReset() {
  stopLoop()
  initGame()
}

function tick() {
  // 更新方向（防止 180 度反向）
  dir = nextDir

  const head = snake[0]
  const nx = head.x + dir.x
  const ny = head.y + dir.y

  // 撞墙
  if (nx < 0 || nx >= cols || ny < 0 || ny >= rows) {
    gameOver.value = true
    stopLoop()
    draw()
    return
  }

  // 撞到自己
  if (snake.some((s) => s.x === nx && s.y === ny)) {
    gameOver.value = true
    stopLoop()
    draw()
    return
  }

  // 前进
  snake.unshift({ x: nx, y: ny })

  // 吃到食物
  if (nx === food.x && ny === food.y) {
    score.value += 1
    spawnFood()
  } else {
    snake.pop() // 未吃到则去尾
  }

  draw()
}

function draw() {
  if (!ctx) return
  // 背景
  ctx.fillStyle = '#111'
  ctx.fillRect(0, 0, canvasWidth, canvasHeight)

  // 画网格（淡色）
  ctx.strokeStyle = 'rgba(255,255,255,0.06)'
  ctx.lineWidth = 1
  for (let x = 0; x <= cols; x++) {
    ctx.beginPath()
    ctx.moveTo(x * tile + 0.5, 0)
    ctx.lineTo(x * tile + 0.5, canvasHeight)
    ctx.stroke()
  }
  for (let y = 0; y <= rows; y++) {
    ctx.beginPath()
    ctx.moveTo(0, y * tile + 0.5)
    ctx.lineTo(canvasWidth, y * tile + 0.5)
    ctx.stroke()
  }

  // 画食物
  drawCell(food.x, food.y, '#e74c3c')

  // 画蛇
  for (let i = snake.length - 1; i >= 0; i--) {
    const seg = snake[i]
    const isHead = i === 0
    drawCell(seg.x, seg.y, isHead ? '#2ecc71' : '#27ae60')
    if (isHead) {
      // 眼睛
      ctx.fillStyle = '#0b3'
      const cx = seg.x * tile
      const cy = seg.y * tile
      const eye = Math.max(2, Math.floor(tile / 6))
      const off = Math.floor(tile / 4)
      const ex1 = cx + (dir.x === 1 ? tile - off : dir.x === -1 ? off : off)
      const ey1 = cy + (dir.y === 1 ? tile - off : dir.y === -1 ? off : off)
      const ex2 = cx + (dir.x === 1 ? tile - off : dir.x === -1 ? off : tile - off)
      const ey2 = cy + (dir.y !== 0 ? (dir.y === 1 ? tile - off : off) : tile - off)
      ctx.fillRect(ex1 - eye / 2, ey1 - eye / 2, eye, eye)
      ctx.fillRect(ex2 - eye / 2, ey2 - eye / 2, eye, eye)
    }
  }

  if (gameOver.value) {
    // 半透明遮罩由模板 overlay 提供
  }
}

function drawCell(x, y, color) {
  const pad = 2
  ctx.fillStyle = color
  ctx.fillRect(x * tile + pad, y * tile + pad, tile - pad * 2, tile - pad * 2)
}

function handleKey(e) {
  const key = e.key
  if (key === ' ') {
    e.preventDefault()
    running.value ? onPause() : onStart()
    return
  }
  let nd = null
  switch (key) {
    case 'ArrowUp':
    case 'w':
    case 'W':
      nd = { x: 0, y: -1 }
      break
    case 'ArrowDown':
    case 's':
    case 'S':
      nd = { x: 0, y: 1 }
      break
    case 'ArrowLeft':
    case 'a':
    case 'A':
      nd = { x: -1, y: 0 }
      break
    case 'ArrowRight':
    case 'd':
    case 'D':
      nd = { x: 1, y: 0 }
      break
  }
  if (nd) {
    // 禁止直接反向
    if (nd.x + dir.x === 0 && nd.y + dir.y === 0) return
    nextDir = nd
  }
}

function focusCanvas() {
  const c = canvasRef.value
  if (c) c.focus()
}

onMounted(() => {
  const c = canvasRef.value
  ctx = c.getContext('2d')
  initGame()
  window.addEventListener('keydown', handleKey)
})

onBeforeUnmount(() => {
  stopLoop()
  window.removeEventListener('keydown', handleKey)
})
</script>

<style scoped>
.wrap {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: #0b0d12;
  color: #eef0f2;
}

.toolbar {
  width: 100%;
  max-width: 760px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 16px 12px;
}

.toolbar h1 {
  font-size: 20px;
  margin: 0;
}

.controls {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.controls button {
  padding: 6px 12px;
  background: #1e293b;
  border: 1px solid #334155;
  color: #e2e8f0;
  border-radius: 6px;
  cursor: pointer;
}
.controls button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
.controls .speed select {
  background: #111827;
  color: #e5e7eb;
  border: 1px solid #374151;
  border-radius: 6px;
  padding: 4px 6px;
}
.score { margin-left: 8px; }

.board {
  position: relative;
  width: fit-content;
  border: 1px solid #223;
  border-radius: 8px;
  box-shadow: 0 6px 24px rgba(0,0,0,.35);
}

canvas {
  display: block;
  width: 100%;
  outline: none;
}

.overlay {
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.45);
  display: grid;
  place-items: center;
}
.overlay.hint { background: rgba(0,0,0,0.25); }

.panel {
  background: #0f172a;
  border: 1px solid #334155;
  padding: 16px 20px;
  border-radius: 10px;
  text-align: center;
}

.tips { margin: 16px 0 24px; opacity: 0.7; }
</style>
