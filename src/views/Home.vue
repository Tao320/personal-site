<script setup>
import { ref, onMounted } from 'vue'

const isVisible = ref({})

onMounted(() => {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        isVisible.value[entry.target.dataset.section] = true
      }
    })
  }, { threshold: 0.1 })

  document.querySelectorAll('.section').forEach(section => {
    observer.observe(section)
  })
})
</script>

<template>
  <div class="home">
    <!-- Hero Section -->
    <section class="hero">
      <div class="hero-bg">
        <div class="gradient-orb orb-1"></div>
        <div class="gradient-orb orb-2"></div>
        <div class="gradient-orb orb-3"></div>
      </div>
      
      <div class="hero-content">
        <div class="hero-text">
          <span class="hero-tag">欢迎来到我的空间</span>
          <h1 class="hero-title">
            <span class="greeting">你好，我是</span>
            <span class="name">陶艺</span>
          </h1>
          <p class="hero-subtitle">前端开发 · 用代码编织界面，以热爱丈量生活</p>
          <p class="hero-desc">
            从嵌入式跨界到前端，在代码的世界里找到了热爱的方向。<br/>
            用技术构建产品，用镜头记录世界。
          </p>
          <div class="hero-actions">
            <router-link to="/about" class="btn btn-primary">
              <span>了解更多</span>
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M5 12h14M12 5l7 7-7 7"/>
              </svg>
            </router-link>
            <router-link to="/gallery" class="btn btn-outline">摄影集</router-link>
          </div>
        </div>
        <div class="hero-visual">
          <div class="floating-shapes">
            <div class="shape shape-1"></div>
            <div class="shape shape-2"></div>
            <div class="shape shape-3"></div>
            <div class="shape shape-4"></div>
          </div>
        </div>
      </div>
      <div class="scroll-hint">
        <span>探索更多</span>
        <div class="scroll-arrow"></div>
      </div>
    </section>

    <!-- Intro Section -->
    <section class="section intro" data-section="intro" :class="{ visible: isVisible.intro }">
      <div class="container">
        <div class="section-header">
          <span class="section-tag">About Me</span>
          <h2 class="section-title">不止程序员</h2>
        </div>
        <div class="intro-grid">
          <div class="intro-card">
            <div class="card-icon-wrap">
              <div class="card-icon">💻</div>
            </div>
            <h3>开发者</h3>
            <p>从嵌入式跨界前端，热爱用代码构建优雅的用户界面。</p>
          </div>
          <div class="intro-card">
            <div class="card-icon-wrap">
              <div class="card-icon">📷</div>
            </div>
            <h3>摄影师</h3>
            <p>用镜头捕捉世界的美好，记录旅行中的每一个瞬间。</p>
          </div>
          <div class="intro-card">
            <div class="card-icon-wrap">
              <div class="card-icon">📚</div>
            </div>
            <h3>学习者</h3>
            <p>永远保持好奇心，持续学习新技术和新知识。</p>
          </div>
          <div class="intro-card">
            <div class="card-icon-wrap">
              <div class="card-icon">✈️</div>
            </div>
            <h3>旅行者</h3>
            <p>热爱旅行，相信世界比想象更精彩。</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Latest Posts -->
    <section class="section posts" data-section="posts" :class="{ visible: isVisible.posts }">
      <div class="container">
        <div class="section-header">
          <span class="section-tag">Blog</span>
          <h2 class="section-title">最新动态</h2>
        </div>
        <div class="posts-grid">
          <article class="post-card">
            <div class="post-image">
              <div class="post-image-placeholder">📝</div>
            </div>
            <div class="post-content">
              <div class="post-meta">
                <span class="post-category">技术</span>
                <span class="post-date">2024.02</span>
              </div>
              <h3>文章标题示例</h3>
              <p>这是一篇示例文章的简介，描述文章的主要内容和亮点...</p>
              <router-link to="/blog" class="post-link">
                阅读更多
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M5 12h14M12 5l7 7-7 7"/>
                </svg>
              </router-link>
            </div>
          </article>
          <article class="post-card">
            <div class="post-image">
              <div class="post-image-placeholder">🚀</div>
            </div>
            <div class="post-content">
              <div class="post-meta">
                <span class="post-category">技术</span>
                <span class="post-date">2024.01</span>
              </div>
              <h3>另一个技术分享</h3>
              <p>分享最近学到的技术知识和实践经验...</p>
              <router-link to="/blog" class="post-link">
                阅读更多
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M5 12h14M12 5l7 7-7 7"/>
                </svg>
              </router-link>
            </div>
          </article>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
