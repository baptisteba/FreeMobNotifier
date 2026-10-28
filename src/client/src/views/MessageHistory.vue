<template>
  <div class="page history-container">
    <h1 class="page-title">
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="page-icon" aria-hidden="true">
        <polyline points="22 12 18 12 15 21 9 3 6 12 2 12"></polyline>
      </svg>
      Historique
      <span v-if="!isLoading && !loadError" class="badge badge-primary" :aria-label="`${filteredSentMessages.length} messages envoyés`">{{ filteredSentMessages.length }}</span>
    </h1>

    <div class="card">
      <div class="row filter-row" role="search">
        <label for="search-filter" class="sr-only">Rechercher un message</label>
        <input
          id="search-filter"
          v-model="filter.search"
          @input="filterSentMessages"
          class="form-control"
          placeholder="Rechercher un message"
          type="search"
          enterkeyhint="search"
          autocomplete="off"
        />
        <button type="button" @click="fetchMessages" class="icon-btn" aria-label="Rafraîchir" :disabled="isLoading">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <polyline points="23 4 23 10 17 10"></polyline>
            <polyline points="1 20 1 14 7 14"></polyline>
            <path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"></path>
          </svg>
        </button>
      </div>

      <div v-if="isLoading" class="loading" role="status">
        <svg class="spinner" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <line x1="12" y1="2" x2="12" y2="6"></line>
          <line x1="12" y1="18" x2="12" y2="22"></line>
          <line x1="4.93" y1="4.93" x2="7.76" y2="7.76"></line>
          <line x1="16.24" y1="16.24" x2="19.07" y2="19.07"></line>
          <line x1="2" y1="12" x2="6" y2="12"></line>
          <line x1="18" y1="12" x2="22" y2="12"></line>
          <line x1="4.93" y1="19.07" x2="7.76" y2="16.24"></line>
          <line x1="16.24" y1="7.76" x2="19.07" y2="4.93"></line>
        </svg>
        Chargement...
      </div>

      <div v-else-if="loadError" class="alert alert-error" role="alert">
        <span>Impossible de charger l'historique.</span>
        <button type="button" class="btn-secondary" @click="fetchMessages">Réessayer</button>
      </div>

      <div v-else-if="filteredSentMessages.length === 0" class="empty-state">
        <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M22 2L11 13"></path>
          <path d="M22 2L15 22L11 13L2 9L22 2Z"></path>
        </svg>
        <template v-if="filter.search">
          <p>Aucun message ne contient « {{ filter.search }} ».</p>
          <button type="button" class="btn-secondary" @click="clearSearch">Effacer la recherche</button>
        </template>
        <template v-else>
          <p>Aucun message envoyé pour le moment.</p>
          <router-link to="/" class="btn-primary">Écrire un message</router-link>
        </template>
      </div>

      <template v-else>
        <ul class="list">
          <li v-for="message in paginatedSentMessages" :key="message._id">
            <button type="button" class="list-item history-item" @click="toggleMessageExpand(message)" aria-haspopup="dialog">
              <span class="history-item-header">
                <span class="badge badge-success">
                  <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <polyline points="20 6 9 17 4 12"></polyline>
                  </svg>
                  Envoyé
                </span>
                <span class="item-meta">{{ formatDate(message.lastSent || message.sendAt) }}</span>
              </span>
              <span class="message-text">{{ message.content }}</span>
            </button>
          </li>
        </ul>

        <nav v-if="totalPages > 1" class="pagination-controls" aria-label="Pagination">
          <button
            type="button"
            @click="changePage(1)"
            class="icon-btn desktop-only"
            :disabled="currentPage === 1"
            aria-label="Première page"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <polyline points="11 17 6 12 11 7"></polyline>
              <polyline points="18 17 13 12 18 7"></polyline>
            </svg>
          </button>
          <button
            type="button"
            @click="changePage(currentPage - 1)"
            class="icon-btn"
            :disabled="currentPage === 1"
            aria-label="Page précédente"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <polyline points="15 18 9 12 15 6"></polyline>
            </svg>
          </button>
          <span class="pagination-info" aria-live="polite">Page {{ currentPage }} / {{ totalPages }}</span>
          <button
            type="button"
            @click="changePage(currentPage + 1)"
            class="icon-btn"
            :disabled="currentPage === totalPages"
            aria-label="Page suivante"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <polyline points="9 18 15 12 9 6"></polyline>
            </svg>
          </button>
          <button
            type="button"
            @click="changePage(totalPages)"
            class="icon-btn desktop-only"
            :disabled="currentPage === totalPages"
            aria-label="Dernière page"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <polyline points="13 17 18 12 13 7"></polyline>
              <polyline points="6 17 11 12 6 7"></polyline>
            </svg>
          </button>
        </nav>
      </template>
    </div>

    <!-- Full message: bottom sheet on mobile, dialog on desktop -->
    <div v-if="modalMessage" class="modal-overlay" @click.self="closeModal">
      <div class="modal-container" role="dialog" aria-modal="true" aria-labelledby="history-modal-title">
        <div class="modal-header">
          <h3 id="history-modal-title">Message envoyé</h3>
          <button type="button" class="icon-btn" @click="closeModal" aria-label="Fermer">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <line x1="18" y1="6" x2="6" y2="18"></line>
              <line x1="6" y1="6" x2="18" y2="18"></line>
            </svg>
          </button>
        </div>
        <div class="modal-content">
          <p class="item-meta modal-date">{{ modalDate }}</p>
          <p class="modal-message">{{ modalMessage }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted, computed } from 'vue';
