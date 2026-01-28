<template>
  <div class="home">
    <section class="hero">
      <div class="hero-content">
        <h2 class="hero-title">Добро пожаловать в мир нонограмм!</h2>
        <p class="hero-subtitle">Разгадывайте головоломки, развивайте логику и получайте удовольствие</p>
        <router-link to="/game" class="hero-button">Начать игру</router-link>
      </div>
    </section>

    <section class="features">
      <h3 class="section-title">Почему нонограммы?</h3>
      <div class="features-grid">
        <div class="feature-card">
          <div class="feature-icon">🧩</div>
          <h4>Развитие логики</h4>
          <p>Тренируйте мозг, решая интересные головоломки</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🎯</div>
          <h4>Разные уровни</h4>
          <p>От простых до сложных - для всех возрастов</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">⏱️</div>
          <h4>Расслабление</h4>
          <p>Идеальный способ отвлечься и отдохнуть</p>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped>
.home {
  padding: 2rem 0;
}

.hero {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 4rem 1rem;
  border-radius: 10px;
  margin-bottom: 3rem;
  text-align: center;
}

.hero-content {
  max-width: 800px;
  margin: 0 auto;
}

.hero-title {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.hero-subtitle {
  font-size: 1.2rem;
  margin-bottom: 2rem;
  opacity: 0.9;
}

.hero-button {
  display: inline-block;
  background: white;
  color: #667eea;
  padding: 1rem 2rem;
  border-radius: 50px;
  text-decoration: none;
  font-weight: bold;
  font-size: 1.1rem;
  transition: transform 0.3s, box-shadow 0.3s;
}

.hero-button:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.2);
}

.section-title {
  text-align: center;
  font-size: 2rem;
  margin-bottom: 3rem;
  color: #2d3748;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.feature-card {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  text-align: center;
  transition: transform 0.3s;
}

.feature-card:hover {
  transform: translateY(-5px);
}

.feature-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.feature-card h4 {
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
  color: #2d3748;
}

.feature-card p {
  color: #718096;
}
</style>