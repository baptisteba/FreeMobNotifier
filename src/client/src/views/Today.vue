<template>
  <div class="page today-container">
    <header class="today-header">
      <h1 class="page-title">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="page-icon" aria-hidden="true">
          <circle cx="12" cy="12" r="10"></circle>
          <polyline points="12 6 12 12 16 14"></polyline>
        </svg>
        Aujourd'hui
      </h1>
      <p class="page-subtitle today-date">{{ todayLabel }}</p>
    </header>

    <section class="card" aria-labelledby="upcoming-title">
      <h2 id="upcoming-title" class="card-title">
        À venir
        <span v-if="!isLoading && !loadError" class="badge badge-primary count-badge">{{ upcoming.length }}</span>
      </h2>

      <div v-if="isLoading" class="loading" role="status">
        <svg class="spinner" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M21 12a9 9 0 1 1-6.219-8.56"></path>
        </svg>
        <span>Chargement...</span>
      </div>

      <div v-else-if="loadError" class="alert alert-error today-error" role="alert">
        <span>Impossible de charger les messages.</span>
        <button type="button" class="btn-secondary" @click="fetchMessages">Réessayer</button>
      </div>

      <div v-else-if="upcoming.length === 0 && past.length === 0" class="empty-state">
        <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
          <line x1="16" y1="2" x2="16" y2="6"></line>
          <line x1="8" y1="2" x2="8" y2="6"></line>
          <line x1="3" y1="10" x2="21" y2="10"></line>
        </svg>
        <p>Aucun rappel aujourd'hui</p>
        <router-link to="/" class="btn-primary">Programmer un message</router-link>
      </div>

      <template v-else>
        <ul v-if="upcoming.length > 0" class="list">
          <li v-for="entry in upcoming" :key="entry.message._id + '-u'" class="list-item today-item">
            <div class="time-col">
              <span class="fire-time">{{ formatTime(entry.fireAt) }}</span>
              <span class="item-meta">{{ relative(entry.fireAt) }}</span>
            </div>
            <div class="body-col">
              <p class="content">{{ entry.message.content }}</p>
              <p class="item-meta">{{ formatRecurrenceShort(entry.message) }}</p>
            </div>
          </li>
        </ul>
        <p v-else class="item-meta text-center today-done">Plus rien de prévu aujourd'hui.</p>

        <details v-if="past.length > 0" class="past-section">
          <summary class="past-summary">
            Déjà écoulés
            <span class="badge">{{ past.length }}</span>
          </summary>
          <ul class="list">
            <li v-for="entry in past" :key="entry.message._id + '-p'" class="list-item today-item past">
              <div class="time-col">
                <span class="fire-time">{{ formatTime(entry.fireAt) }}</span>
                <span class="item-meta">{{ relative(entry.fireAt) }}</span>
              </div>
              <div class="body-col">
                <p class="content">{{ entry.message.content }}</p>
                <p class="item-meta">{{ formatRecurrenceShort(entry.message) }}</p>
              </div>
            </li>
          </ul>
        </details>
      </template>
    </section>

    <section v-if="!isLoading && !loadError" class="card" aria-labelledby="recent-title">
      <h2 id="recent-title" class="card-title">Récemment envoyés</h2>

      <ul v-if="recentSent.length > 0" class="list">
        <li v-for="msg in recentSent" :key="msg._id" class="list-item today-item recent-item">
          <div class="time-col">
            <span class="recent-time">{{ formatTime(msg.lastSent) }}</span>
          </div>
          <p class="content recent-content">{{ msg.content }}</p>
        </li>
      </ul>
      <p v-else class="item-meta text-center">Aucun envoi récent</p>
    </section>
  </div>
</template>

<script>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import axios from 'axios';
import { resolveToday, formatRelative } from '../composables/useResolveToday.js';

