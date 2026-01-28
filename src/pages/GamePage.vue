<template>
  <div class="game-page">
    <div class="page-header">
      <h2 class="page-title">🎮 Игровая зона</h2>
      <p class="page-subtitle">Выберите уровень сложности и начните игру</p>
    </div>

    <div class="game-content">
      <!-- Левая колонка - Управление -->
      <div class="game-sidebar">
        <div class="control-panel">
          <h3 class="panel-title">Управление игрой</h3>
          
          <div class="control-group">
            <h4>Уровень сложности:</h4>
            <div class="difficulty-buttons">
              <button class="difficulty-btn easy" :class="{ active: difficulty === 'easy' }" 
                      @click="setDifficulty('easy')">
                🟢 Легкий (5×5)
              </button>
              <button class="difficulty-btn medium" :class="{ active: difficulty === 'medium' }" 
                      @click="setDifficulty('medium')">
                🟡 Средний (10×10)
              </button>
              <button class="difficulty-btn hard" :class="{ active: difficulty === 'hard' }" 
                      @click="setDifficulty('hard')">
                🔴 Сложный (15×15)
              </button>
            </div>
          </div>

          <div class="control-group">
            <h4>Инструменты:</h4>
            <div class="tool-buttons">
              <button class="tool-btn" :class="{ active: tool === 'fill' }" @click="setTool('fill')">
                ◼️ Заливка
              </button>
              <button class="tool-btn" :class="{ active: tool === 'cross' }" @click="setTool('cross')">
                ❌ Крестик
              </button>
              <button class="tool-btn" @click="clearGrid">
                🗑️ Очистить
              </button>
            </div>
          </div>

          <div class="game-stats">
            <div class="stat-item">
              <span class="stat-label">Время:</span>
              <span class="stat-value">{{ formatTime(gameTime) }}</span>
            </div>
            <div class="stat-item">
              <span class="stat-label">Ходы:</span>
              <span class="stat-value">{{ moves }}</span>
            </div>
            <div class="stat-item">
              <span class="stat-label">Прогресс:</span>
              <span class="stat-value">{{ progress }}%</span>
            </div>
          </div>

          <button class="action-btn start-btn" @click="startGame">
            ▶️ Начать игру
          </button>
          <button class="action-btn pause-btn" @click="togglePause">
            ⏸️ {{ isPaused ? 'Продолжить' : 'Пауза' }}
          </button>
        </div>
      </div>
      <div class="game-main">
        <div class="game-grid-container">
          <div class="grid-wrapper">
            <div class="hints-top">
              <div v-for="(hint, index) in columnHints" :key="'top-' + index" class="hint-cell">
                {{ hint }}
              </div>
            </div>
            <div class="hints-left">
              <div v-for="(hint, index) in rowHints" :key="'left-' + index" class="hint-cell">
                {{ hint }}
              </div>
            </div>
            
            <div class="game-grid" :style="{ 'grid-template-columns': `repeat(${gridSize}, 1fr)` }">
              <div v-for="(row, i) in grid" :key="i" class="grid-row">
                <div v-for="(cell, j) in row" 
                     :key="`${i}-${j}`" 
                     class="grid-cell"
                     :class="{ 
                       filled: cell === 1,
                       crossed: cell === -1,
                       hint: cell === 0
                     }"
                     @click="handleCellClick(i, j)"
                     @mouseenter="hoverCell = {i, j}"
                     @mouseleave="hoverCell = null">
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="game-sidebar">
        <div class="info-panel">
          <h3 class="panel-title">📊 Статистика</h3>
          
          <div class="stats-grid">
            <div class="stat-card">
              <div class="stat-icon">🎯</div>
              <div class="stat-content">
                <div class="stat-number">{{ completedPuzzles }}</div>
                <div class="stat-label">Решено головоломок</div>
              </div>
            </div>
            
            <div class="stat-card">
              <div class="stat-icon">⭐</div>
              <div class="stat-content">
                <div class="stat-number">{{ averageRating.toFixed(1) }}</div>
                <div class="stat-label">Средний рейтинг</div>
              </div>
            </div>
            
            <div class="stat-card">
              <div class="stat-icon">⏱️</div>
              <div class="stat-content">
                <div class="stat-number">{{ bestTime }}</div>
                <div class="stat-label">Лучшее время</div>
              </div>
            </div>
          </div>

          <div class="hint-section">
            <h4>💡 Подсказки:</h4>
            <ul class="hint-list">
              <li v-for="(hint, index) in currentHints" :key="index">{{ hint }}</li>
            </ul>
            <button class="hint-btn" @click="getHint">
              Получить подсказку
            </button>
          </div>

          <div class="achievements">
            <h4>🏆 Достижения:</h4>
            <div class="achievement-badges">
              <span class="badge" v-for="badge in achievements" :key="badge">
                {{ badge }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'


const difficulty = ref<'easy' | 'medium' | 'hard'>('medium')
const tool = ref<'fill' | 'cross'>('fill')
const gridSize = ref(10)
const grid = ref(Array(gridSize.value).fill(null).map(() => Array(gridSize.value).fill(0)))
const gameTime = ref(0)
const moves = ref(0)
const isPaused = ref(false)
const hoverCell = ref<{i: number, j: number} | null>(null)

const completedPuzzles = ref(12)
const averageRating = ref(4.2)
const bestTime = ref('02:30')
const progress = ref(35)
const currentHints = ref([
  'Начните с заполненных строк',
  'Ищите большие блоки',
  'Отмечайте пустые клетки крестиками'
])

const achievements = ref(['🎯 Первая победа', '⏱️ Быстрый решатель', '🧩 10 головоломок'])

const columnHints = computed(() => {
  return Array(gridSize.value).fill(0).map(() => Math.floor(Math.random() * 3) + 1)
})

const rowHints = computed(() => {
  return Array(gridSize.value).fill(0).map(() => Math.floor(Math.random() * 3) + 1)
})
const setDifficulty = (level: 'easy' | 'medium' | 'hard') => {
  difficulty.value = level
  gridSize.value = level === 'easy' ? 5 : level === 'medium' ? 10 : 15
  resetGrid()
}

const setTool = (selectedTool: 'fill' | 'cross') => {
  tool.value = selectedTool
}

const handleCellClick = (i: number, j: number) => {
  if (tool.value === 'fill') {
    grid.value[i][j] = grid.value[i][j] === 1 ? 0 : 1
  } else {
    grid.value[i][j] = grid.value[i][j] === -1 ? 0 : -1
  }
  moves.value++
  updateProgress()
}

const clearGrid = () => {
  grid.value = Array(gridSize.value).fill(null).map(() => Array(gridSize.value).fill(0))
  moves.value = 0
  progress.value = 0
}

const resetGrid = () => {
  grid.value = Array(gridSize.value).fill(null).map(() => Array(gridSize.value).fill(0))
}

const startGame = () => {
  gameTime.value = 0
  moves.value = 0
  isPaused.value = false
  clearGrid()
}

const togglePause = () => {
  isPaused.value = !isPaused.value
}

const getHint = () => {
  currentHints.value.push('Новая подсказка ' + (currentHints.value.length + 1))
}

const updateProgress = () => {
  const totalCells = gridSize.value * gridSize.value
  const filledCells = grid.value.flat().filter(cell => cell === 1).length
  progress.value = Math.round((filledCells / totalCells) * 100)
}

const formatTime = (seconds: number) => {
  const mins = Math.floor(seconds / 60)
  const secs = seconds % 60
  return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`
}
let timer: number | null = null

onMounted(() => {
  timer = setInterval(() => {
    if (!isPaused.value) {
      gameTime.value++
    }
  }, 1000)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<style scoped>
.game-page {
  padding: 2rem 0;
}

.page-header {
  text-align: center;
  margin-bottom: 3rem;
}

.page-title {
  font-size: 2.5rem;
  color: #2d3748;
  margin-bottom: 0.5rem;
}

.page-subtitle {
  color: #718096;
  font-size: 1.2rem;
}

.game-content {
  display: grid;
  grid-template-columns: 300px 1fr 300px;
  gap: 2rem;
  max-width: 1400px;
  margin: 0 auto;
}

.game-sidebar {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.control-panel, .info-panel {
  background: white;
  padding: 1.5rem;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.panel-title {
  font-size: 1.3rem;
  color: #2d3748;
  margin-bottom: 1.5rem;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid #e2e8f0;
}

.control-group {
  margin-bottom: 1.5rem;
}

.control-group h4 {
  color: #4a5568;
  margin-bottom: 0.8rem;
  font-size: 1rem;
}

.difficulty-buttons, .tool-buttons {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.difficulty-btn, .tool-btn, .action-btn {
  padding: 0.8rem 1rem;
  border: none;
  border-radius: 8px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s;
  text-align: left;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.difficulty-btn.easy { background: #c6f6d5; color: #22543d; }
.difficulty-btn.medium { background: #fed7d7; color: #742a2a; }
.difficulty-btn.hard { background: #bee3f8; color: #2a4365; }

.difficulty-btn.active, .tool-btn.active {
  transform: scale(1.02);
  box-shadow: 0 3px 5px rgba(0,0,0,0.2);
}

.tool-btn {
  background: #edf2f7;
  color: #2d3748;
}

.action-btn {
  width: 100%;
  justify-content: center;
  margin-top: 0.5rem;
}

.start-btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.pause-btn {
  background: #e2e8f0;
  color: #4a5568;
}

.game-stats {
  background: #f7fafc;
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
}

.stat-item {
  display: flex;
  justify-content: space-between;
  padding: 0.5rem 0;
  border-bottom: 1px solid #e2e8f0;
}

.stat-item:last-child {
  border-bottom: none;
}

.stat-label {
  color: #718096;
}

.stat-value {
  font-weight: bold;
  color: #2d3748;
}

.game-main {
  display: flex;
  justify-content: center;
  align-items: flex-start;
}

.game-grid-container {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.grid-wrapper {
  display: grid;
  grid-template-areas:
    "top-left hints-top"
    "hints-left grid";
  gap: 10px;
}

.hints-top {
  grid-area: hints-top;
  display: grid;
  grid-auto-flow: column;
  gap: 2px;
}

.hints-left {
  grid-area: hints-left;
  display: grid;
  gap: 2px;
}

.hint-cell {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f7fafc;
  border: 1px solid #e2e8f0;
  font-weight: bold;
}

.game-grid {
  grid-area: grid;
  display: grid;
  gap: 2px;
  background: #cbd5e0;
  padding: 2px;
  border: 2px solid #cbd5e0;
}

.grid-cell {
  width: 40px;
  height: 40px;
  background: white;
  cursor: pointer;
  transition: all 0.2s;
}

.grid-cell:hover {
  background: #e2e8f0;
}

.grid-cell.filled {
  background: #2d3748;
}

.grid-cell.crossed {
  background: white;
  position: relative;
}

.grid-cell.crossed::before,
.grid-cell.crossed::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 80%;
  height: 2px;
  background: #e53e3e;
}

.grid-cell.crossed::before {
  transform: translate(-50%, -50%) rotate(45deg);
}

.grid-cell.crossed::after {
  transform: translate(-50%, -50%) rotate(-45deg);
}

.stats-grid {
  display: grid;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.stat-card {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background: #f7fafc;
  border-radius: 8px;
}

.stat-icon {
  font-size: 2rem;
}

.stat-number {
  font-size: 1.5rem;
  font-weight: bold;
  color: #2d3748;
}

.stat-label {
  color: #718096;
  font-size: 0.9rem;
}

.hint-section {
  margin: 1.5rem 0;
}

.hint-list {
  list-style: none;
  padding: 0;
  margin: 1rem 0;
}

.hint-list li {
  padding: 0.5rem 0;
  border-bottom: 1px solid #e2e8f0;
  color: #4a5568;
}

.hint-btn {
  width: 100%;
  padding: 0.8rem;
  background: #edf2f7;
  border: none;
  border-radius: 8px;
  color: #4a5568;
  cursor: pointer;
  transition: background 0.3s;
}

.hint-btn:hover {
  background: #e2e8f0;
}

.achievement-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 0.5rem;
}

.badge {
  background: linear-gradient(135deg, #f6e05e 0%, #d69e2e 100%);
  color: #744210;
  padding: 0.3rem 0.8rem;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 500;
}

@media (max-width: 1200px) {
  .game-content {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
  
  .game-sidebar {
    order: 2;
  }
  
  .game-main {
    order: 1;
  }
}
</style>