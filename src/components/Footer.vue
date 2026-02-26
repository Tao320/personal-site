<script setup>
const currentYear = new Date().getFullYear()
</script>

<template>
  <footer class="footer">
    <div class="footer-content">
      <div class="footer-brand">
        <span class="footer-logo">✨</span>
        <span class="footer-name">陶艺</span>
      </div>
      
      <div class="footer-links">
        <a href="mailto:peachart@qq.com" class="footer-link" title="Email">
          <svg viewBox="0 0 24 24" width="22" height="22" fill="currentColor">
            <path d="M20 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z"/>
          </svg>
        </a>
      </div>

      <p class="copyright">© {{ currentYear }} 陶艺. 用 ❤️ 和代码构建.</p>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  padding: 3rem 2rem;
  background: var(--color-bg-alt);
  border-top: 1px solid rgba(168, 190, 223, 0.15);
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
}

.footer-brand {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.footer-logo {
  font-size: 1.75rem;
}

.footer-name {
  font-size: 1.25rem;
  font-weight: 600;
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.footer-links {
  display: flex;
  gap: 1rem;
}

.footer-link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  border-radius: 12px;
  background: var(--color-white);
  color: var(--color-text-light);
  transition: all var(--transition-fast);
  border: 1px solid rgba(168, 190, 223, 0.2);
}

.footer-link:hover {
  background: var(--color-primary);
  color: var(--color-white);
  transform: translateY(-4px);
  box-shadow: 0 8px 20px var(--color-shadow);
}

.copyright {
  font-size: 0.9rem;
  color: var(--color-text-muted);
}
</style>
