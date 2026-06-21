<template>
  <div class="day-log card">
    <div class="log-header">
      <h3>📋 事务所日志</h3>
      <div class="filter-bar">
        <button
          v-for="f in filters"
          :key="f.key"
          class="filter-btn"
          :class="{ active: activeFilter === f.key, keyonly: f.key === 'keyNode' }"
          @click="toggleFilter(f.key)"
          :title="f.label"
        >
          <span class="filter-icon">{{ f.icon }}</span>
          <span class="filter-label">{{ f.label }}</span>
          <span class="filter-count" v-if="f.key !== 'all' && f.key !== 'keyNode'">
            {{ getCategoryCount(f.key) }}
          </span>
        </button>
      </div>
    </div>

    <div class="key-node-nav" v-if="keyNodeLogs.length > 0">
      <span class="nav-label">📍 关键节点：</span>
      <button
        v-for="(log, idx) in keyNodeLogs.slice(0, 8)"
        :key="'kn-' + idx"
        class="key-node-chip"
        @click="jumpToLog(log, idx)"
        :title="log.text"
      >
        D{{ log.day }}
      </button>
      <span v-if="keyNodeLogs.length > 8" class="more-chip">+{{ keyNodeLogs.length - 8 }}</span>
    </div>

    <div class="log-list" ref="logRef">
      <div
        v-for="(log, i) in filteredLogs"
        :key="i"
        :ref="(el) => setLogRef(el, i)"
        class="log-item"
        :class="{
          'key-node': log.keyNode,
          'cat-milestone': log.category === 'milestone',
          'cat-activity': log.category === 'activity',
          'cat-schedule': log.category === 'schedule',
          'cat-health': log.category === 'health',
          'cat-relationship': log.category === 'relationship',
          'cat-event-positive': log.category === 'event_positive',
          'cat-event-negative': log.category === 'event_negative',
          'highlighted': highlightedIndex === i,
          'clickable': log.target,
        }"
        @click="handleLogClick(log)"
      >
        <span class="log-marker" v-if="log.keyNode">⭐</span>
        <span class="log-marker placeholder" v-else></span>
        <span class="log-day">D{{ log.day }}</span>
        <span class="log-text">
          {{ log.text }}
          <span class="jump-hint" v-if="log.target">↗</span>
        </span>
      </div>
      <div v-if="filteredLogs.length === 0" class="empty-state">
        当前筛选条件下暂无日志
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, ref, watch, nextTick } from 'vue'

const props = defineProps({
  logs: Array,
})

const emit = defineEmits(['jump'])

const filters = [
  { key: 'all', label: '全部', icon: '📊' },
  { key: 'keyNode', label: '关键', icon: '⭐' },
  { key: 'milestone', label: '里程碑', icon: '🎯' },
  { key: 'event_positive', label: '好事', icon: '✨' },
  { key: 'event_negative', label: '警示', icon: '⚠️' },
  { key: 'health', label: '健康', icon: '💊' },
  { key: 'relationship', label: '关系', icon: '💞' },
  { key: 'activity', label: '活动', icon: '📸' },
  { key: 'schedule', label: '日程', icon: '📅' },
]

const activeFilter = ref('all')
const logRef = ref(null)
const logRefs = ref({})
const highlightedIndex = ref(-1)

const allLogs = computed(() => [...(props.logs || [])].reverse())

const keyNodeLogs = computed(() => allLogs.value.filter((l) => l.keyNode))

const filteredLogs = computed(() => {
  let result = allLogs.value
  if (activeFilter.value === 'keyNode') {
    result = result.filter((l) => l.keyNode)
  } else if (activeFilter.value !== 'all') {
    result = result.filter((l) => l.category === activeFilter.value)
  }
  return result
})

function getCategoryCount(cat) {
  return allLogs.value.filter((l) => l.category === cat).length
}

function toggleFilter(key) {
  activeFilter.value = activeFilter.value === key ? 'all' : key
  highlightedIndex.value = -1
}

function setLogRef(el, i) {
  if (el) logRefs.value[i] = el
}

function jumpToLog(log, _idx) {
  const posInFiltered = filteredLogs.value.findIndex((l) => l === log)
  if (posInFiltered >= 0 && logRefs.value[posInFiltered]) {
    logRefs.value[posInFiltered].scrollIntoView({ behavior: 'smooth', block: 'center' })
    highlightedIndex.value = posInFiltered
    setTimeout(() => {
      highlightedIndex.value = -1
    }, 2000)
  } else if (activeFilter.value !== 'all') {
    activeFilter.value = 'all'
    nextTick(() => {
      const pos = allLogs.value.findIndex((l) => l === log)
      if (pos >= 0 && logRefs.value[pos]) {
        logRefs.value[pos].scrollIntoView({ behavior: 'smooth', block: 'center' })
        highlightedIndex.value = pos
        setTimeout(() => {
          highlightedIndex.value = -1
        }, 2000)
      }
    })
  }
}

