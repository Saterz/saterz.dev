<script setup lang="ts">
import {
  getCurrentlyWatchingAnime,
  getRecentlyFinished,
  type CurrentlyWatchingAnime,
  type RecentlyFinishedAnime,
} from '@/api/anilist'
import { computed, ref } from 'vue'

const siteTitle = `
  █████████    █████████   ███████████ ██████████ ███████████   ███████████
 ███▒▒▒▒▒███  ███▒▒▒▒▒███ ▒█▒▒▒███▒▒▒█▒▒███▒▒▒▒▒█▒▒███▒▒▒▒▒███ ▒█▒▒▒▒▒▒███
▒███    ▒▒▒  ▒███    ▒███ ▒   ▒███  ▒  ▒███  █ ▒  ▒███    ▒███ ▒     ███▒
▒▒█████████  ▒███████████     ▒███     ▒██████    ▒██████████       ███
 ▒▒▒▒▒▒▒▒███ ▒███▒▒▒▒▒███     ▒███     ▒███▒▒█    ▒███▒▒▒▒▒███     ███
 ███    ▒███ ▒███    ▒███     ▒███     ▒███ ▒   █ ▒███    ▒███   ████     █
▒▒█████████  █████   █████    █████    ██████████ █████   █████ ███████████
 ▒▒▒▒▒▒▒▒▒  ▒▒▒▒▒   ▒▒▒▒▒    ▒▒▒▒▒    ▒▒▒▒▒▒▒▒▒▒ ▒▒▒▒▒   ▒▒▒▒▒ ▒▒▒▒▒▒▒▒▒▒▒
`

const birthDate = ref(new Date('10/11/2009'))
const currentDate = ref(new Date())
// const isBirthday = computed(() => {
//   if (
//     currentDate.value.getMonth() === birthDate.value.getMonth() &&
//     currentDate.value.getDay() === birthDate.value.getDay()
//   ) {
//     return true
//   }

//   return false
// })
const currentAge = computed(() => {
  let age = currentDate.value.getFullYear() - birthDate.value.getFullYear()
  if (
    currentDate.value.getMonth() < birthDate.value.getMonth() ||
    (currentDate.value.getMonth() === birthDate.value.getMonth() &&
      currentDate.value.getDay() < birthDate.value.getDay())
  ) {
    age--
  }
  return age
})

const currentAnimes = ref<CurrentlyWatchingAnime[] | null>(null)
const recentlyFinishedAnimes = ref<RecentlyFinishedAnime[] | null>(null)

getCurrentlyWatchingAnime(10).then((animes) => {
  currentAnimes.value = animes
})
getRecentlyFinished(10).then((animes) => {
  recentlyFinishedAnimes.value = animes
})
</script>

<template>
  <div class="home">
    <div class="home__main">
      <div class="home__bio">
        <h1 class="home-bio__title" aria-label="Saterz">{{ siteTitle }}</h1>
        <p class="home-bio__subtitle">
          A {{ currentAge }}yo Caribbean-born bilingual aspiring developer, <a href="/photos">photographer</a> and artist.
        </p>
      </div>
    </div>
  </div>
</template>

<style>
.u-horizontal-scroll {
  display: flex;
  gap: 2rem;
  overflow-x: scroll;
}

.u-no-flex-shrink {
  flex-shrink: 0;
}

.u-width-content {
  width: fit-content;
}

.home {
  display: grid;
  grid-template-columns: 85% 15%;
  height: 100dvh;
}

.home__bio {
  display: flex;
  flex-direction: column;
}

.home-bio__title {
  margin-bottom: 1rem;
  overflow-x: auto;
  white-space: pre;
  font-family: 'JetBrains Mono';
  font-weight: normal;
  font-size: 2rem;
  line-height: 1;
}

.home-bio__subtitle {
  font-size: 2rem;
}
</style>
