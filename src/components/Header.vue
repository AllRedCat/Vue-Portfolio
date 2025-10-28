<script setup lang="ts">
interface Section {
  name: string;
  path: string;
}
defineProps<{ sections: Section[] }>();
</script>

<template>
  <div class="fixed w-full flex justify-center p-4">
    <ul class="flex gap-4">
      <li v-for="section in sections" :key="section.path">
        <a :href="section.path" class="text-white hover:text-white/80">
          {{ section.name }}
        </a>
      </li>
    </ul>
  </div>
</template>

