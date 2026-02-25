<script setup>
import { ref, reactive, watch, onMounted } from 'vue'
import { 
  Plus, 
  Trash2, 
  Calendar, 
  LayoutDashboard,
  ChevronDown
} from 'lucide-vue-next'

// Initialize from localStorage or empty array
const tasks = ref([])

onMounted(() => {
  const savedTasks = localStorage.getItem('taskflow_tasks')
  if (savedTasks) {
    try {
      tasks.value = JSON.parse(savedTasks)
    } catch (e) {
      console.error("Failed to load tasks from cache", e)
      tasks.value = []
    }
  }
})

// Watch for changes and save to localStorage
watch(tasks, (newTasks) => {
  localStorage.setItem('taskflow_tasks', JSON.stringify(newTasks))
}, { deep: true })

const newTask = reactive({
  title: '',
  deadline: '',
  priority: 'Sedang'
})

const priorities = ['Rendah', 'Sedang', 'Tinggi']
const statuses = ['Belum Selesai', 'Selesai', 'Tidak Jadi']

const addTask = () => {
  if (!newTask.title || !newTask.deadline) return
  
  tasks.value.unshift({
    id: Date.now(),
    title: newTask.title,
    deadline: newTask.deadline,
    priority: newTask.priority,
    status: 'Belum Selesai'
  })
  
  // Reset form
  newTask.title = ''
  newTask.deadline = ''
  newTask.priority = 'Sedang'
}

const deleteTask = (id) => {
  tasks.value = tasks.value.filter(task => task.id !== id)
}

const getStatusColor = (status) => {
  switch (status) {
    case 'Selesai': return 'var(--accent-selesai)'
    case 'Belum Selesai': return 'var(--accent-belum)'
    case 'Tidak Jadi': return 'var(--accent-tidak)'
    default: return 'var(--text-secondary)'
  }
}

const getPriorityClass = (priority) => {
  switch (priority) {
    case 'Tinggi': return 'priority-high'
    case 'Sedang': return 'priority-medium'
    case 'Rendah': return 'priority-low'
    default: return ''
  }
}
</script>

