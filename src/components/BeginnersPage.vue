<script setup>
import { computed } from 'vue'
import BokehLights from './BokehLights.vue'
import flyer from '../assets/img/beginners-flyer-dec-nl.jpeg'
import { lang, usePageMeta } from '../i18n/index.js'

usePageMeta('beginners')

// The December flyer exists in Dutch only; the alt text follows the site language
const poster = flyer
const posterAlt = computed(() =>
  lang.value === 'nl'
    ? 'Gratis beginnersles Argentijnse tango — Alma del Sur. Zondag 20 december, 14.30–15.30 uur, Willem de Zwijgerkerk, Olympiaweg 14, Amsterdam-Zuid. Daarna gratis toegang tot de salon.'
    : 'Free beginners class Argentine tango — Alma del Sur. Sunday 20 December, 14:30–15:30, Willem de Zwijgerkerk, Olympiaweg 14, Amsterdam-Zuid. Free entry to the salon afterwards.',
)
</script>

<template>
  <main class="beginners">
    <BokehLights :seed="8" :count="8" />

    <div class="beginners-inner">
      <a href="../" class="beginners-back">← Tango <span>11</span> · Alma del Sur</a>

      <img
        class="beginners-poster"
        :src="poster"
        :alt="posterAlt"
      />
    </div>
  </main>
</template>

<style scoped>
.beginners {
  position: relative;
  min-height: 100svh;
  overflow: hidden;
  padding: 2rem 0 3rem;
}

.beginners-inner {
  position: relative;
  width: min(34rem, 100% - 3rem);
  margin-inline: auto;
}

.beginners-back {
  display: inline-block;
  font-family: var(--font-display);
  font-size: 1.15rem;
  color: var(--text-muted);
  margin-bottom: 1.5rem;
}

.beginners-back:hover {
  color: var(--gold-bright);
}

.beginners-back span {
  color: var(--gold);
}

.beginners-poster {
  width: 100%;
  border-radius: var(--radius);
  border: 1px solid var(--line-strong);
  box-shadow: 0 24px 80px rgba(0, 0, 0, 0.55);
}
</style>
