<script setup lang="ts">
import { ref, onMounted, watch } from 'vue'

const emit = defineEmits(['compare'])

const formData = ref({
  database1: {
    host: '192.168.2.62',
    port: '15432',
    username: 'postgres',
    password: 'postgres',
    database: 'dsx_src',
    db_type: 'postgresql'
  },
  database2: {
    host: '192.168.2.62',
    port: '15432',
    username: 'postgres',
    password: 'postgres',
    database: 'dsx_dest',
    db_type: 'postgresql'
  }
})

const CACHE_KEY = 'db_compare_form_data'

onMounted(() => {
  const cached = localStorage.getItem(CACHE_KEY)
  if (cached) {
    try {
      formData.value = JSON.parse(cached)
    } catch (e) {
      console.error('Failed to parse cached form data', e)
    }
  }
})

watch(formData, (newVal) => {
  localStorage.setItem(CACHE_KEY, JSON.stringify(newVal))
}, { deep: true })

const handleSubmit = () => {
    // Basic validation could go here
  emit('compare', formData.value)
}
</script>

<template>
  <div class="connection-form-container">
    <div class="db-section">
      <h3>Source Database (DB1)</h3>
      <div class="form-grid">
        <div class="form-group">
          <label>Host</label>
          <input v-model="formData.database1.host" type="text" placeholder="127.0.0.1" />
        </div>
        <div class="form-group">
          <label>Port</label>
          <input v-model="formData.database1.port" type="text" placeholder="3306" />
        </div>
        <div class="form-group">
          <label>Username</label>
          <input v-model="formData.database1.username" type="text" placeholder="root" />
        </div>
        <div class="form-group">
          <label>Password</label>
          <input v-model="formData.database1.password" type="password" placeholder="******" />
        </div>
        <div class="form-group full-width">
          <label>Database</label>
          <input v-model="formData.database1.database" type="text" placeholder="db_name" />
        </div>
      </div>
    </div>

    <div class="vs-divider">
      <span>VS</span>
    </div>

    <div class="db-section">
      <h3>Target Database (DB2)</h3>
      <div class="form-grid">
        <div class="form-group">
          <label>Host</label>
          <input v-model="formData.database2.host" type="text" placeholder="127.0.0.1" />
        </div>
        <div class="form-group">
          <label>Port</label>
          <input v-model="formData.database2.port" type="text" placeholder="3306" />
        </div>
        <div class="form-group">
          <label>Username</label>
          <input v-model="formData.database2.username" type="text" placeholder="root" />
        </div>
        <div class="form-group">
          <label>Password</label>
          <input v-model="formData.database2.password" type="password" placeholder="******" />
        </div>
        <div class="form-group full-width">
          <label>Database</label>
          <input v-model="formData.database2.database" type="text" placeholder="db_name" />
        </div>
      </div>
    </div>

    <div class="actions">
      <button @click="handleSubmit" class="compare-btn">Compare Databases</button>
    </div>
  </div>
</template>

<style scoped>
.connection-form-container {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  padding: 2rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
}

.db-section h3 {
  margin-bottom: 1rem;
  color: #fff;
  font-weight: 600;
  font-size: 1.1rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  padding-bottom: 0.5rem;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group.full-width {
  grid-column: span 2;
}

label {
  font-size: 0.85rem;
  color: #a1a1aa;
}

input {
  background: rgba(0, 0, 0, 0.2);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 6px;
  padding: 0.75rem;
  color: #fff;
  font-family: inherit;
  transition: all 0.2s;
}

input:focus {
  outline: none;
  border-color: #646cff;
  box-shadow: 0 0 0 2px rgba(100, 108, 255, 0.2);
}

.vs-divider {
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  height: 20px;
}

.vs-divider::before {
  content: '';
  position: absolute;
  left: 0;
  right: 0;
  height: 1px;
  background: rgba(255, 255, 255, 0.1);
}

.vs-divider span {
  background: #1a1a1a;
  padding: 0 1rem;
  color: #646cff;
  font-weight: bold;
  z-index: 1;
}

.actions {
  display: flex;
  justify-content: center;
  margin-top: 1rem;
}

.compare-btn {
  background: linear-gradient(135deg, #646cff 0%, #a764ff 100%);
  color: white;
  border: none;
  padding: 1rem 3rem;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.compare-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(100, 108, 255, 0.3);
}

.compare-btn:active {
  transform: translateY(0);
}
</style>
