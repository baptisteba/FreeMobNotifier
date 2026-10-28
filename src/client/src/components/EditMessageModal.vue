<template>
  <div v-if="message" class="modal-overlay" @click.self="onCancel">
    <form
      class="modal-container"
      role="dialog"
      aria-modal="true"
      aria-labelledby="edit-modal-title"
      @submit.prevent="onSave"
      @keydown.esc="onCancel"
    >
      <div class="modal-header">
        <h3 id="edit-modal-title">Modifier le message</h3>
        <button type="button" class="icon-btn" @click="onCancel" aria-label="Fermer">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <line x1="18" y1="6" x2="6" y2="18"></line>
            <line x1="6" y1="6" x2="18" y2="18"></line>
          </svg>
        </button>
      </div>

      <div class="modal-content">
        <div class="form-group">
          <label for="edit-content">Message</label>
          <textarea
            id="edit-content"
            v-model="form.content"
            rows="4"
            maxlength="320"
            autocapitalize="sentences"
            class="form-control"
            :class="{'is-invalid': overLimit}"
            :aria-invalid="overLimit"
            aria-describedby="edit-content-hint"
          ></textarea>
          <div id="edit-content-hint" class="form-hint char-line">
            <span v-if="overLimit" class="form-error">Trop long après conversion ASCII.</span>
            <span v-else-if="sanitizedDiffers" class="sanitize-note">Accents retirés à l'envoi</span>
            <span class="char-counter" :class="{'over-limit': overLimit}">{{ sanitized.length }}/160</span>
          </div>
        </div>

        <div v-if="form.recurrence === 'none'" class="form-group">
          <label for="edit-sendat">Date et heure d'envoi</label>
          <input
            id="edit-sendat"
            v-model="form.sendAt"
            type="datetime-local"
            class="form-control"
            :min="minDateTime"
          />
        </div>

        <template v-else>
          <div class="form-group">
            <label for="edit-time">Heure d'envoi</label>
            <input
              id="edit-time"
              v-model="timeValue"
              type="time"
              class="form-control"
              required
            />
            <p v-if="showTimezone" class="form-hint">Fuseau horaire : {{ form.timezone }}</p>
          </div>

          <div v-if="form.recurrence === 'weekly'" class="form-group">
            <span class="form-label" id="edit-days-label">Jours</span>
            <div class="chip-group" role="group" aria-labelledby="edit-days-label">
              <button
                v-for="(short, idx) in weekdayShort"
                :key="idx"
                type="button"
                class="chip day-chip"
                :aria-pressed="form.daysOfWeek.includes(idx)"
                :aria-label="weekdayFull[idx]"
                :title="weekdayFull[idx]"
                @click="toggleDay(idx)"
              >
                {{ short }}
              </button>
            </div>
          </div>

          <div v-if="form.recurrence === 'monthly'" class="form-group">
            <label for="edit-day-of-month">Jour du mois</label>
            <input
              id="edit-day-of-month"
              v-model.number="form.dayOfMonth"
              type="number"
              inputmode="numeric"
              pattern="[0-9]*"
              min="1"
              max="31"
              class="form-control"
            />
          </div>
        </template>

        <p v-if="error" class="alert alert-error" role="alert">{{ error }}</p>
      </div>

      <div class="modal-actions">
        <button type="button" class="btn-secondary" @click="onCancel" :disabled="saving">Annuler</button>
        <button type="submit" class="btn-primary" :disabled="saving || !isValid">
          {{ saving ? 'Enregistrement…' : 'Enregistrer' }}
        </button>
      </div>
    </form>
  </div>
</template>

<script>
import { ref, computed, watch } from 'vue';
import axios from 'axios';
import { sanitizeMessage, MAX_SMS_LENGTH } from '../utils/sanitize.js';

const weekdayShort = ['D', 'L', 'M', 'M', 'J', 'V', 'S'];
const weekdayFull = ['Dimanche', 'Lundi', 'Mardi', 'Mercredi', 'Jeudi', 'Vendredi', 'Samedi'];

