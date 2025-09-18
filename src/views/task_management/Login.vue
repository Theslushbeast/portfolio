<template>
  <div class="login-page">
    <div class="login-container">
      <div class="login-card">
        <!-- Header -->
        <div class="login-header">
          <div class="logo">
            <span class="logo-icon">📋</span>
            <h2>TaskManager</h2>
          </div>
          <p class="login-subtitle">Sign in to your account</p>
        </div>

        <!-- Login Form -->
        <form @submit.prevent="handleLogin" class="login-form">
          <div class="form-group">
            <label for="email">Email Address</label>
            <input 
              type="email" 
              id="email" 
              v-model="loginForm.email" 
              :class="{ error: errors.email }"
              placeholder="Enter your email"
              required
            >
            <span v-if="errors.email" class="error-message">{{ errors.email }}</span>
          </div>

          <div class="form-group">
            <label for="password">Password</label>
            <div class="password-input">
              <input 
                :type="showPassword ? 'text' : 'password'" 
                id="password" 
                v-model="loginForm.password" 
                :class="{ error: errors.password }"
                placeholder="Enter your password"
                required
              >
              <button 
                type="button" 
                class="password-toggle"
                @click="togglePassword"
              >
                {{ showPassword ? '👁️' : '🙈' }}
              </button>
            </div>
            <span v-if="errors.password" class="error-message">{{ errors.password }}</span>
          </div>

          <div class="form-options">
            <label class="checkbox-label">
              <input type="checkbox" v-model="loginForm.rememberMe">
              <span class="checkmark"></span>
              Remember me
            </label>
            <a href="#" class="forgot-link">Forgot password?</a>
          </div>

          <button 
            type="submit" 
            class="login-btn"
            :disabled="isLoading"
          >
            <span v-if="isLoading" class="loading-spinner">⏳</span>
            <span v-else>Sign In</span>
          </button>

          <div v-if="loginMessage" class="login-message" :class="messageType">
            {{ loginMessage }}
          </div>
        </form>

        <!-- Demo Users -->
        <div class="demo-section">
          <p class="demo-title">Demo Accounts:</p>
          <div class="demo-users">
            <button 
              v-for="user in demoUsers" 
              :key="user.email"
              @click="loginAsDemo(user)"
              class="demo-user-btn"
            >
              <span class="demo-avatar">{{ user.avatar }}</span>
              <div class="demo-info">
                <span class="demo-name">{{ user.name }}</span>
                <span class="demo-role">{{ user.role }}</span>
              </div>
            </button>
          </div>
        </div>

        <!-- Footer -->
        <div class="login-footer">
          <p>Don't have an account? <a href="#" class="signup-link">Sign up</a></p>
          <router-link to="/projects" class="back-link">← Back to Portfolio</router-link>
        </div>
      </div>
    </div>

    <!-- Background Animation -->
    <div class="bg-animation">
      <div class="floating-shape" v-for="n in 6" :key="n" :style="getShapeStyle(n)"></div>
    </div>
  </div>
</template>

<script>

export default {
  name: 'Login',
  data() {
    return {
      loginForm: {
        email: '',
        password: '',
        rememberMe: false
      },
      errors: {},
      isLoading: false,
      showPassword: false,
      loginMessage: '',
      messageType: '',
      demoUsers: [
        {
          email: 'admin@taskmanager.com',
          password: 'admin123',
          name: 'Admin User',
          role: 'Administrator',
          avatar: '👨‍💼'
        },
        {
          email: 'alice@taskmanager.com',
          password: 'alice123',
          name: 'Alice Johnson',
          role: 'Project Manager',
          avatar: '👩‍💻'
        },
        {
          email: 'bob@taskmanager.com',
          password: 'bob123',
          name: 'Bob Smith',
          role: 'Developer',
          avatar: '👨‍💻'
        }
      ]
    }
  },
  methods: {
    validateForm() {
      this.errors = {}
      
      if (!this.loginForm.email) {
        this.errors.email = 'Email is required'
      } else if (!this.isValidEmail(this.loginForm.email)) {
        this.errors.email = 'Please enter a valid email'
      }
      
      if (!this.loginForm.password) {
        this.errors.password = 'Password is required'
      } else if (this.loginForm.password.length < 6) {
        this.errors.password = 'Password must be at least 6 characters'
      }
      
      return Object.keys(this.errors).length === 0
    },
    
    isValidEmail(email) {
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
      return emailRegex.test(email)
    },
    
    async handleLogin() {
      if (!this.validateForm()) {
        return
      }
      
      this.isLoading = true
      this.loginMessage = ''
      this.messageType = ''
      
      try {
        const response = await fetch('http://localhost:5172/login', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({
            username: this.loginForm.email,
            password: this.loginForm.password
          })
        })
        if (response.status == 200) {
          const user = await response.json()
          this.loginMessage = `Welcome back, ${user.username}!`
          this.messageType = 'success' 
          this.isLoading = false
          this.$router.push('/tmgt/task-manager')
        }
        else {
          this.loginMessage = 'Invalid email or password'
          this.messageType = 'error'
        }
      }
      catch (error) {
        console.error('Error during login:', error)
        this.loginMessage = 'An error occurred. Please try again.'
        this.messageType = 'error'
        this.isLoading = false
        return
      }
    },
    
    loginAsDemo(user) {
      this.loginForm.email = user.email
      this.loginForm.password = user.password
      this.handleLogin()
    },
    
    togglePassword() {
      this.showPassword = !this.showPassword
    },
    
    getShapeStyle(index) {
      const size = Math.random() * 100 + 50
      const left = Math.random() * 100
      const animationDelay = Math.random() * 20
      const animationDuration = Math.random() * 10 + 10
      
      return {
        width: `${size}px`,
        height: `${size}px`,
        left: `${left}%`,
        animationDelay: `${animationDelay}s`,
        animationDuration: `${animationDuration}s`
      }
    }
  }
}
</script>

