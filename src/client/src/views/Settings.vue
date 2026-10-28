<template>
  <div class="page settings-container">
    <h1 class="page-title">
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="page-icon" aria-hidden="true">
        <circle cx="12" cy="12" r="3"></circle>
        <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"></path>
      </svg>
      Paramètres
    </h1>

    <div v-if="errorMessage" class="alert alert-error page-alert" role="alert">
      {{ errorMessage }}
    </div>

    <!-- Free Mobile API credentials -->
    <section class="card" aria-labelledby="api-title">
      <h2 id="api-title" class="card-title">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="card-icon" aria-hidden="true">
          <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path>
        </svg>
        Free Mobile API
      </h2>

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
        <span>Chargement…</span>
      </div>

      <form v-else @submit.prevent="saveSettings" novalidate>
        <p class="card-text">
          À trouver dans votre espace abonné Free Mobile : « Mes Options » › « Notification par SMS ».
        </p>

        <div class="form-group">
          <label for="userId">Identifiant</label>
          <input
            type="text"
            id="userId"
            v-model="settings.userId"
            class="form-control"
            :class="{'is-invalid': errors.userId}"
            :aria-invalid="errors.userId ? 'true' : 'false'"
            :aria-describedby="errors.userId ? 'userId-error' : undefined"
            placeholder="Ex. 12345678"
            autocomplete="username"
            inputmode="numeric"
            autocapitalize="off"
            spellcheck="false"
            enterkeyhint="next"
          />
          <div v-if="errors.userId" id="userId-error" class="error-message">{{ errors.userId }}</div>
        </div>

        <div class="form-group">
          <label for="apiKey">Clé d'API</label>
          <div class="api-key-input">
            <input
              :type="showApiKey ? 'text' : 'password'"
              id="apiKey"
              v-model="settings.apiKey"
              class="form-control"
              :class="{'is-invalid': errors.apiKey}"
              :aria-invalid="errors.apiKey ? 'true' : 'false'"
              :aria-describedby="errors.apiKey ? 'apiKey-error' : undefined"
              placeholder="Votre clé d'API"
              autocomplete="off"
              autocapitalize="off"
              autocorrect="off"
              spellcheck="false"
              enterkeyhint="done"
            />
            <button
              type="button"
              class="icon-btn toggle-visibility-btn"
              @click="showApiKey = !showApiKey"
              :aria-label="showApiKey ? 'Masquer la clé' : 'Afficher la clé'"
              :aria-pressed="showApiKey ? 'true' : 'false'"
            >
              <svg v-if="showApiKey" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"></path>
                <line x1="1" y1="1" x2="23" y2="23"></line>
              </svg>
              <svg v-else xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path>
                <circle cx="12" cy="12" r="3"></circle>
              </svg>
            </button>
          </div>
          <div v-if="errors.apiKey" id="apiKey-error" class="error-message">{{ errors.apiKey }}</div>
        </div>

        <p v-if="lastUpdated" class="form-hint">
          Mis à jour le {{ formatDate(lastUpdated) }}
        </p>

        <div class="sticky-actions">
          <button
            type="button"
            class="btn-secondary"
            @click="testSettings"
            :disabled="isTesting || !isConfigured"
          >
            {{ isTesting ? 'Envoi…' : 'Tester' }}
          </button>
          <button
            type="submit"
            class="btn-primary"
            :disabled="isSaving"
          >
            {{ isSaving ? 'Enregistrement…' : 'Enregistrer' }}
          </button>
        </div>
      </form>
    </section>

    <!-- Appearance -->
    <section class="card" aria-labelledby="theme-title">
      <h2 id="theme-title" class="card-title">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="card-icon" aria-hidden="true">
          <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"></path>
        </svg>
        Apparence
      </h2>

      <div class="segmented" role="group" aria-labelledby="theme-title">
        <button
          type="button"
          @click="setTheme('light')"
          :aria-pressed="!isDarkMode ? 'true' : 'false'"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <circle cx="12" cy="12" r="5"></circle>
            <path d="M12 1v2M12 21v2M4.22 4.22l1.42 1.42M18.36 18.36l1.42 1.42M1 12h2M21 12h2M4.22 19.78l1.42-1.42M18.36 5.64l1.42-1.42"></path>
          </svg>
          Clair
        </button>
        <button
          type="button"
          @click="setTheme('dark')"
          :aria-pressed="isDarkMode ? 'true' : 'false'"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"></path>
          </svg>
          Sombre
        </button>
      </div>
    </section>

    <!-- Install as app (hidden when the browser cannot install or it is already installed) -->
    <section v-show="canInstallApp" class="card" aria-labelledby="app-title">
      <h2 id="app-title" class="card-title">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="card-icon" aria-hidden="true">
          <rect x="5" y="2" width="14" height="20" rx="2" ry="2"></rect>
          <line x1="12" y1="18" x2="12.01" y2="18"></line>
        </svg>
        Application
      </h2>
      <p class="card-text">
        Ajoutez FreeMobNotifier à votre écran d'accueil pour l'ouvrir en un geste, en plein écran.
      </p>
      <InstallPWA block @availability="canInstallApp = $event" />
    </section>

    <!-- Data management -->
    <section class="card" aria-labelledby="data-title">
      <h2 id="data-title" class="card-title">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="card-icon" aria-hidden="true">
          <ellipse cx="12" cy="5" rx="9" ry="3"></ellipse>
          <path d="M21 12c0 1.66-4 3-9 3s-9-1.34-9-3"></path>
          <path d="M3 5v14c0 1.66 4 3 9 3s9-1.34 9-3V5"></path>
        </svg>
        Données
      </h2>
      <p class="card-text">
        Supprimez l'historique ou les messages programmés.
      </p>
      <button
        type="button"
        class="btn-danger btn-block"
        @click="openClearModal"
        :disabled="isClearingHistory"
      >
        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="btn-icon" aria-hidden="true">
          <path d="M3 6h18"></path>
          <path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"></path>
          <path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"></path>
        </svg>
        {{ isClearingHistory ? 'Suppression…' : 'Effacer des messages' }}
      </button>
    </section>

    <!-- Clear history confirmation (bottom sheet on mobile) -->
    <div
      v-if="showClearHistoryModal"
      class="modal-overlay"
      @click.self="showClearHistoryModal = false"
      @keydown.esc="showClearHistoryModal = false"
    >
      <div class="modal-container" role="dialog" aria-modal="true" aria-labelledby="clear-title">
        <div class="modal-header">
          <h2 id="clear-title">Effacer des messages</h2>
          <button
            type="button"
            class="icon-btn"
            aria-label="Fermer"
            @click="showClearHistoryModal = false"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <line x1="18" y1="6" x2="6" y2="18"></line>
              <line x1="6" y1="6" x2="18" y2="18"></line>
            </svg>
          </button>
        </div>

        <div class="modal-content">
          <fieldset class="clear-options">
            <legend class="form-label">Que souhaitez-vous supprimer ?</legend>

            <label v-for="option in clearOptions" :key="option.value" class="option">
              <input
                type="radio"
                name="clearType"
                :value="option.value"
                v-model="clearType"
              />
              <span class="option-info">
                <span class="option-title">{{ option.title }}</span>
                <span class="option-description">{{ option.description }}</span>
              </span>
            </label>
          </fieldset>

          <p class="alert alert-warning">
            Action irréversible.
          </p>
        </div>

        <div class="modal-actions">
          <button
            type="button"
            class="btn-secondary"
            @click="showClearHistoryModal = false"
          >
            Annuler
          </button>
          <button
            type="button"
            class="btn-danger"
            @click="clearHistory"
            :disabled="isClearingHistory || !clearType"
          >
            {{ isClearingHistory ? 'Suppression…' : 'Supprimer' }}
          </button>
        </div>
      </div>
    </div>

    <div v-if="successMessage" class="toast toast-success" role="status">
      {{ successMessage }}
    </div>
  </div>
