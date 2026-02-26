<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const navLinks = [
  { name: '首页', path: '/' },
  { name: '博客', path: '/blog' },
  { name: '作品', path: '/works' },
  { name: '摄影集', path: '/gallery' },
  { name: '关于', path: '/about' }
]

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <nav class="navbar" :class="{ scrolled: isScrolled }">
    <div class="nav-container">
      <router-link to="/" class="logo">
        <span class="logo-icon">✨</span>
        <span class="logo-text">陶艺</span>
      </router-link>

      <div class="nav-links" :class="{ active: isMobileMenuOpen }">
        <router-link
          v-for="link in navLinks"
          :key="link.path"
          :to="link.path"
          class="nav-link"
          @click="isMobileMenuOpen = false"
        >
          {{ link.name }}
        </router-link>
      </div>

      <button class="mobile-menu-btn" @click="isMobileMenuOpen = !isMobileMenuOpen">
        <span class="menu-line" :class="{ active: isMobileMenuOpen }"></span>
      </button>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  padding: 1.25rem 2rem;
  transition: all var(--transition-normal);
  background: transparent;
}

.navbar.scrolled {
  background: rgba(239, 228, 212, 0.95);
  backdrop-filter: blur(20px);
  box-shadow: 0 4px 30px var(--color-shadow);
  padding: 1rem 2rem;
}

.nav-container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.logo-icon {
  font-size: 1.5rem;
}

.logo-text {
  font-size: 1.5rem;
  font-weight: 700;
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: -0.5px;
}

.nav-links {
  display: flex;
  gap: 2.5rem;
}

.nav-link {
  position: relative;
  font-weight: 500;
  padding: 0.5rem 0;
  color: var(--color-text);
  font-size: 0.95rem;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--gradient-accent);
  transition: width var(--transition-normal);
  border-radius: 2px;
}

.nav-link:hover::after,
.nav-link.router-link-active::after {
  width: 100%;
}

.nav-link.router-link-active {
  color: var(--color-primary-dark);
  font-weight: 600;
}

.mobile-menu-btn {
  display: none;
  width: 32px;
  height: 32px;
  background: none;
  border: none;
  cursor: pointer;
  position: relative;
}

.menu-line,
.menu-line::before,
.menu-line::after {
  content: '';
  position: absolute;
  width: 24px;
  height: 2.5px;
  background: var(--color-text);
  border-radius: 2px;
  transition: all var(--transition-fast);
}

.menu-line {
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

.menu-line::before {
  top: -7px;
  left: 0;
}

.menu-line::after {
  top: 7px;
  left: 0;
}

.menu-line.active {
  background: transparent;
}

.menu-line.active::before {
  top: 0;
  transform: rotate(45deg);
}

.menu-line.active::after {
  top: 0;
  transform: rotate(-45deg);
}

@media (max-width: 768px) {
  .navbar {
    padding: 1rem 1.5rem;
  }

  .mobile-menu-btn {
    display: block;
  }

  .nav-links {
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    background: var(--color-white);
    flex-direction: column;
    padding: 1.5rem 2rem;
    gap: 0.5rem;
    box-shadow: 0 20px 40px var(--color-shadow-strong);
    transform: translateY(-10px);
    opacity: 0;
    pointer-events: none;
    transition: all var(--transition-normal);
    border-radius: 0 0 20px 20px;
  }

  .nav-links.active {
    transform: translateY(0);
    opacity: 1;
    pointer-events: all;
  }

  .nav-link {
    padding: 0.75rem 0;
    font-size: 1.1rem;
  }
}
</style>