<style scoped>
.login-page {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  position: relative;
  overflow: hidden;
}

.login-container {
  width: 100%;
  max-width: 400px;
  position: relative;
  z-index: 10;
}

.login-card {
  background: white;
  border-radius: 20px;
  padding: 2.5rem;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(10px);
}

.login-header {
  text-align: center;
  margin-bottom: 2rem;
}

.logo {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}

.logo-icon {
  font-size: 2rem;
}

.logo h2 {
  font-size: 1.8rem;
  font-weight: 700;
  color: #333;
  margin: 0;
}

.login-subtitle {
  color: #666;
  font-size: 1rem;
  margin: 0;
}

.login-form {
  margin-bottom: 2rem;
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

.form-group input {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
}

.form-group input:focus {
  outline: none;
  border-color: #667eea;
}

.form-group input.error {
  border-color: #f44336;
}

.password-input {
  position: relative;
}

.password-toggle {
  position: absolute;
  right: 0.75rem;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1.2rem;
}

.error-message {
  color: #f44336;
  font-size: 0.9rem;
  margin-top: 0.25rem;
  display: block;
}

.form-options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  font-size: 0.9rem;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  color: #666;
}

.checkbox-label input[type="checkbox"] {
  width: auto;
  margin: 0;
}

.forgot-link {
  color: #667eea;
  text-decoration: none;
  transition: color 0.3s ease;
}

.forgot-link:hover {
  color: #764ba2;
}

.login-btn {
  width: 100%;
  padding: 0.75rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
}

.login-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(102, 126, 234, 0.3);
}

.login-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
  transform: none;
}

.loading-spinner {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.login-message {
  margin-top: 1rem;
  padding: 0.75rem;
  border-radius: 8px;
  text-align: center;
  font-weight: 500;
}

.login-message.success {
  background: #e8f5e8;
  color: #2e7d2e;
  border: 1px solid #4caf50;
}

.login-message.error {
  background: #ffebee;
  color: #c62828;
  border: 1px solid #f44336;
}

.demo-section {
  margin-bottom: 2rem;
  padding-top: 1.5rem;
  border-top: 1px solid #e0e0e0;
}

.demo-title {
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 1rem;
  text-align: center;
}

.demo-users {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.demo-user-btn {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem;
  background: #f8f9fa;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: left;
  width: 100%;
}

.demo-user-btn:hover {
  background: #e3f2fd;
  border-color: #667eea;
  transform: translateY(-1px);
}

.demo-avatar {
  font-size: 1.5rem;
}

.demo-info {
  display: flex;
  flex-direction: column;
}

.demo-name {
  font-weight: 500;
  color: #333;
  font-size: 0.9rem;
}

.demo-role {
  color: #666;
  font-size: 0.8rem;
}

.login-footer {
  text-align: center;
  color: #666;
  font-size: 0.9rem;
}

.login-footer p {
  margin-bottom: 1rem;
}

.signup-link {
  color: #667eea;
  text-decoration: none;
  font-weight: 500;
}

.signup-link:hover {
  color: #764ba2;
}

.back-link {
  color: #888;
  text-decoration: none;
  font-size: 0.8rem;
  transition: color 0.3s ease;
}

.back-link:hover {
  color: #667eea;
}

/* Background Animation */
.bg-animation {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  z-index: 1;
}

.floating-shape {
  position: absolute;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  animation: float-shape linear infinite;
}

@keyframes float-shape {
  0% {
    transform: translateY(100vh) rotate(0deg);
    opacity: 0;
  }
  10% {
    opacity: 1;
  }
  90% {
    opacity: 1;
  }
  100% {
    transform: translateY(-100px) rotate(360deg);
    opacity: 0;
  }
}

/* Responsive Design */
@media (max-width: 480px) {
  .login-page {
    padding: 1rem;
  }
  
  .login-card {
    padding: 2rem;
  }
  
  .logo h2 {
    font-size: 1.5rem;
  }
  
  .form-options {
    flex-direction: column;
    gap: 1rem;
    align-items: flex-start;
  }
  
  .demo-users {
    gap: 0.75rem;
  }
}
</style>
