<template>
  <div class="gomoku-container">
    <div class="game-header">
      <h1>五子棋 Gomoku</h1>
      <div class="game-info">
        <div class="player-info">
          <span class="player-label">玩家：</span>
          <span class="piece-indicator black-piece"></span>
          <span>黑子</span>
        </div>
        <div class="player-info">
          <span class="player-label">AI：</span>
          <span class="piece-indicator white-piece"></span>
          <span>白子</span>
        </div>
      </div>
      <div class="status-bar">
        <span class="current-turn">{{ statusText }}</span>
      </div>
    </div>

    <div class="board-wrapper">
      <div 
        ref="boardRef"
        class="board" 
        :class="{ disabled: gameOver || isAIThinking }"
        @mousemove="handleMouseMove"
        @mouseleave="handleMouseLeave"
        @click="handleBoardClick"
      >
        <!-- 棋盘网格线 -->
        <svg class="board-grid" :width="boardSize" :height="boardSize">
          <!-- 横线 -->
          <line
            v-for="i in BOARD_SIZE"
            :key="'h-' + i"
            :x1="cellSize / 2"
            :y1="(i - 0.5) * cellSize"
            :x2="boardSize - cellSize / 2"
            :y2="(i - 0.5) * cellSize"
            stroke="#8b6914"
            stroke-width="1"
          />
          <!-- 竖线 -->
          <line
            v-for="i in BOARD_SIZE"
            :key="'v-' + i"
            :x1="(i - 0.5) * cellSize"
            :y1="cellSize / 2"
            :x2="(i - 0.5) * cellSize"
            :y2="boardSize - cellSize / 2"
            stroke="#8b6914"
            stroke-width="1"
          />
        </svg>

        <!-- 棋子 -->
        <div
          v-for="(row, rowIndex) in board"
          :key="'row-' + rowIndex"
        >
          <div
            v-for="(cell, colIndex) in row"
            :key="'cell-' + rowIndex + '-' + colIndex"
          >
            <div
              v-if="cell !== 0"
              class="piece placed-piece"
              :class="cell === 1 ? 'black-piece' : 'white-piece'"
              :style="{
                left: (colIndex + 0.5) * cellSize + 'px',
                top: (rowIndex + 0.5) * cellSize + 'px'
              }"
            ></div>
          </div>
        </div>

        <!-- 悬停预览棋子 -->
        <div
          v-if="hoverPosition && !gameOver && !isAIThinking && currentPlayer === BLACK"
          class="piece preview-piece black-piece"
          :style="{
            left: (hoverPosition.col + 0.5) * cellSize + 'px',
            top: (hoverPosition.row + 0.5) * cellSize + 'px'
          }"
        ></div>
      </div>
    </div>

    <div class="game-controls">
      <button class="restart-btn" @click="restartGame">重新开始</button>
    </div>

    <!-- 游戏结束弹窗 -->
    <div v-if="gameOver" class="game-over-modal" @click="closeModal">
      <div class="modal-content" @click.stop>
        <h2>{{ gameOverMessage }}</h2>
        <button class="modal-btn" @click="restartGame">再来一局</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref, computed } from 'vue'

// 常量定义
const BOARD_SIZE = 15
const EMPTY = 0
const BLACK = 1 // 玩家
const WHITE = 2 // AI

// 棋盘尺寸配置
const cellSize = 36
const boardSize = BOARD_SIZE * cellSize

// 方向向量：横、竖、左斜、右斜
const DIRECTIONS = [
  [0, 1],   // 横向
  [1, 0],   // 纵向
  [1, 1],   // 右下斜
  [1, -1]   // 左下斜
]

// 评分权重配置
const SCORE_CONFIG = {
  FIVE: 100000,      // 五连
  LIVE_FOUR: 10000,  // 活四
  RUSH_FOUR: 1000,   // 冲四
  LIVE_THREE: 1000,  // 活三
  SLEEP_THREE: 100,  // 眠三
  LIVE_TWO: 100,     // 活二
  SLEEP_TWO: 10,     // 眠二
  ONE: 1             // 单子
}

