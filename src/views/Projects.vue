<template>
  <div class="projects">
    <section class="projects-hero section">
      <div class="container">
        <h1 class="page-title">My Projects</h1>
        <p class="projects-intro">
          Here's a collection of projects I've worked on, showcasing different 
          technologies and approaches to solve various challenges.
        </p>
        
        <!-- Filter Buttons -->
        <div class="filter-buttons">
          <button 
            v-for="filter in filters" 
            :key="filter"
            :class="{ active: activeFilter === filter }"
            @click="setFilter(filter)"
            class="filter-btn"
          >
            {{ filter }}
          </button>
        </div>
      </div>
    </section>

    <section class="projects-grid-section section">
      <div class="container">
        <div class="projects-grid">
          <div 
            class="project-card"
            v-for="project in filteredProjects" 
            :key="project.id"
            @click="openProject(project)"
          >
            <div class="project-image">
              <div class="project-placeholder">{{ project.placeholder }}</div>
              <div class="project-overlay">
                <div class="project-actions">
                  <a :href="project.liveUrl" target="_blank" class="action-btn" @click.stop>
                    🔗 Live Demo
                  </a>
                  <a :href="project.githubUrl" target="_blank" class="action-btn" @click.stop>
                    💻 GitHub
                  </a>
                </div>
              </div>
            </div>
            <div class="project-content">
              <div class="project-header">
                <h3>{{ project.title }}</h3>
                <span class="project-status" :class="project.status">{{ project.status }}</span>
              </div>
              <p>{{ project.description }}</p>
              <div class="project-tech">
                <span v-for="tech in project.technologies" :key="tech" class="tech-tag">
                  {{ tech }}
                </span>
              </div>
              <div class="project-meta">
                <span class="project-date">{{ project.date }}</span>
                <span class="project-type">{{ project.type }}</span>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Empty State -->
        <div v-if="filteredProjects.length === 0" class="empty-state">
          <div class="empty-icon">🔍</div>
          <h3>No projects found</h3>
          <p>Try selecting a different filter to see more projects.</p>
        </div>
      </div>
    </section>

    <!-- Project Modal -->
    <div v-if="selectedProject" class="modal-overlay" @click="closeProject">
      <div class="modal-content" @click.stop>
        <button class="close-btn" @click="closeProject">✕</button>
        <div class="modal-header">
          <h2>{{ selectedProject.title }}</h2>
          <div class="modal-actions">
            <a :href="selectedProject.liveUrl" target="_blank" class="btn">Live Demo</a>
            <a :href="selectedProject.githubUrl" target="_blank" class="btn btn-outline">GitHub</a>
          </div>
        </div>
        <div class="modal-body">
          <div class="project-gallery">
            <div class="main-image">
              <div class="image-placeholder">{{ selectedProject.placeholder }}</div>
            </div>
          </div>
          <div class="project-details">
            <h3>About This Project</h3>
            <p>{{ selectedProject.longDescription }}</p>
            
            <h3>Technologies Used</h3>
            <div class="tech-list">
              <span v-for="tech in selectedProject.technologies" :key="tech" class="tech-item">
                {{ tech }}
              </span>
            </div>
            
            <h3>Key Features</h3>
            <ul class="features-list">
              <li v-for="feature in selectedProject.features" :key="feature">{{ feature }}</li>
            </ul>
            
            <h3>Challenges & Solutions</h3>
            <p>{{ selectedProject.challenges }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Projects',
  data() {
    return {
      activeFilter: 'All',
      selectedProject: null,
      filters: ['All', 'Web Apps', 'Mobile', 'API', 'Tools'],
      projects: [
        {
          id: 1,
          title: 'E-Commerce Platform',
          description: 'A full-featured e-commerce platform with shopping cart, payment processing, and admin dashboard.',
          longDescription: 'A comprehensive e-commerce solution built with Vue.js and Node.js. Features include user authentication, product catalog, shopping cart, order management, payment integration with Stripe, and a complete admin dashboard for inventory management.',
          technologies: ['Vue.js', 'Node.js', 'Express', 'MongoDB', 'Stripe', 'JWT'],
          placeholder: '🛒',
          type: 'Web Apps',
          status: 'completed',
          date: '2023',
          liveUrl: 'https://example.com',
          githubUrl: 'https://github.com/yourusername/ecommerce',
          features: [
            'User registration and authentication',
            'Product catalog with search and filters',
            'Shopping cart and checkout process',
            'Payment processing with Stripe',
            'Order tracking and history',
            'Admin dashboard for product management',
            'Responsive design for all devices'
          ],
          challenges: 'The main challenge was implementing a secure payment system and ensuring data consistency across the application. I solved this by implementing proper error handling, transaction management, and thorough testing of the payment flow.'
        },
        {
          id: 2,
          title: 'Task Management App',
          description: 'A collaborative task management application with real-time updates and team features.',
          longDescription: 'A collaborative project management tool that allows teams to create, assign, and track tasks in real-time. Built with React and Socket.io for real-time communication, featuring drag-and-drop functionality and team collaboration tools.',
          technologies: ['React', 'Socket.io', 'Express', 'PostgreSQL', 'Redis'],
          placeholder: '📋',
          type: 'Web Apps',
          status: 'completed',
          date: '2023',
          liveUrl: 'https://example.com',
          githubUrl: 'https://github.com/yourusername/taskapp',
          features: [
            'Real-time task updates',
            'Drag and drop task management',
            'Team collaboration features',
            'File attachments and comments',
            'Project timelines and deadlines',
            'Email notifications',
            'Advanced filtering and search'
          ],
          challenges: 'Implementing real-time features while maintaining performance was challenging. I used Socket.io for real-time communication and Redis for caching to ensure smooth user experience even with multiple concurrent users.'
        },
        {
          id: 3,
          title: 'Weather Dashboard',
          description: 'A responsive weather application with location-based forecasts and interactive charts.',
          longDescription: 'A comprehensive weather application that provides current weather conditions, 7-day forecasts, and interactive charts showing weather trends. Features geolocation support and beautiful data visualizations.',
          technologies: ['Vue.js', 'Chart.js', 'Weather API', 'Geolocation API'],
          placeholder: '🌤️',
          type: 'Web Apps',
          status: 'completed',
          date: '2022',
          liveUrl: 'https://example.com',
          githubUrl: 'https://github.com/yourusername/weather',
          features: [
            'Current weather conditions',
            '7-day weather forecast',
            'Interactive weather charts',
            'Geolocation support',
            'Search by city name',
            'Weather alerts and warnings',
            'Beautiful animations and transitions'
          ],
          challenges: 'Handling different weather APIs and creating responsive charts was complex. I implemented a fallback system for API failures and used Chart.js with custom configurations to create beautiful, responsive visualizations.'
        },
        {
          id: 4,
          title: 'REST API for Blog',
          description: 'A robust RESTful API for a blogging platform with authentication and CRUD operations.',
          longDescription: 'A complete REST API built with Node.js and Express, featuring JWT authentication, CRUD operations for blog posts, user management, and comprehensive API documentation with Swagger.',
          technologies: ['Node.js', 'Express', 'MongoDB', 'JWT', 'Swagger'],
          placeholder: '🔌',
          type: 'API',
          status: 'completed',
          date: '2022',
          liveUrl: 'https://api.example.com/docs',
          githubUrl: 'https://github.com/yourusername/blog-api',
          features: [
            'JWT-based authentication',
            'CRUD operations for posts',
            'User profile management',
            'Comment system',
            'File upload for images',
            'API rate limiting',
            'Comprehensive documentation'
          ],
          challenges: 'Designing a scalable API architecture and implementing proper security measures were key challenges. I used middleware for authentication, validation, and implemented rate limiting to prevent abuse.'
        },
        {
          id: 5,
          title: 'React Native Todo App',
          description: 'A cross-platform mobile app for task management with offline capabilities.',
          longDescription: 'A feature-rich mobile application built with React Native, featuring offline data synchronization, push notifications, and a beautiful user interface optimized for mobile devices.',
          technologies: ['React Native', 'AsyncStorage', 'Push Notifications'],
          placeholder: '📱',
          type: 'Mobile',
          status: 'in-progress',
          date: '2023',
          liveUrl: 'https://play.google.com/store',
          githubUrl: 'https://github.com/yourusername/rn-todo',
          features: [
            'Cross-platform compatibility',
            'Offline data storage',
            'Push notifications',
            'Task categories and tags',
            'Dark mode support',
            'Gesture-based interactions',
            'Data export functionality'
          ],
          challenges: 'Implementing offline functionality and ensuring smooth performance on both iOS and Android was challenging. I used AsyncStorage for local data persistence and implemented a sync mechanism for when the device comes back online.'
        },
        {
          id: 6,
          title: 'Build Tool CLI',
          description: 'A command-line tool for automating development workflows and build processes.',
          longDescription: 'A Node.js CLI tool that automates common development tasks like code generation, build optimization, and deployment. Features include customizable templates and plugin architecture.',
          technologies: ['Node.js', 'Commander.js', 'Inquirer.js', 'Chalk'],
          placeholder: '⚙️',
          type: 'Tools',
          status: 'completed',
          date: '2022',
          liveUrl: 'https://npmjs.com/package/your-cli',
          githubUrl: 'https://github.com/yourusername/build-cli',
          features: [
            'Interactive command-line interface',
            'Customizable project templates',
            'Automated build processes',
            'Plugin architecture',
            'Configuration management',
            'Progress indicators',
            'Cross-platform support'
          ],
          challenges: 'Creating a user-friendly CLI experience and ensuring compatibility across different operating systems required careful design. I used inquirer.js for interactive prompts and implemented comprehensive error handling.'
        }
      ]
    }
  },
  computed: {
    filteredProjects() {
      if (this.activeFilter === 'All') {
        return this.projects
      }
      return this.projects.filter(project => project.type === this.activeFilter)
    }
  },
  methods: {
    setFilter(filter) {
      this.activeFilter = filter
    },
    openProject(project) {
      this.selectedProject = project
      document.body.style.overflow = 'hidden'
    },
    closeProject() {
      this.selectedProject = null
      document.body.style.overflow = 'auto'
    }
  },
  beforeUnmount() {
    document.body.style.overflow = 'auto'
  }
}
</script>

