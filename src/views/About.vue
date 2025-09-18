<template>
  <div class="about">
    <section class="about-hero section">
      <div class="container">
        <div class="about-content">
          <div class="about-text">
            <h1 class="page-title">About Me</h1>
            <p class="about-intro">
              I'm a passionate web developer with {{ yearsOfExperience }} years of experience 
              creating digital solutions that make a difference. I love turning complex problems 
              into simple, beautiful, and intuitive designs.
            </p>
          </div>
          <div class="about-image">
            <div class="profile-image">
              <span class="profile-placeholder">👨‍💻</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="experience-section section">
      <div class="container">
        <h2 class="section-title">My Journey</h2>
        <div class="timeline">
          <div class="timeline-item" v-for="item in timeline" :key="item.id">
            <div class="timeline-marker"></div>
            <div class="timeline-content">
              <div class="timeline-date">{{ item.date }}</div>
              <h3>{{ item.title }}</h3>
              <h4>{{ item.company }}</h4>
              <p>{{ item.description }}</p>
              <div class="timeline-skills">
                <span v-for="skill in item.skills" :key="skill" class="skill-tag">
                  {{ skill }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="skills-detailed section">
      <div class="container">
        <h2 class="section-title">Technical Skills</h2>
        <div class="skills-categories">
          <div class="skill-category" v-for="category in skillCategories" :key="category.name">
            <h3>{{ category.name }}</h3>
            <div class="skills-list">
              <div 
                class="skill-item" 
                v-for="skill in category.skills" 
                :key="skill.name"
              >
                <div class="skill-info">
                  <span class="skill-name">{{ skill.name }}</span>
                  <span class="skill-level">{{ skill.level }}%</span>
                </div>
                <div class="skill-bar">
                  <div 
                    class="skill-progress" 
                    :style="{ width: skill.level + '%' }"
                  ></div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="personal-section section">
      <div class="container">
        <h2 class="section-title">Beyond Code</h2>
        <div class="personal-grid">
          <div class="personal-card" v-for="interest in interests" :key="interest.title">
            <div class="personal-icon">{{ interest.icon }}</div>
            <h3>{{ interest.title }}</h3>
            <p>{{ interest.description }}</p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'About',
  data() {
    return {
      yearsOfExperience: new Date().getFullYear() - 2020, // Adjust base year as needed
      timeline: [
        {
          id: 1,
          date: '2023 - Present',
          title: 'Senior Frontend Developer',
          company: 'Tech Company Inc.',
          description: 'Leading frontend development projects, mentoring junior developers, and implementing modern web technologies.',
          skills: ['Vue.js', 'React', 'TypeScript', 'Team Leadership']
        },
        {
          id: 2,
          date: '2021 - 2023',
          title: 'Full Stack Developer',
          company: 'Digital Agency',
          description: 'Developed end-to-end web applications for various clients, from concept to deployment.',
          skills: ['JavaScript', 'Node.js', 'MongoDB', 'AWS']
        },
        {
          id: 3,
          date: '2020 - 2021',
          title: 'Junior Web Developer',
          company: 'Startup Solutions',
          description: 'Started my professional journey building responsive websites and learning modern development practices.',
          skills: ['HTML', 'CSS', 'JavaScript', 'Git']
        }
      ],
      skillCategories: [
        {
          name: 'Frontend',
          skills: [
            { name: 'Vue.js', level: 90 },
            { name: 'React', level: 85 },
            { name: 'JavaScript', level: 95 },
            { name: 'TypeScript', level: 80 },
            { name: 'CSS/SCSS', level: 90 }
          ]
        },
        {
          name: 'Backend',
          skills: [
            { name: 'Node.js', level: 85 },
            { name: 'Express.js', level: 80 },
            { name: 'Python', level: 75 },
            { name: 'REST APIs', level: 90 },
            { name: 'GraphQL', level: 70 }
          ]
        },
        {
          name: 'Database & Tools',
          skills: [
            { name: 'MongoDB', level: 80 },
            { name: 'PostgreSQL', level: 75 },
            { name: 'Git', level: 95 },
            { name: 'Docker', level: 70 },
            { name: 'AWS', level: 65 }
          ]
        }
      ],
      interests: [
        {
          icon: '📚',
          title: 'Continuous Learning',
          description: 'Always exploring new technologies and staying up-to-date with industry trends.'
        },
        {
          icon: '🎨',
          title: 'Design & UX',
          description: 'Passionate about creating beautiful and intuitive user experiences.'
        },
        {
          icon: '🌱',
          title: 'Open Source',
          description: 'Contributing to open source projects and sharing knowledge with the community.'
        },
        {
          icon: '🏃‍♂️',
          title: 'Fitness',
          description: 'Staying active and maintaining work-life balance through regular exercise.'
        }
      ]
    }
  }
}
</script>

