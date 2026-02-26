<script setup>
import { ref } from 'vue'

// 照片数据 - 后续替换为真实照片
const photos = ref([
  {
    id: 1,
    src: null,
    placeholder: '🌅',
    title: '照片标题',
    location: '地点',
    date: '2024'
  },
  {
    id: 2,
    src: null,
    placeholder: '🏔️',
    title: '照片标题',
    location: '地点',
    date: '2024'
  },
  {
    id: 3,
    src: null,
    placeholder: '🌊',
    title: '照片标题',
    location: '地点',
    date: '2024'
  },
  {
    id: 4,
    src: null,
    placeholder: '🌸',
    title: '照片标题',
    location: '地点',
    date: '2024'
  },
  {
    id: 5,
    src: null,
    placeholder: '🌆',
    title: '照片标题',
    location: '地点',
    date: '2024'
  },
  {
    id: 6,
    src: null,
    placeholder: '🌲',
    title: '照片标题',
    location: '地点',
    date: '2024'
  },
  {
    id: 7,
    src: null,
    placeholder: '🍂',
    title: '照片标题',
    location: '地点',
    date: '2024'
  },
  {
    id: 8,
    src: null,
    placeholder: '🌙',
    title: '照片标题',
    location: '地点',
    date: '2024'
  }
])

const selectedPhoto = ref(null)

const openPhoto = (photo) => {
  selectedPhoto.value = photo
}

const closePhoto = () => {
  selectedPhoto.value = null
}
</script>

<template>
  <div class="gallery">
    <header class="page-header">
      <div class="header-bg">
        <div class="gradient-orb orb-1"></div>
        <div class="gradient-orb orb-2"></div>
      </div>
      <div class="header-content">
        <span class="page-tag">Photography</span>
        <h1 class="page-title">摄影集</h1>
        <p class="page-subtitle">用镜头记录世界的美好</p>
      </div>
    </header>

    <div class="container">
      <div class="gallery-grid">
        <div
          v-for="photo in photos"
          :key="photo.id"
          class="photo-card"
          @click="openPhoto(photo)"
        >
          <div class="photo-image">
            <div class="photo-placeholder">{{ photo.placeholder }}</div>
          </div>
          <div class="photo-overlay">
            <h3 class="photo-title">{{ photo.title }}</h3>
            <p class="photo-location">{{ photo.location }}</p>
          </div>
        </div>
      </div>

      <div class="gallery-hint">
        <p>📸 这里将展示你的摄影作品</p>
        <p class="hint-text">将照片放入 public/photos/ 目录，并更新 src/views/Gallery.vue 中的照片数据即可</p>
      </div>
    </div>

    <!-- Lightbox -->
    <div v-if="selectedPhoto" class="lightbox" @click="closePhoto">
      <div class="lightbox-content" @click.stop>
        <button class="lightbox-close" @click="closePhoto">×</button>
        <div class="lightbox-image">
          <div class="photo-placeholder large">{{ selectedPhoto.placeholder }}</div>
        </div>
        <div class="lightbox-info">
          <h3>{{ selectedPhoto.title }}</h3>
          <p>{{ selectedPhoto.location }} · {{ selectedPhoto.date }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.gallery {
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
  background: rgba(216, 201, 186, 0.5);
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

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
}

.photo-card {
  position: relative;
  aspect-ratio: 1;
  border-radius: 16px;
  overflow: hidden;
  cursor: pointer;
  transition: all var(--transition-normal);
  border: 1px solid rgba(168, 190, 223, 0.15);
}

.photo-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 25px 50px var(--color-shadow);
}

.photo-image {
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(168, 190, 223, 0.2) 0%, rgba(199, 213, 232, 0.15) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.photo-placeholder {
  font-size: 4rem;
  opacity: 0.6;
}

.photo-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 1.5rem;
  background: linear-gradient(to top, rgba(61, 74, 92, 0.9) 0%, transparent 100%);
  transform: translateY(100%);
  transition: transform var(--transition-normal);
}

.photo-card:hover .photo-overlay {
  transform: translateY(0);
}

.photo-title {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--color-white);
  margin-bottom: 0.25rem;
}

.photo-location {
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.7);
}

.gallery-hint {
  text-align: center;
  margin-top: 3rem;
  padding: 2rem;
  background: var(--color-white);
  border-radius: 16px;
  border: 1px dashed rgba(168, 190, 223, 0.3);
}

.gallery-hint p {
  color: var(--color-text-light);
  margin-bottom: 0.5rem;
}

.gallery-hint p:first-child {
  font-size: 1.1rem;
  color: var(--color-text);
  font-weight: 500;
}

.hint-text {
  font-size: 0.9rem;
  color: var(--color-text-muted);
}

/* Lightbox */
.lightbox {
  position: fixed;
  inset: 0;
  background: rgba(61, 74, 92, 0.95);
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.lightbox-content {
  max-width: 800px;
  width: 100%;
  background: var(--color-white);
  border-radius: 20px;
  overflow: hidden;
  position: relative;
  animation: scaleIn 0.3s ease;
}

@keyframes scaleIn {
  from { transform: scale(0.9); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}

.lightbox-close {
  position: absolute;
  top: 1rem;
  right: 1rem;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: none;
  background: rgba(61, 74, 92, 0.1);
  font-size: 1.5rem;
  cursor: pointer;
  transition: all var(--transition-fast);
  z-index: 1;
}

.lightbox-close:hover {
  background: rgba(61, 74, 92, 0.2);
}

.lightbox-image {
  width: 100%;
  aspect-ratio: 16/10;
  background: linear-gradient(135deg, rgba(168, 190, 223, 0.2) 0%, rgba(199, 213, 232, 0.15) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.photo-placeholder.large {
  font-size: 6rem;
}

.lightbox-info {
  padding: 1.5rem;
  text-align: center;
}

.lightbox-info h3 {
  font-size: 1.25rem;
  color: var(--color-text);
  margin-bottom: 0.25rem;
}

.lightbox-info p {
  color: var(--color-text-light);
  font-size: 0.9rem;
}

@media (max-width: 768px) {
  .page-title {
    font-size: 2.25rem;
  }

  .gallery-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 1rem;
  }
}
</style>