</template>

<script>
import { ref, reactive, onMounted, computed } from 'vue';
import axios from 'axios';
import { useTheme } from '../composables/useTheme.js';
import InstallPWA from '../components/InstallPWA.vue';

const CLEAR_OPTIONS = [
  { value: 'sent', title: 'Historique', description: 'Messages déjà envoyés (réussis et échoués)' },
  { value: 'scheduled', title: 'Messages programmés', description: 'Messages en attente d\'envoi' },
  { value: 'all', title: 'Tout', description: 'Messages envoyés et programmés' }
];

export default {
  components: {
    InstallPWA
  },
  setup() {
    const { isDarkMode, setTheme } = useTheme();

    const settings = reactive({
      userId: '',
      apiKey: ''
    });

    const errors = reactive({
      userId: '',
      apiKey: ''
    });

    const isLoading = ref(true);
    const isSaving = ref(false);
    const isTesting = ref(false);
    const showApiKey = ref(false);
    const isApiKeyPlaceholder = ref(false);
    const lastUpdated = ref(null);
    const successMessage = ref('');
    const errorMessage = ref('');
    const showClearHistoryModal = ref(false);
    const isClearingHistory = ref(false);
    const clearType = ref('');
    const canInstallApp = ref(false);

    // Check if API is configured
    const isConfigured = computed(() => {
      return settings.userId && settings.apiKey;
    });

    // Format date
    const formatDate = (dateString) => {
      if (!dateString) return '';

      const date = new Date(dateString);
      return new Intl.DateTimeFormat('fr-FR', {
        day: '2-digit',
        month: '2-digit',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      }).format(date);
    };

    // Load settings
    const loadSettings = async () => {
      try {
        isLoading.value = true;
        const response = await axios.get('/api/settings');

        settings.userId = response.data.userId || '';
        // API key is not returned for security reasons
        // If API key exists, set a placeholder value
        if (response.data.hasApiKey) {
          settings.apiKey = '••••••••••••••••••••••';
          isApiKeyPlaceholder.value = true;
        } else {
          settings.apiKey = '';
          isApiKeyPlaceholder.value = false;
        }
        lastUpdated.value = response.data.updatedAt;
      } catch (error) {
        console.error('Error loading settings:', error);
        errorMessage.value = 'Impossible de charger les paramètres';
      } finally {
        isLoading.value = false;
      }
    };

    // Save settings
    const saveSettings = async () => {
      // Reset messages and errors
      successMessage.value = '';
      errorMessage.value = '';
      errors.userId = '';
      errors.apiKey = '';

      // Validate
      let isValid = true;

      if (!settings.userId) {
        errors.userId = 'L\'identifiant est requis';
        isValid = false;
      }

      if (!settings.apiKey) {
        errors.apiKey = 'La clé d\'API est requise';
        isValid = false;
      }

      if (!isValid) return;

      // Save
      try {
        isSaving.value = true;

        // Only send API key if it's not a placeholder (i.e., user has entered a new one)
        const dataToSend = {
          userId: settings.userId
        };

        // If the API key is not a placeholder or empty, include it in the request
        if (!isApiKeyPlaceholder.value) {
          dataToSend.apiKey = settings.apiKey;
        }

        const response = await axios.put('/api/settings', dataToSend);

        // Update UI with placeholder for API key if it was saved
        if (response.data.hasApiKey) {
          settings.apiKey = '••••••••••••••••••••••';
          isApiKeyPlaceholder.value = true;
        }

        lastUpdated.value = response.data.updatedAt;
        successMessage.value = 'Paramètres enregistrés avec succès !';

        // Clear success message after 3 seconds
        setTimeout(() => {
          successMessage.value = '';
        }, 3000);
      } catch (error) {
        console.error('Error saving settings:', error);
        errorMessage.value = error.response?.data?.error || 'Impossible d\'enregistrer les paramètres';
      } finally {
        isSaving.value = false;
      }
    };

    // Test settings
    const testSettings = async () => {
      // Reset messages
      successMessage.value = '';
      errorMessage.value = '';

      try {
        isTesting.value = true;

        const response = await axios.post('/api/settings/test');

        // Use the message from the backend response
        successMessage.value = response.data.message || 'Test réussi ! Un SMS de notification a été envoyé à votre téléphone.';

        // Clear success message after 8 seconds (longer for notification)
        setTimeout(() => {
          successMessage.value = '';
        }, 8000);
      } catch (error) {
        console.error('Error testing settings:', error);

        // Use error messages from backend
        const errorMsg = error.response?.data?.message || error.response?.data?.error || 'Le test a échoué. Vérifiez vos identifiants.';

        errorMessage.value = errorMsg;
      } finally {
        isTesting.value = false;
      }
    };

    // Handle theme change
    const handleThemeChange = (theme) => {
      setTheme(theme);
    };

    // Open the clear confirmation with no option preselected
    const openClearModal = () => {
      clearType.value = '';
      showClearHistoryModal.value = true;
    };

    // Clear message history
    const clearHistory = async () => {
      if (!clearType.value) return;
      try {
        isClearingHistory.value = true;

        const response = await axios.delete('/api/messages', {
          params: { type: clearType.value }
        });

        showClearHistoryModal.value = false;
        successMessage.value = `${response.data.message} ! ${response.data.deletedCount} message(s) supprimé(s).`;

        // Clear success message after 5 seconds
        setTimeout(() => {
          successMessage.value = '';
        }, 5000);
      } catch (error) {
        console.error('Error clearing history:', error);

        showClearHistoryModal.value = false;
        errorMessage.value = error.response?.data?.error || 'Impossible de vider l\'historique';
      } finally {
        isClearingHistory.value = false;
      }
    };

    // Load settings on mount
    onMounted(loadSettings);

    return {
      isDarkMode,
      setTheme: handleThemeChange,
      settings,
      errors,
      isLoading,
      isSaving,
      isTesting,
      showApiKey,
      isApiKeyPlaceholder,
      lastUpdated,
      successMessage,
      errorMessage,
      isConfigured,
      formatDate,
      saveSettings,
      testSettings,
      showClearHistoryModal,
      isClearingHistory,
      clearType,
      clearOptions: CLEAR_OPTIONS,
      openClearModal,
      clearHistory,
      canInstallApp
    };
  }
};
</script>

