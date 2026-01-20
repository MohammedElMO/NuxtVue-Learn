<template>
  <div>
    <NuxtRouteAnnouncer />

    <NuxtPage />
    <div>
      <NuxtLink
        :to="{
          name: 'movies',
          params: { name: 'itersetteler' },
        }"
        no-prefetch
      >
        Movies
      </NuxtLink>
      <nuxt-link
        to="/logging"
        prefetch
        prefetch-on="interaction"
      >
        Logging
      </nuxt-link>
      <NuxtLink
        to="https://vueschool.io"
        external
        target="_blank"
      >
        View school
      </NuxtLink>
    </div>
  </div>
</template>

<script setup>
const hello = 'hello'
</script>
