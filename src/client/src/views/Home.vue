<template>
  <div class="page home-container">
    <h1 class="page-title">
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="page-icon" aria-hidden="true">
        <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path>
      </svg>
      Nouveau SMS
    </h1>

    <!-- Mode: send now / schedule -->
    <div class="segmented mode-tabs" role="tablist" aria-label="Mode d'envoi">
      <button
        id="tab-send"
        type="button"
        role="tab"
        aria-controls="panel-send"
        :aria-selected="activeTab === 'send'"
        @click="activeTab = 'send'"
      >
        Envoyer
      </button>
      <button
        id="tab-schedule"
        type="button"
        role="tab"
        aria-controls="panel-schedule"
        :aria-selected="activeTab === 'schedule'"
        @click="activeTab = 'schedule'"
      >
        Programmer
      </button>
    </div>

    <!-- Send Now -->
    <form
      v-if="activeTab === 'send'"
      id="panel-send"
      class="card"
      role="tabpanel"
      aria-labelledby="tab-send"
      novalidate
      @submit.prevent="sendMessage"
    >
      <div class="form-group">
        <label for="message">Message</label>
        <textarea
          id="message"
          v-model="message"
          class="form-control"
          rows="4"
          placeholder="Votre message…"
          maxlength="320"
          autocapitalize="sentences"
          aria-describedby="message-hint"
          :aria-invalid="!!messageError || messageOverLimit"
          :class="{'is-invalid': messageError || messageOverLimit}"
        ></textarea>
        <div id="message-hint" class="form-hint char-line">
          <span v-if="messageOverLimit" class="error-message">Trop long après retrait des accents</span>
          <span v-else-if="messageSanitizedDiffers">Accents retirés à l'envoi</span>
          <span v-else>1 SMS = 160 caractères</span>
          <span class="char-count" :class="{'over-limit': messageOverLimit}" aria-live="polite">
            {{ messageSanitized.length }}/160
          </span>
        </div>
        <div v-if="messageError" class="error-message" role="alert">{{ messageError }}</div>
        <p v-if="messageSanitizedDiffers && !messageOverLimit" class="sanitize-preview">
          Envoi : <em>{{ messageSanitized }}</em>
        </p>
      </div>

      <div v-if="errorMessage" class="alert alert-error" role="alert">{{ errorMessage }}</div>

      <div class="sticky-actions">
        <button
          type="submit"
          class="btn-primary btn-block"
          :disabled="isSending || !message.trim() || messageOverLimit"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="btn-icon" aria-hidden="true">
            <line x1="22" y1="2" x2="11" y2="13"></line>
            <polygon points="22 2 15 22 11 13 2 9 22 2"></polygon>
          </svg>
          {{ isSending ? 'Envoi…' : 'Envoyer' }}
        </button>
      </div>
    </form>

    <!-- Schedule -->
    <form
      v-if="activeTab === 'schedule'"
      id="panel-schedule"
      class="card"
      role="tabpanel"
      aria-labelledby="tab-schedule"
      novalidate
      @submit.prevent="scheduleMessageFunc"
    >
      <div class="form-group">
        <label for="schedule-message">Message</label>
        <textarea
          id="schedule-message"
          v-model="scheduleMessage"
          class="form-control"
          rows="4"
          placeholder="Votre message…"
          maxlength="320"
          autocapitalize="sentences"
          aria-describedby="schedule-message-hint"
          :aria-invalid="!!scheduleMessageError || scheduleMessageOverLimit"
          :class="{'is-invalid': scheduleMessageError || scheduleMessageOverLimit}"
        ></textarea>
        <div id="schedule-message-hint" class="form-hint char-line">
          <span v-if="scheduleMessageOverLimit" class="error-message">Trop long après retrait des accents</span>
          <span v-else-if="scheduleMessageSanitizedDiffers">Accents retirés à l'envoi</span>
          <span v-else>1 SMS = 160 caractères</span>
          <span class="char-count" :class="{'over-limit': scheduleMessageOverLimit}" aria-live="polite">
            {{ scheduleMessageSanitized.length }}/160
          </span>
        </div>
        <div v-if="scheduleMessageError" class="error-message" role="alert">{{ scheduleMessageError }}</div>
        <p v-if="scheduleMessageSanitizedDiffers && !scheduleMessageOverLimit" class="sanitize-preview">
          Envoi : <em>{{ scheduleMessageSanitized }}</em>
        </p>
      </div>

      <fieldset class="form-group">
        <legend class="form-label">{{ recurrence === 'none' ? 'Quand ?' : 'Premier envoi' }}</legend>
        <FreeDateTimePicker
          v-model="sendAt"
          :dark="isDarkMode"
          :minDate="today"
          datePlaceholder="Choisir une date"
          timePlaceholder="Heure d'envoi"
        />
        <div v-if="dateError" class="error-message" role="alert">{{ dateError }}</div>
      </fieldset>

      <fieldset class="form-group">
        <legend class="form-label">Répéter</legend>
        <div class="chip-group recurrence-chips">
          <button
            v-for="opt in recurrenceOptions"
            :key="opt.value"
            type="button"
            class="chip"
            :aria-pressed="recurrence === opt.value"
            @click="setRecurrence(opt.value)"
          >
            {{ opt.label }}
          </button>
        </div>
      </fieldset>

      <!-- Weekly recurrence options (Monday first, French convention) -->
      <fieldset v-if="recurrence === 'weekly'" class="form-group">
        <legend class="form-label">Jours</legend>
        <div class="days-select">
          <button
            v-for="index in weekOrder"
            :key="index"
            type="button"
            class="chip day-chip"
            :aria-pressed="selectedDaysOfWeek.includes(index)"
            :aria-label="weekDays[index]"
            :title="weekDays[index]"
            @click="toggleWeekDay(index)"
          >
            {{ weekDays[index].substr(0, 2) }}
          </button>
        </div>
      </fieldset>

      <!-- Monthly recurrence options -->
      <div v-if="recurrence === 'monthly'" class="form-group">
        <label for="day-of-month">Jour du mois</label>
        <select id="day-of-month" v-model="dayOfMonth" class="form-control">
          <option v-for="day in 31" :key="day" :value="day">Le {{ day }}</option>
        </select>
      </div>

      <div v-if="errorMessage" class="alert alert-error" role="alert">{{ errorMessage }}</div>

      <div class="sticky-actions">
        <button
          type="submit"
          class="btn-primary btn-block"
          :disabled="isScheduling || scheduleMessageOverLimit || !scheduleMessage.trim()"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="btn-icon" aria-hidden="true">
            <circle cx="12" cy="12" r="10"></circle>
            <polyline points="12 6 12 12 16 14"></polyline>
          </svg>
          {{ isScheduling ? 'Programmation…' : 'Programmer' }}
        </button>
      </div>
    </form>

    <div v-if="successMessage" class="toast toast-success" role="status">
      {{ successMessage }}
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue';
import { useRouter, useRoute } from 'vue-router';
import axios from 'axios';
import FreeDateTimePicker from '../components/FreeDateTimePicker.vue';
import { useTheme } from '../composables/useTheme.js';
import { sanitizeMessage, MAX_SMS_LENGTH } from '../utils/sanitize.js';

