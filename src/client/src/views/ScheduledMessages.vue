<template>
  <div class="page scheduled-container">
    <div class="page-header">
      <h1 class="page-title">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="page-icon" aria-hidden="true">
          <circle cx="12" cy="12" r="10"></circle>
          <polyline points="12 6 12 12 16 14"></polyline>
        </svg>
        Programmés
        <span v-if="!isLoading" class="badge badge-primary">{{ filteredPendingMessages.length }}</span>
      </h1>
      <button @click="fetchMessages" class="icon-btn" aria-label="Rafraîchir" title="Rafraîchir" :disabled="isLoading">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <polyline points="23 4 23 10 17 10"></polyline>
          <polyline points="1 20 1 14 7 14"></polyline>
          <path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"></path>
        </svg>
      </button>
    </div>

    <div class="chip-group filter-chips" role="group" aria-label="Filtrer par récurrence">
      <button
        v-for="opt in recurrenceFilters"
        :key="opt.value"
        type="button"
        class="chip"
        :aria-pressed="filter.recurrence === opt.value"
        @click="filter.recurrence = opt.value"
      >
        {{ opt.label }}
      </button>
    </div>

    <div v-if="errorMessage" class="alert alert-error" role="alert">
      <span>{{ errorMessage }}</span>
    </div>

    <div v-if="isLoading" class="loading" role="status">
      <svg class="spinner" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M21 12a9 9 0 1 1-6.219-8.56"></path>
      </svg>
      <span>Chargement…</span>
    </div>

    <div v-else-if="filteredPendingMessages.length === 0" class="empty-state">
      <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
        <line x1="16" y1="2" x2="16" y2="6"></line>
        <line x1="8" y1="2" x2="8" y2="6"></line>
        <line x1="3" y1="10" x2="21" y2="10"></line>
      </svg>
      <p>{{ filter.recurrence === 'all' ? 'Aucun message programmé.' : 'Aucun message pour ce filtre.' }}</p>
      <router-link v-if="filter.recurrence === 'all'" to="/" class="btn-primary">Programmer un message</router-link>
      <button v-else type="button" class="btn-secondary" @click="filter.recurrence = 'all'">Voir tous les messages</button>
    </div>

    <template v-else>
      <ul class="list">
        <li v-for="message in paginatedScheduledMessages" :key="message._id" class="list-item">
          <button type="button" class="message-body" @click="toggleMessageExpand(message)" aria-label="Voir le message complet">
            <span class="message-text">{{ message.content }}</span>
          </button>
          <div class="message-footer">
            <div class="message-info">
              <span class="item-meta when">
                <svg v-if="message.recurrence === 'none'" xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <circle cx="12" cy="12" r="10"></circle>
                  <polyline points="12 6 12 12 16 14"></polyline>
                </svg>
                <svg v-else xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <polyline points="23 4 23 10 17 10"></polyline>
                  <polyline points="1 20 1 14 7 14"></polyline>
                  <path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"></path>
                </svg>
                {{ message.recurrence === 'none' ? formatCompactDate(message.sendAt) : formatRecurrence(message) }}
              </span>
              <span v-if="message.status !== 'pending'" class="badge" :class="getStatusInfo(message.status).badge">
                {{ getStatusInfo(message.status).label }}<template v-if="message.retryCount > 0"> · {{ message.retryCount }}/5</template>
              </span>
            </div>
            <div class="item-actions">
              <button
                v-if="message.status === 'pending'"
                type="button"
                @click="openEdit(message)"
                class="icon-btn"
                title="Modifier"
                aria-label="Modifier"
              >
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <path d="M12 20h9"></path>
                  <path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"></path>
                </svg>
              </button>
              <button type="button" @click="deleteMessage(message._id)" class="icon-btn danger" title="Supprimer" aria-label="Supprimer">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <polyline points="3 6 5 6 21 6"></polyline>
                  <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path>
                </svg>
              </button>
            </div>
          </div>
        </li>
      </ul>

      <nav v-if="totalPages > 1" class="pagination" aria-label="Pagination">
        <button type="button" @click="changePage(1)" class="icon-btn desktop-only" :disabled="currentPage === 1" aria-label="Première page" title="Première page">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <polyline points="11 17 6 12 11 7"></polyline>
            <polyline points="18 17 13 12 18 7"></polyline>
          </svg>
        </button>
        <button type="button" @click="changePage(currentPage - 1)" class="icon-btn" :disabled="currentPage === 1" aria-label="Page précédente" title="Page précédente">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <polyline points="15 18 9 12 15 6"></polyline>
          </svg>
        </button>
        <span class="pagination-info" aria-live="polite">Page {{ currentPage }} / {{ totalPages }}</span>
        <button type="button" @click="changePage(currentPage + 1)" class="icon-btn" :disabled="currentPage === totalPages" aria-label="Page suivante" title="Page suivante">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <polyline points="9 18 15 12 9 6"></polyline>
          </svg>
        </button>
        <button type="button" @click="changePage(totalPages)" class="icon-btn desktop-only" :disabled="currentPage === totalPages" aria-label="Dernière page" title="Dernière page">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <polyline points="13 17 18 12 13 7"></polyline>
            <polyline points="6 17 11 12 6 7"></polyline>
          </svg>
        </button>
      </nav>
    </template>

    <!-- Full message (bottom sheet on mobile) -->
    <div v-if="modalMessage" class="modal-overlay" @click.self="closeModal">
      <div class="modal-container" role="dialog" aria-modal="true" aria-labelledby="scheduled-detail-title">
        <div class="modal-header">
          <h3 id="scheduled-detail-title">Message programmé</h3>
          <button type="button" class="icon-btn" @click="closeModal" aria-label="Fermer">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <line x1="18" y1="6" x2="6" y2="18"></line>
              <line x1="6" y1="6" x2="18" y2="18"></line>
            </svg>
          </button>
        </div>
        <div class="modal-content">
          <p class="modal-message">{{ modalMessage }}</p>
          <p class="item-meta">{{ modalDate }}</p>
        </div>
        <div class="modal-actions">
          <button type="button" class="btn-secondary" @click="closeModal">Fermer</button>
          <button v-if="modalSource && modalSource.status === 'pending'" type="button" class="btn-primary" @click="editFromModal">Modifier</button>
        </div>
      </div>
    </div>

    <!-- Delete confirmation -->
    <div v-if="pendingDeleteId" class="modal-overlay" @click.self="cancelDelete">
      <div class="modal-container" role="alertdialog" aria-modal="true" aria-labelledby="scheduled-delete-title" aria-describedby="scheduled-delete-desc">
        <div class="modal-header">
          <h3 id="scheduled-delete-title">Supprimer ce message ?</h3>
          <button type="button" class="icon-btn" @click="cancelDelete" aria-label="Fermer">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <line x1="18" y1="6" x2="6" y2="18"></line>
              <line x1="6" y1="6" x2="18" y2="18"></line>
            </svg>
          </button>
        </div>
        <div class="modal-content">
          <p id="scheduled-delete-desc">Le message ne sera pas envoyé. Cette action est définitive.</p>
        </div>
        <div class="modal-actions">
          <button type="button" class="btn-secondary" @click="cancelDelete" :disabled="isDeleting">Annuler</button>
          <button type="button" class="btn-danger" @click="confirmDelete" :disabled="isDeleting">
            {{ isDeleting ? 'Suppression…' : 'Supprimer' }}
          </button>
        </div>
      </div>
    </div>

    <EditMessageModal
      :message="editingMessage"
      @close="closeEdit"
      @saved="onEditSaved"
    />
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted, computed, watch } from 'vue';
import axios from 'axios';
import EditMessageModal from '../components/EditMessageModal.vue';

