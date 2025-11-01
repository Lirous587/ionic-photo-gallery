<template>
  <ion-app>
    <ion-router-outlet />
  </ion-app>
</template>

<script setup lang="ts">
import { IonApp, IonRouterOutlet } from "@ionic/vue";
import { onMounted } from "vue";
import { SafeArea } from "capacitor-plugin-safe-area";

// Fix for bug: https://github.com/ionic-team/ionic-framework/issues/30654
async function safeAreaFix(): Promise<void> {
  try {
    const safeAreaData = await SafeArea.getSafeAreaInsets();
    const { insets } = safeAreaData;

    for (const [key, value] of Object.entries(insets)) {
      document.documentElement.style.setProperty(
        `--ion-safe-area-${key}`,
        `${value}px`
      );
    }
  } catch (error) {
    console.log("SafeArea plugin not available", error);
  }
}

onMounted(() => {
  safeAreaFix();
});
</script>

<style>
:root {
  --ion-safe-area-top: env(safe-area-inset-top);
  --ion-safe-area-bottom: env(safe-area-inset-bottom);
  --ion-safe-area-left: env(safe-area-inset-left);
  --ion-safe-area-right: env(safe-area-inset-right);
}

ion-app {
  padding-top: env(safe-area-inset-top);
}
</style>
