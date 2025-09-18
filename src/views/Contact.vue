<template>
  <div class="contact">
    <section class="contact-hero section">
      <div class="container">
        <h1 class="page-title">Get In Touch</h1>
        <p class="contact-intro">
          I'm always interested in new opportunities and collaborations. 
          Whether you have a project in mind or just want to say hello, 
          I'd love to hear from you!
        </p>
      </div>
    </section>

    <section class="contact-content section">
      <div class="container">
        <div class="contact-grid">
          <!-- Contact Form -->
          <div class="contact-form-section">
            <h2>Send Me a Message</h2>
            <form @submit.prevent="submitForm" class="contact-form">
              <div class="form-group">
                <label for="name">Name *</label>
                <input 
                  type="text" 
                  id="name" 
                  v-model="form.name" 
                  required
                  :class="{ error: errors.name }"
                >
                <span v-if="errors.name" class="error-message">{{ errors.name }}</span>
              </div>
              
              <div class="form-group">
                <label for="email">Email *</label>
                <input 
                  type="email" 
                  id="email" 
                  v-model="form.email" 
                  required
                  :class="{ error: errors.email }"
                >
                <span v-if="errors.email" class="error-message">{{ errors.email }}</span>
              </div>
              
              <div class="form-group">
                <label for="subject">Subject *</label>
                <input 
                  type="text" 
                  id="subject" 
                  v-model="form.subject" 
                  required
                  :class="{ error: errors.subject }"
                >
                <span v-if="errors.subject" class="error-message">{{ errors.subject }}</span>
              </div>
              
              <div class="form-group">
                <label for="message">Message *</label>
                <textarea 
                  id="message" 
                  v-model="form.message" 
                  rows="6" 
                  required
                  :class="{ error: errors.message }"
                ></textarea>
                <span v-if="errors.message" class="error-message">{{ errors.message }}</span>
              </div>
              
              <button type="submit" class="btn submit-btn" :disabled="isSubmitting">
                <span v-if="isSubmitting">Sending...</span>
                <span v-else>Send Message</span>
              </button>
              
              <div v-if="submitMessage" class="submit-message" :class="submitMessageType">
                {{ submitMessage }}
              </div>
            </form>
          </div>

          <!-- Contact Info -->
          <div class="contact-info-section">
            <h2>Other Ways to Reach Me</h2>
            
            <div class="contact-methods">
              <div class="contact-method">
                <div class="method-icon">📧</div>
                <div class="method-content">
                  <h3>Email</h3>
                  <p>your.email@example.com</p>
                  <a href="mailto:your.email@example.com" class="method-link">Send Email</a>
                </div>
              </div>
              
              <div class="contact-method">
                <div class="method-icon">💼</div>
                <div class="method-content">
                  <h3>LinkedIn</h3>
                  <p>Let's connect professionally</p>
                  <a href="https://linkedin.com/in/yourprofile" target="_blank" class="method-link">View Profile</a>
                </div>
              </div>
              
              <div class="contact-method">
                <div class="method-icon">🐙</div>
                <div class="method-content">
                  <h3>GitHub</h3>
                  <p>Check out my code and projects</p>
                  <a href="https://github.com/yourusername" target="_blank" class="method-link">View GitHub</a>
                </div>
              </div>
              
              <div class="contact-method">
                <div class="method-icon">🐦</div>
                <div class="method-content">
                  <h3>Twitter</h3>
                  <p>Follow me for tech updates</p>
                  <a href="https://twitter.com/yourusername" target="_blank" class="method-link">Follow Me</a>
                </div>
              </div>
            </div>

            <!-- Availability -->
            <div class="availability-card">
              <h3>Current Availability</h3>
              <div class="availability-status">
                <span class="status-indicator available"></span>
                <span class="status-text">Available for new projects</span>
              </div>
              <p>I'm currently available for freelance work and full-time opportunities. Response time is typically within 24 hours.</p>
            </div>

            <!-- Location -->
            <div class="location-card">
              <h3>📍 Location</h3>
              <p>Based in Your City, Country</p>
              <p class="timezone">Timezone: GMT+0</p>
              <p class="remote-note">Open to remote work worldwide</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- FAQ Section -->
    <section class="faq-section section">
      <div class="container">
        <h2 class="section-title">Frequently Asked Questions</h2>
        <div class="faq-grid">
          <div class="faq-item" v-for="faq in faqs" :key="faq.id">
            <h3>{{ faq.question }}</h3>
            <p>{{ faq.answer }}</p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'Contact',
  data() {
    return {
      form: {
        name: '',
        email: '',
        subject: '',
        message: ''
      },
      errors: {},
      isSubmitting: false,
      submitMessage: '',
      submitMessageType: '',
      faqs: [
        {
          id: 1,
          question: 'What type of projects do you work on?',
          answer: 'I work on web applications, mobile apps, APIs, and custom development projects. I specialize in Vue.js, React, and Node.js but am always open to learning new technologies.'
        },
        {
          id: 2,
          question: 'What is your typical project timeline?',
          answer: 'Project timelines vary depending on complexity and scope. Small projects typically take 2-4 weeks, while larger applications can take 2-6 months. I always provide detailed estimates upfront.'
        },
        {
          id: 3,
          question: 'Do you work with teams or clients remotely?',
          answer: 'Yes! I have extensive experience working remotely with teams and clients worldwide. I use modern collaboration tools and maintain regular communication throughout projects.'
        },
        {
          id: 4,
          question: 'What is your development process?',
          answer: 'I follow agile development practices with regular check-ins, code reviews, and iterative development. I believe in clear communication and keeping clients involved throughout the process.'
        }
      ]
    }
  },
  methods: {
    validateForm() {
      this.errors = {}
      
      if (!this.form.name.trim()) {
        this.errors.name = 'Name is required'
      }
      
      if (!this.form.email.trim()) {
        this.errors.email = 'Email is required'
      } else if (!this.isValidEmail(this.form.email)) {
        this.errors.email = 'Please enter a valid email'
      }
      
      if (!this.form.subject.trim()) {
        this.errors.subject = 'Subject is required'
      }
      
      if (!this.form.message.trim()) {
        this.errors.message = 'Message is required'
      } else if (this.form.message.trim().length < 10) {
        this.errors.message = 'Message must be at least 10 characters'
      }
      
      return Object.keys(this.errors).length === 0
    },
    
    isValidEmail(email) {
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
      return emailRegex.test(email)
    },
    
    async submitForm() {
      if (!this.validateForm()) {
        return
      }
      
      this.isSubmitting = true
      this.submitMessage = ''
      
      try {
        // Simulate API call
        await new Promise(resolve => setTimeout(resolve, 2000))
        
        // Here you would typically send the form data to your backend
        console.log('Form submitted:', this.form)
        
        this.submitMessage = 'Thank you for your message! I\'ll get back to you within 24 hours.'
        this.submitMessageType = 'success'
        
        // Reset form
        this.form = {
          name: '',
          email: '',
          subject: '',
          message: ''
        }
        
      } catch (error) {
        this.submitMessage = 'Sorry, there was an error sending your message. Please try again or contact me directly.'
        this.submitMessageType = 'error'
      } finally {
        this.isSubmitting = false
        
        // Clear message after 5 seconds
        setTimeout(() => {
          this.submitMessage = ''
        }, 5000)
      }
    }
  }
}
</script>

