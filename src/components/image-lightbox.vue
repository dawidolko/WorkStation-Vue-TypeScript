<!--
  Full-screen photo viewer for the product page.

  Opens on one image of a gallery and lets the visitor browse the rest
  (arrows, swipe, ←/→), zoom (wheel, pinch, double click, +/− buttons,
  keys + and −) and drag the zoomed photo around. Esc or the backdrop
  closes it and focus returns to the photo that opened it.
-->
<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, ref, watch } from "vue";

const props = defineProps<{
  images: { src: string; alt: string }[];
  index: number | null;
}>();

const emit = defineEmits<{
  (e: "close"): void;
  (e: "update:index", value: number): void;
}>();

const MIN = 1;
const MAX = 4;

const dialog = ref<HTMLElement | null>(null);
const stage = ref<HTMLElement | null>(null);
const scale = ref(1);
const x = ref(0);
const y = ref(0);
const dragging = ref(false);

const open = computed(() => props.index !== null && props.images.length > 0);
const current = computed(() =>
  props.index === null ? null : props.images[props.index],
);

const pointers = new Map<number, { x: number; y: number }>();
let pinchStart = 0;
let pinchScale = 1;
let swipeStartX = 0;
let lastTap = 0;
let opener: HTMLElement | null = null;

function reset() {
  scale.value = 1;
  x.value = 0;
  y.value = 0;
}

function clamp() {
  const el = stage.value;
  if (!el || scale.value <= 1) {
    x.value = 0;
    y.value = 0;
    return;
  }
  const maxX = (el.clientWidth * (scale.value - 1)) / 2;
  const maxY = (el.clientHeight * (scale.value - 1)) / 2;
  x.value = Math.min(maxX, Math.max(-maxX, x.value));
  y.value = Math.min(maxY, Math.max(-maxY, y.value));
}

/*
  Zoom towards a point (client coordinates) so the spot under the
  cursor stays put instead of the photo jumping to its centre.
*/
function zoomTo(next: number, cx?: number, cy?: number) {
  const el = stage.value;
  const target = Math.min(MAX, Math.max(MIN, next));
  if (el && cx !== undefined && cy !== undefined) {
    const r = el.getBoundingClientRect();
    const px = cx - (r.left + r.width / 2);
    const py = cy - (r.top + r.height / 2);
    const k = target / scale.value;
    x.value = px - (px - x.value) * k;
    y.value = py - (py - y.value) * k;
  }
  scale.value = target;
  clamp();
}

function go(step: number) {
  if (props.index === null) return;
  const n = props.images.length;
  emit("update:index", (props.index + step + n) % n);
}

function close() {
  emit("close");
}

function onWheel(e: WheelEvent) {
  e.preventDefault();
  zoomTo(scale.value * (e.deltaY < 0 ? 1.15 : 1 / 1.15), e.clientX, e.clientY);
}

function onDblClick(e: MouseEvent) {
  if (scale.value > 1) reset();
  else zoomTo(2.5, e.clientX, e.clientY);
}

function distance() {
  const [a, b] = [...pointers.values()];
  return Math.hypot(a.x - b.x, a.y - b.y);
}

function onPointerDown(e: PointerEvent) {
  (e.currentTarget as HTMLElement).setPointerCapture(e.pointerId);
  pointers.set(e.pointerId, { x: e.clientX, y: e.clientY });
  if (pointers.size === 2) {
    pinchStart = distance();
    pinchScale = scale.value;
  } else {
    swipeStartX = e.clientX;
    dragging.value = true;
    /* Touch screens have no double click, so a double tap stands in for it. */
    if (e.pointerType === "touch") {
      const now = Date.now();
      if (now - lastTap < 300) onDblClick(e);
      lastTap = now;
    }
  }
}

function onPointerMove(e: PointerEvent) {
  const prev = pointers.get(e.pointerId);
  if (!prev) return;
  pointers.set(e.pointerId, { x: e.clientX, y: e.clientY });
  if (pointers.size === 2) {
    scale.value = Math.min(MAX, Math.max(MIN, (pinchScale * distance()) / pinchStart));
    clamp();
  } else if (scale.value > 1) {
    x.value += e.clientX - prev.x;
    y.value += e.clientY - prev.y;
    clamp();
  }
}

function onPointerUp(e: PointerEvent) {
  pointers.delete(e.pointerId);
  if (pointers.size === 0) {
    dragging.value = false;
    /*
      Swipe only when unzoomed: a zoomed photo uses the same gesture to pan.
    */
    const dx = e.clientX - swipeStartX;
    if (scale.value === 1 && e.pointerType !== "mouse" && Math.abs(dx) > 60) {
      go(dx < 0 ? 1 : -1);
    }
  }
}

function onKey(e: KeyboardEvent) {
  if (!open.value) return;
  if (e.key === "Escape") close();
  else if (e.key === "ArrowRight") go(1);
  else if (e.key === "ArrowLeft") go(-1);
  else if (e.key === "+" || e.key === "=") zoomTo(scale.value * 1.25);
  else if (e.key === "-") zoomTo(scale.value / 1.25);
  else if (e.key === "0") reset();
  else if (e.key === "Tab") trapFocus(e);
  else return;
  if (e.key !== "Tab") e.preventDefault();
}

function trapFocus(e: KeyboardEvent) {
  const items = dialog.value?.querySelectorAll<HTMLElement>("button");
  if (!items || items.length === 0) return;
  const first = items[0];
  const last = items[items.length - 1];
  if (e.shiftKey && document.activeElement === first) {
    last.focus();
    e.preventDefault();
  } else if (!e.shiftKey && document.activeElement === last) {
    first.focus();
    e.preventDefault();
  }
}