const recurrenceFilters = [
  { value: 'all', label: 'Tous' },
  { value: 'none', label: 'Une fois' },
  { value: 'daily', label: 'Quotidien' },
  { value: 'weekly', label: 'Hebdo' },
  { value: 'monthly', label: 'Mensuel' }
];

const localTimezone = Intl.DateTimeFormat().resolvedOptions().timeZone;

export default {
  components: { EditMessageModal },
  setup() {
    const messages = ref([]);
    const isLoading = ref(true);
    const errorMessage = ref('');
    const filter = ref({
      recurrence: 'all'
    });

    // Pagination
    const currentPage = ref(1);
    const itemsPerPage = ref(7); // Number of items to show per page

    // Computed properties for pending/failed/error messages (schedulable messages)
    const pendingMessages = computed(() => {
      return messages.value.filter(msg =>
        msg.status === 'pending' || msg.status === 'failed' || msg.status === 'error'
      );
    });

    const filteredPendingMessages = computed(() => {
      if (filter.value.recurrence === 'all') {
        return pendingMessages.value;
      }
      return pendingMessages.value.filter(msg => msg.recurrence === filter.value.recurrence);
    });

    // Pagination computed properties
    const totalPages = computed(() => {
      return Math.ceil(filteredPendingMessages.value.length / itemsPerPage.value);
    });

    const paginatedScheduledMessages = computed(() => {
      const start = (currentPage.value - 1) * itemsPerPage.value;
      const end = start + itemsPerPage.value;
      return filteredPendingMessages.value.slice(start, end);
    });

    // Change page
    const changePage = (page) => {
      currentPage.value = page;
    };

    // Modal state
    const modalMessage = ref(null);
    const modalDate = ref(null);
    const modalSource = ref(null);

    // Open the full message sheet
    const toggleMessageExpand = (message) => {
      modalMessage.value = message.content;
      modalDate.value = message.recurrence === 'none'
        ? `Envoi : ${formatCompactDate(message.sendAt)}`
        : formatRecurrence(message);
      modalSource.value = message;
      document.body.classList.add('modal-open');
    };

    // Close modal
    const closeModal = () => {
      modalMessage.value = null;
      modalDate.value = null;
      modalSource.value = null;
      document.body.classList.remove('modal-open');
    };

    // Delete confirmation state
    const pendingDeleteId = ref(null);
    const isDeleting = ref(false);

    // Handle keyboard events for modals (ESC to close)
    const handleKeyDown = (e) => {
      if (e.key !== 'Escape') return;
      if (pendingDeleteId.value && !isDeleting.value) {
        cancelDelete();
      } else if (modalMessage.value) {
        closeModal();
      }
    };

    // Setup event listeners when component is mounted
    onMounted(() => {
      fetchMessages();
      window.addEventListener('keydown', handleKeyDown);
    });

    // Cleanup event listeners when component is unmounted
    onUnmounted(() => {
      window.removeEventListener('keydown', handleKeyDown);
      // Make sure to remove modal-open class if component is unmounted with modal open
      document.body.classList.remove('modal-open');
    });

    // Fetch messages
    const fetchMessages = async () => {
      try {
        isLoading.value = true;
        errorMessage.value = '';
        messages.value = [];
        const response = await axios.get('/api/messages');
        messages.value = response.data;
        currentPage.value = 1; // Reset to first page when fetching new data
      } catch (error) {
        console.error('Error fetching messages:', error);
        errorMessage.value = 'Impossible de charger les messages. Vérifiez votre connexion puis rafraîchissez.';
      } finally {
        isLoading.value = false;
      }
    };

    // Format compact date for scheduled messages
    const formatCompactDate = (dateString) => {
      if (!dateString) return 'N/A';

      const date = new Date(dateString);
      const now = new Date();
      const yesterday = new Date(now);
      yesterday.setDate(yesterday.getDate() - 1);
      const tomorrow = new Date(now);
      tomorrow.setDate(tomorrow.getDate() + 1);

      const timeStr = new Intl.DateTimeFormat('fr-FR', {
        hour: '2-digit',
        minute: '2-digit'
      }).format(date);

      // Check if date is today, tomorrow, or yesterday
      if (date.toDateString() === now.toDateString()) {
        return `Aujourd'hui ${timeStr}`;
      } else if (date.toDateString() === tomorrow.toDateString()) {
        return `Demain ${timeStr}`;
      } else if (date.toDateString() === yesterday.toDateString()) {
        return `Hier ${timeStr}`;
      }

      // Check if it's within this week
      const startOfWeek = new Date(now);
      startOfWeek.setDate(now.getDate() - now.getDay());
      startOfWeek.setHours(0, 0, 0, 0);

      const endOfWeek = new Date(startOfWeek);
      endOfWeek.setDate(startOfWeek.getDate() + 7);

      if (date >= startOfWeek && date < endOfWeek) {
        const dayName = new Intl.DateTimeFormat('fr-FR', { weekday: 'short' }).format(date);
        return `${dayName} ${timeStr}`;
      }

      // For other dates, show compact format
      const sameYear = date.getFullYear() === now.getFullYear();
      if (sameYear) {
        return new Intl.DateTimeFormat('fr-FR', {
          day: 'numeric',
          month: 'short',
          hour: '2-digit',
          minute: '2-digit'
        }).format(date);
      } else {
        return new Intl.DateTimeFormat('fr-FR', {
          day: 'numeric',
          month: 'short',
          year: '2-digit',
          hour: '2-digit',
          minute: '2-digit'
        }).format(date);
      }
    };

    // Format recurrence
    const formatRecurrence = (message) => {
      if (!message.recurrence || message.recurrence === 'none') {
        return 'Une seule fois';
      }

      const config = message.recurrenceConfig || {};
      let result = '';

      switch (message.recurrence) {
        case 'daily':
          result = 'Tous les jours';
          break;
        case 'weekly':
          result = 'Hebdo';
          if (config.daysOfWeek && config.daysOfWeek.length > 0) {
            const days = ['dim', 'lun', 'mar', 'mer', 'jeu', 'ven', 'sam'];
            const selectedDays = config.daysOfWeek.map(day => days[day]).join(', ');
            result += ` (${selectedDays})`;
          }
          break;
        case 'monthly':
          result = 'Mensuel';
          if (config.dayOfMonth) {
            result += ` (le ${config.dayOfMonth})`;
          }
          break;
        default:
          result = message.recurrence;
      }

      // Add time if available
      if (config.hour !== undefined && config.minute !== undefined) {
        const hour = String(config.hour).padStart(2, '0');
        const minute = String(config.minute).padStart(2, '0');
        result += ` à ${hour}:${minute}`;
      }

      // Only mention the timezone when it differs from this device's
      if (config.timezone && config.timezone !== localTimezone) {
        result += ` (${config.timezone})`;
      }

      return result;
    };

    // Get status display info
    const getStatusInfo = (status) => {
      switch (status) {
        case 'pending':
          return { label: 'En attente', badge: 'badge-primary' };
        case 'sent':
          return { label: 'Envoyé', badge: 'badge-success' };
        case 'failed':
          return { label: 'Échec, nouvel essai', badge: 'badge-warning' };
        case 'error':
          return { label: 'Erreur définitive', badge: 'badge-error' };
        default:
          return { label: status, badge: '' };
      }
    };

    // Ask for confirmation before deleting
    const deleteMessage = (messageId) => {
      pendingDeleteId.value = messageId;
      document.body.classList.add('modal-open');
    };

    const cancelDelete = () => {
      pendingDeleteId.value = null;
      document.body.classList.remove('modal-open');
    };

    const confirmDelete = async () => {
      if (!pendingDeleteId.value) return;
      isDeleting.value = true;
      try {
        await axios.delete(`/api/messages/${pendingDeleteId.value}`);
        cancelDelete();
        await fetchMessages(); // Refresh the list
      } catch (error) {
        console.error('Error deleting message:', error);
        cancelDelete();
        errorMessage.value = 'Impossible de supprimer le message.';
      } finally {
        isDeleting.value = false;
      }
    };

    // Filtering is client-side: just go back to the first page
    watch(() => filter.value.recurrence, (newVal, oldVal) => {
      if (newVal !== oldVal) {
        currentPage.value = 1;
      }
    });

    // Edit modal state
    const editingMessage = ref(null);
    const openEdit = (msg) => {
      editingMessage.value = msg;
      document.body.classList.add('modal-open');
    };
    const closeEdit = () => {
      editingMessage.value = null;
      document.body.classList.remove('modal-open');
    };
    const onEditSaved = async () => {
      closeEdit();
      await fetchMessages();
    };
    const editFromModal = () => {
      const msg = modalSource.value;
      closeModal();
      if (msg) openEdit(msg);
    };

    return {
      messages,
      pendingMessages,
      filteredPendingMessages,
      paginatedScheduledMessages,
      isLoading,
      errorMessage,
      filter,
      recurrenceFilters,
      currentPage,
      totalPages,
      formatCompactDate,
      formatRecurrence,
      getStatusInfo,
      toggleMessageExpand,
      deleteMessage,
      cancelDelete,
      confirmDelete,
      pendingDeleteId,
      isDeleting,
      fetchMessages,
      changePage,
      modalMessage,
      modalDate,
      modalSource,
      closeModal,
      editFromModal,
      editingMessage,
      openEdit,
      closeEdit,
      onEditSaved
    };
  }
};
</script>