const toLocalInputValue = (date) => {
  const d = new Date(date);
  const pad = (n) => String(n).padStart(2, '0');
  return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}T${pad(d.getHours())}:${pad(d.getMinutes())}`;
};

export default {
  name: 'EditMessageModal',
  props: {
    message: { type: Object, default: null }
  },
  emits: ['close', 'saved'],
  setup(props, { emit }) {
    const form = ref({
      content: '',
      recurrence: 'none',
      sendAt: '',
      hour: 9,
      minute: 0,
      daysOfWeek: [],
      dayOfMonth: 1,
      timezone: Intl.DateTimeFormat().resolvedOptions().timeZone
    });
    const saving = ref(false);
    const error = ref('');

    const minDateTime = toLocalInputValue(new Date());

    const resetFrom = (msg) => {
      if (!msg) return;
      const cfg = msg.recurrenceConfig || {};
      form.value = {
        content: msg.content || '',
        recurrence: msg.recurrence || 'none',
        sendAt: msg.sendAt ? toLocalInputValue(msg.sendAt) : '',
        hour: cfg.hour ?? 9,
        minute: cfg.minute ?? 0,
        daysOfWeek: Array.isArray(cfg.daysOfWeek) ? [...cfg.daysOfWeek] : [],
        dayOfMonth: cfg.dayOfMonth ?? new Date().getDate(),
        timezone: cfg.timezone || Intl.DateTimeFormat().resolvedOptions().timeZone
      };
      error.value = '';
    };

    watch(() => props.message, resetFrom, { immediate: true });

    const toggleDay = (idx) => {
      const set = new Set(form.value.daysOfWeek);
      if (set.has(idx)) set.delete(idx); else set.add(idx);
      form.value.daysOfWeek = [...set].sort();
    };

    // Single native time picker mapped onto hour/minute
    const timeValue = computed({
      get: () => `${String(form.value.hour ?? 0).padStart(2, '0')}:${String(form.value.minute ?? 0).padStart(2, '0')}`,
      set: (val) => {
        if (!val) return;
        const [h, m] = val.split(':').map(Number);
        form.value.hour = h;
        form.value.minute = m;
      }
    });

    const showTimezone = computed(() =>
      form.value.timezone !== Intl.DateTimeFormat().resolvedOptions().timeZone
    );

    const sanitized = computed(() => sanitizeMessage(form.value.content));
    const sanitizedDiffers = computed(() =>
      form.value.content.trim() !== '' && sanitized.value !== form.value.content
    );
    const overLimit = computed(() => sanitized.value.length > MAX_SMS_LENGTH);

    const isValid = computed(() => {
      if (!form.value.content.trim()) return false;
      if (overLimit.value) return false;
      if (form.value.recurrence === 'none') {
        if (!form.value.sendAt) return false;
        if (new Date(form.value.sendAt) <= new Date()) return false;
        return true;
      }
      if (form.value.recurrence === 'weekly' && form.value.daysOfWeek.length === 0) return false;
      if (form.value.recurrence === 'monthly' && (form.value.dayOfMonth < 1 || form.value.dayOfMonth > 31)) return false;
      return true;
    });

    const onCancel = () => emit('close');

    const onSave = async () => {
      error.value = '';
      if (!isValid.value) {
        error.value = 'Formulaire incomplet';
        return;
      }
      saving.value = true;
      try {
        const payload = {
          content: form.value.content.trim(),
          recurrence: form.value.recurrence
        };
        if (form.value.recurrence === 'none') {
          payload.sendAt = new Date(form.value.sendAt).toISOString();
          payload.recurrenceConfig = {};
        } else {
          const cfg = {
            hour: form.value.hour,
            minute: form.value.minute,
            timezone: form.value.timezone
          };
          if (form.value.recurrence === 'weekly') cfg.daysOfWeek = form.value.daysOfWeek;
          if (form.value.recurrence === 'monthly') cfg.dayOfMonth = form.value.dayOfMonth;
          payload.recurrenceConfig = cfg;
          payload.sendAt = null;
        }

        await axios.put(`/api/messages/${props.message._id}`, payload);
        emit('saved');
      } catch (err) {
        error.value = err.response?.data?.error || 'Erreur lors de la modification';
      } finally {
        saving.value = false;
      }
    };

    return {
      form,
      saving,
      error,
      isValid,
      sanitized,
      sanitizedDiffers,
      overLimit,
      minDateTime,
      timeValue,
      showTimezone,
      weekdayShort,
      weekdayFull,
      toggleDay,
      onCancel,
      onSave
    };
  }
};
</script>

<style scoped>
.char-line {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: var(--space-2);
}

.char-counter {
  margin-left: auto;
  font-variant-numeric: tabular-nums;
}

.char-counter.over-limit {
  color: var(--free-error-color);
  font-weight: 600;
}

.char-line .form-error {
  margin: 0;
}

.day-chip {
  padding: 0;
  width: var(--tap-size);
}

.alert {
  margin-top: var(--space-2);
}
</style>
