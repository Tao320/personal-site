<script setup>
import { ref } from 'vue'

const posts = ref([
  {
    id: 1,
    title: 'Vue 3 组合式 API 实践指南',
    date: '2024-02-15',
    category: '技术',
    excerpt: '深入探索 Vue 3 Composition API 的最佳实践，包括响应式原理、生命周期管理和代码组织方式...',
    tags: ['Vue', '前端']
  },
  {
    id: 2,
    title: '构建高性能前端应用的思考',
    date: '2024-01-28',
    category: '技术',
    excerpt: '从前端架构、资源加载、运行时优化等多个维度，探讨如何构建真正高性能的前端应用...',
    tags: ['性能优化', '架构']
  },
  {
    id: 3,
    title: '一次说走就走的旅行',
    date: '2024-01-10',
    category: '生活',
    excerpt: '旅行不仅是去看风景，更是一种与自己对话的方式。记录这次难忘的旅程...',
    tags: ['旅行', '摄影']
  },
  {
    id: 4,
    title: '从零开始学习 Node.js',
    date: '2023-12-20',
    category: '技术',
    excerpt: '作为前端开发者，学习 Node.js 是理解后端的第一步。这篇文章记录我的学习路径...',
    tags: ['Node.js', '后端']
  }
])

const selectedCategory = ref('全部')
const categories = ['全部', '技术', '生活']

const filteredPosts = ref(posts.value)

const filterPosts = (category) => {
  selectedCategory.value = category
  if (category === '全部') {
    filteredPosts.value = posts.value
  } else {
    filteredPosts.value = posts.value.filter(post => post.category === category)
  }
}
</script>

<template>
  <div class="blog">
    <header class="page-header">
      <div class="header-bg">
        <div class="gradient-orb orb-1"></div>
        <div class="gradient-orb orb-2"></div>
      </div>
      <div class="header-content">
        <span class="page-tag">Blog</span>
        <h1 class="page-title">博客</h1>
        <p class="page-subtitle">记录技术探索与生活感悟</p>
      </div>
    </header>

    <div class="container">
      <div class="filter-tabs">
        <button
          v-for="cat in categories"
          :key="cat"
          class="filter-btn"
          :class="{ active: selectedCategory === cat }"
          @click="filterPosts(cat)"
        >
          {{ cat }}
        </button>
      </div>

      <div class="posts-list">
        <article v-for="post in filteredPosts" :key="post.id" class="post-item">
          <div class="post-number">{{ String(post.id).padStart(2, '0') }}</div>
          <div class="post-content">
            <div class="post-meta">
              <span class="post-category">{{ post.category }}</span>
              <span class="post-date">{{ post.date }}</span>
            </div>
            <h2 class="post-title">{{ post.title }}</h2>
            <p class="post-excerpt">{{ post.excerpt }}</p>
            <div class="post-tags">
              <span v-for="tag in post.tags" :key="tag" class="tag">{{ tag }}</span>
            </div>
          </div>
          <div class="post-arrow">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M5 12h14M12 5l7 7-7 7"/>
            </svg>
          </div>
        </article>
      </div>
    </div>
  </div>
</template>

<style scoped>
.blog {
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
  width: 300px;
  height: 300px;
  background: rgba(168, 190, 223, 0.5);
  top: -50%;
  right: -10%;
}

.orb-2 {
  width: 250px;
  height: 250px;
  background: rgba(199, 213, 232, 0.5);
  bottom: -30%;
  left: -5%;
}

.header-content {
  position: relative;
  z-index: 1;
}

.page-tag {
  display: inline-block;
  padding: 0.375rem 1rem;
  background: rgba(168, 190, 223, 0.3);
  color: var(--color-primary-dark);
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
  max-width: 900px;
  margin: 0 auto;
  padding: 3rem 2rem;
}

.filter-tabs {
  display: flex;
  justify-content: center;
  gap: 0.75rem;
  margin-bottom: 3rem;
}

.filter-btn {
  padding: 0.75rem 1.5rem;
  border: none;
  background: var(--color-white);
  color: var(--color-text-light);
  font-size: 0.95rem;
  font-weight: 500;
  cursor: pointer;
  border-radius: 10px;
  transition: all var(--transition-fast);
  border: 1px solid rgba(168, 190, 223, 0.2);
}

.filter-btn:hover {
  color: var(--color-primary-dark);
  border-color: var(--color-primary);
}

.filter-btn.active {
  background: var(--color-primary);
  color: var(--color-text);
  border-color: var(--color-primary);
}

.posts-list {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.post-item {
  background: var(--color-white);
  padding: 2rem 2.5rem;
  border-radius: 16px;
  transition: all var(--transition-normal);
  cursor: pointer;
  display: flex;
  align-items: flex-start;
  gap: 2rem;
  border: 1px solid rgba(168, 190, 223, 0.15);
}

.post-item:hover {
  transform: translateX(12px);
  box-shadow: 0 15px 40px var(--color-shadow);
  border-color: transparent;
}

.post-number {
  font-size: 2.5rem;
  font-weight: 800;
  color: rgba(168, 190, 223, 0.3);
  line-height: 1;
  min-width: 50px;
}

.post-content {
  flex: 1;
}

.post-meta {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 0.5rem;
}

.post-category {
  padding: 0.25rem 0.75rem;
  background: rgba(199, 213, 232, 0.4);
  color: var(--color-text);
  font-size: 0.75rem;
  font-weight: 600;
  border-radius: 4px;
}

.post-date {
  font-size: 0.85rem;
  color: var(--color-text-muted);
}

.post-title {
  font-size: 1.35rem;
  color: var(--color-text);
  margin-bottom: 0.5rem;
  font-weight: 700;
}

.post-excerpt {
  color: var(--color-text-light);
  margin-bottom: 1rem;
  line-height: 1.7;
  font-size: 0.95rem;
}

.post-tags {
  display: flex;
  gap: 0.5rem;
}

.tag {
  padding: 0.25rem 0.75rem;
  background: rgba(168, 190, 223, 0.2);
  color: var(--color-text-light);
  font-size: 0.8rem;
  border-radius: 20px;
  transition: all var(--transition-fast);
}

.post-item:hover .tag {
  background: rgba(168, 190, 223, 0.35);
  color: var(--color-primary-dark);
}

.post-arrow {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border-radius: 10px;
  background: rgba(168, 190, 223, 0.2);
  color: var(--color-primary-dark);
  transition: all var(--transition-fast);
}

.post-item:hover .post-arrow {
  background: var(--color-primary);
  color: var(--color-text);
  transform: translateX(5px);
}

@media (max-width: 768px) {
  .page-title {
    font-size: 2.25rem;
  }

  .post-item {
    flex-direction: column;
    padding: 1.5rem;
    gap: 1rem;
  }

  .post-number {
    font-size: 2rem;
  }

  .post-item:hover {
    transform: translateY(-5px);
  }

  .post-arrow {
    display: none;
  }
}
</style>
