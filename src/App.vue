<template>
  <div class="site">
    <a href="#main" class="skip-link">Skip to content</a>
    <NavBar :theme="theme" @toggle-theme="toggleTheme" />
    <SectionNav :theme="theme" @toggle-theme="toggleTheme" />
    <main id="main" tabindex="-1">
      <HeroSection />
      <ExperienceSection id="experience" label="Experience" :items="resume.experience" />
      <ProjectsSection />
      <ExperienceSection id="volunteering" label="Volunteering" :items="resume.volunteer" />
      <EducationSection />
      <SkillsSection />
      <ContactSection />
    </main>
    <footer class="footer grid">
      <p class="muted">&copy; {{ year }} {{ resume.name }}</p>
      <p class="muted"><a href="#top" class="link--target">Back to top</a></p>
    </footer>
  </div>
</template>

<script setup>
import { ref, nextTick } from 'vue'
import { resume } from './content.js'
import NavBar from './components/NavBar.vue'
import SectionNav from './components/SectionNav.vue'
import HeroSection from './components/HeroSection.vue'
import ExperienceSection from './components/ExperienceSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'
import EducationSection from './components/EducationSection.vue'
import SkillsSection from './components/SkillsSection.vue'
import ContactSection from './components/ContactSection.vue'

// index.html sets data-theme before first paint
const theme = ref(document.documentElement.dataset.theme || 'light')

const year = new Date().getFullYear()

function applyTheme() {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
  document.documentElement.dataset.theme = theme.value
  try {
    localStorage.setItem('theme', theme.value)
  } catch {
    // storage blocked: the choice lasts for this visit only
  }
  return nextTick()
}

// The new theme spreads outward in a circle from the toggle button
function toggleTheme(button) {
  if (!document.startViewTransition || matchMedia('(prefers-reduced-motion: reduce)').matches) {
    applyTheme()
    return
  }
  const { left, top, width, height } = button.getBoundingClientRect()
  const x = left + width / 2
  const y = top + height / 2
  const r = Math.hypot(Math.max(x, innerWidth - x), Math.max(y, innerHeight - y))
  document.startViewTransition(applyTheme).ready.then(() => {
    document.documentElement.animate(
      { clipPath: [`circle(0 at ${x}px ${y}px)`, `circle(${r}px at ${x}px ${y}px)`] },
      { duration: 650, easing: 'cubic-bezier(0.16, 1, 0.3, 1)', pseudoElement: '::view-transition-new(root)' },
    )
  })
}
</script>

<style scoped>
.footer {
  align-items: baseline;
  padding: 1.5rem 0 2.5rem;
}

main:focus { outline: none; }

.site {
  max-width: calc(75rem + 2 * var(--gutter));
  margin: 0 auto;
  padding: 0 var(--gutter);
}
</style>