/* Hero */
.hero {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 2rem;
  position: relative;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: 0;
  overflow: hidden;
}

.gradient-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.5;
}

.orb-1 {
  width: 500px;
  height: 500px;
  background: rgba(168, 190, 223, 0.5);
  top: -10%;
  right: -5%;
  animation: float-slow 20s ease-in-out infinite;
}

.orb-2 {
  width: 400px;
  height: 400px;
  background: rgba(199, 213, 232, 0.5);
  bottom: 10%;
  left: -10%;
  animation: float-slow 25s ease-in-out infinite reverse;
}

.orb-3 {
  width: 300px;
  height: 300px;
  background: rgba(216, 201, 186, 0.5);
  top: 50%;
  left: 30%;
  animation: float-slow 18s ease-in-out infinite;
}

@keyframes float-slow {
  0%, 100% {
    transform: translate(0, 0) scale(1);
  }
  33% {
    transform: translate(30px, -30px) scale(1.05);
  }
  66% {
    transform: translate(-20px, 20px) scale(0.95);
  }
}

.hero-content {
  max-width: 1200px;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 4rem;
  position: relative;
  z-index: 1;
}

.hero-text {
  flex: 1;
}

.hero-tag {
  display: inline-block;
  padding: 0.5rem 1rem;
  background: rgba(199, 213, 232, 0.5);
  color: var(--color-text);
  font-size: 0.875rem;
  font-weight: 500;
  border-radius: 20px;
  margin-bottom: 1.5rem;
}

.greeting {
  display: block;
  font-size: 1.25rem;
  color: var(--color-text-light);
  margin-bottom: 0.5rem;
  font-weight: 400;
}

.name {
  display: block;
  font-size: clamp(2.5rem, 8vw, 4.5rem);
  font-weight: 800;
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1.1;
  letter-spacing: -1px;
}

.hero-subtitle {
  font-size: 1.35rem;
  color: var(--color-accent-dark);
  margin: 1.5rem 0 1rem;
  font-weight: 600;
}

.hero-desc {
  font-size: 1.1rem;
  color: var(--color-text-light);
  max-width: 500px;
  margin-bottom: 2rem;
  line-height: 1.8;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem 2rem;
  border-radius: 12px;
  font-weight: 600;
  font-size: 1rem;
  transition: all var(--transition-normal);
  cursor: pointer;
}

.btn-primary {
  background: var(--gradient-primary);
  color: var(--color-text);
  border: none;
  box-shadow: 0 4px 15px rgba(168, 190, 223, 0.4);
}

.btn-primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(168, 190, 223, 0.5);
}

.btn-primary svg {
  transition: transform var(--transition-fast);
}

.btn-primary:hover svg {
  transform: translateX(4px);
}

.btn-outline {
  background: transparent;
  border: 2px solid var(--color-primary);
  color: var(--color-primary-dark);
}

.btn-outline:hover {
  background: var(--color-primary);
  color: var(--color-text);
}

/* Floating Shapes */
.hero-visual {
  flex: 1;
  position: relative;
  height: 450px;
}

.floating-shapes {
  position: relative;
  width: 100%;
  height: 100%;
}

.shape {
  position: absolute;
  border-radius: 24px;
  animation: float 6s ease-in-out infinite;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08);
}

.shape-1 {
  width: 180px;
  height: 180px;
  background: var(--gradient-primary);
  top: 5%;
  right: 15%;
  animation-delay: 0s;
}

.shape-2 {
  width: 140px;
  height: 140px;
  background: linear-gradient(135deg, #C7D5E8 0%, #D8C9BA 100%);
  top: 45%;
  right: 35%;
  animation-delay: -2s;
  border-radius: 50%;
}

.shape-3 {
  width: 100px;
  height: 100px;
  background: linear-gradient(135deg, #EFE4D4 0%, #FDFBF7 100%);
  top: 25%;
  right: 5%;
  animation-delay: -4s;
  border: 1px solid rgba(168, 190, 223, 0.3);
}

.shape-4 {
  width: 80px;
  height: 80px;
  background: var(--color-white);
  bottom: 15%;
  right: 20%;
  animation-delay: -1s;
  border-radius: 50%;
  border: 2px solid var(--color-primary-light);
}

@keyframes float {
  0%, 100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-25px) rotate(5deg);
  }
}