<style scoped>
.page-alert {
  margin-bottom: var(--space-4);
}

.card-text {
  margin-bottom: var(--space-4);
  font-size: 0.9375rem;
  line-height: 1.5;
  color: var(--free-text-color-secondary);
}

/* API key field with the show/hide button inside it */
.api-key-input {
  position: relative;
}

.api-key-input .form-control {
  padding-right: calc(var(--tap-size) + var(--space-1));
}

.toggle-visibility-btn {
  position: absolute;
  top: 50%;
  right: 0;
  transform: translateY(-50%);
}

/* Clear confirmation: each option row is fully tappable */
.clear-options {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  margin: 0 0 var(--space-4);
  padding: 0;
  border: none;
}

.clear-options legend {
  margin-bottom: var(--space-2);
  padding: 0;
}

.option {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  min-height: var(--tap-size);
  padding: var(--space-3);
  border: 1px solid var(--free-border-color);
  border-radius: var(--radius-sm);
  cursor: pointer;
  transition: background-color 0.15s ease, border-color 0.15s ease;
}

.option:has(input:checked) {
  border-color: var(--free-primary-color);
  background: var(--free-primary-soft);
}

.option input {
  flex-shrink: 0;
  width: 20px;
  height: 20px;
  margin: 0;
  accent-color: var(--free-primary-color);
}

.option-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.option-title {
  font-weight: 600;
  color: var(--free-text-color);
}

.option-description {
  font-size: 0.8125rem;
  line-height: 1.4;
  color: var(--free-text-color-secondary);
}
</style>
