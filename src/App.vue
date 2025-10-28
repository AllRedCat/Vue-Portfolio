<script setup lang="ts">
import HelloWorld from "./components/HelloWorld.vue";
import Header from "./components/Header.vue";
import Footer from "./components/Footer.vue";

const sections = [
  { name: "home", path: "/" },
  { name: "presentation", path: "/presentation" },
];
</script>

<template>
  <Header :sections="sections" />
  <section class="w-full h-dvh flex flex-col justify-center">
    <HelloWorld msg="Vite + Vue" />
  </section>
  <Footer />
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
