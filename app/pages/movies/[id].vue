<script setup>
const route = useRoute()

const { data } = useAsyncData(`movies/${route.params.id}`, () => fetchMovies())

const fetchMovies = () => {
  return $fetch('https://www.omdbapi.com/?apiKey=c26d32be&i=' + route.params.id)
}
</script>
<template>
  <div>
    <pre>
      {{ data }}
    </pre>
  </div>
</template>