<template>
  <div class="app-wrapper">
    <!-- Clean Header -->
    <header class="main-header">
      <div class="container header-content">
        <div class="logo">
          <LayoutDashboard :size="28" />
          <span>TaskFlow</span>
        </div>
        <div class="header-info">
          <span class="date-now">{{ new Date().toLocaleDateString('id-ID', { weekday: 'long', day: 'numeric', month: 'long' }) }}</span>
        </div>
      </div>
    </header>

    <main class="container main-content">
      <!-- Welcome Section -->
      <section class="welcome-section">
        <h1>👋 Dashboard Kamu</h1>
        <p>Kelola tugas harianmu dengan lebih teratur.</p>
      </section>

      <!-- Add Task Form -->
      <section class="add-task-section">
        <div class="card add-task-card">
          <div class="card-header">
            <h3><Plus :size="20" /> Tambah Tugas</h3>
          </div>
          <form @submit.prevent="addTask" class="task-form">
            <div class="input-group">
              <label>Judul Tugas</label>
              <input v-model="newTask.title" type="text" placeholder="Apa tugasmu selanjutnya?" required />
            </div>
            <div class="form-row">
              <div class="input-group">
                <label>Deadline</label>
                <div class="input-with-icon">
                  <Calendar class="icon" :size="18" />
                  <input v-model="newTask.deadline" type="date" required />
                </div>
              </div>
              <div class="input-group">
                <label>Prioritas</label>
                <select v-model="newTask.priority">
                  <option v-for="p in priorities" :key="p" :value="p">{{ p }}</option>
                </select>
              </div>
              <button type="submit" class="submit-btn">
                <Plus :size="20" /> <span>Tambah</span>
              </button>
            </div>
          </form>
        </div>
      </section>

      <!-- Task Table / Card List -->
      <section class="task-list-section">
        <div class="card table-card">
          <div class="card-header space-between">
            <h3>Daftar Tugas</h3>
            <span class="badge-count">{{ tasks.length }} Total</span>
          </div>
          
          <!-- Desktop Table -->
          <div class="table-container desktop-only">
            <table>
              <thead>
                <tr>
                  <th width="60">No</th>
                  <th>Tugas</th>
                  <th width="150">Deadline</th>
                  <th width="120">Prioritas</th>
                  <th width="180">Status</th>
                  <th width="80">Aksi</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(task, index) in tasks" :key="task.id" class="task-row">
                  <td>{{ index + 1 }}</td>
                  <td class="task-title">{{ task.title }}</td>
                  <td>
                    <div class="flex-align text-sm">
                      <Calendar :size="14" class="mr-2" /> {{ task.deadline }}
                    </div>
                  </td>
                  <td>
                    <span :class="['priority-badge', getPriorityClass(task.priority)]">
                      {{ task.priority }}
                    </span>
                  </td>
                  <td>
                    <div class="status-select-custom">
                      <select v-model="task.status" :style="{ color: getStatusColor(task.status), borderColor: getStatusColor(task.status) }">
                        <option v-for="s in statuses" :key="s" :value="s">{{ s }}</option>
                      </select>
                      <ChevronDown class="arrow" :size="14" :style="{ color: getStatusColor(task.status) }" />
                    </div>
                  </td>
                  <td>
                    <button @click="deleteTask(task.id)" class="btn-icon delete" title="Hapus">
                      <Trash2 :size="18" />
                    </button>
                  </td>
                </tr>
                <tr v-if="tasks.length === 0">
                  <td colspan="6" class="empty-state">
                    <div class="empty-content">
                      <p>Belum ada tugas. Selesaikan harimu!</p>
                    </div>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>

          <!-- Mobile Card List -->
          <div class="mobile-only card-list">
            <div v-for="(task, index) in tasks" :key="task.id" class="task-mobile-card">
              <div class="mobile-card-top">
                <span class="mobile-no">#{{ index + 1 }}</span>
                <span :class="['priority-badge-sm', getPriorityClass(task.priority)]">{{ task.priority }}</span>
                <button @click="deleteTask(task.id)" class="btn-icon delete">
                  <Trash2 :size="18" />
                </button>
              </div>
              <h4 class="mobile-task-title">{{ task.title }}</h4>
              <div class="mobile-details">
                <div class="flex-align text-sm text-secondary">
                  <Calendar :size="14" class="mr-2" /> {{ task.deadline }}
                </div>
              </div>
              <div class="mobile-status">
                <div class="status-select-custom full-width">
                  <select v-model="task.status" :style="{ color: getStatusColor(task.status), borderColor: getStatusColor(task.status) }">
                    <option v-for="s in statuses" :key="s" :value="s">{{ s }}</option>
                  </select>
                  <ChevronDown class="arrow" :size="16" :style="{ color: getStatusColor(task.status) }" />
                </div>
              </div>
            </div>
            <div v-if="tasks.length === 0" class="empty-state-mobile">
              Belum ada tugas.
            </div>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>

<style>
/* Layout Utilities */
.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

.flex-align { display: flex; align-items: center; }
.space-between { justify-content: space-between; }
.mr-2 { margin-right: 0.5rem; }
.text-sm { font-size: 0.875rem; }
.text-secondary { color: var(--text-secondary); }

/* Header */
.main-header {
  background: var(--surface-color);
  border-bottom: 1px solid var(--surface-border);
  position: sticky;
  top: 0;
  z-index: 100;
  padding: 1rem 0;
  backdrop-filter: blur(10px);
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1.5rem;
  font-weight: 800;
  color: var(--primary-color);
  letter-spacing: -0.5px;
}

.date-now {
  font-weight: 500;
  color: var(--text-secondary);
  font-size: 0.95rem;
}

/* Main Content area */
.main-content {
  padding-top: 3rem;
  padding-bottom: 5rem;
}

.welcome-section {
  margin-bottom: 3rem;
}

.welcome-section h1 {
  font-size: 2.25rem;
  margin-bottom: 0.5rem;
  letter-spacing: -1px;
}

.welcome-section p {
  color: var(--text-secondary);
  font-size: 1.1rem;
}