<style scoped>
.about {
  margin-top: 80px;
}

.about-hero {
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  min-height: 50vh;
  display: flex;
  align-items: center;
}

.about-content {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 3rem;
  align-items: center;
}

.page-title {
  font-size: 3rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.about-intro {
  font-size: 1.2rem;
  line-height: 1.6;
  color: #666;
}

.profile-image {
  width: 250px;
  height: 250px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto;
  box-shadow: 0 20px 40px rgba(102, 126, 234, 0.3);
}

.profile-placeholder {
  font-size: 5rem;
}

.section-title {
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 3rem;
  font-weight: 600;
}

/* Timeline */
.timeline {
  position: relative;
  max-width: 800px;
  margin: 0 auto;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 50%;
  top: 0;
  bottom: 0;
  width: 2px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  transform: translateX(-50%);
}

.timeline-item {
  position: relative;
  margin-bottom: 3rem;
}

.timeline-item:nth-child(odd) .timeline-content {
  margin-right: calc(50% + 2rem);
  text-align: right;
}

.timeline-item:nth-child(even) .timeline-content {
  margin-left: calc(50% + 2rem);
}

.timeline-marker {
  position: absolute;
  left: 50%;
  top: 0;
  width: 20px;
  height: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50%;
  transform: translateX(-50%);
  box-shadow: 0 0 0 4px white, 0 0 0 8px #667eea;
}

.timeline-content {
  background: white;
  padding: 2rem;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.timeline-date {
  color: #667eea;
  font-weight: 600;
  font-size: 0.9rem;
  margin-bottom: 0.5rem;
}

.timeline-content h3 {
  font-size: 1.3rem;
  margin-bottom: 0.25rem;
  color: #333;
}

.timeline-content h4 {
  font-size: 1rem;
  color: #666;
  margin-bottom: 1rem;
  font-weight: 500;
}

.timeline-content p {
  color: #777;
  line-height: 1.6;
  margin-bottom: 1rem;
}

.timeline-skills {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.timeline-item:nth-child(odd) .timeline-skills {
  justify-content: flex-end;
}

.skill-tag {
  background: #e3f2fd;
  color: #1976d2;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 500;
}

/* Skills Detailed */
.skills-detailed {
  background: #f8f9fa;
}

.skills-categories {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.skill-category {
  background: white;
  padding: 2rem;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.skill-category h3 {
  font-size: 1.3rem;
  margin-bottom: 1.5rem;
  color: #333;
  text-align: center;
}

.skill-item {
  margin-bottom: 1.5rem;
}

.skill-info {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
}

.skill-name {
  font-weight: 500;
  color: #333;
}

.skill-level {
  color: #667eea;
  font-weight: 600;
}

.skill-bar {
  height: 8px;
  background: #e0e0e0;
  border-radius: 4px;
  overflow: hidden;
}

.skill-progress {
  height: 100%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 4px;
  transition: width 0.3s ease;
}

/* Personal Section */
.personal-section {
  background: white;
}

.personal-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.personal-card {
  text-align: center;
  padding: 2rem;
  border-radius: 15px;
  background: #f8f9fa;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.personal-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
}

.personal-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.personal-card h3 {
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
  color: #333;
}

.personal-card p {
  color: #666;
  line-height: 1.5;
}

/* Responsive Design */
@media (max-width: 768px) {
  .about-content {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 2rem;
  }
  
  .page-title {
    font-size: 2.5rem;
  }
  
  .profile-image {
    width: 200px;
    height: 200px;
  }
  
  .profile-placeholder {
    font-size: 4rem;
  }
  
  .timeline::before {
    left: 20px;
  }
  
  .timeline-marker {
    left: 20px;
  }
  
  .timeline-item:nth-child(odd) .timeline-content,
  .timeline-item:nth-child(even) .timeline-content {
    margin-left: 3rem;
    margin-right: 0;
    text-align: left;
  }
  
  .timeline-item:nth-child(odd) .timeline-skills {
    justify-content: flex-start;
  }
  
  .skills-categories {
    grid-template-columns: 1fr;
  }
  
  .section-title {
    font-size: 2rem;
  }
}
</style>