// 状态管理
const board = reactive(createEmptyBoard())
const currentPlayer = ref(BLACK)
const gameOver = ref(false)
const gameOverMessage = ref('')
const isAIThinking = ref(false)
const hoverPosition = ref(null)
const boardRef = ref(null)

// 计算属性
const statusText = computed(() => {
  if (gameOver.value) return gameOverMessage.value
  if (isAIThinking.value) return 'AI 思考中...'
  return currentPlayer.value === BLACK ? '玩家回合（黑子）' : 'AI 回合（白子）'
})

// 创建空棋盘
function createEmptyBoard() {
  return Array(BOARD_SIZE).fill(null).map(() => Array(BOARD_SIZE).fill(EMPTY))
}

// 处理鼠标移动
function handleMouseMove(event) {
  if (gameOver.value || isAIThinking.value || currentPlayer.value !== BLACK) {
    hoverPosition.value = null
    return
  }

  const rect = boardRef.value.getBoundingClientRect()
  const x = event.clientX - rect.left
  const y = event.clientY - rect.top

  // 计算最近的交叉点
  const col = Math.round(x / cellSize - 0.5)
  const row = Math.round(y / cellSize - 0.5)

  // 检查是否在有效范围内
  if (row >= 0 && row < BOARD_SIZE && col >= 0 && col < BOARD_SIZE) {
    // 检查该位置是否已有棋子
    if (board[row][col] === EMPTY) {
      hoverPosition.value = { row, col }
    } else {
      hoverPosition.value = null
    }
  } else {
    hoverPosition.value = null
  }
}

// 处理鼠标离开
function handleMouseLeave() {
  hoverPosition.value = null
}

// 处理棋盘点击
function handleBoardClick(event) {
  if (gameOver.value || isAIThinking.value || currentPlayer.value !== BLACK) {
    return
  }

  const rect = boardRef.value.getBoundingClientRect()
  const x = event.clientX - rect.left
  const y = event.clientY - rect.top

  // 计算最近的交叉点
  const col = Math.round(x / cellSize - 0.5)
  const row = Math.round(y / cellSize - 0.5)

  // 检查是否在有效范围内且该位置为空
  if (row >= 0 && row < BOARD_SIZE && col >= 0 && col < BOARD_SIZE && board[row][col] === EMPTY) {
    handleCellClick(row, col)
  }
}

// 处理玩家点击
function handleCellClick(row, col) {
  // 检查游戏状态
  if (gameOver.value || isAIThinking.value) return
  if (currentPlayer.value !== BLACK) return
  if (board[row][col] !== EMPTY) return

  // 清除悬停预览
  hoverPosition.value = null

  // 玩家落子
  placeStone(row, col, BLACK)

  // 检查胜负
  if (checkWin(row, col, BLACK)) {
    endGame('🎉 恭喜你获胜！')
    return
  }

  // 检查平局
  if (isBoardFull()) {
    endGame('⚖️ 平局！')
    return
  }

  // 切换到 AI
  currentPlayer.value = WHITE
  
  // AI 延迟落子（模拟思考）
  setTimeout(() => {
    aiMove()
  }, 500)
}

// 落子
function placeStone(row, col, player) {
  board[row][col] = player
}

// AI 落子逻辑
function aiMove() {
  isAIThinking.value = true

  // 寻找最佳位置
  const bestMove = findBestMove()
  
  if (bestMove) {
    const { row, col } = bestMove
    placeStone(row, col, WHITE)

    // 检查 AI 是否获胜
    if (checkWin(row, col, WHITE)) {
      isAIThinking.value = false
      endGame('💻 AI 获胜！')
      return
    }

    // 检查平局
    if (isBoardFull()) {
      isAIThinking.value = false
      endGame('⚖️ 平局！')
      return
    }

    // 切换回玩家
    currentPlayer.value = BLACK
  }

  isAIThinking.value = false
}

