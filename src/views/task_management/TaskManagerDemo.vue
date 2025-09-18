<template>
  <div class="task-manager-demo">
    <!-- Header -->
    <header class="demo-header">
      <div class="container">
        <div class="header-content">
          <div class="demo-info">
            <h1>Task Management Dashboard</h1>
            <p>Welcome back! Here's your project overview</p>
          </div>
          <div class="demo-actions">
            <router-link to="/projects" class="btn btn-outline">← Back to Portfolio</router-link>
            <button @click="logout" class="btn">Logout</button>
          </div>
        </div>
      </div>
    </header>

    <!-- Demo Content -->
    <main class="demo-content">
      <div class="container">
        <div class="demo-layout">
          <!-- Sidebar -->
          <aside class="demo-sidebar">
            <div class="sidebar-section">
              <h3>Projects</h3>
              <ul class="project-list">
                <li v-for="project in projects" :key="project.id" 
                    :class="{ active: selectedProject === project.id }"
                    @click="selectProject(project.id)">
                  {{ project.name }}
                </li>
              </ul>
            </div>
            
            <div class="sidebar-section">
              <h3>Team Members</h3>
              <div class="team-list">
                <div v-for="member in teamMembers" :key="member.id" class="team-member">
                  <div class="member-avatar">{{ member.avatar }}</div>
                  <span>{{ member.name }}</span>
                  <span class="member-status" :class="member.status">{{ member.status }}</span>
                </div>
              </div>
            </div>
          </aside>

          <!-- Main Content -->
          <div class="demo-main">
            <!-- Task Board -->
            <div class="task-board">
              <div v-for="column in taskColumns" :key="column.id" class="task-column">
                <div class="column-header">
                  <h3>{{ column.title }}</h3>
                  <span class="task-count">{{ getTaskCount(column.id) }}</span>
                </div>
                
                <div class="task-list" 
                     @dragover.prevent 
                     @drop="dropTask($event, column.id)">
                  <div v-for="task in getTasksByColumn(column.id)" 
                       :key="task.id"
                       class="task-card"
                       :class="{ 'high-priority': task.priority === 'high' }"
                       draggable="true"
                       @dragstart="dragTask($event, task)">
                    <div class="task-header">
                      <span class="task-title">{{ task.title }}</span>
                      <span class="task-priority" :class="task.priority">{{ task.priority }}</span>
                    </div>
                    <p class="task-description">{{ task.description }}</p>
                    <div class="task-meta">
                      <div class="task-assignee">
                        <span class="assignee-avatar">{{ task.assignee.avatar }}</span>
                        <span>{{ task.assignee.name }}</span>
                      </div>
                      <span class="task-date">{{ task.dueDate }}</span>
                    </div>
                    <div class="task-tags">
                      <span v-for="tag in task.tags" :key="tag" class="task-tag">{{ tag }}</span>
                    </div>
                  </div>
                  
                  <!-- Add Task Button -->
                  <button class="add-task-btn" @click="showAddTask(column.id)">
                    + Add Task
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>

    <!-- Add Task Modal -->
    <div v-if="showAddTaskModal" class="modal-overlay" @click="closeAddTask">
      <div class="modal-content" @click.stop>
        <h3>Add New Task</h3>
        <form @submit.prevent="addTask">
          <div class="form-group">
            <label>Task Title</label>
            <input v-model="newTask.title" type="text" required>
          </div>
          <div class="form-group">
            <label>Description</label>
            <textarea v-model="newTask.description" rows="3"></textarea>
          </div>
          <div class="form-row">
            <div class="form-group">
              <label>Priority</label>
              <select v-model="newTask.priority">
                <option value="low">Low</option>
                <option value="medium">Medium</option>
                <option value="high">High</option>
              </select>
            </div>
            <div class="form-group">
              <label>Assignee</label>
              <select v-model="newTask.assigneeId">
                <option v-for="member in teamMembers" :key="member.id" :value="member.id">
                  {{ member.name }}
                </option>
              </select>
            </div>
          </div>
          <div class="form-group">
            <label>Due Date</label>
            <input v-model="newTask.dueDate" type="date">
          </div>
          <div class="form-actions">
            <button type="button" @click="closeAddTask" class="btn btn-outline">Cancel</button>
            <button type="submit" class="btn">Add Task</button>
          </div>
        </form>
      </div>
    </div>

    <!-- Demo Note -->
    <div class="demo-note">
      <div class="container">
        <p>🎯 This is a functional demo! Try dragging tasks between columns and adding new tasks.</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TaskManagerDemo',
  data() {
    return {
      selectedProject: 1,
      showAddTaskModal: false,
      newTaskColumnId: null,
      newTask: {
        title: '',
        description: '',
        priority: 'medium',
        assigneeId: 1,
        dueDate: ''
      },
      projects: [
        { id: 1, name: 'Website Redesign' },
        { id: 2, name: 'Mobile App' },
        { id: 3, name: 'API Development' }
      ],
      teamMembers: [
        { id: 1, name: 'Alice Johnson', avatar: '👩‍💻', status: 'online' },
        { id: 2, name: 'Bob Smith', avatar: '👨‍💼', status: 'away' },
        { id: 3, name: 'Carol Davis', avatar: '👩‍🎨', status: 'online' },
        { id: 4, name: 'David Wilson', avatar: '👨‍💻', status: 'offline' }
      ],
      taskColumns: [
        { id: 'todo', title: 'To Do' },
        { id: 'in-progress', title: 'In Progress' },
        { id: 'review', title: 'Review' },
        { id: 'done', title: 'Done' }
      ],
      tasks: [
        {
          id: 1,
          title: 'Design homepage mockup',
          description: 'Create wireframes and high-fidelity mockups for the new homepage',
          priority: 'high',
          column: 'todo',
          assignee: { id: 3, name: 'Carol', avatar: '👩‍🎨' },
          dueDate: '2023-12-15',
          tags: ['design', 'ui/ux']
        },
        {
          id: 2,
          title: 'Set up database schema',
          description: 'Design and implement the database structure for user management',
          priority: 'medium',
          column: 'in-progress',
          assignee: { id: 1, name: 'Alice', avatar: '👩‍💻' },
          dueDate: '2023-12-10',
          tags: ['backend', 'database']
        },
        {
          id: 3,
          title: 'Implement user authentication',
          description: 'Add login/register functionality with JWT tokens',
          priority: 'high',
          column: 'in-progress',
          assignee: { id: 2, name: 'Bob', avatar: '👨‍💼' },
          dueDate: '2023-12-12',
          tags: ['auth', 'security']
        },
        {
          id: 4,
          title: 'Write API documentation',
          description: 'Document all API endpoints with examples',
          priority: 'low',
          column: 'review',
          assignee: { id: 4, name: 'David', avatar: '👨‍💻' },
          dueDate: '2023-12-08',
          tags: ['documentation']
        },
        {
          id: 5,
          title: 'Setup CI/CD pipeline',
          description: 'Configure automated testing and deployment',
          priority: 'medium',
          column: 'done',
          assignee: { id: 1, name: 'Alice', avatar: '👩‍💻' },
          dueDate: '2023-12-05',
          tags: ['devops', 'automation']
        }
      ]
    }
  },
  methods: {
    selectProject(projectId) {
      this.selectedProject = projectId
    },
    getTasksByColumn(columnId) {
      return this.tasks.filter(task => task.column === columnId)
    },
    getTaskCount(columnId) {
      return this.getTasksByColumn(columnId).length
    },
    dragTask(event, task) {
      event.dataTransfer.setData('task', JSON.stringify(task))
    },
    dropTask(event, columnId) {
      const taskData = JSON.parse(event.dataTransfer.getData('task'))
      const taskIndex = this.tasks.findIndex(t => t.id === taskData.id)
      if (taskIndex !== -1) {
        this.tasks[taskIndex].column = columnId
      }
    },
    showAddTask(columnId) {
      this.newTaskColumnId = columnId
      this.showAddTaskModal = true
    },
    closeAddTask() {
      this.showAddTaskModal = false
      this.newTask = {
        title: '',
        description: '',
        priority: 'medium',
        assigneeId: 1,
        dueDate: ''
      }
    },
    addTask() {
      const assignee = this.teamMembers.find(m => m.id === this.newTask.assigneeId)
      const newTask = {
        id: Date.now(),
        title: this.newTask.title,
        description: this.newTask.description,
        priority: this.newTask.priority,
        column: this.newTaskColumnId,
        assignee: {
          id: assignee.id,
          name: assignee.name.split(' ')[0],
          avatar: assignee.avatar
        },
        dueDate: this.newTask.dueDate,
        tags: ['new']
      }
      this.tasks.push(newTask)
      this.closeAddTask()
    },
    logout() {
      this.$router.push('/tmgt/login')
    }
  }
}
</script>