/* Scroll Hint */
.scroll-hint {
  position: absolute;
  bottom: 2.5rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  color: var(--color-text-light);
  font-size: 0.875rem;
  font-weight: 500;
}

.scroll-arrow {
  width: 24px;
  height: 24px;
  border-right: 2.5px solid var(--color-primary);
  border-bottom: 2.5px solid var(--color-primary);
  transform: rotate(45deg);
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0) rotate(45deg);
  }
  40% {
    transform: translateY(10px) rotate(45deg);
  }
  60% {
    transform: translateY(5px) rotate(45deg);
  }
}

/* Sections */
.section {
  padding: 6rem 2rem;
  opacity: 0;
  transform: translateY(40px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.section.visible {
  opacity: 1;
  transform: translateY(0);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.section-header {
  text-align: center;
  margin-bottom: 3rem;
}

.section-tag {
  display: inline-block;
  padding: 0.375rem 1rem;
  background: rgba(199, 213, 232, 0.4);
  color: var(--color-text);
  font-size: 0.8rem;
  font-weight: 600;
  border-radius: 20px;
  margin-bottom: 1rem;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.section-title {
  font-size: 2.75rem;
  font-weight: 800;
  color: var(--color-text);
  letter-spacing: -0.5px;
}

/* Intro Grid */
.intro-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.5rem;
}

.intro-card {
  background: var(--color-white);
  padding: 2.5rem 2rem;
  border-radius: 20px;
  text-align: center;
  transition: all var(--transition-normal);
  border: 1px solid rgba(168, 190, 223, 0.15);
}

.intro-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 25px 50px var(--color-shadow);
  border-color: transparent;
}

.card-icon-wrap {
  width: 80px;
  height: 80px;
  margin: 0 auto 1.5rem;
  background: linear-gradient(135deg, rgba(168, 190, 223, 0.2) 0%, rgba(199, 213, 232, 0.15) 100%);
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform var(--transition-fast);
}

.intro-card:hover .card-icon-wrap {
  transform: scale(1.1) rotate(5deg);
}

.card-icon {
  font-size: 2.5rem;
}

.intro-card h3 {
  font-size: 1.25rem;
  color: var(--color-text);
  margin-bottom: 0.75rem;
  font-weight: 700;
}

.intro-card p {
  color: var(--color-text-light);
  font-size: 0.95rem;
  line-height: 1.7;
}

/* Posts Grid */
.posts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 2rem;
}

.post-card {
  background: var(--color-white);
  border-radius: 20px;
  overflow: hidden;
  transition: all var(--transition-normal);
  border: 1px solid rgba(168, 190, 223, 0.15);
}

.post-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 25px 50px var(--color-shadow);
}

.post-image {
  height: 180px;
  background: linear-gradient(135deg, rgba(168, 190, 223, 0.2) 0%, rgba(199, 213, 232, 0.15) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.post-image-placeholder {
  font-size: 3rem;
}

.post-content {
  padding: 1.75rem;
}

.post-meta {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 0.75rem;
}

.post-category {
  padding: 0.25rem 0.75rem;
  background: rgba(168, 190, 223, 0.3);
  color: var(--color-primary-dark);
  font-size: 0.75rem;
  font-weight: 600;
  border-radius: 4px;
}

.post-date {
  font-size: 0.85rem;
  color: var(--color-text-muted);
}

.post-card h3 {
  font-size: 1.25rem;
  color: var(--color-text);
  margin-bottom: 0.75rem;
  font-weight: 700;
}

.post-card p {
  color: var(--color-text-light);
  margin-bottom: 1.25rem;
  line-height: 1.6;
}

.post-link {
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
  color: var(--color-primary-dark);
  font-weight: 600;
  font-size: 0.95rem;
}

.post-link:hover {
  color: var(--color-accent-dark);
}

.post-link svg {
  transition: transform var(--transition-fast);
}

.post-link:hover svg {
  transform: translateX(4px);
}

/* Responsive */
@media (max-width: 768px) {
  .hero-content {
    flex-direction: column;
    text-align: center;
  }

  .hero-visual {
    display: none;
  }

  .hero-actions {
    justify-content: center;
  }

  .section {
    padding: 4rem 1.5rem;
  }

  .section-title {
    font-size: 2rem;
  }

  .posts-grid {
    grid-template-columns: 1fr;
  }
}
</style>
