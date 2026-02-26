<script setup>
import { ref, reactive, watch, onMounted } from 'vue'
import { 
  Plus, 
  Trash2, 
  Calendar, 
  LayoutDashboard,
  ChevronDown,
  Briefcase,
  GraduationCap,
  Menu,
  X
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

const activeCategory = ref('Semua')
const isSidebarOpen = ref(false)

const newTask = reactive({
  title: '',
  deadline: '',
  priority: 'Sedang',
  category: 'Kuliah',
  subject: ''
})

const priorities = ['Rendah', 'Sedang', 'Tinggi']
const statuses = ['Belum Selesai', 'Selesai', 'Tidak Jadi']
const categories = ['Kuliah', 'Kerja']
const subjects = [
  'Sistem Operasi',
  'Sistem Manajemen Basis Data',
  'Jaringan Komputer',
  'Interaksi Manusia Komputer',
  'Kewirausahaan',
  'Sistem Cerdas',
  'Teknologi Informasi Untuk Masyarakat'
]

const filteredTasks = ref([])

watch([tasks, activeCategory], () => {
  if (activeCategory.value === 'Semua') {
    filteredTasks.value = tasks.value
  } else {
    filteredTasks.value = tasks.value.filter(t => t.category === activeCategory.value)
  }
}, { immediate: true, deep: true })

const addTask = () => {
  if (!newTask.title || !newTask.deadline) return
  if (newTask.category === 'Kuliah' && !newTask.subject) return
  
  tasks.value.unshift({
    id: Date.now(),
    title: newTask.title,
    deadline: newTask.deadline,
    priority: newTask.priority,
    category: newTask.category,
    subject: newTask.category === 'Kuliah' ? newTask.subject : '',
    status: 'Belum Selesai'
  })
  
  // Reset form
  newTask.title = ''
  newTask.deadline = ''
  newTask.priority = 'Sedang'
  newTask.subject = ''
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
  <div :class="['app-wrapper', { 'sidebar-open': isSidebarOpen }]">
    <!-- Sidebar -->
    <aside class="sidebar">
      <div class="sidebar-header">
        <div class="logo">
          <LayoutDashboard :size="28" />
          <span>TaskFlow</span>
        </div>
        <button @click="isSidebarOpen = false" class="mobile-only close-sidebar">
          <X :size="24" />
        </button>
      </div>
      
      <nav class="sidebar-nav">
        <div class="nav-section">
          <p class="section-title">Kategori</p>
          <button 
            @click="activeCategory = 'Semua'; isSidebarOpen = false" 
            :class="['nav-item', { active: activeCategory === 'Semua' }]"
          >
            <LayoutDashboard :size="20" /> <span>Semua Tugas</span>
          </button>
          <button 
            @click="activeCategory = 'Kuliah'; isSidebarOpen = false" 
            :class="['nav-item', { active: activeCategory === 'Kuliah' }]"
          >
            <GraduationCap :size="20" /> <span>Tugas Kuliah</span>
          </button>
          <button 
            @click="activeCategory = 'Kerja'; isSidebarOpen = false" 
            :class="['nav-item', { active: activeCategory === 'Kerja' }]"
          >
            <Briefcase :size="20" /> <span>Tugas Kerja</span>
          </button>
        </div>
      </nav>
    </aside>

    <div class="main-container">
      <!-- Clean Header -->
      <header class="main-header">
        <div class="header-content">
          <div class="header-left">
            <button @click="isSidebarOpen = true" class="mobile-only menu-toggle">
              <Menu :size="24" />
            </button>
            <div class="logo mobile-only-inline">
              <LayoutDashboard :size="24" />
              <span>TaskFlow</span>
            </div>
          </div>
          <div class="header-info">
            <span class="date-now">{{ new Date().toLocaleDateString('id-ID', { weekday: 'long', day: 'numeric', month: 'long' }) }}</span>
          </div>
        </div>
      </header>

      <main class="main-content">
        <!-- Welcome Section -->
        <section class="welcome-section">
          <h1>👋 {{ activeCategory === 'Semua' ? 'Dashboard Kamu' : activeCategory }}</h1>
          <p>Kelola tugas {{ activeCategory.toLowerCase() }}mu dengan lebih teratur.</p>
        </section>

        <!-- Add Task Form -->
        <section class="add-task-section">
          <div class="card add-task-card">
            <div class="card-header">
              <h3><Plus :size="20" /> Tambah Tugas</h3>
            </div>
            <form @submit.prevent="addTask" class="task-form">
              <div class="form-grid">
                <div class="input-group">
                  <label>Judul Tugas</label>
                  <input v-model="newTask.title" type="text" placeholder="Apa tugasmu selanjutnya?" required />
                </div>
                <div class="input-group">
                  <label>Kategori</label>
                  <select v-model="newTask.category">
                    <option v-for="c in categories" :key="c" :value="c">{{ c }}</option>
                  </select>
                </div>
              </div>

              <div class="form-row">
                <div v-if="newTask.category === 'Kuliah'" class="input-group">
                  <label>Mata Kuliah</label>
                  <select v-model="newTask.subject" required>
                    <option value="" disabled selected>Pilih Mata Kuliah</option>
                    <option v-for="s in subjects" :key="s" :value="s">{{ s }}</option>
                  </select>
                </div>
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
              <span class="badge-count">{{ filteredTasks.length }} Total</span>
            </div>
            
            <!-- Desktop Table -->
            <div class="table-container desktop-only">
              <table>
                <thead>
                  <tr>
                    <th width="60">No</th>
                    <th>Tugas</th>
                    <th>Kategori</th>
                    <th width="150">Deadline</th>
                    <th width="120">Prioritas</th>
                    <th width="180">Status</th>
                    <th width="80">Aksi</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(task, index) in filteredTasks" :key="task.id" class="task-row">
                    <td>{{ index + 1 }}</td>
                    <td class="task-title-cell">
                      <div class="task-title">{{ task.title }}</div>
                      <div v-if="task.subject" class="task-subject">{{ task.subject }}</div>
                    </td>
                    <td>
                      <span :class="['category-tag', task.category === 'Kuliah' ? 'tag-kuliah' : 'tag-kerja']">
                        {{ task.category }}
                      </span>
                    </td>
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
                  <tr v-if="filteredTasks.length === 0">
                    <td colspan="7" class="empty-state">
                      <div class="empty-content">
                        <p>Belum ada tugas di kategori ini.</p>
                      </div>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>

            <!-- Mobile Card List -->
            <div class="mobile-only card-list">
              <div v-for="(task, index) in filteredTasks" :key="task.id" class="task-mobile-card">
                <div class="mobile-card-top">
                  <span class="mobile-no">#{{ index + 1 }}</span>
                  <div class="flex-align gap-2">
                    <span :class="['category-tag-sm', task.category === 'Kuliah' ? 'tag-kuliah' : 'tag-kerja']">{{ task.category }}</span>
                    <span :class="['priority-badge-sm', getPriorityClass(task.priority)]">{{ task.priority }}</span>
                  </div>
                  <button @click="deleteTask(task.id)" class="btn-icon delete">
                    <Trash2 :size="18" />
                  </button>
                </div>
                <h4 class="mobile-task-title">{{ task.title }}</h4>
                <div v-if="task.subject" class="mobile-subject">{{ task.subject }}</div>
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
              <div v-if="filteredTasks.length === 0" class="empty-state-mobile">
                Belum ada tugas di kategori ini.
              </div>
            </div>
          </div>
        </section>
      </main>
    </div>
  </div>
</template>

<style>
/* Layout Utilities */
.app-wrapper {
  display: flex;
  min-height: 100vh;
  background-color: var(--bg-color);
}

.main-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.flex-align { display: flex; align-items: center; }
.space-between { justify-content: space-between; }
.mr-2 { margin-right: 0.5rem; }
.gap-2 { gap: 0.5rem; }
.text-sm { font-size: 0.875rem; }
.text-secondary { color: var(--text-secondary); }

/* Sidebar */
.sidebar {
  width: 280px;
  background: var(--surface-color);
  border-right: 1px solid var(--surface-border);
  display: flex;
  flex-direction: column;
  height: 100vh;
  position: sticky;
  top: 0;
  z-index: 1000;
  transition: all 0.3s ease;
}

.sidebar-header {
  padding: 2rem 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.sidebar-nav {
  padding: 0 1rem;
}

.nav-section {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.section-title {
  font-size: 0.75rem;
  font-weight: 700;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 1px;
  padding: 0 0.5rem;
  margin-bottom: 0.5rem;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.85rem 1rem;
  border-radius: 12px;
  color: var(--text-secondary);
  font-weight: 600;
  background: transparent;
  width: 100%;
  text-align: left;
}

.nav-item:hover {
  background: rgba(255, 255, 255, 0.05);
  color: var(--text-primary);
}

.nav-item.active {
  background: rgba(99, 102, 241, 0.1);
  color: var(--primary-color);
}

/* Header */
.main-header {
  background: rgba(22, 26, 35, 0.85);
  border-bottom: 1px solid var(--surface-border);
  position: sticky;
  top: 0;
  z-index: 100;
  padding: 0.75rem 1rem;
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 1400px;
  margin: 0 auto;
  width: 100%;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 1rem;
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

.mobile-only-inline { display: none; }

.date-now {
  font-weight: 500;
  color: var(--text-secondary);
  font-size: 0.95rem;
}

/* Main Content area */
.main-content {
  padding: 3rem 1.5rem 5rem 1.5rem;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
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

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.25rem;
}

.form-row {
  display: flex;
  flex-wrap: wrap;
  gap: 1.25rem;
  margin-top: 1.25rem;
  align-items: flex-end;
}

.form-row > .input-group {
  flex: 1;
  min-width: 200px;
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
  min-width: 140px;
  justify-content: center;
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
  overflow-x: auto;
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

.task-title-cell {
  max-width: 300px;
}

.task-title {
  font-weight: 600;
  font-size: 1rem;
  color: var(--text-primary);
}

.task-subject {
  font-size: 0.8rem;
  color: var(--primary-color);
  font-weight: 600;
  margin-top: 0.25rem;
}

.category-tag {
  font-size: 0.7rem;
  font-weight: 700;
  padding: 0.25rem 0.6rem;
  border-radius: 6px;
  text-transform: uppercase;
}

.tag-kuliah { background: rgba(99, 102, 241, 0.15); color: var(--primary-color); }
.tag-kerja { background: rgba(16, 185, 129, 0.15); color: #10b981; }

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

@media (max-width: 1024px) {
  .sidebar {
    position: fixed;
    left: -280px;
  }

  .sidebar-open .sidebar {
    left: 0;
  }

  .sidebar-open .main-container::after {
    content: '';
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0,0,0,0.5);
    z-index: 999;
  }
}

@media (max-width: 850px) {
  .desktop-only { display: none !important; }
  .mobile-only { display: block !important; }
  .mobile-only-inline { display: flex !important; }
  
  .header-content {
    gap: 0.5rem;
  }

  .logo {
    gap: 0.5rem;
    font-size: 1.25rem;
  }

  .header-info {
    font-size: 0.8rem;
    text-align: right;
  }

  .date-now {
    font-size: 0.8rem;
  }
  
  .form-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .form-row {
    flex-direction: column;
    align-items: stretch;
    gap: 1rem;
    margin-top: 1rem;
  }
  
  .form-row > .input-group {
    min-width: 0;
  }

  .submit-btn {
    width: 100%;
    margin-top: 0.5rem;
  }

  .main-content {
    padding: 1.25rem 0.75rem 5rem 0.75rem;
  }

  .welcome-section {
    margin-bottom: 1.5rem;
    padding: 0 0.25rem;
  }

  .welcome-section h1 {
    font-size: 1.5rem;
  }

  .welcome-section p {
    font-size: 0.9rem;
  }

  .card-list {
    padding: 0.5rem;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .task-mobile-card {
    background: #1e2433;
    border: 1px solid var(--surface-border);
    border-radius: 12px;
    padding: 1rem;
    position: relative;
    border-left: 4px solid var(--primary-color);
  }

  /* Status-based border colors */
  .task-mobile-card:has(select option:checked[value="Selesai"]) { border-left-color: var(--accent-selesai); }
  .task-mobile-card:has(select option:checked[value="Tidak Jadi"]) { border-left-color: var(--accent-tidak); }

  .mobile-card-top {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 0.75rem;
    padding-right: 2.5rem; /* Space for absolute delete button */
  }

  .mobile-no {
    font-size: 0.75rem;
    color: var(--text-secondary);
    font-weight: 700;
  }

  .task-mobile-card .btn-icon.delete {
    position: absolute;
    top: 0.75rem;
    right: 0.75rem;
    background: rgba(239, 68, 68, 0.05);
    padding: 0.5rem;
    border-radius: 8px;
    color: var(--text-secondary);
  }

  .task-mobile-card .btn-icon.delete:hover {
    background: rgba(239, 68, 68, 0.15);
    color: #ef4444;
  }

  .mobile-task-title {
    font-size: 1.05rem;
    line-height: 1.3;
    font-weight: 700;
    margin-bottom: 0.2rem;
    color: var(--text-primary);
  }

  .mobile-subject {
    font-size: 0.85rem;
    color: var(--primary-color);
    font-weight: 600;
    margin-bottom: 0.75rem;
  }

  .mobile-details {
    margin: 0.75rem 0 1rem 0;
    padding-top: 0.75rem;
    border-top: 1px dashed var(--surface-border);
  }

  .category-tag-sm {
    font-size: 0.65rem;
    padding: 0.2rem 0.5rem;
    border-radius: 4px;
    font-weight: 700;
    text-transform: uppercase;
  }

  .priority-badge-sm {
    font-size: 0.7rem;
    padding: 0.2rem 0.6rem;
    border-radius: 6px;
    font-weight: 700;
  }

  .status-select-custom.full-width select {
    width: 100%;
    padding: 0.6rem 1rem;
    font-size: 0.85rem;
  }

  .menu-toggle, .close-sidebar {
    background: transparent;
    color: var(--text-primary);
    padding: 0.5rem;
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


