<template>
  <div class="home">
    <!-- Hero Section -->
    <section class="hero">
      <div class="container">
        <div class="hero-content">
          <div class="hero-text">
            <h1 class="hero-title">
              Hi, I'm <span class="highlight">Clyde Tome</span>
            </h1>
            <h2 class="hero-subtitle">Full-Stack Web Developer</h2>
            <p class="hero-description">
              I create responsive websites and web applications 
              using modern technologies like Vue.js, ASP.NET Web APIs, and SQL.
              Currently working with VBScript/ASP Classic and maintaining legacy systems.
            </p>
            <div class="hero-buttons">
              <router-link to="/projects" class="btn">View My Work</router-link>
              <router-link to="/contact" class="btn btn-outline">Get in Touch</router-link>
              <button class="btn btn-secondary" @click="testAPI()">Test API</button>
            </div>
          </div>
          <div class="hero-image">
            <div class="profile-card">
              <div class="profile-avatar">
                <img src="/src/img/profile2.jpg" alt="Clyde Tome" class="profile-image" />
              </div>
              <div class="floating-elements">
                <div class="floating-element" style="--delay: 0s">⚡</div>
                <div class="floating-element" style="--delay: 1s">🚀</div>
                <div class="floating-element" style="--delay: 2s">💡</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Skills Section -->
    <section class="skills section">
      <div class="container">
        <h2 class="section-title">Technologies I Work With</h2>
        <div class="skills-grid">
          <div class="skill-card" v-for="skill in skills" :key="skill.name">
            <div class="skill-icon">{{ skill.icon }}</div>
            <h3>{{ skill.name }}</h3>
            <p>{{ skill.description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Featured Projects -->
    <section class="featured-projects section">
      <div class="container">
        <h2 class="section-title">Featured Projects</h2>
        <div class="projects-grid">
          <div class="project-card" v-for="project in featuredProjects" :key="project.id">
            <div class="project-image">
              <div class="project-placeholder">{{ project.placeholder }}</div>
            </div>
            <div class="project-content">
              <h3>{{ project.title }}</h3>
              <p>{{ project.description }}</p>
              <div class="project-tech">
                <span v-for="tech in project.technologies" :key="tech" class="tech-tag">
                  {{ tech }}
                </span>
              </div>
              <div class="project-links">
                <a href="#" class="project-link">Live Demo</a>
                <a href="#" class="project-link">GitHub</a>
              </div>
            </div>
          </div>
        </div>
        <div class="section-footer">
          <router-link to="/projects" class="btn">View All Projects</router-link>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'Home',
  data() {
    return {
      testAPI: async () => {
        try {
          const response = await fetch('http://localhost:5172/weatherforecast');
          const data = await response.json();
          console.log('API Response:', data);
          alert('API Test Successful! Check console for details.');
        } catch (error) {
          console.error('API Test Failed:', error);
          alert('API Test Failed! Check console for details.');
        }
      },
      skills: [
        {
          name: 'Frontend',
          icon: '🎨',
          description: 'Vue.js, HTML5, CSS3, JavaScript ES6+'
        },
        {
          name: 'Backend',
          icon: '⚙️',
          description: 'Node.js, Python, RESTful APIs'
        },
        {
          name: 'Database',
          icon: '🗄️',
          description: 'MySQL, MSSQL, Firebase'
        },
        {
          name: 'Tools',
          icon: '🛠️',
          description: 'Git, Vite'
        }
      ],
      featuredProjects: [
        {
          id: 1,
          title: 'E-Commerce Platform',
          description: 'A full-stack e-commerce solution with Vue.js frontend and Node.js backend.',
          technologies: ['Vue.js', 'Node.js', 'MongoDB', 'Stripe'],
          placeholder: '🛒'
        },
        {
          id: 2,
          title: 'Task Management App',
          description: 'A collaborative task management application with real-time updates.',
          technologies: ['React', 'Socket.io', 'Express', 'PostgreSQL'],
          placeholder: '📋'
        },
        {
          id: 3,
          title: 'Weather Dashboard',
          description: 'A responsive weather application with location-based forecasts.',
          technologies: ['Vue.js', 'Weather API', 'Chart.js'],
          placeholder: '🌤️'
        }
      ]
    }
  }
}
</script>

<style scoped>
/* Hero Section */
.hero {
  min-height: calc(100vh - 80px);
  display: flex;
  align-items: center;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  margin-top: 80px;
}

.hero-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 700;
  margin-bottom: 1rem;
  line-height: 1.2;
}

.highlight {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-subtitle {
  font-size: 1.5rem;
  color: #666;
  margin-bottom: 1.5rem;
  font-weight: 400;
}

.hero-description {
  font-size: 1.1rem;
  color: #777;
  margin-bottom: 2rem;
  line-height: 1.6;
}

.hero-buttons {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.profile-card {
  position: relative;
  background: white;
  border-radius: 20px;
  padding: 3rem;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  text-align: center;
}

.profile-avatar {
  width: 200px;
  height: 200px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto;
  position: relative;
}

.avatar-placeholder {
  font-size: 4rem;
}

.profile-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 50%;
}

.floating-elements {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  pointer-events: none;
}

.floating-element {
  position: absolute;
  font-size: 2rem;
  animation: float 3s ease-in-out infinite;
  animation-delay: var(--delay);
}

.floating-element:nth-child(1) {
  top: 20%;
  left: 10%;
}

.floating-element:nth-child(2) {
  top: 60%;
  right: 15%;
}

.floating-element:nth-child(3) {
  bottom: 20%;
  left: 20%;
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-20px); }
}

/* Section Styles */
.section-title {
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 3rem;
  font-weight: 600;
}

/* Skills Section */
.skills {
  background: white;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.skill-card {
  text-align: center;
  padding: 2rem;
  border-radius: 15px;
  background: #f8f9fa;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.skill-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
}

.skill-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.skill-card h3 {
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
  color: #333;
}

.skill-card p {
  color: #666;
  line-height: 1.5;
}

/* Featured Projects */
.featured-projects {
  background: #f8f9fa;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.project-card {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.project-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
}

.project-image {
  height: 200px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.project-placeholder {
  font-size: 4rem;
}

.project-content {
  padding: 1.5rem;
}

.project-content h3 {
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
  color: #333;
}

.project-content p {
  color: #666;
  margin-bottom: 1rem;
  line-height: 1.5;
}

.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.tech-tag {
  background: #e3f2fd;
  color: #1976d2;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 500;
}

.project-links {
  display: flex;
  gap: 1rem;
}

.project-link {
  color: #667eea;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.3s ease;
}

.project-link:hover {
  color: #764ba2;
}

.section-footer {
  text-align: center;
}

/* Responsive Design */
@media (max-width: 768px) {
  .hero-content {
    grid-template-columns: 1fr;
    gap: 2rem;
    text-align: center;
  }
  
  .hero-title {
    font-size: 2.5rem;
  }
  
  .hero-subtitle {
    font-size: 1.2rem;
  }
  
  .profile-card {
    padding: 2rem;
  }
  
  .profile-avatar {
    width: 150px;
    height: 150px;
  }
  
  .avatar-placeholder {
    font-size: 3rem;
  }
  
  .section-title {
    font-size: 2rem;
  }
  
  .projects-grid {
    grid-template-columns: 1fr;
  }
  
  .hero-buttons {
    justify-content: center;
  }
}
</style>
