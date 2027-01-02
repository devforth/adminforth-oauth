<template>
  <div class="flex items-center justify-center min-h-screen">
    <div v-if="error" class="py-8 px-4 mx-auto max-w-screen-xl lg:py-16 lg:px-6">
      <div class="mx-auto max-w-screen-sm text-center">
        <h1 class="mb-4 text-7xl tracking-tight font-extrabold lg:text-9xl text-lightPrimary dark:text-darkPrimary">
          {{$t('Oops!')}}
        </h1>
        <p class="mb-4 text-3xl tracking-tight font-bold md:text-4xl text-lightCardTitle dark:text-darkCardTitle">
          {{$t('Authentication Failed')}}
        </p>
        <p class="mb-4 text-lg font-light text-lightCardDescription dark:text-darkCardDescription">
          {{ error }}
        </p>
        <div class="flex justify-center">
          <LinkButton to="/login">{{$t('Back to Login')}}</LinkButton>
        </div>
      </div>
    </div>
    <Spinner v-else />
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue';
import { useUserStore } from '@/stores/user';
import { useCoreStore } from '@/stores/core';
import { useRouter, useRoute } from 'vue-router';
import { callAdminForthApi } from '@/utils';
import { Spinner, LinkButton } from '@/afcl';
import { useI18n } from 'vue-i18n';

const { t } = useI18n();

const router = useRouter();
const userStore = useUserStore();
const coreStore = useCoreStore();
const route = useRoute();
const error = ref(null);

onMounted(async () => {
  const urlParams = new URLSearchParams(window.location.search);
  const code = urlParams.get('code');
  const state = urlParams.get('state');
  
  const baseUrl = route.meta.baseUrl;
  const normalizedBaseUrl = baseUrl.endsWith('/') ? baseUrl : `${baseUrl}/`;
  const redirectUri = window.location.origin + normalizedBaseUrl + 'oauth/callback';
  
  if (code && state && redirectUri) {
    const encodedCode = encodeURIComponent(code);
    const encodedState = encodeURIComponent(state);
    const encodedRedirectUri = encodeURIComponent(redirectUri);
    const response = await callAdminForthApi({
      path: `/oauth/callback?code=${encodedCode}&state=${encodedState}&redirect_uri=${encodedRedirectUri}`,
      method: 'POST',
    }) ?? { error: t('Something went wrong, please try again later') };
    
    if (response.allowedLogin) {
      const next = response.redirectTo || sessionStorage.getItem('oauthNext');
      if (next) await router.replace({ query: { next } });
      await userStore.finishLogin();
    } else if (response.redirectTo && !(response.error && response.redirectTo === '/login')) {
      // a second login step comes without a session yet, then only the public config is loaded
      await coreStore.fetchConfig({ redirectToLoginIfNotLoggedIn: false });
      router.replace(response.redirectTo);
    } else if (response.error) {
      error.value = response.error;
    }
  } else {
    error.value = urlParams.get('error')?.match(/^\w{1,40}$/) ? t('The provider cancelled or refused the sign-in: {error}', { error: urlParams.get('error') }) : t('Invalid authentication request. Missing required parameters.');
  }
});
</script>
