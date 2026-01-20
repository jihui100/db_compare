<script setup lang="ts">
import { ref } from 'vue'
import axios from 'axios'
import DbConnectionForm from './components/DbConnectionForm.vue'
import DiffViewer from './components/DiffViewer.vue'

const results = ref<any[] | null>(null)
const isLoading = ref(false)
const error = ref<string | null>(null)

const API_URL = 'http://192.168.2.62:8000/api/v1/diff/compare-all-structure'

const handleCompare = async (formData: any) => {
  isLoading.value = true
  error.value = null
  results.value = null

  console.log(formData)

  try {
    const response = await axios.post(API_URL, formData)
    if (response.data && response.data.results) {
      results.value = response.data.results
    } else {
      // Fallback if API returns array directly or different format
      results.value = Array.isArray(response.data) ? response.data : []
    }
  } catch (err: any) {
    console.error(err)
    if(err.code === 'ERR_NETWORK') {
         error.value = "Network Error: Could not connect to backend. Ensure it is running at " + API_URL
    } else {
        error.value = err.response?.data?.detail || err.message || 'An unexpected error occurred.'
    }
  } finally {
    isLoading.value = false
  }
}
</script>

<template>
  <div class="app-container">
    <header class="app-header">
      <div class="logo">
        <span class="logo-icon">🔍</span>
        <h1>DB Compare Pro</h1>
      </div>
      <p class="subtitle">Compare database structures instantly.</p>
    </header>

    <main>
      <DbConnectionForm @compare="handleCompare" />

      <div v-if="isLoading" class="loading-state">
        <div class="spinner"></div>
        <p>Analyzing Schemas...</p>
      </div>

      <div v-if="error" class="error-container">
        ⚠️ {{ error }}
      </div>

      <DiffViewer v-if="results" :results="results" />
    </main>
    
    <footer>
       <p>&copy; 2026 DB Compare Tool</p>
    </footer>
  </div>
</template>

<style scoped>
.app-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
  min-height: 100vh;
}

.app-header {
  text-align: center;
  margin-bottom: 3rem;
}

.logo {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 0.5rem;
}

.logo-icon {
  font-size: 2.5rem;
}

h1 {
  font-size: 2.5rem;
  font-weight: 800;
  background: linear-gradient(135deg, #eee 0%, #999 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin: 0;
}

.subtitle {
  color: #666;
  font-size: 1.1rem;
}

.loading-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  margin: 4rem 0;
  color: #646cff;
}

.spinner {
  width: 50px;
  height: 50px;
  border: 4px solid rgba(100, 108, 255, 0.1);
  border-left-color: #646cff;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin-bottom: 1rem;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.error-container {
  background: rgba(255, 107, 107, 0.1);
  border: 1px solid rgba(255, 107, 107, 0.3);
  color: #ff6b6b;
  padding: 1rem;
  border-radius: 8px;
  margin-top: 2rem;
  text-align: center;
}

footer {
  margin-top: 4rem;
  text-align: center;
  color: #444;
  font-size: 0.8rem;
}
</style>
