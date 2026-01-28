<template>
  <div class="help-page">
    <div class="page-header">
      <h2 class="page-title">❓ Помощь и правила</h2>
      <p class="page-subtitle">Всё, что нужно знать для успешной игры</p>
    </div>

    <div class="help-sections">
      <section class="help-section">
        <div class="section-header">
          <div class="section-icon">📘</div>
          <h3>Основные правила</h3>
        </div>
        <div class="section-content">
          <div class="rule-card" v-for="(rule, index) in basicRules" :key="index">
            <div class="rule-number">{{ index + 1 }}</div>
            <div class="rule-text">{{ rule }}</div>
          </div>
        </div>
      </section>
      <section class="help-section">
        <div class="section-header">
          <div class="section-icon">💡</div>
          <h3>Советы и стратегии</h3>
        </div>
        <div class="tips-grid">
          <div class="tip-card" v-for="(tip, index) in tips" :key="index">
            <div class="tip-icon">{{ tip.icon }}</div>
            <h4>{{ tip.title }}</h4>
            <p>{{ tip.description }}</p>
          </div>
        </div>
      </section>
      <section class="help-section">
        <div class="section-header">
          <div class="section-icon">❓</div>
          <h3>Частые вопросы</h3>
        </div>
        <div class="faq-list">
          <div class="faq-item" v-for="(faq, index) in faqs" :key="index" 
               @click="toggleFaq(index)">
            <div class="faq-question">
              <span>{{ faq.question }}</span>
              <span class="faq-toggle">{{ expandedFaq === index ? '−' : '+' }}</span>
            </div>
            <div class="faq-answer" v-if="expandedFaq === index">
              {{ faq.answer }}
            </div>
          </div>
        </div>
      </section>
      <section class="help-section">
        <div class="section-header">
          <div class="section-icon">🎯</div>
          <h3>Пример решения</h3>
        </div>
        <div class="example-container">
          <div class="example-grid">
            <div class="example-cell filled"></div>
            <div class="example-cell"></div>
            <div class="example-cell filled"></div>
            <div class="example-cell"></div>
            <div class="example-cell filled"></div>
          </div>
          <div class="example-explanation">
            <p><strong>Подсказка:</strong> [2, 1, 2]</p>
            <p><strong>Решение:</strong> Чередуем группы из 2 и 1 клетки</p>
          </div>
        </div>
      </section>
      <section class="help-section">
        <div class="section-header">
          <div class="section-icon">⌨️</div>
          <h3>Горячие клавиши</h3>
        </div>
        <div class="shortcuts-grid">
          <div class="shortcut-item" v-for="shortcut in shortcuts" :key="shortcut.key">
            <kbd class="shortcut-key">{{ shortcut.key }}</kbd>
            <span class="shortcut-description">{{ shortcut.description }}</span>
          </div>
        </div>
      </section>


      <section class="help-section">
        <div class="section-header">
          <div class="section-icon">📞</div>
          <h3>Нужна помощь?</h3>
        </div>
        <div class="support-options">
          <div class="support-card">
            <div class="support-icon">📧</div>
            <h4>Email поддержка</h4>
            <p>support@nonogram-game.ru</p>
            <p>Ответ в течение 24 часов</p>
          </div>
          <div class="support-card">
            <div class="support-icon">💬</div>
            <h4>Форум сообщества</h4>
            <p>Обсуждение с другими игроками</p>
            <button class="forum-btn">Перейти на форум</button>
          </div>
          <div class="support-card">
            <div class="support-icon">📚</div>
            <h4>Документация</h4>
            <p>Полное руководство по игре</p>
            <button class="docs-btn">Открыть руководство</button>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const expandedFaq = ref<number | null>(0)

const basicRules = [
  'Цифры слева и сверху указывают группы закрашенных клеток',
  'Группы разделяются минимум одной пустой клеткой',
  'Клик левой кнопкой - закрасить клетку',
  'Клик правой кнопкой или Shift+клик - поставить крестик',
  'Двойной клик - очистить клетку'
]

const tips = [
  { icon: '🎯', title: 'Начинайте с краёв', description: 'Ищите строки и столбцы с большими числами' },
  { icon: '🔍', title: 'Отмечайте невозможное', description: 'Крестики помогают сузить варианты' },
  { icon: '📐', title: 'Работайте с пересечениями', description: 'Совмещайте подсказки по горизонтали и вертикали' },
  { icon: '💾', title: 'Сохраняйте прогресс', description: 'Игра автоматически сохраняется' }
]

