<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <div class="footer-section">
          <h3>Let's Connect</h3>
          <div class="social-links">
            <a href="https://github.com/yourusername" target="_blank" rel="noopener">
              <span class="social-icon">📧</span> Email
            </a>
            <a href="https://linkedin.com/in/yourusername" target="_blank" rel="noopener">
              <span class="social-icon">💼</span> LinkedIn
            </a>
            <a href="https://github.com/yourusername" target="_blank" rel="noopener">
              <span class="social-icon">🐙</span> GitHub
            </a>
            <a href="https://twitter.com/yourusername" target="_blank" rel="noopener">
              <span class="social-icon">🐦</span> Twitter
            </a>
          </div>
        </div>
        
        <div class="footer-section">
          <h3>Quick Links</h3>
          <div class="footer-links">
            <router-link to="/about">About Me</router-link>
            <router-link to="/projects">My Work</router-link>
            <router-link to="/contact">Get in Touch</router-link>
          </div>
        </div>
      </div>
      
      <div class="footer-bottom">
        <p>&copy; {{ currentYear }} Your Name. Built with Vue.js</p>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'Footer',
  computed: {
    currentYear() {
      return new Date().getFullYear()
    }
  }
}
</script>

<style scoped>
.footer {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 3rem 0 1rem;
  margin-top: 4rem;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-bottom: 2rem;
}

.footer-section h3 {
  margin-bottom: 1rem;
  font-size: 1.2rem;
  font-weight: 600;
}

.social-links,
.footer-links {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.social-links a,
.footer-links a {
  color: rgba(255, 255, 255, 0.8);
  text-decoration: none;
  transition: color 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.social-links a:hover,
.footer-links a:hover {
  color: white;
}

.social-icon {
  font-size: 1.2rem;
}

.footer-bottom {
  text-align: center;
  padding-top: 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
  color: rgba(255, 255, 255, 0.8);
}

@media (max-width: 768px) {
  .footer {
    padding: 2rem 0 1rem;
  }
  
  .footer-content {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
  
  .social-links,
  .footer-links {
    flex-direction: row;
    flex-wrap: wrap;
    gap: 1rem;
  }
}
</style>