<style scoped>
.page-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-2);
  margin-bottom: var(--space-3);
}

.page-header .page-title {
  margin-bottom: 0;
}

/* Filter chips: one horizontally scrollable row on phones */
.filter-chips {
  flex-wrap: nowrap;
  overflow-x: auto;
  margin: 0 calc(-1 * var(--page-gutter)) var(--space-4);
  padding: 0 var(--page-gutter) var(--space-1);
  scrollbar-width: none;
}

.filter-chips::-webkit-scrollbar {
  display: none;
}

.filter-chips .chip {
  flex-shrink: 0;
}

.alert {
  margin-bottom: var(--space-4);
}

.list-item {
  gap: var(--space-1);
  padding: var(--space-2) var(--space-2) var(--space-1) var(--space-3);
}

/* Whole text area is tappable and opens the full message */
.message-body {
  display: block;
  width: 100%;
  min-height: var(--tap-size);
  padding: var(--space-1) var(--space-1) 0 0;
  text-align: left;
  background: none;
  border: none;
  color: inherit;
  font: inherit;
  cursor: pointer;
}

.message-text {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  overflow: hidden;
  font-size: 1rem;
  line-height: 1.45;
  color: var(--free-text-color);
  overflow-wrap: anywhere;
}

.message-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-2);
}

.message-info {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--space-1) var(--space-2);
  min-width: 0;
}

.when {
  display: inline-flex;
  align-items: center;
  gap: var(--space-1);
}

.when svg {
  flex-shrink: 0;
}

.item-actions {
  flex-shrink: 0;
  gap: 0;
}

.pagination {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  margin-top: var(--space-4);
}

.pagination-info {
  min-width: 7ch;
  text-align: center;
  font-size: 0.875rem;
  color: var(--free-text-color-secondary);
}

.modal-message {
  margin-bottom: var(--space-3);
  font-size: 1rem;
  line-height: 1.5;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}
</style>

<style>
/* Prevent background scroll while a sheet is open (must be unscoped to reach body) */
body.modal-open {
  overflow: hidden;
}
</style>