<style scoped>
.task-manager-demo {
  margin-top: 80px;
  min-height: calc(100vh - 80px);
}

.demo-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 2rem 0;
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 2rem;
}

.demo-info h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

.demo-info p {
  font-size: 1.1rem;
  opacity: 0.9;
}

.demo-actions {
  display: flex;
  gap: 1rem;
}

.demo-content {
  flex: 1;
  padding: 2rem 0;
}

.demo-layout {
  display: grid;
  grid-template-columns: 300px 1fr;
  gap: 2rem;
  height: calc(100vh - 240px);
}

.demo-sidebar {
  background: white;
  border-radius: 15px;
  padding: 1.5rem;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  height: fit-content;
}

.sidebar-section {
  margin-bottom: 2rem;
}

.sidebar-section h3 {
  font-size: 1.1rem;
  color: #333;
  margin-bottom: 1rem;
  font-weight: 600;
}

.project-list {
  list-style: none;
  padding: 0;
}

.project-list li {
  padding: 0.75rem;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.3s ease;
  margin-bottom: 0.5rem;
}

.project-list li:hover,
.project-list li.active {
  background: #f0f0f0;
}

.team-member {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 0;
  font-size: 0.9rem;
}

.member-avatar {
  font-size: 1.2rem;
}

.member-status {
  margin-left: auto;
  padding: 0.2rem 0.5rem;
  border-radius: 10px;
  font-size: 0.7rem;
  text-transform: uppercase;
  font-weight: 500;
}