// 寻找最佳落子位置（评分算法）
function findBestMove() {
  let bestScore = -Infinity
  let bestMoves = []

  // 遍历所有空位
  for (let row = 0; row < BOARD_SIZE; row++) {
    for (let col = 0; col < BOARD_SIZE; col++) {
      if (board[row][col] !== EMPTY) continue

      // 只评估有邻居的位置（优化性能）
      if (!hasNeighbor(row, col)) continue

      // 计算该位置的评分
      const score = evaluatePosition(row, col)
      
      if (score > bestScore) {
        bestScore = score
        bestMoves = [{ row, col }]
      } else if (score === bestScore) {
        bestMoves.push({ row, col })
      }
    }
  }

  // 从最佳位置中随机选择一个
  if (bestMoves.length > 0) {
    return bestMoves[Math.floor(Math.random() * bestMoves.length)]
  }

  // 如果没有找到合适位置，返回中心点
  return { row: 7, col: 7 }
}

// 检查是否有邻居（周围2格内有棋子）
function hasNeighbor(row, col) {
  for (let dr = -2; dr <= 2; dr++) {
    for (let dc = -2; dc <= 2; dc++) {
      if (dr === 0 && dc === 0) continue
      const newRow = row + dr
      const newCol = col + dc
      if (isInBounds(newRow, newCol) && board[newRow][newCol] !== EMPTY) {
        return true
      }
    }
  }
  return false
}

// 评估某个位置的分数
function evaluatePosition(row, col) {
  // AI 进攻分数
  const aiScore = calculateScore(row, col, WHITE)
  // 防守分数（阻止玩家）
  const defenseScore = calculateScore(row, col, BLACK)
  
  // 进攻和防守权重：优先进攻，但也要防守
  return aiScore * 1.2 + defenseScore * 1.0
}

// 计算某个位置对某个玩家的分数
function calculateScore(row, col, player) {
  let totalScore = 0

  // 在四个方向上计算分数
  for (const [dr, dc] of DIRECTIONS) {
    const pattern = getLinePattern(row, col, dr, dc, player)
    totalScore += evaluatePattern(pattern)
  }

  return totalScore
}

// 获取某个方向上的棋型
function getLinePattern(row, col, dr, dc, player) {
  const line = []
  
  // 向前扫描 4 个位置
  for (let i = -4; i <= 4; i++) {
    const newRow = row + i * dr
    const newCol = col + i * dc
    
    if (!isInBounds(newRow, newCol)) {
      line.push(-1) // 边界
    } else if (newRow === row && newCol === col) {
      line.push(player) // 假设在此位置落子
    } else {
      line.push(board[newRow][newCol])
    }
  }

  return line
}

// 评估棋型分数
function evaluatePattern(line) {
  const player = line[4] // 中心位置的玩家
  let count = 0
  let block = 0
  let empty = 0

  // 统计连续棋子数
  for (let i = 0; i < line.length; i++) {
    if (line[i] === player) {
      count++
    } else if (line[i] === EMPTY) {
      empty++
    } else {
      block++
    }
  }

  // 根据棋型返回分数
  if (count >= 5) return SCORE_CONFIG.FIVE

  // 活四：两端都是空位
  if (count === 4 && block === 0) return SCORE_CONFIG.LIVE_FOUR
  
  // 冲四：一端被堵
  if (count === 4 && block === 1) return SCORE_CONFIG.RUSH_FOUR

  // 活三
  if (count === 3 && block === 0) return SCORE_CONFIG.LIVE_THREE
  
  // 眠三
  if (count === 3 && block === 1) return SCORE_CONFIG.SLEEP_THREE

  // 活二
  if (count === 2 && block === 0) return SCORE_CONFIG.LIVE_TWO
  
  // 眠二
  if (count === 2 && block === 1) return SCORE_CONFIG.SLEEP_TWO

  // 单子
  if (count === 1) return SCORE_CONFIG.ONE

  return 0
}

// 检查是否在棋盘范围内
function isInBounds(row, col) {
  return row >= 0 && row < BOARD_SIZE && col >= 0 && col < BOARD_SIZE
}

// 检查是否获胜
function checkWin(row, col, player) {
  // 检查四个方向
  for (const [dr, dc] of DIRECTIONS) {
    let count = 1

    // 正方向
    count += countDirection(row, col, dr, dc, player)
    // 反方向
    count += countDirection(row, col, -dr, -dc, player)

    if (count >= 5) return true
  }

  return false
}

// 统计某个方向的连续棋子数
function countDirection(row, col, dr, dc, player) {
  let count = 0
  let r = row + dr
  let c = col + dc

  while (isInBounds(r, c) && board[r][c] === player) {
    count++
    r += dr
    c += dc
  }

  return count
}

