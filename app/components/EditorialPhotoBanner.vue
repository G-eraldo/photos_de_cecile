<script setup>
defineProps({
  src: { type: String, required: true },
  alt: { type: String, required: true },
  position: { type: String, default: 'center' },
})
</script>

<template>
  <section class="h-[52svh] min-h-96 max-h-168 overflow-hidden bg-[#e6dfdd]">
    <NuxtImg :src="src" format="webp" :width="1800" :height="900" :alt="alt" loading="eager" fetchpriority="high"
      sizes="sm:860px md:100vw lg:100vw xl:100vw 2xl:100vw" :preload="{ fetchPriority: 'high' }"
      decoding="async" class="h-full w-full object-cover" :style="{ objectPosition: position }" />
  </section>
</template>
