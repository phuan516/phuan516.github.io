<template>
  <dialog
    ref="dialog"
    class="viewer"
    :aria-label="project ? `${project.name} screenshots` : 'Screenshots'"
    @close="onClose"
    @click.self="dialog.close()"
    @keydown.left.prevent="step(-1)"
    @keydown.right.prevent="step(1)"
  >
    <template v-if="shot">
      <div class="viewer-bar">
        <p>
          {{ project.name }}
          <span class="muted viewer-count">{{ index + 1 }} of {{ project.shots.length }}</span>
        </p>
        <button class="link link--quiet link--target" @click="dialog.close()">Close</button>
      </div>
      <img
        :key="shot.file"
        class="viewer-image"
        :src="`./projects/${shot.file}.webp`"
        :alt="`${project.name}: ${shot.label}`"
        @click="dialog.close()"
      />
      <div class="viewer-bar">
        <p class="muted" aria-live="polite">{{ shot.label }}</p>
        <p v-if="project.shots.length > 1" class="viewer-steps">
          <button class="link link--quiet link--target" @click="step(-1)">Previous</button>
          <button class="link link--quiet link--target" @click="step(1)">Next</button>
        </p>
      </div>
    </template>
  </dialog>
</template>

<script setup>
import { computed, ref } from 'vue'

const dialog = ref(null)
const project = ref(null)
const index = ref(0)
const shot = computed(() => project.value?.shots[index.value])

function open(p, i) {
  project.value = p
  index.value = i
  dialog.value.showModal()
  // The viewer covers the screen: hold the page still behind it, as the section menu does
  document.documentElement.style.overflow = 'hidden'
}

function step(by) {
  const n = project.value.shots.length
  index.value = (index.value + by + n) % n
}

function onClose() {
  document.documentElement.style.overflow = ''
}

defineExpose({ open })
</script>

<style scoped>
.viewer {
  width: 100%;
  max-width: none;
  height: 100dvh;
  max-height: none;
  margin: 0;
  padding: 0 var(--gutter);
  border: 0;
  background: var(--bg);
  color: var(--ink);
  display: none;
  grid-template-rows: auto minmax(0, 1fr) auto;
  justify-items: center;
  align-items: center;
}
.viewer[open] {
  display: grid;
  animation: viewer-in var(--dur) var(--ease-out);
}
.viewer::backdrop { background: var(--bg); }

.viewer-bar {
  justify-self: stretch;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: var(--gap);
  min-height: 4rem;
  font-size: var(--text-sm);
}

.viewer-count {
  margin-left: 0.75rem;
  font-variant-numeric: tabular-nums;
}

.viewer-steps {
  display: flex;
  gap: 1.5rem;
  flex: none;
}

/* Fit the whole shot on screen at its own shape, never larger than it was captured */
.viewer-image {
  max-width: 100%;
  max-height: 100%;
  width: auto;
  height: auto;
  min-height: 0;
  cursor: zoom-out;
  outline: 1px solid color-mix(in srgb, var(--ink) 10%, transparent);
  outline-offset: -1px;
  animation: viewer-image-in var(--dur-slow) var(--ease-out);
}

@keyframes viewer-in { from { opacity: 0; } }
@keyframes viewer-image-in { from { opacity: 0; transform: scale(0.98); } }

@media (prefers-reduced-motion: reduce) {
  .viewer[open],
  .viewer-image { animation: none; }
}
</style>
