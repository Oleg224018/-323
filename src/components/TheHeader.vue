<template>
  <header class="header">
    <div class="container">
      <div class="logo-section">
        <h1 class="logo">🧩 Нонограммы</h1>
        <div class="menu-toggle" @click="toggleMenu" v-if="isMobile">
          ☰
        </div>
      </div>
      
      <nav class="nav" :class="{ 'mobile-active': menuOpen }">
        <div class="nav-main">
          <router-link to="/" class="nav-link" @click="closeMenu">
            <span class="nav-icon">🏠</span> Главная
          </router-link>
          <router-link to="/game" class="nav-link" @click="closeMenu">
            <span class="nav-icon">🎮</span> Играть
          </router-link>
          <router-link to="/help" class="nav-link" @click="closeMenu">
            <span class="nav-icon">❓</span> Помощь
          </router-link>
       
    
        </div>
      </nav>
    </div>
  </header>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const menuOpen = ref(false)
const isMobile = ref(false)

const checkMobile = () => {
  isMobile.value = window.innerWidth < 768
}

const toggleMenu = () => {
  menuOpen.value = !menuOpen.value
}

const closeMenu = () => {
  menuOpen.value = false
}

onMounted(() => {
  checkMobile()
  window.addEventListener('resize', checkMobile)
})

onUnmounted(() => {
  window.removeEventListener('resize', checkMobile)
})
</script>

<style scoped>
.header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 1rem 0;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  position: sticky;
  top: 0;
  z-index: 1000;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo-section {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
}

.logo {
  font-size: 1.8rem;
  font-weight: bold;
  margin: 0;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.menu-toggle {
  display: none;
  font-size: 1.5rem;
  cursor: pointer;
  padding: 0.5rem;
}

.nav {
  display: flex;
  gap: 2rem;
  align-items: center;
}

.nav-main, .nav-secondary {
  display: flex;
  gap: 1rem;
}

.nav-link {
  color: white;
  text-decoration: none;
  font-weight: 500;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  white-space: nowrap;
}

.nav-link:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateY(-2px);
}

.nav-link.router-link-active {
  background: rgba(255, 255, 255, 0.2);
  box-shadow: 0 2px 5px rgba(0,0,0,0.2);
}

.nav-icon {
  font-size: 1.2rem;
}

@media (max-width: 767px) {
  .menu-toggle {
    display: block;
  }
  
  .nav {
    position: fixed;
    top: 70px;
    left: 0;
    right: 0;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    flex-direction: column;
    padding: 1rem;
    gap: 1rem;
    transform: translateY(-100%);
    opacity: 0;
    transition: all 0.3s ease;
    box-shadow: 0 5px 15px rgba(0,0,0,0.2);
  }
  
  .nav.mobile-active {
    transform: translateY(0);
    opacity: 1;
  }
  
  .nav-main, .nav-secondary {
    flex-direction: column;
    width: 100%;
    gap: 0.5rem;
  }
  
  .nav-link {
    padding: 0.8rem 1rem;
    border-radius: 8px;
  }
}
</style>