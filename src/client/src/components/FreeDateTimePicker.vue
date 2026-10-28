<template>
  <div class="free-datetime-picker" :class="{ 'dark-mode': dark }">
    <div class="picker-row">
      <!-- Date: calendar centered on screen on mobile, no keyboard -->
      <div class="picker-group">
        <label class="picker-label" :for="dateId">Date</label>
        <Datepicker
          v-model="dateValue"
          :uid="dateId"
          :dark="dark"
          :locale="locale"
          format="dd/MM/yyyy"
          :placeholder="datePlaceholder"
          :enableTimePicker="false"
          :minDate="minDate"
          :monthChangeOnScroll="monthChangeOnScroll"
          :autoApply="autoApply"
          :clearable="clearable"
          :teleport="teleport"
          :teleportCenter="isNarrow"
          :textInput="!isNarrow"
          :monthNameFormat="monthNameFormat"
          :ui="{ input: 'free-datepicker-input', menu: 'free-datepicker-menu' }"
          class="free-datepicker"
          @update:model-value="handleDateChange"
        >
          <template #input-icon>
            <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="picker-icon" aria-hidden="true">
              <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
              <line x1="16" y1="2" x2="16" y2="6"></line>
              <line x1="8" y1="2" x2="8" y2="6"></line>
              <line x1="3" y1="10" x2="21" y2="10"></line>
            </svg>
          </template>
        </Datepicker>
      </div>

      <!-- Time: native input (wheel on iOS, clock on Android, typing on desktop) -->
      <div class="picker-group">
        <label class="picker-label" :for="timeId">Heure</label>
        <input
          :id="timeId"
          type="time"
          class="form-control time-input"
          step="60"
          :value="timeValue"
          :aria-label="timePlaceholder"
          @change="handleTimeInput"
          @input="handleTimeInput"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount } from 'vue';
import Datepicker from '@vuepic/vue-datepicker';
import '@vuepic/vue-datepicker/dist/main.css';

// Props with default values
const props = defineProps({
  modelValue: {
    type: [Date, String, null],
    default: null
  },
  dark: {
    type: Boolean,
    default: false
  },
  locale: {
    type: String,
    default: 'fr-FR'
  },
  datePlaceholder: {
    type: String,
    default: 'Choisir une date'
  },
  timePlaceholder: {
    type: String,
    default: 'Choisir une heure'
  },
  minDate: {
    type: [Date, String, null],
    default: null
  },
  monthChangeOnScroll: {
    type: [Boolean, String],
    default: true
  },
  autoApply: {
    type: Boolean,
    default: true
  },
  clearable: {
    type: Boolean,
    default: true
  },
  teleport: {
    type: [Boolean, String],
    default: false
  },
  monthNameFormat: {
    type: String,
    default: 'long'
  }
});

// Emits
const emit = defineEmits(['update:modelValue']);

// Unique ids so the labels point at their fields
const uid = `fdtp-${Math.random().toString(36).slice(2, 9)}`;
const dateId = `${uid}-date`;
const timeId = `${uid}-time`;

// Mobile: open the calendar centered on screen and avoid the keyboard
const isNarrow = ref(false);
let mediaQuery = null;
const updateNarrow = () => {
  isNarrow.value = !!mediaQuery?.matches;
};

// Separate date and time values
const dateValue = ref(null);
const hours = ref(12);
const minutes = ref(0);

// Format number with leading zero
const formatNumber = (num) => {
  return String(num).padStart(2, '0');
};

const timeValue = computed(() => `${formatNumber(hours.value)}:${formatNumber(minutes.value)}`);

// Initialize values from modelValue
const initializeValues = () => {
  if (props.modelValue) {
    const date = new Date(props.modelValue);
    if (!isNaN(date.getTime())) {
      dateValue.value = date;
      hours.value = date.getHours();
      minutes.value = date.getMinutes();
    }
  } else {
    dateValue.value = null;
    hours.value = 12;
    minutes.value = 0;
  }
};

// Watch for external changes
watch(() => props.modelValue, () => {
  initializeValues();
}, { immediate: true });

// Combine date and time into a single value
const combineDateTime = () => {
  if (!dateValue.value) {
    emit('update:modelValue', null);
    return;
  }

  const combined = new Date(dateValue.value);
  combined.setHours(hours.value);
  combined.setMinutes(minutes.value);
  combined.setSeconds(0);
  combined.setMilliseconds(0);

  emit('update:modelValue', combined);
};