// 检查棋盘是否已满
function isBoardFull() {
  for (let row = 0; row < BOARD_SIZE; row++) {
    for (let col = 0; col < BOARD_SIZE; col++) {
      if (board[row][col] === EMPTY) return false
    }
  }
  return true
}

// 结束游戏
function endGame(message) {
  gameOver.value = true
  gameOverMessage.value = message
}

// 关闭弹窗
function closeModal() {
  // 点击背景关闭
}

// 重新开始游戏
function restartGame() {
  // 重置棋盘
  for (let row = 0; row < BOARD_SIZE; row++) {
    for (let col = 0; col < BOARD_SIZE; col++) {
      board[row][col] = EMPTY
    }
  }

  currentPlayer.value = BLACK
  gameOver.value = false
  gameOverMessage.value = ''
  isAIThinking.value = false
}
</script>

<style scoped>
.gomoku-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.game-header {
  text-align: center;
  margin-bottom: 30px;
  background: rgba(255, 255, 255, 0.95);
  padding: 25px;
  border-radius: 20px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

.game-header h1 {
  font-size: 2.5rem;
  color: #333;
  margin-bottom: 20px;
  font-weight: 700;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.game-info {
  display: flex;
  justify-content: center;
  gap: 40px;
  margin-bottom: 15px;
}

.player-info {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 1.1rem;
  color: #555;
}

.player-label {
  font-weight: 600;
}

.piece-indicator {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
  display: inline-block;
  flex-shrink: 0;
}

.status-bar {
  margin-top: 15px;
  padding: 12px 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 25px;
  font-size: 1.1rem;
  font-weight: 600;
  display: inline-block;
}

.current-turn {
  display: inline-block;
}

.board-wrapper {
  display: flex;
  justify-content: center;
  margin-bottom: 30px;
}

.board {
  position: relative;
  width: 540px;
  height: 540px;
  background: #daa520;
  padding: 0;
  border-radius: 10px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
  cursor: crosshair;
}

.board.disabled {
  pointer-events: none;
  opacity: 0.7;
  cursor: not-allowed;
}

.board-grid {
  position: absolute;
  top: 0;
  left: 0;
  pointer-events: none;
}

.piece {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
  position: absolute;
  transform: translate(-50%, -50%);
  pointer-events: none;
}

.placed-piece {
  /* 移除动画，避免从格子中心飘到交叉点的效果 */
}

.preview-piece {
  opacity: 0.5;
}

/* 移除落子动画 */

.black-piece {
  background: radial-gradient(circle at 30% 30%, #4a4a4a, #000);
}

.white-piece {
  background: radial-gradient(circle at 30% 30%, #fff, #ddd);
}

.game-controls {
  text-align: center;
}

.restart-btn {
  padding: 15px 40px;
  font-size: 1.1rem;
  font-weight: 600;
  color: white;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border: none;
  border-radius: 30px;
  cursor: pointer;
  box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
  transition: all 0.3s ease;
}

.restart-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.6);
}

.restart-btn:active {
  transform: translateY(0);
}

/* 游戏结束弹窗 */
.game-over-modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.3s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.modal-content {
  background: white;
  padding: 50px 60px;
  border-radius: 20px;
  text-align: center;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: slideUp 0.4s ease-out;
}

@keyframes slideUp {
  from {
    transform: translateY(50px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.modal-content h2 {
  font-size: 2rem;
  margin-bottom: 30px;
  color: #333;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.modal-btn {
  padding: 15px 50px;
  font-size: 1.1rem;
  font-weight: 600;
  color: white;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border: none;
  border-radius: 30px;
  cursor: pointer;
  box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
  transition: all 0.3s ease;
}

.modal-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.6);
}

.modal-btn:active {
  transform: translateY(0);
}

/* 响应式设计 */
@media (max-width: 768px) {
  .game-header h1 {
    font-size: 2rem;
  }

  .board-cell {
    width: 28px;
    height: 28px;
  }

  .piece {
    width: 24px;
    height: 24px;
  }

  .game-info {
    flex-direction: column;
    gap: 10px;
  }
}
</style>
