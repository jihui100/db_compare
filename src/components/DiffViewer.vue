<script setup lang="ts">
import { ref, computed } from 'vue'

interface ColumnDef {
  type: string
  nullable: boolean
  default: any
  autoincrement: boolean
}

interface ModifiedColumn {
  column_name: string
  db1: ColumnDef
  db2: ColumnDef
}

interface TableDiff {
  table_name: string
  added_columns: any[] // structure not fully specified in prompt, assuming string or object
  removed_columns: any[]
  modified_columns: ModifiedColumn[]
  is_identical: boolean
}

const props = defineProps<{
  results: TableDiff[]
}>()

const showOnlyDiff = ref(true)

const filteredResults = computed(() => {
  if (showOnlyDiff.value) {
    return props.results.filter(t => !t.is_identical)
  }
  return props.results
})

const getStatusColor = (table: TableDiff) => {
  if (table.is_identical) return 'text-green'
  return 'text-red'
}
</script>

<template>
  <div class="diff-viewer">
    <div class="controls">
      <div class="summary">
        Found {{ results.length }} tables. 
        <span class="diff-count">{{ results.filter(r => !r.is_identical).length }} differences.</span>
      </div>
      <label class="toggle-switch">
        <input type="checkbox" v-model="showOnlyDiff" />
        <span class="slider"></span>
        <span class="label-text">Show Only Differences</span>
      </label>
    </div>

    <div class="results-list">
      <div v-if="filteredResults.length === 0" class="no-results">
        <div class="empty-state">
          <span v-if="showOnlyDiff && results.length > 0">All tables are identical! 🎉</span>
          <span v-else>No tables found.</span>
        </div>
      </div>

      <div 
        v-for="table in filteredResults" 
        :key="table.table_name" 
        class="table-card"
        :class="{ 'is-diff': !table.is_identical }"
      >
        <div class="card-header">
          <div class="table-name">
            <span class="icon">📄</span>
            {{ table.table_name }}
          </div>
          <div class="status" :class="getStatusColor(table)">
            {{ table.is_identical ? 'Identical' : 'Different' }}
          </div>
        </div>

        <div v-if="!table.is_identical" class="card-body">
          <!-- Added Columns -->
          <div v-if="table.added_columns.length > 0" class="diff-section added">
            <h4>Added Columns (in DB2)</h4>
            <ul>
              <li v-for="col in table.added_columns" :key="typeof col === 'string' ? col : col.column_name">
                {{ col.column_name || col }}
              </li>
            </ul>
          </div>

          <!-- Removed Columns -->
          <div v-if="table.removed_columns.length > 0" class="diff-section removed">
            <h4>Removed Columns (from DB2)</h4>
            <ul>
              <li v-for="col in table.removed_columns" :key="typeof col === 'string' ? col : col.column_name">
                {{ col.column_name || col }}
              </li>
            </ul>
          </div>

          <!-- Modified Columns -->
          <div v-if="table.modified_columns.length > 0" class="diff-section modified">
            <h4>Modified Columns</h4>
            <div class="mod-grid-header">
              <span>Column</span>
              <span>DB1 (Source)</span>
              <span>DB2 (Target)</span>
            </div>
            <div v-for="mod in table.modified_columns" :key="mod.column_name" class="mod-item">
              <div class="col-name">{{ mod.column_name }}</div>
              <div class="db-val">
                <div class="prop-tag">{{ mod.db1.type }}</div>
                <div v-if="mod.db1.nullable" class="tag is-null">NULL</div>
                <div v-if="!mod.db1.nullable" class="tag is-not-null">NOT NULL</div>
                <div v-if="mod.db1.default" class="tag is-default">Def: {{ mod.db1.default }}</div>
              </div>
              <div class="db-val">
                <div class="prop-tag" :class="{ 'changed': mod.db1.type !== mod.db2.type }">
                  {{ mod.db2.type }}
                </div>
                <div v-if="mod.db2.nullable" class="tag is-null" :class="{ 'changed': mod.db1.nullable !== mod.db2.nullable }">NULL</div>
                <div v-if="!mod.db2.nullable" class="tag is-not-null" :class="{ 'changed': mod.db1.nullable !== mod.db2.nullable }">NOT NULL</div>
                <div v-if="mod.db2.default" class="tag is-default">Def: {{ mod.db2.default }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.diff-viewer {
  margin-top: 2rem;
}

.controls {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  background: rgba(0,0,0,0.2);
  padding: 1rem;
  border-radius: 8px;
}

.summary {
  color: #ccc;
}
.diff-count {
  color: #ff6b6b;
  font-weight: bold;
  margin-left: 0.5rem;
}

/* Toggle Switch */
.toggle-switch {
  display: flex;
  align-items: center;
  cursor: pointer;
  gap: 0.75rem;
}
.toggle-switch input {
  display: none;
}
.slider {
  position: relative;
  width: 48px;
  height: 24px;
  background-color: #333;
  border-radius: 24px;
  transition: .4s;
}
.slider:before {
  content: "";
  position: absolute;
  height: 18px;
  width: 18px;
  left: 3px;
  bottom: 3px;
  background-color: white;
  border-radius: 50%;
  transition: .4s;
}
input:checked + .slider {
  background-color: #646cff;
}
input:checked + .slider:before {
  transform: translateX(24px);
}
.label-text {
  color: #eee;
  font-size: 0.9rem;
}

/* Results List */
.results-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.no-results {
  text-align: center;
  padding: 3rem;
  background: rgba(255,255,255,0.05);
  border-radius: 12px;
  color: #888;
}

.table-card {
  background: #1e1e1e;
  border: 1px solid #333;
  border-radius: 8px;
  overflow: hidden;
  transition: all 0.3s ease;
}

.table-card.is-diff {
  border-left: 4px solid #ff6b6b;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  background: rgba(255,255,255,0.02);
}

.table-name {
  font-size: 1.1rem;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: #e1e1e1;
}

.status {
  font-size: 0.85rem;
  font-weight: 600;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  background: rgba(0,0,0,0.2);
}
.text-green { color: #4cc9f0; background: rgba(76, 201, 240, 0.1); }
.text-red { color: #ff6b6b; background: rgba(255, 107, 107, 0.1); }

.card-body {
  padding: 1.5rem;
  border-top: 1px solid #333;
}

.diff-section {
  margin-bottom: 1.5rem;
}
.diff-section:last-child {
  margin-bottom: 0;
}
.diff-section h4 {
  margin: 0 0 0.75rem 0;
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: #888;
}

.diff-section ul {
  list-style: none;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}
.diff-section li {
  background: rgba(255,255,255,0.1);
  padding: 0.25rem 0.75rem;
  border-radius: 4px;
  font-size: 0.9rem;
}

/* Mod Grid */
.mod-grid-header {
  display: grid;
  grid-template-columns: 1.2fr 1fr 1fr;
  padding: 0.5rem 0;
  color: #888;
  font-size: 0.85rem;
  border-bottom: 1px solid #333;
  margin-bottom: 0.5rem;
}

.mod-item {
  display: grid;
  grid-template-columns: 1.2fr 1fr 1fr;
  align-items: center;
  padding: 0.5rem 0;
  border-bottom: 1px solid rgba(255,255,255,0.05);
}
.mod-item:last-child { border-bottom: none; }

.col-name {
  font-family: monospace;
  color: #ffd93d;
}

.db-val {
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem;
}

.tag {
  font-size: 0.75rem;
  padding: 1px 6px;
  border-radius: 4px;
  border: 1px solid rgba(255,255,255,0.1);
}
.prop-tag {
  font-family: monospace;
  background: rgba(255,255,255,0.1);
  padding: 1px 6px;
  border-radius: 4px;
}
.prop-tag.changed {
  color: #ff6b6b;
  border: 1px solid rgba(255, 107, 107, 0.3);
}
.tag.is-null { background: #2c2c2c; color: #888; }
.tag.is-not-null { background: #2c2c2c; color: #aaa; }
.tag.changed { border-color: #ff6b6b; color: #ff6b6b; }
</style>