function handleLogClick(log) {
  if (log.target) {
    emit('jump', log.target)
  }
}

watch(() => props.logs?.length, async () => {
  await nextTick()
  if (logRef.value) logRef.value.scrollTop = 0
})
</script>

<style scoped>
.day-log h3 {
  margin: 0;
}

.log-header {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-bottom: 0.75rem;
}

.filter-bar {
  display: flex;
  flex-wrap: wrap;
  gap: 0.3rem;
}

.filter-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.2rem;
  padding: 0.25rem 0.5rem;
  font-size: 0.72rem;
  border: 1px solid var(--border);
  background: var(--bg-secondary);
  color: var(--text-secondary);
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.15s ease;
}

.filter-btn:hover {
  border-color: var(--accent);
  color: var(--text-primary);
}

.filter-btn.active {
  background: var(--accent);
  border-color: var(--accent);
  color: #fff;
}

.filter-btn.active .filter-count {
  background: rgba(255, 255, 255, 0.25);
  color: #fff;
}

.filter-btn.keyonly.active {
  background: #f0b429;
  border-color: #f0b429;
}

.filter-icon {
  font-size: 0.75rem;
}

.filter-count {
  background: var(--bg-tertiary);
  padding: 0.05rem 0.35rem;
  border-radius: 10px;
  font-size: 0.65rem;
  color: var(--text-muted);
}

.key-node-nav {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.3rem;
  padding: 0.4rem 0.5rem;
  margin-bottom: 0.6rem;
  background: var(--bg-secondary);
  border-radius: 6px;
  border: 1px solid var(--border);
}

.nav-label {
  font-size: 0.72rem;
  color: var(--text-muted);
  flex-shrink: 0;
}

.key-node-chip {
  padding: 0.12rem 0.45rem;
  font-size: 0.7rem;
  border: 1px solid #f0b429;
  background: rgba(240, 180, 41, 0.1);
  color: #f0b429;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.15s ease;
  font-weight: 500;
}

.key-node-chip:hover {
  background: #f0b429;
  color: #fff;
}

.more-chip {
  font-size: 0.68rem;
  color: var(--text-muted);
  padding: 0.12rem 0.3rem;
}

.log-list {
  max-height: 340px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.log-item {
  display: flex;
  align-items: flex-start;
  gap: 0.4rem;
  font-size: 0.82rem;
  line-height: 1.45;
  padding: 0.4rem 0.5rem;
  border-radius: 6px;
  border-left: 2px solid transparent;
  transition: all 0.2s ease;
  background: transparent;
}

.log-item.clickable {
  cursor: pointer;
}

.log-item.clickable:hover {
  background: var(--bg-secondary);
  border-left-color: var(--accent);
}

.log-item.key-node {
  background: rgba(240, 180, 41, 0.06);
  border-left-color: #f0b429;
}

.log-item.key-node.clickable:hover {
  background: rgba(240, 180, 41, 0.14);
}

.log-item.highlighted {
  animation: highlightPulse 1.5s ease;
}

@keyframes highlightPulse {
  0%, 100% { background: transparent; }
  30% { background: rgba(99, 102, 241, 0.2); }
}

.log-item.key-node.highlighted {
  animation: highlightPulseGold 1.5s ease;
}

@keyframes highlightPulseGold {
  0%, 100% { background: rgba(240, 180, 41, 0.06); }
  30% { background: rgba(240, 180, 41, 0.3); }
}

.log-item.cat-milestone { border-left-color: #6366f1; }
.log-item.cat-event-positive { border-left-color: #10b981; }
.log-item.cat-event-negative { border-left-color: #ef4444; }
.log-item.cat-health { border-left-color: #f59e0b; }
.log-item.cat-relationship { border-left-color: #ec4899; }
.log-item.cat-activity { border-left-color: #06b6d4; }
.log-item.cat-schedule { border-left-color: #8b5cf6; }

.log-marker {
  flex-shrink: 0;
  width: 16px;
  font-size: 0.75rem;
  text-align: center;
  line-height: 1.5;
}

.log-marker.placeholder {
  visibility: hidden;
}

.log-day {
  flex-shrink: 0;
  color: var(--text-muted);
  font-size: 0.72rem;
  width: 34px;
  font-variant-numeric: tabular-nums;
  padding-top: 1px;
}

.log-text {
  color: var(--text-secondary);
  flex: 1;
  word-break: break-all;
}

.jump-hint {
  margin-left: 0.3rem;
  opacity: 0;
  color: var(--accent);
  font-size: 0.75rem;
  transition: opacity 0.15s ease;
}

.log-item.clickable:hover .jump-hint {
  opacity: 1;
}

.empty-state {
  text-align: center;
  padding: 2rem 1rem;
  color: var(--text-muted);
  font-size: 0.82rem;
}
</style>