watch(
  () => props.index,
  async (value, old) => {
    reset();
    if (value !== null) {
      await nextTick();
      dialog.value
        ?.querySelector(`[data-thumb="${value}"]`)
        ?.scrollIntoView({ block: "nearest", inline: "center" });
    }
    if (value !== null && old === null) {
      opener = document.activeElement as HTMLElement | null;
      document.documentElement.style.overflow = "hidden";
      window.addEventListener("keydown", onKey);
      await nextTick();
      dialog.value?.querySelector<HTMLElement>("[data-autofocus]")?.focus();
    } else if (value === null && old !== null) {
      document.documentElement.style.overflow = "";
      window.removeEventListener("keydown", onKey);
      opener?.focus();
    }
  },
);

onBeforeUnmount(() => {
  document.documentElement.style.overflow = "";
  window.removeEventListener("keydown", onKey);
});
</script>

<template>
  <Teleport to="body">
    <div
      v-if="open && current"
      ref="dialog"
      role="dialog"
      aria-modal="true"
      :aria-label="`Photo ${props.index! + 1} of ${props.images.length}: ${current.alt}`"
      class="lightbox fixed inset-0 flex flex-col text-white"
      @click.self="close">
      <div class="flex items-center justify-between gap-2 p-3 md:p-4">
        <p class="text-sm opacity-80" aria-live="polite">
          {{ props.index! + 1 }} / {{ props.images.length }}
        </p>
        <div class="flex items-center gap-1">
          <button
            type="button"
            class="lb-btn"
            aria-label="Zoom out"
            :disabled="scale <= MIN"
            @click="zoomTo(scale / 1.25)">
            −
          </button>
          <span class="w-14 text-center text-sm tabular-nums">{{ Math.round(scale * 100) }}%</span>
          <button
            type="button"
            class="lb-btn"
            aria-label="Zoom in"
            :disabled="scale >= MAX"
            @click="zoomTo(scale * 1.25)">
            +
          </button>
          <button type="button" class="lb-btn" aria-label="Fit photo to screen" @click="reset">
            Fit
          </button>
          <button
            type="button"
            class="lb-btn ml-2"
            aria-label="Close"
            data-autofocus
            @click="close">
            ✕
          </button>
        </div>
      </div>

      <div
        ref="stage"
        class="relative flex-1 touch-none select-none overflow-hidden"
        :class="scale > 1 ? (dragging ? 'cursor-grabbing' : 'cursor-grab') : 'cursor-zoom-in'"
        @wheel="onWheel"
        @dblclick="onDblClick"
        @pointerdown="onPointerDown"
        @pointermove="onPointerMove"
        @pointerup="onPointerUp"
        @pointercancel="onPointerUp">
        <img
          :key="current.src"
          :src="current.src"
          :alt="current.alt"
          draggable="false"
          class="absolute inset-0 m-auto max-h-full max-w-full object-contain p-2 md:p-8"
          :class="dragging ? '' : 'transition-transform duration-150 motion-reduce:transition-none'"
          :style="{ transform: `translate(${x}px, ${y}px) scale(${scale})` }" />

        <template v-if="props.images.length > 1">
          <button
            type="button"
            class="lb-btn lb-nav left-2 md:left-4"
            aria-label="Previous photo"
            @pointerdown.stop
            @click="go(-1)">
            ‹
          </button>
          <button
            type="button"
            class="lb-btn lb-nav right-2 md:right-4"
            aria-label="Next photo"
            @pointerdown.stop
            @click="go(1)">
            ›
          </button>
        </template>
      </div>

      <div
        v-if="props.images.length > 1"
        class="overflow-x-auto p-3 md:p-4">
        <div class="mx-auto flex w-max gap-2">
        <button
          v-for="(img, i) in props.images"
          :key="img.src"
          type="button"
          class="h-14 w-14 flex-none overflow-hidden rounded border-2 bg-white/5 md:h-16 md:w-16"
          :class="i === props.index ? 'border-k-main' : 'border-transparent opacity-60 hover:opacity-100'"
          :aria-label="`Show photo ${i + 1}`"
          :aria-current="i === props.index ? 'true' : undefined"
          :data-thumb="i"
          @click="emit('update:index', i)">
          <img :src="img.src" alt="" class="h-full w-full object-contain" loading="lazy" />
        </button>
        </div>
      </div>

      <p class="sr-only">
        Use the arrow keys to change the photo, plus and minus to zoom, and Escape to close.
      </p>
    </div>
  </Teleport>
</template>

<style scoped>
/*
  The page's accessibility button sits at z-index 2147483000; the viewer is
  modal, so it has to cover that too.
*/
.lightbox {
  z-index: 2147483100;
  background: rgb(8 8 8);
}
.lb-btn {
  display: inline-flex;
  min-width: 2.75rem;
  height: 2.75rem;
  align-items: center;
  justify-content: center;
  border-radius: 0.375rem;
  background: rgb(255 255 255 / 0.1);
  padding: 0 0.6rem;
  font-size: 1.15rem;
  line-height: 1;
  color: #fff;
  transition: background-color 0.2s;
}
.lb-btn:hover:not(:disabled) {
  background: rgb(255 255 255 / 0.22);
}
.lb-btn:disabled {
  opacity: 0.35;
}
.lb-btn:focus-visible {
  outline: 2px solid #fff;
  outline-offset: 2px;
}
.lb-nav {
  position: absolute;
  top: 50%;
  z-index: 1;
  transform: translateY(-50%);
  font-size: 2rem;
}
</style>