export default {
  components: {
    FreeDateTimePicker
  },
  setup() {
    const router = useRouter();
    const route = useRoute();
    const { isDarkMode } = useTheme();
    
    // Tab state
    const activeTab = ref('send');
    
    // Send message variables
    const message = ref('');
    const messageError = ref('');
    const isSending = ref(false);
    
    // Schedule message variables
    const scheduleMessage = ref('');
    const scheduleMessageError = ref('');
    const sendAt = ref(null);
    const recurrence = ref('none');
    const selectedDaysOfWeek = ref([]);
    const dayOfMonth = ref(new Date().getDate());
    const dateError = ref('');
    const isScheduling = ref(false);
    
    // Global state
    const errorMessage = ref('');
    const successMessage = ref('');

    // Preview of what the server will actually send (accents stripped).
    // The SMS limit applies to the sanitized form: sanitization can expand
    // (œ→oe, …→...) or shrink (emoji dropped), so the raw .length is
    // misleading.
    const messageSanitized = computed(() => sanitizeMessage(message.value));
    const messageSanitizedDiffers = computed(() =>
      message.value.trim() !== '' && messageSanitized.value !== message.value
    );
    const messageOverLimit = computed(() => messageSanitized.value.length > MAX_SMS_LENGTH);
    const scheduleMessageSanitized = computed(() => sanitizeMessage(scheduleMessage.value));
    const scheduleMessageSanitizedDiffers = computed(() =>
      scheduleMessage.value.trim() !== '' && scheduleMessageSanitized.value !== scheduleMessage.value
    );
    const scheduleMessageOverLimit = computed(() => scheduleMessageSanitized.value.length > MAX_SMS_LENGTH);
    
    const weekDays = ['Dimanche', 'Lundi', 'Mardi', 'Mercredi', 'Jeudi', 'Vendredi', 'Samedi'];
    // Display order: Monday first (indices into weekDays, values unchanged)
    const weekOrder = [1, 2, 3, 4, 5, 6, 0];
    const recurrenceOptions = [
      { value: 'none', label: 'Une fois' },
      { value: 'daily', label: 'Chaque jour' },
      { value: 'weekly', label: 'Chaque semaine' },
      { value: 'monthly', label: 'Chaque mois' }
    ];
    // Earliest selectable day in the calendar
    const today = new Date();
    today.setHours(0, 0, 0, 0);
    
    // Initialize message from query parameter if present
    onMounted(() => {
      if (route.query.message) {
        message.value = route.query.message;
        scheduleMessage.value = route.query.message;
      }
    });
    
    // Format date for display
    const formatDateTime = (date) => {
      if (!date) return '';
      return new Intl.DateTimeFormat('fr-FR', {
        day: '2-digit',
        month: '2-digit',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      }).format(date);
    };
    
    // Toggle day selection for weekly recurrence
    const toggleWeekDay = (dayIndex) => {
      const index = selectedDaysOfWeek.value.indexOf(dayIndex);
      if (index !== -1) {
        selectedDaysOfWeek.value.splice(index, 1);
      } else {
        selectedDaysOfWeek.value.push(dayIndex);
      }
    };
    
    // Set recurrence type
    const setRecurrence = (type) => {
      recurrence.value = type;
      
      // Initialize default values based on recurrence type
      if (type === 'weekly' && selectedDaysOfWeek.value.length === 0) {
        // Default to current day of week
        selectedDaysOfWeek.value = [new Date().getDay()];
      }
    };
    
    // Send message immediately
    const sendMessage = async () => {
      // Reset errors
      messageError.value = '';
      errorMessage.value = '';
      successMessage.value = '';
      
      // Validate
      if (!message.value.trim()) {
        messageError.value = 'Le message est requis';
        return;
      }
      if (messageOverLimit.value) {
        messageError.value = `Le message fait ${messageSanitized.value.length} caractères après conversion (max 160).`;
        return;
      }

      // Send request
      try {
        isSending.value = true;
        const response = await axios.post('/api/messages/send', {
          content: message.value
        });
        
        successMessage.value = 'Message envoyé avec succès !';
        message.value = '';
        
        // Clear success message after 3 seconds
        setTimeout(() => {
          successMessage.value = '';
        }, 3000);
        
      } catch (error) {
        console.error('Error sending message:', error);
        errorMessage.value = error.response?.data?.error || 'Une erreur est survenue lors de l\'envoi du message';
      } finally {
        isSending.value = false;
      }
    };
    
    // Schedule message
    const scheduleMessageFunc = async () => {
      // Reset errors
      scheduleMessageError.value = '';
      dateError.value = '';
      errorMessage.value = '';
      
      // Validate form
      let isValid = true;
      
      if (!scheduleMessage.value.trim()) {
        scheduleMessageError.value = 'Le message est requis';
        isValid = false;
      } else if (scheduleMessageOverLimit.value) {
        scheduleMessageError.value = `Le message fait ${scheduleMessageSanitized.value.length} caractères après conversion (max 160).`;
        isValid = false;
      }
      
      if (!sendAt.value) {
        dateError.value = 'La date d\'envoi est requise';
        isValid = false;
      } else if (new Date(sendAt.value) < new Date()) {
        dateError.value = 'La date d\'envoi doit être dans le futur';
        isValid = false;
      }
      
      if (recurrence.value === 'weekly' && selectedDaysOfWeek.value.length === 0) {
        errorMessage.value = 'Veuillez sélectionner au moins un jour de la semaine';
        isValid = false;
      }
      
      if (!isValid) return;
      
      // Prepare recurrence config
      const recurrenceConfig = {};
      
      if (recurrence.value === 'weekly') {
        recurrenceConfig.daysOfWeek = selectedDaysOfWeek.value;
      } else if (recurrence.value === 'monthly') {
        recurrenceConfig.dayOfMonth = dayOfMonth.value;
      }
      
      // Add time components
      if (recurrence.value !== 'none') {
        const dateObj = new Date(sendAt.value);
        recurrenceConfig.hour = dateObj.getHours();
        recurrenceConfig.minute = dateObj.getMinutes();
        recurrenceConfig.timezone = Intl.DateTimeFormat().resolvedOptions().timeZone;
      }
      
      // Prepare request data
      const messageData = {
        content: scheduleMessage.value,
        sendAt: sendAt.value,
        recurrence: recurrence.value,
        recurrenceConfig: Object.keys(recurrenceConfig).length > 0 ? recurrenceConfig : undefined
      };
      
      // Send request
      try {
        isScheduling.value = true;
        const response = await axios.post('/api/messages/schedule', messageData);
        
        successMessage.value = 'Message programmé avec succès !';
        
        // Reset form after successful submission
        scheduleMessage.value = '';
        sendAt.value = null;
        recurrence.value = 'none';
        selectedDaysOfWeek.value = [];
        
        // Clear success message after 3 seconds
        setTimeout(() => {
          successMessage.value = '';
        }, 3000);
      } catch (error) {
        console.error('Error scheduling message:', error);
        errorMessage.value = error.response?.data?.error || 'Une erreur est survenue lors de la programmation du message';
      } finally {
        isScheduling.value = false;
      }
    };
    
    return {
      isDarkMode,
      activeTab,
      message,
      messageError,
      isSending,
      scheduleMessage,
      scheduleMessageError,
      sendAt,
      recurrence,
      selectedDaysOfWeek,
      dayOfMonth,
      weekDays,
      weekOrder,
      recurrenceOptions,
      today,
      dateError,
      isScheduling,
      errorMessage,
      successMessage,
      messageSanitized,
      messageSanitizedDiffers,
      messageOverLimit,
      scheduleMessageSanitized,
      scheduleMessageSanitizedDiffers,
      scheduleMessageOverLimit,
      toggleWeekDay,
      setRecurrence,
      sendMessage,
      scheduleMessageFunc
    };
  }
};
</script>