.member-status.online {
  background: #e8f5e8;
  color: #2e7d2e;
}

.member-status.away {
  background: #fff3cd;
  color: #856404;
}

.member-status.offline {
  background: #f8d7da;
  color: #721c24;
}

.demo-main {
  background: white;
  border-radius: 15px;
  padding: 1.5rem;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

.task-board {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.5rem;
  height: 100%;
}

.task-column {
  background: #f8f9fa;
  border-radius: 12px;
  padding: 1rem;
  display: flex;
  flex-direction: column;
}

.column-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid #e0e0e0;
}

.column-header h3 {
  font-size: 1.1rem;
  color: #333;
  margin: 0;
}

.task-count {
  background: #667eea;
  color: white;
  padding: 0.25rem 0.5rem;
  border-radius: 10px;
  font-size: 0.8rem;
  font-weight: 500;
}

.task-list {
  flex: 1;
  min-height: 200px;
}

.task-card {
  background: white;
  border-radius: 8px;
  padding: 1rem;
  margin-bottom: 1rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  cursor: move;
  transition: all 0.3s ease;
}

.task-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.task-card.high-priority {
  border-left: 4px solid #e74c3c;
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 0.5rem;
}

.task-title {
  font-weight: 600;
  color: #333;
  font-size: 0.9rem;
}

.task-priority {
  padding: 0.2rem 0.5rem;
  border-radius: 10px;
  font-size: 0.7rem;
  text-transform: uppercase;
  font-weight: 500;
}

.task-priority.high {
  background: #ffebee;
  color: #c62828;
}

.task-priority.medium {
  background: #fff8e1;
  color: #ef6c00;
}

.task-priority.low {
  background: #e8f5e8;
  color: #2e7d2e;
}

.task-description {
  font-size: 0.8rem;
  color: #666;
  margin-bottom: 0.75rem;
  line-height: 1.4;
}

.task-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.5rem;
  font-size: 0.8rem;
}

.task-assignee {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.assignee-avatar {
  font-size: 1rem;
}

.task-date {
  color: #888;
}

.task-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem;
}

.task-tag {
  background: #e3f2fd;
  color: #1976d2;
  padding: 0.2rem 0.5rem;
  border-radius: 8px;
  font-size: 0.7rem;
  font-weight: 500;
}

.add-task-btn {
  width: 100%;
  padding: 0.75rem;
  background: transparent;
  border: 2px dashed #ccc;
  border-radius: 8px;
  color: #666;
  cursor: pointer;
  transition: all 0.3s ease;
}

.add-task-btn:hover {
  border-color: #667eea;
  color: #667eea;
  background: #f8f9ff;
}

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  border-radius: 15px;
  padding: 2rem;
  max-width: 500px;
  width: 90%;
  max-height: 90vh;
  overflow-y: auto;
}

.modal-content h3 {
  margin-bottom: 1.5rem;
  color: #333;
}

.form-group {
  margin-bottom: 1rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #333;
}

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
}

.form-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
  margin-top: 1.5rem;
}

.demo-note {
  background: #f8f9fa;
  padding: 1rem 0;
  text-align: center;
  color: #666;
  border-top: 1px solid #e0e0e0;
}

/* Responsive Design */
@media (max-width: 1024px) {
  .demo-layout {
    grid-template-columns: 250px 1fr;
  }
  
  .task-board {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    text-align: center;
  }
  
  .demo-layout {
    grid-template-columns: 1fr;
    height: auto;
  }
  
  .task-board {
    grid-template-columns: 1fr;
  }
  
  .form-row {
    grid-template-columns: 1fr;
  }
  
  .demo-actions {
    flex-direction: column;
  }
}
</style>
