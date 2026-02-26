<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const trails = ref([])
const mousePos = ref({ x: 0, y: 0 })
let animationId = null

const trailCount = 15
const trailDelay = 0.35  // 加快跟随速度

// 初始化轨迹点
for (let i = 0; i < trailCount; i++) {
  trails.value.push({
    x: 0,
    y: 0,
    scale: 1 - (i / trailCount) * 0.7,
    opacity: 1 - (i / trailCount) * 0.85
  })
}

const handleMouseMove = (e) => {
  mousePos.value = { x: e.clientX, y: e.clientY }
}

const animate = () => {
  // 第一个点直接跟随鼠标
  trails.value[0].x += (mousePos.value.x - trails.value[0].x) * trailDelay
  trails.value[0].y += (mousePos.value.y - trails.value[0].y) * trailDelay

  // 后续点跟随前一个点
  for (let i = 1; i < trailCount; i++) {
    const delay = trailDelay * (1 - i * 0.015)
    trails.value[i].x += (trails.value[i - 1].x - trails.value[i].x) * delay
    trails.value[i].y += (trails.value[i - 1].y - trails.value[i].y) * delay
  }

  animationId = requestAnimationFrame(animate)
}

onMounted(() => {
  // 初始化位置
  trails.value.forEach(trail => {
    trail.x = window.innerWidth / 2
    trail.y = window.innerHeight / 2
  })
  
  window.addEventListener('mousemove', handleMouseMove)
  animate()
})

onUnmounted(() => {
  window.removeEventListener('mousemove', handleMouseMove)
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
})
</script>

<template>
  <div class="mouse-trail">
    <div
      v-for="(trail, index) in trails"
      :key="index"
      class="trail-dot"
      :style="{
        left: trail.x + 'px',
        top: trail.y + 'px',
        transform: `translate(-50%, -50%) scale(${trail.scale})`,
        opacity: trail.opacity
      }"
    ></div>
  </div>
</template>

<style scoped>
.mouse-trail {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 9999;
}

.trail-dot {
  position: absolute;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: linear-gradient(135deg, #A8BEDF 0%, #C7D5E8 100%);
  will-change: transform, left, top, opacity;
}

.trail-dot:nth-child(odd) {
  background: linear-gradient(135deg, #7A9BC4 0%, #A8BEDF 100%);
}

@media (max-width: 768px) {
  .mouse-trail {
    display: none;
  }
}
</style>
