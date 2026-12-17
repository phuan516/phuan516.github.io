<template>
  <header class="hero">
    <h1 class="hero-title">
      <span>Hello, I'm {{ resume.name }}.</span>
      <span>A {{ resume.role.toLowerCase() }}.</span>
    </h1>
    <div class="hero-facts grid">
      <ul>
        <li>{{ resume.location }}</li>
        <li>Open to relocation</li>
      </ul>
      <ul class="accent">
        <li>{{ resume.status }}</li>
        <li><a :href="`mailto:${resume.email}`">{{ resume.email }}</a></li>
      </ul>
    </div>
  </header>

  <SectionBlock id="about" label="About">
    <p class="about-intro">{{ resume.intro }}</p>
    <div class="about-lines">
      <p v-for="line in resume.about" :key="line">{{ line }}</p>
    </div>
  </SectionBlock>
</template>

<script setup>
import { resume } from '../content.js'
import SectionBlock from './SectionBlock.vue'
</script>

<style scoped>
.hero {
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  min-height: calc(100svh - 4rem);
  padding: 6rem 0 3rem;
  margin-bottom: var(--gap-section);
}

.hero-title {
  font-size: var(--text-display);
  line-height: 1.05;
  letter-spacing: -0.035em;
  margin-left: -0.05em;
}
.hero-title span { display: block; }

.hero-facts {
  margin-top: clamp(2.5rem, 6vw, 4.5rem);
  row-gap: var(--gap);
}

.about-intro {
  font-size: var(--text-lg);
  line-height: 1.5;
}

.about-lines {
  display: grid;
  gap: 0.75rem;
  margin-top: 2.5rem;
}

@media (max-width: 760px) {
  .hero {
    min-height: calc(100svh - 7rem);
    padding-top: 3rem;
  }
}

/* Short phones: the wrapped nav leaves no room for a full-height hero */
@media (max-width: 760px) and (max-height: 700px) {
  .hero {
    min-height: 0;
    padding-top: 2rem;
  }
}
</style>
