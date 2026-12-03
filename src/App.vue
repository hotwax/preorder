<template>
  <ion-app>
    <ion-split-pane content-id="main-content" when="lg">
      <Menu v-if="router.currentRoute.value.name !== 'Login'" />
      <ion-router-outlet id="main-content" />
    </ion-split-pane>
    <!-- Fast Travel: Cmd/Ctrl+K app switcher + deep-link router across the HotWax suite -->
    <FastTravel current-app="preorder" />
  </ion-app>
</template>

<script setup lang="ts">
import { IonApp, IonRouterOutlet, IonSplitPane, loadingController } from '@ionic/vue';
import { computed, onMounted, onUnmounted, ref, watch } from 'vue';
import { emitter, FastTravel, translate, useSessionChangeAlert, useAppUpdate } from '@common';
import { useAuth } from '@common/composables/useAuth';
import { startAppDbSync } from '@/db/appDbSync';
import Menu from '@/components/layout/Menu.vue';
import router from './router';
import { useUserStore } from '@/store/user';
import { setUserZone } from '@/utils/format';

const loader = ref<HTMLIonLoadingElement | null>(null);
const { isAuthenticated } = useAuth();
const userStore = useUserStore();

// A login in another tab or app replaced the shared session cookies: ask the user to reload.
useSessionChangeAlert();
const userProfile = computed(() => userStore.getUserProfile);

async function presentLoader(options = { message: '', backdropDismiss: true }) {
  if (options.message && loader.value) dismissLoader();

  if (!loader.value) {
    loader.value = await loadingController.create({
      message: options.message ? translate(options.message) : translate("Click the backdrop to dismiss."),
      translucent: true,
      backdropDismiss: options.backdropDismiss
    });
  }

  loader.value.present();
}

function dismissLoader() {
  if (loader.value) {
    loader.value.dismiss();
    loader.value = null;
  }
}

// Shows the framework's update toast; it never reloads on its own, so unsaved work is safe.
const { startAppUpdateWatch } = useAppUpdate();

onMounted(async () => {
  startAppUpdateWatch();
  loader.value = await loadingController.create({
    message: translate("Click the backdrop to dismiss."),
    translucent: true,
    backdropDismiss: true
  });
  emitter.on('presentLoader', presentLoader);
  emitter.on('dismissLoader', dismissLoader);

  setUserZone(userProfile.value?.timeZone || userProfile.value?.userTimeZone);

});

watch(isAuthenticated, (authenticated) => {
  if (authenticated) {
    userStore.fetchPermissions().catch(() => undefined);
    void startAppDbSync();
  }
}, { immediate: true });

onUnmounted(() => {
  emitter.off('presentLoader', presentLoader);
  emitter.off('dismissLoader', dismissLoader);
});
</script>
