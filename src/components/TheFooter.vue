<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <div class="footer-section">
          <h3>Нонограммы</h3>
          <p>Головоломка для развития логического мышления</p>
        </div>
        <div class="footer-section">
          <h3>Ссылки</h3>
          <router-link to="/" class="footer-link">Главная</router-link>
          <router-link to="/game" class="footer-link">Игра</router-link>
          <router-link to="/help" class="footer-link">Помощь</router-link>
        </div>
        <div class="footer-section">
          <h3>Контакты</h3>
          <p>© 2026 Нонограммы</p>
          <p>Все права защищены</p>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
</script>

<style scoped>
.footer {
  background: #2d3748;
  color: #cbd5e0;
  padding: 2rem 0;
  margin-top: auto;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.footer-section h3 {
  color: white;
  margin-bottom: 1rem;
  font-size: 1.2rem;
}

.footer-section p {
  margin: 0.5rem 0;
  line-height: 1.5;
}

.footer-link {
  display: block;
  color: #cbd5e0;
  text-decoration: none;
  margin: 0.3rem 0;
  transition: color 0.3s;
}

.footer-link:hover {
  color: white;
}
</style>