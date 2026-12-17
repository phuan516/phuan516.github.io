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
        <a v-if="p.site" :href="`https://${p.site}`" class="link--target" target="_blank" rel="noopener noreferrer">Live site</a>
        <a v-if="p.link" :href="`https://${p.link}`" class="link--target" target="_blank" rel="noopener noreferrer">GitHub</a>
        <span v-if="!p.site && !p.link" class="muted">{{ p.status }}</span>
      </p>
      <div :id="detailId(p)" class="project-detail">
        <div class="project-detail-inner">
          <p>{{ p.detail }}</p>
          <p class="muted">{{ p.stack.join(', ') }}</p>
          <p v-if="p.site || p.link" class="muted">{{ p.status }}</p>
        </div>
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
  transition: color var(--dur) var(--ease-out);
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
  border-radius: 50%;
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
  transition: transform var(--dur-slow) var(--ease-out);
}
.project-toggle:hover .project-icon { transform: rotate(90deg); }
.project--open .project-icon { transform: rotate(180deg); }

.project-icon-bar {
  transform-origin: center;
  transition: transform var(--dur-slow) var(--ease-out);
}
.project--open .project-icon-bar { transform: scaleY(0); }

.project-blurb { padding-right: calc(var(--gap) + 1rem); }

.project-links {
  display: flex;
  flex-wrap: wrap;
  column-gap: 1.5rem;
  /* Links carry 0.625rem hit padding; pull the row back so it sits where the text would */
  margin-block: calc(var(--gap-tight) - 0.625rem) -0.625rem;
  font-size: var(--text-sm);
}
.project-links > span { padding-block: 0.625rem; }

/* Closed rows keep the description in the DOM at zero height, so opening can slide */
.project-detail {
  display: grid;
  grid-template-rows: 0fr;
  visibility: hidden;
  opacity: 0;
  transition:
    grid-template-rows var(--dur) var(--ease-out),
    opacity var(--dur-fast) var(--ease-out),
    visibility 0s linear var(--dur);
}

.project--open .project-detail {
  grid-template-rows: 1fr;
  visibility: visible;
  opacity: 1;
  transition:
    grid-template-rows var(--dur-slow) var(--ease-out),
    opacity var(--dur-slow) var(--ease-out) 0.08s,
    visibility 0s;
}

.project-detail-inner {
  display: grid;
  gap: 0.75rem;
  min-height: 0;
  overflow: hidden;
  padding-right: calc(var(--gap) + 1rem);
}
.project-detail-inner > :first-child { margin-top: var(--gap); }
.project-detail-inner > :last-child { margin-bottom: 0.5rem; }

/* Emphasis by subtraction: the open project stays black, the rest recede */
.project-list--focus .project:not(.project--open):not(:hover, :focus-within) {
  color: var(--muted);
}

@media (max-width: 760px) {
  .project-blurb,
  .project-detail-inner { padding-right: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .project-icon,
  .project-icon-bar { transition: none; }
  .project-detail,
  .project--open .project-detail {
    transition: opacity var(--dur-fast) linear, visibility 0s;
  }
}
</style>
