<script setup>
const skills = [
  { name: 'Vue.js', level: 90 },
  { name: 'JavaScript/TypeScript', level: 85 },
  { name: 'HTML/CSS', level: 90 },
  { name: 'React', level: 50 },
  { name: 'Node.js', level: 60 },
  { name: 'Python', level: 55 }
]

const experience = [
  {
    title: '前端开发工程师',
    company: '国电南瑞',
    period: '2024.06 - 至今',
    description: '负责公司核心产品的前端开发与维护，参与技术架构设计与优化。'
  },
  {
    title: '前端开发工程师',
    company: '华为终端（OD）',
    period: '2021.10 - 2024.06',
    description: '参与华为终端相关产品的前端开发，积累了大型项目协作经验。'
  },
  {
    title: '前端开发工程师',
    company: '苏州慧工云信息科技有限公司',
    period: '2019.11 - 2021.05',
    description: '负责工业互联网平台前端开发，从嵌入式转向前端开发的起点。'
  }
]

const education = [
  {
    title: '网络工程（嵌入式）',
    school: '苏州工学院',
    period: '2016.09 - 2020.06'
  }
]

const interests = ['✈️ 旅行', '📷 摄影']
</script>

<template>
  <div class="about">
    <header class="page-header">
      <div class="header-bg">
        <div class="gradient-orb orb-1"></div>
        <div class="gradient-orb orb-2"></div>
      </div>
      <div class="header-content">
        <div class="avatar-wrapper">
          <div class="avatar">
            <span>TY</span>
          </div>
          <div class="avatar-ring"></div>
        </div>
        <h1 class="page-title">陶艺</h1>
        <p class="page-subtitle">前端开发 · 用代码编织界面，以热爱丈量生活</p>
        <div class="header-tags">
          <span class="header-tag">💡 Vue</span>
          <span class="header-tag">🎨 Design</span>
          <span class="header-tag">📷 Photography</span>
        </div>
      </div>
    </header>

    <div class="container">
      <!-- About Me -->
      <section class="section">
        <h2 class="section-title">关于我</h2>
        <div class="about-content">
          <p>
            你好！我是陶艺，一名前端开发者。从嵌入式跨界到前端，在代码的世界里找到了热爱的方向。
          </p>
          <p>
            我相信技术不仅是工具，更是表达自我的方式。工作中追求代码的优雅与实用；生活中喜欢探索不同的可能——旅行、摄影，都是我认识世界的方式。
          </p>
          <p>
            这个网站是我的个人空间，记录技术探索的轨迹，也分享生活的点滴。希望能与你产生一些有意义的连接。
          </p>
        </div>
      </section>

      <!-- Skills -->
      <section class="section">
        <h2 class="section-title">技能</h2>
        <div class="skills-grid">
          <div v-for="skill in skills" :key="skill.name" class="skill-item">
            <div class="skill-header">
              <span class="skill-name">{{ skill.name }}</span>
              <span class="skill-level">{{ skill.level }}%</span>
            </div>
            <div class="skill-bar">
              <div class="skill-progress" :style="{ width: skill.level + '%' }"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Experience -->
      <section class="section">
        <h2 class="section-title">工作经历</h2>
        <div class="timeline">
          <div v-for="(exp, index) in experience" :key="index" class="timeline-item">
            <div class="timeline-dot"></div>
            <div class="timeline-content">
              <div class="timeline-header">
                <h3 class="timeline-title">{{ exp.title }}</h3>
                <span class="timeline-period">{{ exp.period }}</span>
              </div>
              <p class="timeline-company">{{ exp.company }}</p>
              <p class="timeline-desc">{{ exp.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Education -->
      <section class="section">
        <h2 class="section-title">教育经历</h2>
        <div class="timeline">
          <div v-for="(edu, index) in education" :key="index" class="timeline-item">
            <div class="timeline-dot"></div>
            <div class="timeline-content">
              <div class="timeline-header">
                <h3 class="timeline-title">{{ edu.title }}</h3>
                <span class="timeline-period">{{ edu.period }}</span>
              </div>
              <p class="timeline-company">{{ edu.school }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Interests -->
      <section class="section">
        <h2 class="section-title">兴趣</h2>
        <div class="interests-grid">
          <div v-for="interest in interests" :key="interest" class="interest-tag">
            {{ interest }}
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section class="section contact">
        <h2 class="section-title">联系我</h2>
        <p class="contact-text">
          欢迎通过以下方式与我取得联系：
        </p>
        <div class="contact-links">
          <a href="mailto:peachart@qq.com" class="contact-link">
            <div class="contact-icon">📧</div>
            <div class="contact-info">
              <span class="contact-label">邮箱</span>
              <span class="contact-value">peachart@qq.com</span>
            </div>
          </a>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
.about {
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
  width: 400px;
  height: 400px;
  background: rgba(168, 190, 223, 0.5);
  top: -30%;
  right: -5%;
}

.orb-2 {
  width: 300px;
  height: 300px;
  background: rgba(199, 213, 232, 0.5);
  bottom: -20%;
  left: 0;
}

.header-content {
  position: relative;
  z-index: 1;
}

.avatar-wrapper {
  position: relative;
  width: 140px;
  height: 140px;
  margin: 0 auto 1.5rem;
}

.avatar {
  width: 140px;
  height: 140px;
  border-radius: 50%;
  background: var(--gradient-primary);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 3rem;
  font-weight: 800;
  color: var(--color-text);
  position: relative;
  z-index: 1;
}

.avatar-ring {
  position: absolute;
  inset: -8px;
  border-radius: 50%;
  border: 3px dashed var(--color-primary-light);
  animation: spin 20s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.page-title {
  font-size: 2.75rem;
  font-weight: 800;
  color: var(--color-text);
  margin-bottom: 0.5rem;
  letter-spacing: -0.5px;
}

.page-subtitle {
  font-size: 1.15rem;
  color: var(--color-text-light);
  margin-bottom: 1.25rem;
}

.header-tags {
  display: flex;
  justify-content: center;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.header-tag {
  padding: 0.5rem 1rem;
  background: rgba(199, 213, 232, 0.4);
  color: var(--color-text);
  font-size: 0.85rem;
  font-weight: 500;
  border-radius: 20px;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 3rem 2rem;
}

.section {
  margin-bottom: 4rem;
}

.section-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-text);
  margin-bottom: 1.75rem;
  padding-bottom: 0.75rem;
  border-bottom: 3px solid var(--color-primary-light);
  display: inline-block;
}

.about-content p {
  color: var(--color-text);
  line-height: 1.9;
  margin-bottom: 1.25rem;
  font-size: 1.05rem;
}

.about-content p:last-child {
  margin-bottom: 0;
}

/* Skills */
.skills-grid {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.skill-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.625rem;
}

.skill-name {
  font-weight: 600;
  color: var(--color-text);
}

.skill-level {
  color: var(--color-primary-dark);
  font-size: 0.9rem;
  font-weight: 600;
}

.skill-bar {
  height: 10px;
  background: rgba(168, 190, 223, 0.2);
  border-radius: 5px;
  overflow: hidden;
}

.skill-progress {
  height: 100%;
  background: var(--gradient-primary);
  border-radius: 5px;
  transition: width 1s ease;
  position: relative;
}

.skill-progress::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(90deg, transparent 0%, rgba(255, 255, 255, 0.3) 50%, transparent 100%);
  animation: shimmer 2s infinite;
}

@keyframes shimmer {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}

/* Timeline */
.timeline {
  position: relative;
  padding-left: 2.5rem;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 0;
  top: 8px;
  bottom: 8px;
  width: 3px;
  background: linear-gradient(to bottom, var(--color-primary), var(--color-primary-light));
  border-radius: 3px;
}

.timeline-item {
  position: relative;
  padding-bottom: 2.5rem;
}

.timeline-item:last-child {
  padding-bottom: 0;
}

.timeline-dot {
  position: absolute;
  left: -2.5rem;
  top: 8px;
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: var(--color-white);
  border: 3px solid var(--color-primary);
  transform: translateX(-5.5px);
}

.timeline-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 0.25rem;
}

.timeline-title {
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--color-text);
}

