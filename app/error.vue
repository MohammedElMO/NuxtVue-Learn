<script setup lang="ts">
import { type NuxtError } from '#app'

const props = defineProps<{ err: NuxtError }>()
console.log(props)
</script>

<template>ERROR {{ props.err }}</template>

<style scoped></style>
