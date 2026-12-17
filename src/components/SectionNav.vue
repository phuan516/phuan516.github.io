<template>
  <nav
    ref="nav"
    :class="['section-nav', { 'section-nav--shown': shown, 'section-nav--open': open }]"
    aria-label="Sections"
    :inert="!shown"
    @keydown.esc="close(true)"
  >
    <div class="section-nav-bar">
      <p class="section-nav-current">
        <span class="visually-hidden">Current section: </span>
        <span class="section-nav-current-mask">
          <Transition :name="`label-${direction}`">
            <span :key="activeLabel" class="section-nav-current-label">{{ activeLabel }}</span>
          </Transition>
        </span>
      </p>
      <button
        ref="toggle"
        class="link link--quiet link--target section-nav-toggle"
        :aria-expanded="open"
        aria-controls="section-nav-list"
        @click="open = !open"
      >{{ open ? 'Close' : 'Sections' }}</button>
    </div>
    <ul id="section-nav-list" class="section-nav-list">
      <li v-for="(s, i) in sections" :key="s.id" :style="{ '--i': i }">
        <a
          :href="`#${s.id}`"
          :class="['link--quiet', 'link--target', { 'section-nav-link--active': active === s.id }]"
          :aria-current="active === s.id ? 'location' : null"
          @click="close(false)"
        >{{ s.label }}</a>
      </li>
      <li class="section-nav-theme" :style="{ '--i': sections.length }">
        <button
          class="link link--quiet link--target"
          :aria-label="`Switch to ${other.toLowerCase()} theme`"
          @click="$emit('toggle-theme', $event.currentTarget)"
        >{{ other }}</button>
      </li>
    </ul>
  </nav>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import { sections } from '../sections.js'
import { resume } from '../content.js'

const props = defineProps({ theme: { type: String, required: true } })
defineEmits(['toggle-theme'])

const other = computed(() => (props.theme === 'dark' ? 'Light' : 'Dark'))
const nav = ref(null)
const toggle = ref(null)
const shown = ref(false)
const open = ref(false)
const active = ref(null)
// Above the first section the bar reads as a site header
const activeLabel = computed(() => sections.find((s) => s.id === active.value)?.label ?? resume.name)

// The section name rolls the way the page moved: up when reading on, down when going back
const direction = ref('next')
const indexOf = (id) => sections.findIndex((s) => s.id === id)
watch(active, (id, prev) => {
  direction.value = indexOf(id) > indexOf(prev) ? 'next' : 'prev'
})

// Must match the media query in the styles below
const sideLayout = matchMedia('(min-width: 761px) and (min-height: 560px)')

function update() {
  // Side layout waits until the hero facts have scrolled up past the menu's top-left spot;
  // the phone bar is the site header, so it always shows
  const facts = document.querySelector('.hero-facts')
  shown.value = !sideLayout.matches || (!!facts && facts.getBoundingClientRect().bottom < nav.value.getBoundingClientRect().top)

  const line = innerHeight * 0.35
  let current = null
  for (const s of sections) {
    const el = document.getElementById(s.id)
    if (el && el.getBoundingClientRect().top <= line) current = s.id
  }
  if (innerHeight + scrollY >= document.documentElement.scrollHeight - 2) current = sections.at(-1).id
  active.value = current
}

let frame = 0
function onScroll() {
  if (open.value) return
  cancelAnimationFrame(frame)
  frame = requestAnimationFrame(update)
}

function close(returnFocus) {
  if (!open.value) return
  open.value = false
  if (returnFocus) toggle.value.focus()
}

function onPointerDown(e) {
  if (!nav.value.contains(e.target)) close(false)
}

function onLayoutChange() {
  close(false)
  onScroll()
}

// The open phone menu covers the screen: hold the page still and out of reach behind it
watch(open, (isOpen) => {
  document.documentElement.style.overflow = isOpen ? 'hidden' : ''
  for (const el of nav.value.parentElement.children) if (el !== nav.value) el.inert = isOpen
  if (isOpen) addEventListener('pointerdown', onPointerDown)
  else removeEventListener('pointerdown', onPointerDown)
})

onMounted(() => {
  update()
  addEventListener('scroll', onScroll, { passive: true })
  addEventListener('resize', onScroll)
  sideLayout.addEventListener('change', onLayoutChange)
})

onUnmounted(() => {
  removeEventListener('scroll', onScroll)
  removeEventListener('resize', onScroll)
  removeEventListener('pointerdown', onPointerDown)
  sideLayout.removeEventListener('change', onLayoutChange)
  cancelAnimationFrame(frame)
  open.value = false
})
</script>

