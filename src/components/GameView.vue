<template>
  <div class="game-view">
    <GameHeader
      :state="state"
      :days-left="daysLeft"
      :profit="profit"
      :theme="theme"
      @back="$emit('back')"
      @toggle-theme="$emit('toggle-theme')"
    />

    <div class="game-body" ref="gameBodyRef">
      <aside class="sidebar" ref="sidebarRef">
        <div class="trainee-grid">
          <TraineeCard
            v-for="t in activeTrainees"
            :key="t.id"
            :ref="(el) => setTraineeRef(el, t.id)"
            :trainee="t"
            :score="calcScore(t)"
            :class="{ 'card-highlight': highlightedTraineeId === t.id }"
          />
        </div>
      </aside>

      <main class="main-panel">
        <SchedulePanel
          ref="scheduleRef"
          :trainees="activeTrainees"
          :schedule="state.schedule"
          :can-end="canEndDay"
          :class="{ 'panel-highlight': highlightedPanel === 'schedule' }"
          @set="(id, act) => $emit('set-schedule', id, act)"
          @clear="$emit('clear-schedule')"
          @end-day="$emit('end-day')"
        />
        <DayLog :logs="state.logs" @jump="handleLogJump" />
      </main>

      <aside class="right-panel" ref="rightPanelRef">
        <GroupsPanel
          ref="groupsRef"
          :groups="state.groups"
          :trainees="state.trainees"
          :money="state.money"
          :class="{ 'panel-highlight': highlightedPanel === 'groups' }"
          @release="(id) => $emit('release-single', id)"
        />
        <RelationshipPanel
          ref="relationshipRef"
          :trainees="state.trainees"
          :relationships="state.relationships"
          :class="{ 'panel-highlight': highlightedPanel === 'relationship' }"
        />
      </aside>
    </div>

    <RatingModal
      v-if="state.pendingRating && state.gameStatus === 'playing'"
      :results="ratingResults"
      @close="$emit('dismiss-rating')"
      @debut="showDebut = true"
    />

    <DebutModal
      v-if="showDebut"
      :candidates="ratingResults"
      @close="showDebut = false"
      @confirm="onDebut"
    />

    <EventModal
      v-if="state.pendingEvent"
      :event="state.pendingEvent"
      @resolve="(keep) => $emit('resolve-poaching', keep)"
    />

    <GameOverModal
      v-if="state.gameStatus !== 'playing'"
      :status="state.gameStatus"
      :state="state"
      :profit="profit"
      @back="$emit('back')"
    />

    <div v-if="toast" class="toast">{{ toast }}</div>
  </div>
</template>

<script setup>
import { ref, nextTick } from 'vue'
import GameHeader from './GameHeader.vue'
import TraineeCard from './TraineeCard.vue'
import SchedulePanel from './SchedulePanel.vue'
import DayLog from './DayLog.vue'
import GroupsPanel from './GroupsPanel.vue'
import RelationshipPanel from './RelationshipPanel.vue'
import RatingModal from './RatingModal.vue'
import DebutModal from './DebutModal.vue'
import EventModal from './EventModal.vue'
import GameOverModal from './GameOverModal.vue'

const props = defineProps({
  state: Object,
  activeTrainees: Array,
  daysLeft: Number,
  profit: Number,
  theme: String,
  canEndDay: Boolean,
  ratingResults: Array,
  calcScore: Function,
})

const emit = defineEmits([
  'back',
  'toggle-theme',
  'set-schedule',
  'clear-schedule',
  'end-day',
  'dismiss-rating',
  'debut',
  'resolve-poaching',
  'release-single',
])

const showDebut = ref(false)
const toast = ref('')

const gameBodyRef = ref(null)
const sidebarRef = ref(null)
const rightPanelRef = ref(null)
const scheduleRef = ref(null)
const groupsRef = ref(null)
const relationshipRef = ref(null)
const traineeRefs = ref({})
const highlightedTraineeId = ref(null)
const highlightedPanel = ref(null)

function setTraineeRef(el, id) {
  if (el) traineeRefs.value[id] = el
}

function clearHighlights() {
  highlightedTraineeId.value = null
  highlightedPanel.value = null
}

function flashPanel(panelName, refEl) {
  highlightedPanel.value = panelName
  setTimeout(() => {
    if (highlightedPanel.value === panelName) highlightedPanel.value = null
  }, 2000)
  if (refEl?.value?.$el) {
    refEl.value.$el.scrollIntoView({ behavior: 'smooth', block: 'start' })
  } else if (refEl?.value) {
    refEl.value.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}

function handleLogJump(target) {
  if (!target) return
  clearHighlights()

  if (target.type === 'trainee' && target.traineeId) {
    const cardEl = traineeRefs.value[target.traineeId]?.$el || traineeRefs.value[target.traineeId]
    if (cardEl) {
      if (sidebarRef.value) {
        sidebarRef.value.scrollIntoView({ behavior: 'smooth', block: 'start' })
      }
      nextTick(() => {
        cardEl.scrollIntoView({ behavior: 'smooth', block: 'center' })
        highlightedTraineeId.value = target.traineeId
        setTimeout(() => {
          if (highlightedTraineeId.value === target.traineeId) highlightedTraineeId.value = null
        }, 2000)
      })
    } else {
      showJumpToast('该练习生已不在事务所中')
    }
  } else if (target.type === 'group' && target.groupId) {
    if (rightPanelRef.value) {
      rightPanelRef.value.scrollIntoView({ behavior: 'smooth', block: 'start' })
    }
    nextTick(() => {
      flashPanel('groups', groupsRef)
    })
  } else if (target.type === 'overview') {
    if (gameBodyRef.value) {
      gameBodyRef.value.scrollIntoView({ behavior: 'smooth', block: 'start' })
    }
  }
}

function showJumpToast(msg) {
  toast.value = msg
  setTimeout(() => { toast.value = '' }, 2000)
}

function onDebut(memberIds, groupName) {
  emit('debut', memberIds, groupName, (result) => {
    if (result?.success) {
      showDebut.value = false
      toast.value = '出道成功！'
      setTimeout(() => { toast.value = '' }, 2500)
    } else if (result?.message) {
      toast.value = result.message
      setTimeout(() => { toast.value = '' }, 3000)
    }
  })
}
</script>

<style scoped>
.game-view {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.game-body {
  display: grid;
  grid-template-columns: 1fr 1.1fr 0.9fr;
  gap: 1rem;
  padding: 1rem;
  flex: 1;
}

@media (max-width: 1100px) {
  .game-body {
    grid-template-columns: 1fr;
  }
}

.sidebar .trainee-grid {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.main-panel,
.right-panel {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.toast {
  position: fixed;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  background: var(--bg-card);
  border: 1px solid var(--accent);
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  z-index: 200;
  box-shadow: var(--shadow);
}

:deep(.card-highlight) {
  animation: cardFlash 1.5s ease;
  border-color: var(--accent) !important;
  box-shadow: 0 0 0 2px var(--accent-soft);
}

@keyframes cardFlash {
  0%, 100% { box-shadow: none; }
  30% { box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.35); }
}

:deep(.panel-highlight) {
  animation: panelFlash 1.5s ease;
}

@keyframes panelFlash {
  0%, 100% { box-shadow: none; }
  30% { box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.3); border-radius: 12px; }
}
</style>