import axios from 'axios';

export default {
  setup() {
    const messages = ref([]);
    const isLoading = ref(true);
    const loadError = ref(false);
    const filter = ref({
      search: ''
    });
    
    // Pagination
    const currentPage = ref(1);
    const itemsPerPage = ref(7); // Number of items to show per page
    
    // Computed properties for sent messages only
    const sentMessages = computed(() => {
      return messages.value.filter(msg => msg.status === 'sent');
    });
    
    const filteredSentMessages = computed(() => {
      if (filter.value.search) {
        return sentMessages.value.filter(msg => msg.content.toLowerCase().includes(filter.value.search.toLowerCase()));
      }
      return sentMessages.value;
    });
    
    // Pagination computed properties
    const totalPages = computed(() => {
      return Math.ceil(filteredSentMessages.value.length / itemsPerPage.value);
    });
    
    const paginatedSentMessages = computed(() => {
      const start = (currentPage.value - 1) * itemsPerPage.value;
      const end = start + itemsPerPage.value;
      return filteredSentMessages.value.slice(start, end);
    });
    
    // Change page
    const changePage = (page) => {
      currentPage.value = page;
    };
    
    // Open the full message in a sheet
    const toggleMessageExpand = (message) => {
      modalMessage.value = message.content;
      modalDate.value = formatDate(message.lastSent || message.sendAt);
      // Add animation class to body to prevent scrolling when modal is open
      document.body.classList.add('modal-open');
    };
    
    // Close modal
    const closeModal = () => {
      modalMessage.value = null;
      modalDate.value = null;
      document.body.classList.remove('modal-open');
    };
    
    // Handle keyboard events for modal (ESC to close)
    const handleKeyDown = (e) => {
      if (e.key === 'Escape' && modalMessage.value) {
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
        loadError.value = false;
        messages.value = [];
        const response = await axios.get('/api/messages');
        messages.value = response.data;
        currentPage.value = 1; // Reset to first page when fetching new data
      } catch (error) {
        console.error('Error fetching messages:', error);
        loadError.value = true;
      } finally {
        isLoading.value = false;
      }
    };
    
    // Format date
    const formatDate = (dateString) => {
      if (!dateString) return 'N/A';
      
      const date = new Date(dateString);
      const now = new Date();
      const yesterday = new Date(now);
      yesterday.setDate(yesterday.getDate() - 1);
      
      // Check if date is today or yesterday
      if (date.toDateString() === now.toDateString()) {
        return `Aujourd'hui, ${new Intl.DateTimeFormat('fr-FR', {
          hour: '2-digit',
          minute: '2-digit'
        }).format(date)}`;
      } else if (date.toDateString() === yesterday.toDateString()) {
        return `Hier, ${new Intl.DateTimeFormat('fr-FR', {
          hour: '2-digit',
          minute: '2-digit'
        }).format(date)}`;
      }
      
      // For other dates
      return new Intl.DateTimeFormat('fr-FR', {
        day: '2-digit',
        month: '2-digit',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      }).format(date);
    };


    
    // Filter sent messages
    const filterSentMessages = () => {
      // Debounce to avoid excessive filtering on rapid typing
      clearTimeout(filterTimeout.value);
      filterTimeout.value = setTimeout(() => {
        currentPage.value = 1; // Reset to first page when filtering
      }, 300);
    };
    
    const clearSearch = () => {
      filter.value.search = '';
      currentPage.value = 1;
    };
    
    // Timeout reference for debouncing
    const filterTimeout = ref(null);
    
    // Modal state
    const modalMessage = ref(null);
    const modalDate = ref(null);
    
    return {
      messages,
      sentMessages,
      filteredSentMessages,
      paginatedSentMessages,
      isLoading,
      loadError,
      filter,
      currentPage,
      totalPages,
      formatDate,
      toggleMessageExpand,
      fetchMessages,
      filterSentMessages,
      clearSearch,
      changePage,
      modalMessage,
      modalDate,
      closeModal
    };
  }
};
</script>

<style scoped>
.filter-row {
  margin-bottom: var(--space-4);
}

.filter-row .form-control {
  flex: 1;
  min-width: 0;
}

.alert {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-2);
}

/* Whole row is one tap target that opens the full message */
.history-item {
  width: 100%;
  text-align: left;
  font: inherit;
  color: var(--free-text-color);
  cursor: pointer;
  transition: border-color 0.15s ease, background-color 0.15s ease;
}

.history-item:hover {
  border-color: var(--free-primary-color);
}

.history-item:active {
  background-color: var(--free-primary-soft);
}

.history-item-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-2);
}

.message-text {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  line-height: 1.4;
  overflow-wrap: anywhere;
  white-space: pre-line;
}

.pagination-controls {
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

.modal-date {
  margin-bottom: var(--space-3);
}

.modal-message {
  white-space: pre-wrap;
  overflow-wrap: anywhere;
  line-height: 1.5;
}
</style>