const faqs = [
  { 
    question: 'Как восстановить прогресс?', 
    answer: 'Прогресс сохраняется автоматически в localStorage. При повторном посещении игра продолжится с того же места.' 
  },
  { 
    question: 'Можно ли играть без интернета?', 
    answer: 'Да, игра работает полностью оффлайн после первой загрузки.' 
  },
  { 
    question: 'Как сбросить статистику?', 
    answer: 'В настройках игры есть кнопка "Сбросить статистику".' 
  },
  { 
    question: 'Есть ли мобильная версия?', 
    answer: 'Да, сайт полностью адаптирован для мобильных устройств.' 
  }
]

const shortcuts = [
  { key: 'Space', description: 'Пауза/продолжить игру' },
  { key: 'R', description: 'Перезапустить уровень' },
  { key: 'Z', description: 'Отменить последнее действие' },
  { key: 'H', description: 'Показать подсказку' },
  { key: 'F', description: 'Переключить инструмент заливки' },
  { key: 'C', description: 'Переключить инструмент крестика' }
]

const toggleFaq = (index: number) => {
  expandedFaq.value = expandedFaq.value === index ? null : index
}
</script>

<style scoped>
.help-page {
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

.help-sections {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
  max-width: 1400px;
  margin: 0 auto;
}

.help-section {
  background: white;
  padding: 1.5rem;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.section-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 2px solid #e2e8f0;
}

.section-icon {
  font-size: 2rem;
}

.section-header h3 {
  font-size: 1.5rem;
  color: #2d3748;
  margin: 0;
}

.section-content {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.rule-card {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 1rem;
  background: #f7fafc;
  border-radius: 8px;
  transition: transform 0.3s;
}

.rule-card:hover {
  transform: translateY(-2px);
}

.rule-number {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  flex-shrink: 0;
}

.rule-text {
  color: #4a5568;
  line-height: 1.5;
}

.tips-grid {
  display: grid;
  gap: 1rem;
}

.tip-card {
  padding: 1rem;
  background: #f7fafc;
  border-radius: 8px;
  border-left: 4px solid #667eea;
}

.tip-icon {
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
}

.tip-card h4 {
  color: #2d3748;
  margin-bottom: 0.5rem;
}

.tip-card p {
  color: #718096;
  font-size: 0.9rem;
  line-height: 1.5;
}

.faq-list {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.faq-item {
  background: #f7fafc;
  border-radius: 8px;
  overflow: hidden;
  cursor: pointer;
  transition: all 0.3s;
}

.faq-item:hover {
  background: #edf2f7;
}

.faq-question {
  padding: 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 500;
  color: #2d3748;
}

.faq-toggle {
  font-size: 1.2rem;
  font-weight: bold;
  color: #667eea;
}

.faq-answer {
  padding: 1rem;
  padding-top: 0;
  color: #4a5568;
  line-height: 1.5;
  border-top: 1px solid #e2e8f0;
}

.example-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.example-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 2px;
  background: #cbd5e0;
  padding: 2px;
  border-radius: 4px;
}

.example-cell {
  width: 40px;
  height: 40px;
  background: white;
  border-radius: 2px;
}

.example-cell.filled {
  background: #2d3748;
}

.example-explanation {
  text-align: center;
  color: #4a5568;
}

.shortcuts-grid {
  display: grid;
  gap: 0.8rem;
}

.shortcut-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.8rem;
  background: #f7fafc;
  border-radius: 8px;
}

.shortcut-key {
  background: #2d3748;
  color: white;
  padding: 0.3rem 0.6rem;
  border-radius: 4px;
  font-family: monospace;
  font-size: 0.9rem;
  min-width: 50px;
  text-align: center;
}

.shortcut-description {
  color: #4a5568;
}

.support-options {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
}

.support-card {
  padding: 1.5rem;
  background: #f7fafc;
  border-radius: 8px;
  text-align: center;
  transition: transform 0.3s;
}

.support-card:hover {
  transform: translateY(-5px);
}

.support-icon {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.support-card h4 {
  color: #2d3748;
  margin-bottom: 0.5rem;
}

.support-card p {
  color: #718096;
  font-size: 0.9rem;
  margin-bottom: 0.5rem;
}

.forum-btn, .docs-btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  margin-top: 0.5rem;
  width: 100%;
}

.forum-btn:hover, .docs-btn:hover {
  opacity: 0.9;
}
</style>