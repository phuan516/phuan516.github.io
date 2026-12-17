<template>
  <SectionBlock id="contact" label="Contact" class="contact">
    <div class="contact-email-row">
      <a :href="`mailto:${resume.email}`" class="contact-email accent">{{ resume.email }}</a>
      <button class="contact-copy link link--target" @click="copyEmail">{{ labels[state] }}</button>
      <span class="visually-hidden" aria-live="polite">{{ announcements[state] }}</span>
    </div>
    <ul class="contact-links">
      <li><a :href="`https://github.com/${resume.github}`" target="_blank" rel="noopener noreferrer">github.com/{{ resume.github }}</a></li>
      <li><a :href="`https://linkedin.com/in/${resume.linkedin}`" target="_blank" rel="noopener noreferrer">linkedin.com/in/{{ resume.linkedin }}</a></li>
    </ul>
  </SectionBlock>
</template>

<script setup>
import { ref } from 'vue'
import { resume } from '../content.js'
import SectionBlock from './SectionBlock.vue'

const labels = { idle: 'Copy', copied: 'Copied', failed: 'Copy failed' }
const announcements = {
  idle: '',
  copied: 'Email address copied',
  failed: 'Could not copy. Select the email address to copy it yourself.',
}
const state = ref('idle')
let timer

async function copyEmail() {
  try {
    await navigator.clipboard.writeText(resume.email)
    state.value = 'copied'
  } catch {
    state.value = 'failed'
  }
  clearTimeout(timer)
  timer = setTimeout(() => { state.value = 'idle' }, 2500)
}
</script>

<style scoped>
.contact { margin-bottom: clamp(5rem, 10vw, 8rem); }

.contact-email-row {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  column-gap: 1.25rem;
  row-gap: 0.5rem;
}

.contact-copy {
  font-size: var(--text-sm);
  color: var(--muted);
  transition: color var(--dur-fast) var(--ease-out), background-size var(--dur-fast) var(--ease-out);
}
.contact-copy:hover { color: var(--ink); }

.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

.contact-email {
  display: inline-block;
  font-size: clamp(1.5rem, 5vw, 3.5rem);
  line-height: 1.1;
  letter-spacing: -0.025em;
  overflow-wrap: anywhere;
  --underline: 2px;
  padding-bottom: 0.05em;
}

.contact-links {
  display: grid;
  gap: 0.75rem;
  margin-top: 2.5rem;
  overflow-wrap: anywhere;
}
</style>