/* Base Card Styling */
.card {
  background: var(--surface-color);
  border: 1px solid var(--surface-border);
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

.card-header {
  padding: 1.5rem 1.5rem 0 1.5rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.card-header h3 {
  font-size: 1.1rem;
  color: var(--text-primary);
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.badge-count {
  background: rgba(99, 102, 241, 0.15);
  color: var(--primary-color);
  padding: 0.25rem 0.75rem;
  border-radius: 50px;
  font-size: 0.8rem;
  font-weight: 700;
}

/* Form Styling */
.task-form {
  padding: 1.5rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1.5fr 1fr auto;
  gap: 1.25rem;
  margin-top: 1.25rem;
  align-items: flex-end;
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

.input-group label {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

input, select {
  background: #1e2433;
  border: 1.5px solid var(--surface-border);
  color: var(--text-primary);
  padding: 0.8rem 1rem;
  border-radius: 12px;
  font-weight: 500;
  width: 100%;
  transition: all 0.2s;
}

input:focus, select:focus {
  border-color: var(--primary-color);
  background: #242b3d;
  box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.1);
}

.input-with-icon {
  position: relative;
}

.input-with-icon .icon {
  position: absolute;
  right: 1rem;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-secondary);
  pointer-events: none;
}

.submit-btn {
  background: var(--primary-color);
  color: white;
  padding: 0 1.5rem;
  height: 48px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-weight: 700;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.2);
}

.submit-btn:hover {
  background: var(--primary-hover);
  transform: translateY(-2px);
}

/* Table Styling */
.table-card {
  margin-top: 2rem;
}

.table-container {
  padding: 1rem;
}

table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
}

th {
  text-align: left;
  padding: 1.25rem 1rem;
  font-size: 0.75rem;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 1px;
  border-bottom: 2px solid var(--surface-border);
}

td {
  padding: 1.25rem 1rem;
  border-bottom: 1px solid var(--surface-border);
}

.task-row:last-child td { border-bottom: none; }

.task-title {
  font-weight: 600;
  font-size: 1rem;
}

/* Badges */
.priority-badge {
  padding: 0.3rem 0.8rem;
  border-radius: 8px;
  font-size: 0.75rem;
  font-weight: 700;
}

.priority-high { background: rgba(239, 68, 68, 0.15); color: #ef4444; }
.priority-medium { background: rgba(245, 158, 11, 0.15); color: #f59e0b; }
.priority-low { background: rgba(16, 185, 129, 0.15); color: #10b981; }

/* Custom Status Dropdown */
.status-select-custom {
  position: relative;
  display: inline-block;
  min-width: 140px;
}

.status-select-custom select {
  appearance: none;
  background: transparent;
  padding: 0.4rem 2rem 0.4rem 0.75rem;
  font-size: 0.85rem;
  font-weight: 700;
  border-width: 1.5px;
  border-radius: 8px;
  cursor: pointer;
}

.status-select-custom .arrow {
  position: absolute;
  right: 0.75rem;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
}

/* Buttons */
.btn-icon {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 0.6rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-icon.delete:hover {
  background: rgba(239, 68, 68, 0.15);
  color: #ef4444;
}

/* Responsive Handling */
.mobile-only { display: none; }

@media (max-width: 850px) {
  .desktop-only { display: none; }
  .mobile-only { display: block; }
  
  .form-row {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
  
  .submit-btn {
    width: 100%;
    justify-content: center;
  }

  .main-content {
    padding-top: 1.5rem;
  }

  .welcome-section h1 {
    font-size: 1.75rem;
  }

  .card-list {
    padding: 1rem;
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .task-mobile-card {
    background: #1e2433;
    border: 1px solid var(--surface-border);
    border-radius: 16px;
    padding: 1.25rem;
  }

  .mobile-card-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 0.75rem;
  }

  .mobile-no {
    font-size: 0.75rem;
    color: var(--text-secondary);
    font-weight: 600;
  }

  .mobile-task-title {
    font-size: 1.1rem;
    margin-bottom: 0.5rem;
  }

  .mobile-details {
    margin-bottom: 1.25rem;
  }

  .priority-badge-sm {
    font-size: 0.7rem;
    padding: 0.2rem 0.6rem;
    border-radius: 6px;
    font-weight: 700;
  }

  .full-width {
    width: 100% !important;
  }

  .status-select-custom.full-width select {
    width: 100%;
    padding: 0.6rem 1rem;
  }
}

.empty-state {
  text-align: center;
  padding: 4rem 0;
  color: var(--text-secondary);
}

.empty-state-mobile {
  text-align: center;
  padding: 2rem 0;
  color: var(--text-secondary);
}
</style>


