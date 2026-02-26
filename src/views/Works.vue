<script setup>
import { ref } from 'vue'

const works = ref([
  {
    id: 1,
    title: '项目名称 A',
    description: '一个基于 Vue 3 的现代化后台管理系统，包含用户管理、数据分析等功能模块。',
    image: null,
    icon: '🖥️',
    tags: ['Vue 3', 'TypeScript', 'Element Plus'],
    link: '#'
  },
  {
    id: 2,
    title: '项目名称 B',
    description: '响应式电商网站，支持商品展示、购物车、订单管理等核心功能。',
    image: null,
    icon: '🛒',
    tags: ['Vue 3', 'Node.js', 'MongoDB'],
    link: '#'
  },
  {
    id: 3,
    title: '摄影作品集',
    description: '记录旅行中的美好瞬间，用镜头捕捉世界的不同面貌。',
    image: null,
    icon: '📷',
    tags: ['摄影', '旅行'],
    link: '#'
  },
  {
    id: 4,
    title: '开源工具',
    description: '一个提升开发效率的 CLI 工具，自动化处理重复性工作。',
    image: null,
    icon: '⚡',
    tags: ['Node.js', 'CLI'],
    link: '#'
  }
])
</script>

<template>
  <div class="works">
    <header class="page-header">
      <div class="header-bg">
        <div class="gradient-orb orb-1"></div>
        <div class="gradient-orb orb-2"></div>
      </div>
      <div class="header-content">
        <span class="page-tag">Portfolio</span>
        <h1 class="page-title">作品集</h1>
        <p class="page-subtitle">代码、设计、创意的集合</p>
      </div>
    </header>

    <div class="container">
      <div class="works-grid">
        <article v-for="work in works" :key="work.id" class="work-card">
          <div class="work-image">
            <div class="work-icon">{{ work.icon }}</div>
            <div class="work-overlay">
              <a :href="work.link" target="_blank" class="view-btn">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/>
                  <polyline points="15 3 21 3 21 9"/>
                  <line x1="10" y1="14" x2="21" y2="3"/>
                </svg>
                <span>查看详情</span>
              </a>
            </div>
          </div>
          <div class="work-content">
            <h3 class="work-title">{{ work.title }}</h3>
            <p class="work-desc">{{ work.description }}</p>
            <div class="work-tags">
              <span v-for="tag in work.tags" :key="tag" class="tag">{{ tag }}</span>
            </div>
          </div>
        </article>
      </div>
    </div>
  </div>
</template>

<style scoped>
.works {
  padding-bottom: 4rem;
}

.page-header {
  position: relative;
  text-align: center;
  padding: 5rem 2rem;
  overflow: hidden;
}

.header-bg {
  position: absolute;
  inset: 0;
}

.gradient-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(60px);
  opacity: 0.5;
}

.orb-1 {
  width: 350px;
  height: 350px;
  background: rgba(199, 213, 232, 0.5);
  top: -40%;
  left: 10%;
}

.orb-2 {
  width: 300px;
  height: 300px;
  background: rgba(168, 190, 223, 0.45);
  bottom: -20%;
  right: 5%;
}

.header-content {
  position: relative;
  z-index: 1;
}

.page-tag {
  display: inline-block;
  padding: 0.375rem 1rem;
  background: rgba(216, 201, 186, 0.4);
  color: var(--color-text);
  font-size: 0.8rem;
  font-weight: 600;
  border-radius: 20px;
  margin-bottom: 1rem;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.page-title {
  font-size: 3.5rem;
  font-weight: 800;
  color: var(--color-text);
  margin-bottom: 0.75rem;
  letter-spacing: -1px;
}

.page-subtitle {
  font-size: 1.15rem;
  color: var(--color-text-light);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 3rem 2rem;
}

.works-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2rem;
}

.work-card {
  background: var(--color-white);
  border-radius: 20px;
  overflow: hidden;
  transition: all var(--transition-normal);
  border: 1px solid rgba(168, 190, 223, 0.15);
}

.work-card:hover {
  transform: translateY(-12px);
  box-shadow: 0 30px 60px var(--color-shadow);
  border-color: transparent;
}

.work-image {
  position: relative;
  height: 200px;
  background: linear-gradient(135deg, rgba(168, 190, 223, 0.2) 0%, rgba(199, 213, 232, 0.15) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.work-icon {
  font-size: 4rem;
  transition: transform var(--transition-normal);
}

.work-card:hover .work-icon {
  transform: scale(1.15);
}

.work-overlay {
  position: absolute;
  inset: 0;
  background: rgba(168, 190, 223, 0.95);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity var(--transition-normal);
}

.work-card:hover .work-overlay {
  opacity: 1;
}

.view-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.875rem 1.5rem;
  background: var(--color-white);
  color: var(--color-text);
  border-radius: 10px;
  font-weight: 600;
  transition: all var(--transition-fast);
  transform: translateY(10px);
  opacity: 0;
}

.work-card:hover .view-btn {
  transform: translateY(0);
  opacity: 1;
}

.view-btn:hover {
  background: var(--color-bg-alt);
}

.work-content {
  padding: 1.75rem;
}

.work-title {
  font-size: 1.35rem;
  color: var(--color-text);
  margin-bottom: 0.75rem;
  font-weight: 700;
}

.work-desc {
  color: var(--color-text-light);
  font-size: 0.95rem;
  margin-bottom: 1.25rem;
  line-height: 1.7;
}

.work-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tag {
  padding: 0.375rem 0.875rem;
  background: rgba(168, 190, 223, 0.2);
  color: var(--color-text-light);
  font-size: 0.8rem;
  border-radius: 20px;
  transition: all var(--transition-fast);
}

.work-card:hover .tag {
  background: rgba(168, 190, 223, 0.35);
  color: var(--color-primary-dark);
}

@media (max-width: 768px) {
  .page-title {
    font-size: 2.25rem;
  }

  .works-grid {
    grid-template-columns: 1fr;
  }
}
</style>