// Handle date changes
const handleDateChange = (value) => {
  dateValue.value = value;
  combineDateTime();
};

// Handle time changes ("HH:MM"); an empty/partial value keeps the previous time
const handleTimeInput = (event) => {
  const match = /^(\d{1,2}):(\d{2})/.exec(event.target.value || '');
  if (!match) return;
  const h = parseInt(match[1], 10);
  const m = parseInt(match[2], 10);
  if (h < 0 || h > 23 || m < 0 || m > 59) return;
  if (h === hours.value && m === minutes.value) return;
  hours.value = h;
  minutes.value = m;
  combineDateTime();
};

onMounted(() => {
  initializeValues();
  if (typeof window !== 'undefined' && window.matchMedia) {
    mediaQuery = window.matchMedia('(max-width: 767px)');
    updateNarrow();
    mediaQuery.addEventListener?.('change', updateNarrow);
  }
});

onBeforeUnmount(() => {
  mediaQuery?.removeEventListener?.('change', updateNarrow);
});
</script>

<style>
/* Not scoped: the calendar menu can be teleported outside the component. */

.free-datetime-picker {
  width: 100%;
}

.free-datetime-picker .picker-row {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
  width: 100%;
}

.free-datetime-picker .picker-group {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  min-width: 0;
}

.free-datetime-picker .picker-label {
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--free-text-color-secondary);
}

.free-datetime-picker .picker-icon {
  color: var(--free-primary-color);
}

.free-datetime-picker .time-input {
  font-variant-numeric: tabular-nums;
}

/* Native time input: keep the picker icon visible in dark mode */
:root.dark-theme .free-datetime-picker .time-input {
  color-scheme: dark;
}

@media (min-width: 768px) {
  .free-datetime-picker .picker-row {
    flex-direction: row;
  }

  .free-datetime-picker .picker-group {
    flex: 1;
  }
}

/* Datepicker: map the library variables to the app tokens (both themes) */
.dp__theme_light,
.dp__theme_dark {
  --dp-font-family: inherit;
  --dp-font-size: 1rem;
  --dp-border-radius: var(--radius-sm);
  --dp-cell-border-radius: var(--radius-pill);
  --dp-cell-size: 40px;
  --dp-button-height: var(--tap-size);
  --dp-month-year-row-height: var(--tap-size);
  --dp-month-year-row-button-size: 40px;
  --dp-action-button-height: 36px;
  --dp-input-padding: 10px 36px 10px var(--space-3);
  --dp-background-color: var(--free-card-background);
  --dp-text-color: var(--free-text-color);
  --dp-hover-color: var(--free-primary-soft);
  --dp-hover-text-color: var(--free-text-color);
  --dp-hover-icon-color: var(--free-primary-color);
  --dp-primary-color: var(--free-primary-color);
  --dp-primary-disabled-color: var(--free-primary-soft);
  --dp-primary-text-color: var(--free-on-primary);
  --dp-secondary-color: var(--free-text-color-secondary);
  --dp-border-color: var(--free-border-color);
  --dp-menu-border-color: var(--free-border-color);
  --dp-border-color-hover: var(--free-primary-color);
  --dp-border-color-focus: var(--free-primary-color);
  --dp-disabled-color: var(--free-background-color);
  --dp-disabled-color-text: var(--free-text-color-secondary);
  --dp-icon-color: var(--free-primary-color);
  --dp-danger-color: var(--free-error-color);
  --dp-marker-color: var(--free-primary-color);
  --dp-highlight-color: var(--free-primary-soft);
  --dp-range-between-dates-background-color: var(--free-primary-soft);
  --dp-range-between-dates-text-color: var(--free-text-color);
  --dp-range-between-border-color: var(--free-primary-soft);
}

.free-datepicker {
  width: 100%;
}

.free-datepicker-input {
  min-height: var(--tap-size);
  font-size: max(16px, 1rem);
  line-height: 1.4;
}

.free-datepicker-input:focus {
  box-shadow: var(--free-focus-ring);
}

.free-datepicker-menu {
  border-radius: var(--radius-md);
  overflow: hidden;
  box-shadow: 0 8px 24px var(--free-shadow);
}

.free-datepicker-menu .dp__today {
  border-color: var(--free-primary-color);
}
</style>
