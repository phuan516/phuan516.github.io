<template>
  <SectionBlock :id="id" :label="label">
    <article v-for="exp in items" :key="exp.company" class="exp-item">
      <h3 class="exp-role">{{ exp.role }}</h3>
      <p class="exp-company">{{ exp.company }}</p>
      <p class="muted">{{ exp.period }}, {{ exp.location }}</p>
      <ul class="exp-bullets">
        <li v-for="b in exp.bullets" :key="b">{{ b }}</li>
      </ul>
      <p v-if="exp.stack.length" class="muted">{{ exp.stack.join(', ') }}</p>
    </article>
  </SectionBlock>
</template>

<script setup>
import SectionBlock from './SectionBlock.vue'

defineProps({
  id: { type: String, required: true },
  label: { type: String, required: true },
  items: { type: Array, required: true },
})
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
  margin-top: var(--gap);
}
.exp-bullets + .muted { margin-top: var(--gap); }
</style>
