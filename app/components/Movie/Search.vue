<script setup>
const title = ref('')
const movies = ref([])
const onTitleChange = (e) => {
  title.value = e.target.value
}
const OnSubmit = () => {
  const fetcher = $fetch(
    'https://www.omdbapi.com/?apiKey=c26d32be&s=' + title.value,
  )

  fetcher.then((data) => {
    movies.value = data['Search']
  })
}
</script>

<template>
  <main>
    <form
      class="flex flex-col m-10 items-start gap-3"
      @submit.prevent="OnSubmit"
    >
      <label for="">Title</label>
      <input
        type="text"
        :value="title"
        class="outline-1 outline-red-200 w-40 rounded-md"
        @change="onTitleChange"
      />

      <button
        type="submit"
        class="bg-gray-200 p-3 rounded cursor-pointer"
      >
        Search By title
      </button>
    </form>
    <div v-if="movies.length">
      <h1>Preview</h1>
      <ul class="flex flex-col gap-2 border border-slate-800/80">
        <li
          v-for="m in movies"
          :key="'movie-' + m.imdbID"
          class="shadow-2xl"
        >
          <NuxtLink :to="{ name: 'movie-details', params: { id: m.imdbID } }">
            <img
              :src="m.Poster"
              alt="img"
            />
          </NuxtLink>
        </li>
      </ul>
    </div>
  </main>
</template>