.timeline-period {
  font-size: 0.9rem;
  color: var(--color-text);
  background: var(--color-primary);
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-weight: 500;
}

.timeline-company {
  font-size: 1rem;
  color: var(--color-accent-dark);
  margin-bottom: 0.5rem;
  font-weight: 500;
}

.timeline-desc {
  font-size: 0.95rem;
  color: var(--color-text-light);
  line-height: 1.7;
}

/* Interests */
.interests-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.interest-tag {
  padding: 1rem 1.5rem;
  background: var(--color-white);
  border-radius: 12px;
  font-size: 1rem;
  color: var(--color-text);
  border: 1px solid rgba(168, 190, 223, 0.25);
  transition: all var(--transition-fast);
}

.interest-tag:hover {
  background: var(--gradient-primary);
  color: var(--color-text);
  border-color: transparent;
  transform: translateY(-3px);
  box-shadow: 0 8px 20px var(--color-shadow);
}

/* Contact */
.contact-text {
  color: var(--color-text-light);
  margin-bottom: 1.5rem;
  font-size: 1.05rem;
}

.contact-links {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.contact-link {
  display: flex;
  align-items: center;
  gap: 1.25rem;
  padding: 1.25rem 1.5rem;
  background: var(--color-white);
  border-radius: 16px;
  transition: all var(--transition-fast);
  border: 1px solid rgba(168, 190, 223, 0.15);
}

.contact-link:hover {
  background: var(--gradient-primary);
  color: var(--color-text);
  transform: translateX(10px);
  border-color: transparent;
  box-shadow: 0 10px 25px var(--color-shadow);
}

.contact-icon {
  font-size: 2rem;
}

.contact-info {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.contact-label {
  font-size: 0.8rem;
  opacity: 0.7;
}

.contact-value {
  font-weight: 600;
  font-size: 1rem;
}

@media (max-width: 768px) {
  .page-title {
    font-size: 2rem;
  }

  .timeline-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .contact-link:hover {
    transform: translateY(-5px);
  }
}
</style>