<style scoped>
.section-nav {
  position: fixed;
  z-index: 2;
  font-size: var(--text-sm);
  color: var(--muted);
  visibility: hidden;
  transition: visibility 0s linear var(--dur);
}

.section-nav--shown {
  visibility: visible;
  transition: visibility 0s;
}

.section-nav a,
.section-nav button {
  transition:
    color var(--dur) var(--ease-out),
    background-size var(--dur) var(--ease-out);
}
.section-nav a:hover,
.section-nav button:hover { color: var(--ink); }

.section-nav-link--active {
  color: var(--ink);
  background-size: 100% 1px, 0% 1px;
}

/* Side layout: a vertical index pinned to the top of the left column,
   first item level with the section headings (2rem down, less the link's hit padding) */
@media (min-width: 761px) and (min-height: 560px) {
  .section-nav {
    left: max(var(--gutter), calc((100% - 75rem) / 2));
    top: calc(2rem - 0.625rem);
  }

  .section-nav-bar { display: none; }

  .section-nav-list { display: grid; }
  .section-nav-theme { margin-top: 0.75rem; }

  .section-nav li {
    opacity: 0;
    transform: translateX(-0.75rem);
    transition:
      opacity var(--dur-fast) var(--ease-out),
      transform var(--dur-fast) var(--ease-out);
  }

  .section-nav--shown li {
    opacity: 1;
    transform: none;
    transition:
      opacity var(--dur) var(--ease-out) calc(var(--i) * 30ms),
      transform var(--dur-slow) var(--ease-out) calc(var(--i) * 30ms);
  }
}

/* Phone and short screens: a slim bar naming the current section; Sections opens the full list */
@media not ((min-width: 761px) and (min-height: 560px)) {
  .section-nav {
    top: 0;
    left: 0;
    right: 0;
    background: var(--bg);
    transform: translateY(-100%);
    transition:
      transform var(--dur-fast) var(--ease-out),
      visibility 0s linear var(--dur-fast);
  }

  .section-nav--shown {
    transform: none;
    transition:
      transform var(--dur) var(--ease-out),
      visibility 0s;
  }

  .section-nav--open {
    bottom: 0;
    overflow-y: auto;
    overscroll-behavior: contain;
  }

  .section-nav-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: var(--gap);
    height: var(--bar-h);
    padding: 0 var(--gutter);
  }

  .section-nav-current {
    color: var(--ink);
    transition: opacity var(--dur-fast) var(--ease-out);
  }
  .section-nav--open .section-nav-current { opacity: 0; }

  /* Old and new names share one grid cell, clipped like the headline lines */
  .section-nav-current-mask {
    display: grid;
    overflow: clip;
    padding-block: 0.1em;
  }
  .section-nav-current-label { grid-area: 1 / 1; }

  .label-next-enter-active,
  .label-prev-enter-active {
    transition:
      transform var(--dur-slow) var(--ease-out),
      opacity var(--dur-slow) var(--ease-out);
  }
  .label-next-leave-active,
  .label-prev-leave-active {
    transition:
      transform var(--dur-fast) var(--ease-out),
      opacity var(--dur-fast) var(--ease-out);
  }

  .label-next-enter-from,
  .label-prev-leave-to { transform: translateY(100%); opacity: 0; }
  .label-next-leave-to,
  .label-prev-enter-from { transform: translateY(-100%); opacity: 0; }

  .section-nav-list {
    display: none;
    padding: 1.5rem var(--gutter) 2.5rem;
    font-size: var(--text-lg);
  }

  .section-nav--open .section-nav-list { display: grid; }
  .section-nav--open li { animation: menu-item-in var(--dur-slow) var(--ease-out) calc(var(--i) * 30ms) both; }
  .section-nav-theme {
    margin-top: 1rem;
    font-size: var(--text-sm);
  }
}

@keyframes menu-item-in {
  from {
    opacity: 0;
    transform: translateY(-0.5rem);
  }
}

@media (prefers-reduced-motion: reduce) {
  .section-nav,
  .section-nav--shown {
    transform: none;
    opacity: 0;
    transition: opacity var(--dur-fast) linear, visibility 0s;
  }
  .section-nav--shown { opacity: 1; }

  .section-nav li,
  .section-nav--shown li { transform: none; }
  .section-nav--open li { animation-name: menu-item-fade; }

  .label-next-enter-from,
  .label-next-leave-to,
  .label-prev-enter-from,
  .label-prev-leave-to { transform: none; }
}

@keyframes menu-item-fade {
  from { opacity: 0; }
}
</style>
