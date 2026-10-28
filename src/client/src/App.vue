<template>
  <div class="app">
    <a class="skip-link" href="#main-content">Aller au contenu</a>
    <Navbar />

    <main id="main-content" class="main-content" tabindex="-1">
      <router-view />
    </main>

    <footer class="footer desktop-only">
      <p class="text-center">FreeMobNotifier &copy; {{ new Date().getFullYear() }}</p>
    </footer>
  </div>
</template>

<script>
import Navbar from './components/Navbar.vue'

export default {
  name: 'App',
  components: {
    Navbar
  }
}
</script>

<style>
/*
 * Design tokens. Colors live here (light + :root.dark-theme).
 * Shared component classes (.btn, .card, .form-control, .chip, .modal-*, ...)
 * live in assets/main.css and only consume these tokens.
 */
:root {
  /* Brand & surfaces */
  --free-primary-color: #E1000F;
  --free-primary-hover: #c5000d;
  --free-primary-soft: rgba(225, 0, 15, 0.08);
  --free-on-primary: #ffffff;
  --free-secondary-color: #333333;
  --free-background-color: #f8f8f8;
  --free-border-color: #cccccc;
  --free-success-color: #2e7d32;
  --free-success-soft: rgba(46, 125, 50, 0.12);
  --free-warning-color: #b26a00;
  --free-warning-soft: rgba(255, 152, 0, 0.14);
  --free-error-color: #d32f2f;
  --free-error-soft: rgba(211, 47, 47, 0.1);
  --free-text-color: #333333;
  --free-text-color-secondary: #666666;
  --free-card-background: #ffffff;
  --free-navbar-background: #ffffff;
  --free-footer-background: #f5f5f5;
  --free-shadow: rgba(0, 0, 0, 0.1);
  --free-overlay: rgba(0, 0, 0, 0.45);
  --free-focus-ring: 0 0 0 3px rgba(225, 0, 15, 0.35);

  /* Layout */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-pill: 999px;
  --tap-size: 44px;
  --page-max-width: 720px;
  --page-gutter: 16px;

  /* Navigation: bottom tab bar on mobile, top bar on desktop */
  --app-nav-height: 64px;
  --safe-top: env(safe-area-inset-top, 0px);
  --safe-bottom: env(safe-area-inset-bottom, 0px);
  --safe-left: env(safe-area-inset-left, 0px);
  --safe-right: env(safe-area-inset-right, 0px);
  /* Space occupied at the bottom of the viewport by the tab bar (0 on desktop).
     Use it for page bottom padding, sticky actions and toasts. */
  --app-bottom-inset: calc(var(--app-nav-height) + var(--safe-bottom));
  /* Space occupied at the top by the desktop nav (0 on mobile). */
  --app-top-inset: var(--safe-top);

  /* Layers */
  --z-nav: 1000;
  --z-sticky: 900;
  --z-modal: 1100;
  --z-toast: 1200;

  color-scheme: light;
}

:root.dark-theme {
  --free-primary-color: #FF5864;
  --free-primary-hover: #ff7680;
  --free-primary-soft: rgba(255, 88, 100, 0.16);
  /* White on #FF5864 is ~3:1; dark text keeps AA contrast on primary buttons */
  --free-on-primary: #1a1a1a;
  --free-secondary-color: #e0e0e0;
  --free-background-color: #1a1a1a;
  --free-border-color: #404040;
  --free-success-color: #5CBF60;
  --free-success-soft: rgba(92, 191, 96, 0.16);
  --free-warning-color: #FFA726;
  --free-warning-soft: rgba(255, 167, 38, 0.16);
  --free-error-color: #F66859;
  --free-error-soft: rgba(246, 104, 89, 0.16);
  --free-text-color: #e0e0e0;
  --free-text-color-secondary: #b8b8b8;
  --free-card-background: #2a2a2a;
  --free-navbar-background: #242424;
  --free-footer-background: #1f1f1f;
  --free-shadow: rgba(0, 0, 0, 0.4);
  --free-overlay: rgba(0, 0, 0, 0.6);
  --free-focus-ring: 0 0 0 3px rgba(255, 88, 100, 0.45);

  color-scheme: dark;
}

@media (min-width: 768px) {
  :root {
    --page-gutter: 24px;
    --app-bottom-inset: 0px;
    --app-top-inset: var(--app-nav-height);
  }
}

/* App shell */
.app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  min-height: 100dvh;
}

.main-content {
  flex: 1;
  width: 100%;
  padding-top: var(--app-top-inset);
  padding-bottom: calc(var(--app-bottom-inset) + var(--space-4));
  padding-left: var(--safe-left);
  padding-right: var(--safe-right);
  background-color: var(--free-background-color);
  color: var(--free-text-color);
}

.main-content:focus {
  outline: none;
}

.footer {
  background-color: var(--free-footer-background);
  padding: var(--space-4) 0;
  border-top: 1px solid var(--free-border-color);
  font-size: 0.875rem;
  color: var(--free-text-color-secondary);
}

.skip-link {
  position: absolute;
  left: var(--space-2);
  top: -100px;
  z-index: calc(var(--z-toast) + 1);
  padding: var(--space-2) var(--space-4);
  background: var(--free-primary-color);
  color: var(--free-on-primary);
  border-radius: var(--radius-sm);
  font-weight: 600;
  text-decoration: none;
}

.skip-link:focus {
  top: calc(var(--safe-top) + var(--space-2));
}
</style>
