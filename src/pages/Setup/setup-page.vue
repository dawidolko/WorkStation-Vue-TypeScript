<script setup lang="ts">
import { ref } from "vue";
import ImageLightbox from "../../components/image-lightbox.vue";
import Navigation from "../../components/navigation-global.vue";
import Footer from "../../components/footer-global.vue";
import setupMainImage from "/products/workspace/mystation-3.webp";
import setupSideImage from "/products/workspace/mystation-1.webp";
import setupTopImage from "/products/workspace/mystation-2.webp";
import setupCloseImage from "/products/workspace/mystation-3.webp";

const photos = [
  { src: setupMainImage, alt: "Main setup view" },
  { src: setupSideImage, alt: "Side view" },
  { src: setupTopImage, alt: "Top view" },
  { src: setupCloseImage, alt: "Close up" },
];
const viewing = ref<number | null>(null);
</script>

<template>
  <Navigation color="black" />
  <section aria-label="Page introduction" class="flex w-full flex-col items-center bg-black lg:rounded-b-lg">
    <div
      class="my-8 flex w-4/5 max-w-6xl flex-col items-center justify-center lg:my-12">
      <h1
        class="text-4xl font-semibold uppercase tracking-wider text-white antialiased">
        Setup Overview
      </h1>
    </div>
  </section>
  <main id="main-content" tabindex="-1"
    class="main-container flex h-full w-screen flex-col items-center bg-white">
    <section
      class="flex w-full flex-col items-center bg-white py-12">
      <div class="w-4/5 max-w-6xl">
        <div class="grid gap-8 md:grid-cols-2">
        <div>
          <h2 class="text-3xl font-bold text-k-black mb-4">My WorkStation</h2>
          <p class="text-black opacity-70 mb-6">
            Welcome to my complete gaming and work station. This is where
            passion for technology meets functionality. Every element has been
            carefully selected to ensure maximum performance and comfort during
            long work and gaming sessions.
          </p>
          <p class="text-black opacity-70">
            The setup consists of a powerful PC with Ryzen 7 5800X and RX
            9070 XT, MacBook Pro M3 for mobile work, three monitors for maximum
            productivity, and professional audio equipment from EDIFIER and
            HyperX.
          </p>
        </div>
        <div class="overflow-hidden">
          <button type="button" class="block h-full w-full cursor-zoom-in overflow-hidden" aria-label="Open the photo full screen: main setup view" @click="viewing = 0">
          <img
            :src="setupMainImage"
            alt="Main setup view"
            class="w-full h-full object-cover grayscale hover:grayscale-0 transition-all duration-500 transform hover:scale-105 shadow-lg" />
          </button>
        </div>
      </div>
      </div>
    </section>

    <section
      class="flex w-full flex-col items-center bg-k-light-grey py-12">
      <div class="w-4/5 max-w-6xl">
      <h2 class="text-3xl font-bold text-k-black mb-8 text-center">
        Different Perspectives
      </h2>
      <div class="grid gap-8 md:grid-cols-3">
        <div class="overflow-hidden group">
          <button type="button" class="block w-full cursor-zoom-in overflow-hidden" aria-label="Open the photo full screen: side view" @click="viewing = 1">
          <img
            :src="setupSideImage"
            alt="Side view"
            class="w-full h-64 object-cover grayscale hover:grayscale-0 transition-all duration-500 transform hover:scale-105 shadow-lg hover:shadow-xl" />
          </button>
          <div
            class="p-4 bg-k-grey group-hover:bg-k-main transition-colors duration-300">
            <h3 class="font-semibold text-k-black">Side View</h3>
            <p class="text-sm text-k-black opacity-70">
              Side perspective showing monitor layout
            </p>
          </div>
        </div>
        <div class="overflow-hidden group">
          <button type="button" class="block w-full cursor-zoom-in overflow-hidden" aria-label="Open the photo full screen: top view" @click="viewing = 2">
          <img
            :src="setupTopImage"
            alt="Top view"
            class="w-full h-64 object-cover grayscale hover:grayscale-0 transition-all duration-500 transform hover:scale-105 shadow-lg hover:shadow-xl" />
          </button>
          <div
            class="p-4 bg-k-grey group-hover:bg-k-main transition-colors duration-300">
            <h3 class="font-semibold text-k-black">Top View</h3>
            <p class="text-sm text-k-black opacity-70">
              Desk space organization
            </p>
          </div>
        </div>
        <div class="overflow-hidden group">
          <button type="button" class="block w-full cursor-zoom-in overflow-hidden" aria-label="Open the photo full screen: close up" @click="viewing = 3">
          <img
            :src="setupCloseImage"
            alt="Close up"
            class="w-full h-64 object-cover grayscale hover:grayscale-0 transition-all duration-500 transform hover:scale-105 shadow-lg hover:shadow-xl" />
          </button>
          <div
            class="p-4 bg-k-grey group-hover:bg-k-main transition-colors duration-300">
            <h3 class="font-semibold text-k-black">Details</h3>
            <p class="text-sm text-k-black opacity-70">
              Peripherals and setup details
            </p>
          </div>
        </div>
      </div>
      </div>
    </section>

    <section
      class="flex w-full flex-col items-center bg-white py-12">
      <div class="w-4/5 max-w-6xl">
      <h2 class="text-3xl font-bold text-k-black mb-8 text-center">
        Key Components
      </h2>
      <div class="grid gap-6 md:grid-cols-2">
        <div
          class="p-6 bg-k-grey hover:bg-k-main transition-colors duration-300 cursor-pointer group">
          <h3
            class="text-xl font-semibold text-k-black mb-3 transition-transform duration-300 group-hover:scale-[1.02]">
            Gaming PC
          </h3>
          <p
            class="text-k-black opacity-70 transition-transform duration-300 group-hover:scale-[1.02]">
            Heart of the setup - Ryzen 7 5800X, RX 9070 XT, 64GB RAM in Phanteks
            NV7 case
          </p>
        </div>
        <div
          class="p-6 bg-k-grey hover:bg-k-main transition-colors duration-300 cursor-pointer group">
          <h3
            class="text-xl font-semibold text-k-black mb-3 transition-transform duration-300 group-hover:scale-[1.02]">
            MacBook Pro M3
          </h3>
          <p
            class="text-k-black opacity-70 transition-transform duration-300 group-hover:scale-[1.02]">
            16" laptop with M3 chip and 18GB RAM for mobile work and development
          </p>
        </div>
        <div
          class="p-6 bg-k-grey hover:bg-k-main transition-colors duration-300 cursor-pointer group">
          <h3
            class="text-xl font-semibold text-k-black mb-3 transition-transform duration-300 group-hover:scale-[1.02]">
            Triple Monitor
          </h3>
          <p
            class="text-k-black opacity-70 transition-transform duration-300 group-hover:scale-[1.02]">
            2x IIYAMA 75Hz + HP 144Hz for maximum productivity
          </p>
        </div>
        <div
          class="p-6 bg-k-grey hover:bg-k-main transition-colors duration-300 cursor-pointer group">
          <h3
            class="text-xl font-semibold text-k-black mb-3 transition-transform duration-300 group-hover:scale-[1.02]">
            Ergonomics
          </h3>
          <p
            class="text-k-black opacity-70 transition-transform duration-300 group-hover:scale-[1.02]">
            Custom desk with height adjustment and ergonomic chair
          </p>
        </div>
      </div>
      </div>
    </section>

    <ImageLightbox
      :images="photos"
      :index="viewing"
      @update:index="viewing = $event"
      @close="viewing = null" />
    <Footer />
  </main>
</template>
