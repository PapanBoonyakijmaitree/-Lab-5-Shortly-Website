<script setup>
import { ref } from 'vue'

const linkInput = ref('')
const isError = ref(false)
const links = ref([
  { original: 'https://frontendmentor.io', short: 'https://rel.ink/k4yk', copied: false },
  { original: 'https://twitter.com/frontendmentor', short: 'https://rel.ink/gxOXp', copied: true },
  { original: 'https://linkedin.com/frontend-mentor', short: 'https://rel.ink/gob3X9', copied: false }
])

const handleShorten = () => {
  if (!linkInput.value.trim()) {
    isError.value = true
  } else {
    isError.value = false
  }
}
</script>

<template>
  <section class="container mx-auto px-6 relative z-10">
    <div class="bg-indigo-950 p-6 md:p-12 rounded-lg -mt-20 flex flex-col md:flex-row gap-6 bg-cover bg-no-repeat bg-[url('../assets/bg-shorten-mobile.svg')] md:bg-[url('../assets/bg-shorten-desktop.svg')]">
      <div class="flex-1 relative">
        <input v-model="linkInput" type="text" placeholder="Shorten a link here..." 
              :class="['w-full p-4 rounded-lg text-lg focus:outline-none bg-white border-4', isError ? 'border-red-500 placeholder-red-300' : 'border-transparent']" />
        <p v-if="isError" class="absolute -bottom-8 italic text-red-500 text-sm">Please add a link</p>
      </div>
      <button @click="handleShorten" class="bg-cyan-400 text-white font-bold px-10 py-4 rounded-lg text-lg hover:bg-cyan-200 transition md:w-auto">Shorten It!</button>
    </div>

    <div class="mt-8 space-y-4 pb-20">
      <div v-for="(item, index) in links" :key="index" class="bg-white rounded-md flex flex-col md:flex-row items-center justify-between p-4 md:p-6 shadow-sm">
        <p class="text-black font-medium border-b md:border-none border-gray-100 w-full md:w-auto pb-3 md:pb-0 truncate">{{ item.original }}</p>
        <div class="flex flex-col md:flex-row items-center w-full md:w-auto gap-4 pt-3 md:pt-0">
          <p class="text-cyan-400 font-bold w-full md:w-auto">{{ item.short }}</p>
          <button :class="['w-full md:w-28 py-2 rounded-md font-bold text-white transition', item.copied ? 'bg-indigo-950' : 'bg-cyan-400 hover:opacity-70']">
            {{ item.copied ? 'Copied!' : 'Copy' }}
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
</style>