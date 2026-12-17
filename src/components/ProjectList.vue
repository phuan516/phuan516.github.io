<template>
  <ul :class="['project-list', { 'project-list--focus': openName }]">
    <li v-for="p in projects" :key="p.name" :class="['project', { 'project--open': openName === p.name }]">
      <div class="project-head">
        <h3 class="project-name">{{ p.name }}</h3>
        <span class="project-year">{{ p.year }}</span>
        <button
          class="project-toggle"
          :aria-expanded="openName === p.name"
          :aria-controls="detailId(p)"
          :aria-label="`More about ${p.name}`"
          @click="$emit('toggle', p.name)"
        >
          <svg class="project-icon" viewBox="0 0 16 16" aria-hidden="true">
            <path d="M2 8h12" />
            <path class="project-icon-bar" d="M8 2v12" />
          </svg>
        </button>
      </div>
      <p class="project-blurb">{{ p.blurb }}</p>
      <p class="project-links">
        <a v-if="p.site" :href="`https://${p.site}`" target="_blank" rel="noopener noreferrer">Live site</a>
        <a v-if="p.link" :href="`https://${p.link}`" target="_blank" rel="noopener noreferrer">GitHub</a>
        <span v-if="!p.site && !p.link" class="muted">{{ p.status }}</span>
      </p>
      <div v-show="openName === p.name" :id="detailId(p)" class="project-detail">
        <p>{{ p.detail }}</p>
        <p class="muted">{{ p.stack.join(', ') }}</p>
        <p v-if="p.site || p.link" class="muted">{{ p.status }}</p>
      </div>
    </li>
  </ul>
</template>

<script setup>
defineProps({
  projects: { type: Array, required: true },
  openName: { type: String, default: null },
})
defineEmits(['toggle'])

const detailId = (p) => `project-${p.name.toLowerCase().replace(/[^a-z0-9]+/g, '-')}`
</script>

<style scoped>
.project-list {
  display: grid;
  gap: 2.25rem;
}

.project {
  transition: color 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.project-head {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto auto;
  column-gap: var(--gap);
  align-items: baseline;
}

.project-name {
  font-size: var(--text-lg);
  line-height: 1.35;
}

.project-year {
  font-size: var(--text-sm);
  font-variant-numeric: tabular-nums;
}

.project-toggle {
  align-self: center;
  display: grid;
  place-items: center;
  width: 2.75rem;
  height: 2.75rem;
  margin: -0.875rem -0.875rem -0.875rem 0;
}

.project-icon {
  width: 1rem;
  height: 1rem;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.25;
}

.project-icon-bar {
  transform-origin: center;
  transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}
.project--open .project-icon-bar { transform: scaleY(0); }

.project-blurb { padding-right: calc(var(--gap) + 1rem); }

.project-links {
  display: flex;
  flex-wrap: wrap;
  column-gap: 1.5rem;
  margin-top: var(--gap-tight);
  font-size: var(--text-sm);
}

.project-detail {
  display: grid;
  gap: 0.75rem;
  padding: var(--gap) calc(var(--gap) + 1rem) 0.5rem 0;
}

/* Emphasis by subtraction: the open project stays black, the rest recede */
.project-list--focus .project:not(.project--open):not(:hover, :focus-within) {
  color: var(--muted);
}

@media (max-width: 760px) {
  .project-blurb,
  .project-detail { padding-right: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .project,
  .project-icon-bar { transition: none; }
}
</style>
