<script setup lang="ts">
import { ref } from "vue";
import ImageLightbox from "../../../components/image-lightbox.vue";
import workspaceImage from "/products/peripherals/bolid3.webp";

const alt = "LEGO racing car on the shelf next to the desk";
const viewing = ref<number | null>(null);
</script>

<template>
  <section
    class="flex flex-col items-center justify-center bg-k-light-grey py-12 md:py-16">
    <div
      class="flex w-4/5 max-w-6xl flex-col items-center gap-10 md:w-11/12 md:flex-row md:justify-between md:gap-16 lg:w-4/5">
      <div
        class="flex h-full flex-col items-center justify-center text-center md:w-1/2 md:items-start md:text-start">
        <h3 class="text-4xl font-semibold uppercase text-k-black md:text-5xl">
          What stands on my <br class="hidden xl:inline" />
          <span class="text-k-main-dark">desk</span>
        </h3>
        <p class="mt-6 tracking-wide text-black opacity-70 md:mt-6">
          The tower stands in a Phanteks NV7 case with nine fans and a water
          loop. Next to it are two 25 inch monitors for code and a faster one
          for games, a HyperX microphone and EDIFIER speakers. <br />
          <br />
          The shelf holds what I build away from the screen: LEGO racing cars,
          the bolid from the photo among them. Open any photo to see it in full
          size.
        </p>
      </div>
      <button
        type="button"
        class="group order-first aspect-[4/3] w-full cursor-zoom-in overflow-hidden rounded-md md:order-last md:w-1/2"
        aria-label="Open the photo full screen"
        @click="viewing = 0">
        <img
          loading="lazy"
          class="h-full w-full object-cover object-bottom grayscale transition-all duration-500 group-hover:scale-105 group-hover:grayscale-0 group-focus-visible:grayscale-0"
          :src="workspaceImage"
          :alt="alt" />
      </button>
    </div>
    <ImageLightbox
      :images="[{ src: workspaceImage, alt }]"
      :index="viewing"
      @update:index="viewing = $event"
      @close="viewing = null" />
  </section>
</template>