<style scoped>
.contact {
  margin-top: 80px;
}

.contact-hero {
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

.contact-intro {
  font-size: 1.2rem;
  color: #666;
  max-width: 600px;
  margin: 0 auto;
  line-height: 1.6;
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: start;
}

.contact-form-section h2,
.contact-info-section h2 {
  font-size: 1.8rem;
  margin-bottom: 2rem;
  color: #333;
}

/* Form Styles */
.contact-form {
  background: white;
  padding: 2rem;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #333;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
  font-family: inherit;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #667eea;
}

.form-group input.error,
.form-group textarea.error {
  border-color: #f44336;
}

.error-message {
  color: #f44336;
  font-size: 0.9rem;
  margin-top: 0.25rem;
  display: block;
}

.submit-btn {
  width: 100%;
  padding: 1rem;
  font-size: 1rem;
  font-weight: 600;
  transition: all 0.3s ease;
}

.submit-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
  transform: none;
}

.submit-message {
  margin-top: 1rem;
  padding: 1rem;
  border-radius: 8px;
  text-align: center;
  font-weight: 500;
}

.submit-message.success {
  background: #e8f5e8;
  color: #2e7d2e;
  border: 1px solid #4caf50;
}

.submit-message.error {
  background: #ffebee;
  color: #c62828;
  border: 1px solid #f44336;
}

/* Contact Methods */
.contact-methods {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.contact-method {
  display: flex;
  gap: 1rem;
  padding: 1.5rem;
  background: white;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.contact-method:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.12);
}

.method-icon {
  font-size: 2rem;
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 15px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.method-content h3 {
  font-size: 1.2rem;
  margin-bottom: 0.25rem;
  color: #333;
}

.method-content p {
  color: #666;
  margin-bottom: 0.5rem;
  font-size: 0.9rem;
}

.method-link {
  color: #667eea;
  text-decoration: none;
  font-weight: 500;
  font-size: 0.9rem;
  transition: color 0.3s ease;
}

.method-link:hover {
  color: #764ba2;
}

/* Availability Card */
.availability-card,
.location-card {
  background: white;
  padding: 1.5rem;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
  margin-bottom: 1.5rem;
}

.availability-card h3,
.location-card h3 {
  font-size: 1.2rem;
  margin-bottom: 1rem;
  color: #333;
}

.availability-status {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.status-indicator {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.status-indicator.available {
  background: #4caf50;
  box-shadow: 0 0 0 3px rgba(76, 175, 80, 0.2);
}

.status-text {
  font-weight: 500;
  color: #4caf50;
}

.availability-card p,
.location-card p {
  color: #666;
  line-height: 1.5;
  margin-bottom: 0.5rem;
}

.timezone {
  font-weight: 500;
  color: #555;
}

.remote-note {
  font-style: italic;
  color: #888;
}

/* FAQ Section */
.faq-section {
  background: #f8f9fa;
}

.section-title {
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 3rem;
  font-weight: 600;
}

.faq-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.faq-item {
  background: white;
  padding: 2rem;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
}

.faq-item h3 {
  font-size: 1.2rem;
  margin-bottom: 1rem;
  color: #333;
}

.faq-item p {
  color: #666;
  line-height: 1.6;
}

/* Responsive Design */
@media (max-width: 768px) {
  .page-title {
    font-size: 2.5rem;
  }
  
  .contact-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  
  .contact-form {
    padding: 1.5rem;
  }
  
  .contact-method {
    flex-direction: column;
    text-align: center;
  }
  
  .method-icon {
    margin: 0 auto;
  }
  
  .faq-grid {
    grid-template-columns: 1fr;
  }
  
  .section-title {
    font-size: 2rem;
  }
}
</style>