<style scoped>
.projects {
  margin-top: 80px;
}

.projects-hero {
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  text-align: center;
  padding: 4rem 0;
}

.page-title {
  font-size: 3rem;
  font-weight: 700;
  margin-bottom: 1rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.projects-intro {
  font-size: 1.2rem;
  color: #666;
  max-width: 600px;
  margin: 0 auto 2rem;
  line-height: 1.6;
}

.filter-buttons {
  display: flex;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.filter-btn {
  padding: 0.5rem 1.5rem;
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 25px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 500;
}

.filter-btn:hover,
.filter-btn.active {
  background: #667eea;
  color: white;
  border-color: #667eea;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
}

.project-card {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  cursor: pointer;
}

.project-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
}

.project-image {
  position: relative;
  height: 200px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.project-placeholder {
  font-size: 4rem;
  transition: transform 0.3s ease;
}

.project-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.project-card:hover .project-overlay {
  opacity: 1;
}

.project-card:hover .project-placeholder {
  transform: scale(1.1);
}

.project-actions {
  display: flex;
  gap: 1rem;
}

.action-btn {
  padding: 0.5rem 1rem;
  background: white;
  color: #333;
  text-decoration: none;
  border-radius: 25px;
  font-weight: 500;
  transition: transform 0.3s ease;
}

.action-btn:hover {
  transform: scale(1.05);
}

.project-content {
  padding: 1.5rem;
}

.project-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 0.5rem;
}

.project-content h3 {
  font-size: 1.3rem;
  color: #333;
  margin: 0;
}

.project-status {
  padding: 0.25rem 0.75rem;
  border-radius: 15px;
  font-size: 0.8rem;
  font-weight: 500;
  text-transform: uppercase;
}

.project-status.completed {
  background: #e8f5e8;
  color: #2e7d2e;
}

.project-status.in-progress {
  background: #fff3cd;
  color: #856404;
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
  border-radius: 15px;
  font-size: 0.8rem;
  font-weight: 500;
}

.project-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.9rem;
  color: #888;
}

