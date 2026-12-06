<script setup lang="ts">
import Navigation from "../../components/navigation-global.vue";
import Footer from "../../components/footer-global.vue";
import YmalBoxes from "../../components/ymal-boxes.vue";
import { getComponent } from "../../data/WorkStation-utils";
import ImageLightbox from "../../components/image-lightbox.vue";
import { computed, ref, watch } from "vue";

const props = defineProps<{
  category: string;
  componentId: number;
}>();

let item = computed(() => {
  return getComponent(props.category, props.componentId);
});

/* The main photo and the detail photos form one gallery in the viewer. */
const gallery = computed(() => {
  if (!item.value) return [];
  return [
    { src: item.value.image, alt: item.value.name },
    ...(item.value.detailImages ?? []).map((src, i) => ({
      src,
      alt: `${item.value!.name} detail ${i + 1}`,
    })),
  ];
});

const viewing = ref<number | null>(null);

watch(
  () => props.componentId,
  () => (viewing.value = null),
);
</script>

<template>
  <main id="main-content" tabindex="-1" class="flex h-full w-screen flex-col items-center bg-white">
    <Navigation color="black" />

    <div v-if="item" class="mt-16 flex w-4/5 max-w-6xl flex-col md:mt-32">
      <div class="grid gap-8 md:grid-cols-2 mb-16">
        <button
          type="button"
          class="group relative block overflow-hidden cursor-zoom-in"
          :aria-label="`Open ${item.name} photo full screen`"
          @click="viewing = 0">
          <img
            :src="item.image"
            :alt="item.name"
            class="w-full h-full object-contain filter grayscale transition duration-300 group-hover:grayscale-0 group-focus-visible:grayscale-0" />
          <span
            aria-hidden="true"
            class="pointer-events-none absolute bottom-3 right-3 rounded bg-black/70 px-2 py-1 text-xs font-semibold uppercase text-white opacity-0 transition-opacity group-hover:opacity-100 group-focus-visible:opacity-100">
            Zoom
          </span>
        </button>
        <div class="flex flex-col justify-center">
          <div class="mb-4">
            <span
              v-if="item.type === 'main'"
              class="px-3 py-1 bg-k-main text-k-black text-sm font-semibold rounded mb-4 inline-block">
              MAIN COMPONENT
            </span>
          </div>
          <h1 class="text-4xl font-bold text-k-black mb-2">{{ item.name }}</h1>
          <h2 class="text-2xl font-medium text-k-black opacity-80 mb-4">
            {{ item.model }}
          </h2>
          <p class="text-k-black opacity-70 mb-6">{{ item.description }}</p>

          <div class="bg-k-light-grey p-6">
            <h3 class="text-xl font-semibold text-k-black mb-4">Full Specs:</h3>
            <div class="grid gap-3">
              <div
                v-for="(spec, index) in item.specs"
                :key="index"
                class="flex items-center">
                <span
                  class="w-3 h-3 bg-k-main rounded-full mr-4 flex-shrink-0"></span>
                <span class="text-k-black">{{ spec }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div
        v-if="item.detailImages && item.detailImages.length > 0"
        class="mb-16">
        <h3 class="text-2xl font-bold text-k-black mb-6">Detailed photos</h3>
        <div class="grid gap-4 md:grid-cols-3">
          <button
            v-for="(image, index) in item.detailImages"
            :key="index"
            type="button"
            class="group block overflow-hidden cursor-zoom-in"
            :aria-label="`Open ${item.name} detail ${index + 1} full screen`"
            @click="viewing = index + 1">
            <img
              :src="image"
              :alt="`${item.name} detail ${index + 1}`"
              loading="lazy"
              class="w-full h-64 object-contain filter grayscale transition duration-300 group-hover:grayscale-0 group-focus-visible:grayscale-0" />
          </button>
        </div>
      </div>
    </div>

    <ImageLightbox
      :images="gallery"
      :index="viewing"
      @update:index="viewing = $event"
      @close="viewing = null" />

    <YmalBoxes
      :productCategory="props.category"
      :productId="props.componentId" />
    <Footer />
  </main>
</template>
