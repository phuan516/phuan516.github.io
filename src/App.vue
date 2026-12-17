<template>
  <div class="site">
    <NavBar :theme="theme" @toggle-theme="toggleTheme" />
    <main>
      <HeroSection />
      <ExperienceSection id="experience" label="Experience" :items="resume.experience" />
      <ProjectsSection />
      <ExperienceSection id="volunteering" label="Volunteering" :items="resume.volunteer" />
      <EducationSection />
      <SkillsSection />
      <ContactSection />
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { resume } from './content.js'
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import ExperienceSection from './components/ExperienceSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'
import EducationSection from './components/EducationSection.vue'
import SkillsSection from './components/SkillsSection.vue'
import ContactSection from './components/ContactSection.vue'

// index.html sets data-theme before first paint
const theme = ref(document.documentElement.dataset.theme)

function toggleTheme() {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
  document.documentElement.dataset.theme = theme.value
  localStorage.setItem('theme', theme.value)
}
</script>

<style scoped>
.site {
  max-width: calc(75rem + 2 * var(--gutter));
  margin: 0 auto;
  padding: 0 var(--gutter);
}
</style>
