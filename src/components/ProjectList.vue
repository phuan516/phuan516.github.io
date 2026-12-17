<template>
  <div class="project-list">
    <details v-for="p in projects" :key="p.name" name="project" class="project">
      <summary class="project-summary">
        <h3 class="project-name">{{ p.name }}</h3>
        <span class="project-year">{{ p.year }}</span>
        <span class="project-blurb">{{ p.blurb }}</span>
        <svg class="project-icon" viewBox="0 0 16 16" aria-hidden="true">
          <path d="M2 8h12" />
          <path class="project-icon-bar" d="M8 2v12" />
        </svg>
      </summary>
      <div class="project-detail">
        <p>{{ p.detail }}</p>
        <p class="muted">{{ p.stack.join(', ') }}</p>
        <p class="muted">{{ p.status }}</p>
        <a :href="`https://${p.link}`" target="_blank" rel="noopener noreferrer">{{ p.link }}</a>
      </div>
    </details>
  </div>
</template>

<script setup>
defineProps({ projects: { type: Array, required: true } })
</script>

<style scoped>
.project-summary {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto 1rem;
  column-gap: var(--gap);
  align-items: baseline;
  padding: 1rem 0;
  list-style: none;
  cursor: pointer;
  transition: color 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}
.project-summary::-webkit-details-marker { display: none; }

.project:first-child > .project-summary { padding-top: 0; }

.project-name {
  font-size: var(--text-lg);
  line-height: 1.35;
}

.project-year {
  grid-column: 2;
  font-size: var(--text-sm);
  font-variant-numeric: tabular-nums;
}

.project-blurb {
  grid-column: 1;
  grid-row: 2;
}

.project-icon {
  grid-column: 3;
  grid-row: 1;
  width: 1rem;
  height: 1rem;
  align-self: center;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.25;
}

.project-icon-bar {
  transform-origin: center;
  transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}
.project[open] .project-icon-bar { transform: scaleY(0); }

.project-detail {
  display: grid;
  gap: 0.75rem;
  justify-items: start;
  padding: 0.5rem calc(var(--gap) + 1rem) 2rem 0;
  overflow-wrap: anywhere;
}

/* Emphasis by subtraction: the project in focus stays black, the rest recede */
.project-list:has(.project[open]) .project:not([open]) > .project-summary:not(:hover, :focus-visible) {
  color: var(--muted);
}

@media (hover: hover) {
  .project-list:has(.project-summary:hover) .project:not([open]) > .project-summary:not(:hover, :focus-visible) {
    color: var(--muted);
  }
}

@media (max-width: 760px) {
  .project-blurb { grid-column: 1 / -1; }
  .project-detail { padding-right: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .project-summary,
  .project-icon-bar { transition: none; }
}
</style>
