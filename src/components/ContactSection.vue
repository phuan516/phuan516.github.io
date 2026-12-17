<template>
  <SectionBlock id="contact" label="Contact" class="contact">
    <a :href="`mailto:${resume.email}`" class="contact-email accent">{{ resume.email }}</a>
    <ul class="contact-links">
      <li><a :href="`https://github.com/${resume.github}`" target="_blank" rel="noopener noreferrer">github.com/{{ resume.github }}</a></li>
      <li><a :href="`https://linkedin.com/in/${resume.linkedin}`" target="_blank" rel="noopener noreferrer">linkedin.com/in/{{ resume.linkedin }}</a></li>
    </ul>
  </SectionBlock>
</template>

<script setup>
import { resume } from '../content.js'
import SectionBlock from './SectionBlock.vue'
</script>

<style scoped>
.contact { margin-bottom: 6rem; }

.contact-email {
  display: inline-block;
  font-size: clamp(1.5rem, 5vw, 3.5rem);
  line-height: 1.1;
  letter-spacing: -0.025em;
  overflow-wrap: anywhere;
  text-underline-offset: 0.15em;
}

.contact-links {
  display: grid;
  gap: 0.75rem;
  margin-top: 2.5rem;
  overflow-wrap: anywhere;
}
</style>
