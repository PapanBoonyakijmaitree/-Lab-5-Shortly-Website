<script setup>
import { ref } from 'vue'
const isOpen = ref(false)
</script>

<template>
  <nav class="container mx-auto p-6 flex items-center justify-between relative">
    <div class="flex items-center space-x-10">
      <img src="../assets/logo.svg" alt="logo" />
      <div class="hidden lg:flex space-x-8 font-bold text-gray-400">
        <a href="#" class="hover:text-black">Features</a>
        <a href="#" class="hover:text-black">Pricing</a>
        <a href="#" class="hover:text-black">Resources</a>
      </div>
    </div>

    <div class="flex items-center">
      <div class="hidden lg:flex items-center space-x-8 font-bold text-gray-400">
        <button class="hover:text-black">Login</button>
        <button class="bg-cyan-400 text-white px-6 py-2 rounded-full hover:opacity-70">Sign Up</button>
      </div>
      <button @click="isOpen = !isOpen" class="lg:hidden">
        <span class="text-3xl text-gray-400">☰</span>
      </button>
    </div>

    <div v-if="isOpen" class="absolute top-20 left-6 right-6 bg-indigo-950 rounded-xl p-8 text-white text-center font-bold z-50 lg:hidden">
      <div class="flex flex-col space-y-6">
        <a href="#">Features</a>
        <a href="#">Pricing</a>
        <a href="#" class="border-b border-gray-600 pb-6">Resources</a>
        <a href="#">Login</a>
        <button class="bg-cyan-400 py-3 rounded-full">Sign Up</button>
      </div>
    </div>
  </nav>
</template>

<style scoped>
</style>