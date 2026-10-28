<template>
  <div v-if="canInstall" class="install-pwa" :class="{ 'install-pwa--block': block }">
    <button
      type="button"
      @click="installPWA"
      class="btn-primary install-btn"
      :class="{ 'btn-block': block }"
      :disabled="installing"
      :aria-busy="installing ? 'true' : 'false'"
    >
      <svg v-if="!installing" class="btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
        <polyline points="7,10 12,15 17,10"/>
        <line x1="12" y1="15" x2="12" y2="3"/>
      </svg>
      <svg v-else class="btn-icon spinner install-spinner" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M21 12a9 9 0 1 1-6.22-8.56"/>
      </svg>
      <span>{{ installing ? 'Installation…' : (block ? 'Installer l\'application' : 'Installer') }}</span>
    </button>

    <div v-if="instructionsOpen" class="modal-overlay" @click.self="closeInstructions" @keydown.esc="closeInstructions">
      <div class="modal-container" role="dialog" aria-modal="true" aria-labelledby="pwa-instructions-title">
        <div class="modal-header">
          <h2 id="pwa-instructions-title">{{ instructionsTitle }}</h2>
          <button type="button" class="icon-btn" @click="closeInstructions" aria-label="Fermer">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <line x1="18" y1="6" x2="6" y2="18"></line>
              <line x1="6" y1="6" x2="18" y2="18"></line>
            </svg>
          </button>
        </div>
        <div class="modal-content">
          <ol class="pwa-steps">
            <li v-for="(step, i) in instructionsSteps" :key="i" class="pwa-step">
              <span class="step-num" aria-hidden="true">{{ i + 1 }}</span>
              <span class="step-body" v-html="step.html"></span>
            </li>
          </ol>
        </div>
        <div class="modal-actions">
          <button type="button" class="btn-primary" @click="closeInstructions">J'ai compris</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
const DISMISS_KEY = 'freemob-ios-install-dismissed';

