<template>
  <div>
    <h1>Nuxt I18n Starter - {{ $t('hello') }}!</h1>
    <NuxtLink :to="localePath({ name: 'index-signup' })">Sign up</NuxtLink>
    <NuxtPage />
  </div>
</template>

<script setup>
const localePath = useLocalePath();
</script>