export default {
  name: 'Today',
  setup() {
    const messages = ref([]);
    const isLoading = ref(true);
    const loadError = ref(false);
    const nowTick = ref(new Date());

    const todayLabel = computed(() =>
      new Intl.DateTimeFormat('fr-FR', { weekday: 'long', day: 'numeric', month: 'long' })
        .format(nowTick.value)
    );

    const resolved = computed(() => resolveToday(messages.value, nowTick.value));
    const upcoming = computed(() => resolved.value.filter((e) => e.status === 'upcoming'));
    const past = computed(() => resolved.value.filter((e) => e.status === 'past'));

    const recentSent = computed(() =>
      [...messages.value]
        .filter((m) => m.status === 'sent' && m.lastSent)
        .sort((a, b) => new Date(b.lastSent) - new Date(a.lastSent))
        .slice(0, 5)
    );

    const formatTime = (d) =>
      d ? new Intl.DateTimeFormat('fr-FR', { hour: '2-digit', minute: '2-digit' }).format(new Date(d)) : '';

    const relative = (d) => formatRelative(new Date(d), nowTick.value);

    const formatRecurrenceShort = (msg) => {
      if (!msg.recurrence || msg.recurrence === 'none') return 'Ponctuel';
      const cfg = msg.recurrenceConfig || {};
      if (msg.recurrence === 'daily') return 'Quotidien';
      if (msg.recurrence === 'weekly') {
        const days = ['Di', 'Lu', 'Ma', 'Me', 'Je', 'Ve', 'Sa'];
        const picked = (cfg.daysOfWeek || []).map((d) => days[d]).join(', ');
        return `Hebdo (${picked})`;
      }
      if (msg.recurrence === 'monthly') return `Mensuel (jour ${cfg.dayOfMonth})`;
      return msg.recurrence;
    };

    const fetchMessages = async () => {
      isLoading.value = true;
      loadError.value = false;
      messages.value = [];
      try {
        const res = await axios.get('/api/messages');
        messages.value = res.data || [];
      } catch (err) {
        console.error('Error loading messages', err);
        loadError.value = true;
      } finally {
        isLoading.value = false;
      }
    };

    let tickInterval;
    onMounted(() => {
      fetchMessages();
      tickInterval = setInterval(() => {
        nowTick.value = new Date();
      }, 30000);
    });

    onUnmounted(() => clearInterval(tickInterval));

    return {
      isLoading,
      loadError,
      fetchMessages,
      todayLabel,
      upcoming,
      past,
      recentSent,
      formatTime,
      relative,
      formatRecurrenceShort
    };
  }
};
</script>

<style scoped>
.today-header {
  margin-bottom: var(--space-4);
}

.today-header .page-title {
  margin-bottom: var(--space-1);
}

.today-date {
  text-transform: capitalize;
}

.count-badge {
  margin-left: auto;
}

/* Agenda row: time on the left, message on the right */
.today-item {
  flex-direction: row;
  align-items: flex-start;
  gap: var(--space-3);
}

.time-col {
  display: flex;
  flex-direction: column;
  flex: 0 0 4.5rem;
  min-width: 0;
}

.fire-time {
  font-size: 1.125rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  color: var(--free-primary-color);
}

.body-col {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  flex: 1;
  min-width: 0;
}

.content {
  color: var(--free-text-color);
  overflow-wrap: anywhere;
}

.today-item.past {
  opacity: 0.65;
}

.today-item.past .fire-time {
  color: var(--free-text-color-secondary);
}

.today-done {
  padding: var(--space-2) 0;
}

.past-section {
  margin-top: var(--space-4);
}

.past-summary {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  min-height: var(--tap-size);
  cursor: pointer;
  font-size: 0.9375rem;
  font-weight: 600;
  color: var(--free-text-color-secondary);
  list-style: none;
}

.past-summary::-webkit-details-marker {
  display: none;
}

.past-summary::before {
  content: '';
  width: 8px;
  height: 8px;
  border-right: 2px solid currentColor;
  border-bottom: 2px solid currentColor;
  transform: rotate(-45deg);
  transition: transform 0.2s ease;
}

.past-section[open] > .past-summary::before {
  transform: rotate(45deg);
}

.past-section[open] > .past-summary {
  margin-bottom: var(--space-2);
}

.recent-time {
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  color: var(--free-text-color-secondary);
}

.recent-content {
  flex: 1;
  min-width: 0;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.today-error {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: var(--space-3);
}

@media (max-width: 359px) {
  .today-item {
    flex-direction: column;
    gap: var(--space-1);
  }

  .time-col {
    flex: none;
    flex-direction: row;
    align-items: baseline;
    gap: var(--space-2);
  }
}
</style>