export default {
  name: 'InstallPWA',
  props: {
    // Full-width button with a longer label (used in Paramètres)
    block: { type: Boolean, default: false }
  },
  emits: ['availability'],
  data() {
    return {
      canInstall: false,
      installing: false,
      instructionsOpen: false,
      instructionsKind: 'ios' // 'ios' | 'manual-chrome' | 'manual-firefox' | 'manual-safari' | 'manual-other'
    };
  },
  watch: {
    canInstall: {
      immediate: true,
      handler(value) {
        this.$emit('availability', value);
      }
    }
  },
  computed: {
    instructionsTitle() {
      return this.instructionsKind === 'ios' ? 'Installer sur iOS' : 'Installer l\'application';
    },
    instructionsSteps() {
      switch (this.instructionsKind) {
        case 'ios':
          return [
            { html: 'Appuyez sur le bouton <strong>Partager</strong> <svg style="display:inline;vertical-align:middle" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 12v8a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-8"></path><polyline points="16 6 12 2 8 6"></polyline><line x1="12" y1="2" x2="12" y2="15"></line></svg> en bas de Safari.' },
            { html: 'Faites défiler et choisissez <strong>« Sur l\'écran d\'accueil »</strong>.' },
            { html: 'Appuyez sur <strong>Ajouter</strong>. L\'application apparaît sur votre écran d\'accueil.' }
          ];
        case 'manual-chrome':
          return [
            { html: 'Ouvrez le menu ⋮ dans Chrome.' },
            { html: 'Choisissez <strong>« Installer l\'application »</strong>.' },
            { html: 'Confirmez avec <strong>Installer</strong>.' }
          ];
        case 'manual-firefox':
          return [
            { html: 'Cherchez l\'icône d\'installation dans la barre d\'adresse.' },
            { html: 'Cliquez dessus pour installer l\'application.' },
            { html: 'Note : Firefox a un support PWA limité.' }
          ];
        case 'manual-safari':
          return [
            { html: 'Cliquez sur <strong>Partager</strong> dans Safari.' },
            { html: 'Choisissez <strong>« Ajouter au Dock »</strong>.' },
            { html: 'Confirmez avec <strong>Ajouter</strong>.' }
          ];
        default:
          return [
            { html: 'Cherchez une option d\'installation dans le menu de votre navigateur.' },
            { html: 'Ou ajoutez cette page à vos favoris pour un accès rapide.' }
          ];
      }
    }
  },
  mounted() {
    this.checkInstallable();
    window.addEventListener('beforeinstallprompt', this.onBeforeInstallPrompt);
    window.addEventListener('appinstalled', this.onAppInstalled);
  },
  beforeUnmount() {
    window.removeEventListener('beforeinstallprompt', this.onBeforeInstallPrompt);
    window.removeEventListener('appinstalled', this.onAppInstalled);
  },
  methods: {
    checkInstallable() {
      if (this.$pwa && this.$pwa.checkInstallable()) {
        this.canInstall = true;
      } else {
        const isIOS = /iPad|iPhone|iPod/.test(navigator.userAgent);
        const isStandalone = window.navigator.standalone;
        const isSafari = /Safari/.test(navigator.userAgent) && !/Chrome/.test(navigator.userAgent);
        if (isIOS && !isStandalone && isSafari) {
          try {
            if (localStorage.getItem(DISMISS_KEY) === '1') return;
          } catch {}
          this.canInstall = true;
        }
      }
    },

    async installPWA() {
      if (this.installing) return;
      this.installing = true;
      try {
        const isIOS = /iPad|iPhone|iPod/.test(navigator.userAgent);
        const isSafari = /Safari/.test(navigator.userAgent) && !/Chrome/.test(navigator.userAgent);

        if (isIOS && isSafari) {
          this.openInstructions('ios');
          return;
        }

        if (this.$pwa && this.$pwa.checkInstallable()) {
          const result = await this.$pwa.showInstallPrompt();
          if (result) console.log('PWA installed successfully');
        } else {
          this.openInstructions(this.detectBrowserKind());
        }
      } catch (error) {
        console.error('PWA installation failed:', error);
        this.openInstructions(this.detectBrowserKind());
      } finally {
        this.installing = false;
      }
    },

    detectBrowserKind() {
      const ua = navigator.userAgent;
      if (ua.includes('Chrome')) return 'manual-chrome';
      if (ua.includes('Firefox')) return 'manual-firefox';
      if (ua.includes('Safari')) return 'manual-safari';
      return 'manual-other';
    },

    openInstructions(kind) {
      this.instructionsKind = kind;
      this.instructionsOpen = true;
      document.body.classList.add('modal-open');
    },

    closeInstructions() {
      this.instructionsOpen = false;
      document.body.classList.remove('modal-open');
      if (this.instructionsKind === 'ios') {
        try { localStorage.setItem(DISMISS_KEY, '1'); } catch {}
      }
    },

    onBeforeInstallPrompt() {
      this.canInstall = true;
    },

    onAppInstalled() {
      this.canInstall = false;
      this.closeInstructions();
      console.log('PWA installed successfully');
    }
  }
};
</script>

<style scoped>
.install-pwa {
  display: flex;
  align-items: center;
}

.install-pwa--block {
  display: block;
}

.install-btn {
  white-space: nowrap;
}

.install-spinner {
  width: 18px;
  height: 18px;
}

.pwa-steps {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

.pwa-step {
  display: flex;
  gap: var(--space-3);
  align-items: flex-start;
}

.step-num {
  flex-shrink: 0;
  width: 28px;
  height: 28px;
  border-radius: var(--radius-pill);
  background: var(--free-primary-color);
  color: var(--free-on-primary);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 0.875rem;
}

.step-body {
  flex: 1;
  padding-top: 2px;
  line-height: 1.5;
}
</style>