.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  color: #666;
}

.empty-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
}

.empty-state h3 {
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
}

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 2rem;
}

.modal-content {
  background: white;
  border-radius: 20px;
  max-width: 800px;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
  width: 100%;
}

.close-btn {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: #f0f0f0;
  border: none;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  cursor: pointer;
  font-size: 1.2rem;
  z-index: 10;
  transition: background 0.3s ease;
}

.close-btn:hover {
  background: #e0e0e0;
}

.modal-header {
  padding: 2rem 2rem 1rem;
  border-bottom: 1px solid #e0e0e0;
}

.modal-header h2 {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: #333;
}

.modal-actions {
  display: flex;
  gap: 1rem;
}

.modal-body {
  padding: 2rem;
}

.project-gallery {
  margin-bottom: 2rem;
}

.main-image {
  height: 300px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 15px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.image-placeholder {
  font-size: 6rem;
}

.project-details h3 {
  font-size: 1.3rem;
  color: #333;
  margin: 2rem 0 1rem;
}

.project-details p {
  color: #666;
  line-height: 1.6;
  margin-bottom: 1rem;
}

.tech-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.tech-item {
  background: #f0f0f0;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-weight: 500;
  color: #333;
}

.features-list {
  list-style: none;
  padding: 0;
}

.features-list li {
  padding: 0.5rem 0;
  color: #666;
  position: relative;
  padding-left: 1.5rem;
}

.features-list li::before {
  content: '✓';
  position: absolute;
  left: 0;
  color: #4caf50;
  font-weight: bold;
}

/* Responsive Design */
@media (max-width: 768px) {
  .page-title {
    font-size: 2.5rem;
  }
  
  .projects-grid {
    grid-template-columns: 1fr;
  }
  
  .filter-buttons {
    gap: 0.5rem;
  }
  
  .filter-btn {
    padding: 0.4rem 1rem;
    font-size: 0.9rem;
  }
  
  .modal-overlay {
    padding: 1rem;
  }
  
  .modal-content {
    max-height: 95vh;
  }
  
  .modal-header,
  .modal-body {
    padding: 1.5rem;
  }
  
  .modal-header h2 {
    font-size: 1.5rem;
  }
  
  .modal-actions {
    flex-direction: column;
  }
  
  .project-actions {
    flex-direction: column;
    gap: 0.5rem;
  }
  
  .project-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }
}
</style>
