<template>
  <SectionBlock id="experience" label="Experience">
    <article v-for="exp in resume.experience" :key="exp.company" class="exp-item">
      <h3 class="exp-role">{{ exp.role }}</h3>
      <p class="exp-company">{{ exp.company }}</p>
      <p class="muted">{{ exp.period }}, {{ exp.location }}</p>
      <ul class="exp-bullets">
        <li v-for="b in exp.bullets" :key="b">{{ b }}</li>
      </ul>
      <p class="muted">{{ exp.stack.join(', ') }}</p>
    </article>
  </SectionBlock>
</template>

<script setup>
import { resume } from '../content.js'
import SectionBlock from './SectionBlock.vue'
</script>

<style scoped>
.exp-item + .exp-item { margin-top: var(--gap-item); }

.exp-role,
.exp-company {
  font-size: var(--text-lg);
  line-height: 1.35;
}
.exp-company { margin-bottom: var(--gap-tight); }

.exp-bullets {
  display: grid;
  gap: 0.75rem;
  margin: var(--gap) 0;
}
</style>