<style scoped>
/* Layout, cards, forms, chips, buttons, toast: shared classes in assets/main.css */

.mode-tabs {
  margin-bottom: var(--space-4);
}

fieldset.form-group {
  border: 0;
  padding: 0;
  min-width: 0;
}

fieldset.form-group > legend {
  padding: 0;
  margin-bottom: var(--space-1);
}

/* Compact hint line under the message: note on the left, counter on the right */
.char-line {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: var(--space-2);
}

.char-line .error-message {
  font-size: inherit;
}

.char-count {
  margin-left: auto;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.char-count.over-limit {
  color: var(--free-error-color);
  font-weight: 600;
}

.sanitize-preview {
  font-size: 0.8125rem;
  color: var(--free-text-color-secondary);
  margin: var(--space-1) 0 0;
  padding: var(--space-2) var(--space-3);
  background: var(--free-background-color);
  border-radius: var(--radius-sm);
  border: 1px dashed var(--free-border-color);
  overflow-wrap: anywhere;
}

/* Recurrence: 2x2 grid on phones, one row on desktop */
.recurrence-chips {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
}

/* Week days: 7 equal columns so they always fit on one line */
.days-select {
  display: grid;
  grid-template-columns: repeat(7, minmax(0, 1fr));
  gap: var(--space-1);
}

.day-chip {
  min-width: 0;
  padding: 0;
}

.alert {
  margin-bottom: var(--space-4);
}

@media (min-width: 768px) {
  .recurrence-chips {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }

  .days-select {
    gap: var(--space-2);
  }
}
</style>
