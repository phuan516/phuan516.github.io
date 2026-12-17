<template>
  <section :id="id" class="section grid" :aria-labelledby="`${id}-heading`">
    <h2 :id="`${id}-heading`" class="section-heading">{{ label }}</h2>
    <div class="section-body"><slot /></div>
  </section>
</template>

<script setup>
defineProps({ id: { type: String, required: true }, label: { type: String, required: true } })
</script>

<style scoped>
.section {
  padding-top: 2rem;
  margin-bottom: calc(var(--gap-section) - 2rem);
}

.section-heading {
  position: sticky;
  top: calc(2rem + var(--bar-h, 0px));
  align-self: start;
  font-size: var(--text-xl);
  line-height: 1;
}

.section-body {
  min-width: 0;
  max-width: 44rem;
}

@media (max-width: 760px) {
  .section-heading {
    position: static;
    margin-bottom: 2.5rem;
  }
}

/* With the side menu showing where you are, headings move above their content
   so the left column belongs to the menu alone (matches SectionNav's media query) */
@media (min-width: 761px) and (min-height: 560px) {
  .section-heading,
  .section-body { grid-column: 2; }

  .section-heading {
    position: static;
    margin-bottom: 2.5rem;
  }
}
</style>
