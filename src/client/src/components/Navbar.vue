<template>
  <nav class="navbar" aria-label="Navigation principale">
    <div class="navbar-container">
      <router-link to="/" class="navbar-logo desktop-only" aria-label="FreeMobNotifier, accueil">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="logo-icon" aria-hidden="true" focusable="false">
          <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path>
        </svg>
        <span class="logo-text">FreeMobNotifier</span>
      </router-link>

      <div class="navbar-actions">
        <router-link to="/" class="nav-item" :active-class="''" exact-active-class="active">
          <span class="nav-indicator">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="nav-icon" aria-hidden="true" focusable="false">
              <path d="M12 20h9"></path>
              <path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"></path>
            </svg>
          </span>
          <span class="nav-text">Composer</span>
        </router-link>
        <router-link to="/today" class="nav-item" active-class="active">
          <span class="nav-indicator">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="nav-icon" aria-hidden="true" focusable="false">
              <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
              <line x1="16" y1="2" x2="16" y2="6"></line>
              <line x1="8" y1="2" x2="8" y2="6"></line>
              <line x1="3" y1="10" x2="21" y2="10"></line>
              <line x1="12" y1="14" x2="12" y2="18"></line>
            </svg>
          </span>
          <span class="nav-text">Aujourd'hui</span>
        </router-link>
        <router-link to="/scheduled" class="nav-item" active-class="active" title="Messages programmés">
          <span class="nav-indicator">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="nav-icon" aria-hidden="true" focusable="false">
              <circle cx="12" cy="12" r="10"></circle>
              <polyline points="12 6 12 12 16 14"></polyline>
            </svg>
          </span>
          <span class="nav-text">Programmés</span>
        </router-link>
        <router-link to="/history" class="nav-item" active-class="active">
          <span class="nav-indicator">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="nav-icon" aria-hidden="true" focusable="false">
              <polyline points="22 12 18 12 15 21 9 3 6 12 2 12"></polyline>
            </svg>
          </span>
          <span class="nav-text">Historique</span>
        </router-link>
        <router-link to="/settings" class="nav-item" active-class="active">
          <span class="nav-indicator">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="nav-icon" aria-hidden="true" focusable="false">
              <circle cx="12" cy="12" r="3"></circle>
              <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"></path>
            </svg>
          </span>
          <span class="nav-text">Paramètres</span>
        </router-link>

        <!-- PWA install button: desktop only (on mobile it lives in Paramètres) -->
        <InstallPWA class="desktop-only install-pwa-button" />
      </div>
    </div>
  </nav>
</template>

<script>
import InstallPWA from './InstallPWA.vue';

export default {
  name: 'Navbar',
  components: {
    InstallPWA
  }
};
</script>

<style scoped>
/* Mobile: bottom tab bar in the thumb zone */
.navbar {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: var(--z-nav);
  background-color: var(--free-navbar-background);
  border-top: 1px solid var(--free-border-color);
  padding-bottom: var(--safe-bottom);
  padding-left: var(--safe-left);
  padding-right: var(--safe-right);
}

.navbar-container {
  display: flex;
  align-items: stretch;
  height: var(--app-nav-height);
  max-width: 1200px;
  margin: 0 auto;
}

.navbar-actions {
  display: flex;
  align-items: stretch;
  flex: 1;
  min-width: 0;
}

.nav-item {
  flex: 1 1 0;
  min-width: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2px;
  padding: 6px 0;
  color: var(--free-text-color-secondary);
  text-decoration: none;
  -webkit-tap-highlight-color: transparent;
}

.nav-indicator {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 56px;
  height: 30px;
  border-radius: var(--radius-pill);
  transition: background-color 0.15s ease;
}

.nav-icon {
  width: 22px;
  height: 22px;
}

.nav-text {
  max-width: 100%;
  font-size: 0.75rem;
  line-height: 1.2;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.nav-item.active {
  color: var(--free-primary-color);
}

.nav-item.active .nav-indicator {
  background-color: var(--free-primary-soft);
}

.nav-item:focus-visible {
  outline: none;
}

.nav-item:focus-visible .nav-indicator {
  outline: 2px solid var(--free-primary-color);
  outline-offset: 1px;
}

.navbar-logo {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  color: var(--free-primary-color);
  font-weight: 700;
  font-size: 1.1rem;
  text-decoration: none;
  flex-shrink: 0;
}

/* Narrow phones (<= 360px): slightly smaller labels so 5 tabs fit without truncation */
@media (max-width: 360px) {
  .nav-indicator {
    width: 48px;
  }

  .nav-text {
    font-size: 0.6875rem;
  }
}

/* Desktop: top bar, horizontal items */
@media (min-width: 768px) {
  .navbar {
    top: 0;
    bottom: auto;
    padding-bottom: 0;
    padding-top: var(--safe-top);
    border-top: none;
    border-bottom: 1px solid var(--free-border-color);
  }

  .navbar-container {
    align-items: center;
    padding: 0 var(--space-5);
  }

  .navbar-actions {
    align-items: center;
    justify-content: flex-end;
    gap: var(--space-1);
  }

  .nav-item {
    flex: 0 0 auto;
    flex-direction: row;
    gap: var(--space-2);
    min-height: var(--tap-size);
    padding: 0 var(--space-3);
    border-radius: var(--radius-sm);
    transition: background-color 0.15s ease, color 0.15s ease;
  }

  .nav-indicator {
    width: auto;
    height: auto;
    background: none !important;
  }

  .nav-icon {
    width: 20px;
    height: 20px;
  }

  .nav-text {
    font-size: 0.9375rem;
  }

  .nav-item:hover {
    background-color: var(--free-primary-soft);
    color: var(--free-primary-color);
  }

  .nav-item.active {
    background-color: var(--free-primary-soft);
  }

  /* Bold only on desktop: on mobile the wider glyphs would truncate "Programmés" */
  .nav-item.active .nav-text {
    font-weight: 600;
  }

  .nav-item:focus-visible {
    outline: 2px solid var(--free-primary-color);
    outline-offset: 2px;
  }

  .nav-item:focus-visible .nav-indicator {
    outline: none;
  }

  .install-pwa-button {
    margin-left: var(--space-3);
  }
}
</style>
