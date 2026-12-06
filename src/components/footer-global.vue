<script setup lang="ts">
import facebookIcon from "/icons/facebook.svg";
import instagramIcon from "/icons/instagram.svg";
import SupportLinks from "./support-links.vue";
</script>

<template>
  <footer
    class="footer-clear relative mt-20 flex h-full w-screen flex-col items-center bg-black md:mt-32 lg:mt-40">
    <div
      class="flex w-4/5 flex-row justify-center md:w-11/12 md:max-w-6xl md:justify-start lg:w-4/5">
      <div
        id="colorStrip"
        class="absolute top-0 h-1 w-20 max-w-6xl bg-k-main"></div>
    </div>
    <div
      id="container"
      class="my-10 flex h-full w-4/5 max-w-6xl flex-col justify-center md:w-11/12 lg:w-4/5">
      <div
        id="titleNav"
        class="mb-10 flex flex-col items-center justify-between md:flex-row">
        <router-link
          to="/"
          class="mb-8 cursor-pointer text-4xl font-bold text-white subpixel-antialiased transition duration-300 hover:scale-110 hover:text-k-main md:mb-0 md:text-3xl">
          WorkStation
        </router-link>
        <nav
          aria-label="Footer"
          class="flex flex-col items-center justify-between gap-6 md:flex-row md:items-start md:gap-10">
          <router-link
            class="font-semibold uppercase tracking-wider text-white transition duration-300 hover:text-k-main"
            active-class="!text-k-main underline"
            to="/"
            >Home
          </router-link>
          <router-link
            class="font-semibold uppercase tracking-wider text-white transition duration-300 hover:text-k-main"
            active-class="!text-k-main underline"
            to="/setup/"
            >Setup
          </router-link>
          <router-link
            class="font-semibold uppercase tracking-wider text-white transition duration-300 hover:text-k-main"
            active-class="!text-k-main underline"
            to="/components/"
            >Components
          </router-link>
          <router-link
            class="font-semibold uppercase tracking-wider text-white transition duration-300 hover:text-k-main"
            active-class="!text-k-main underline"
            to="/specs/"
            >Specs
          </router-link>
        </nav>
      </div>
      <div
        id="textSocials"
        class="flex flex-col items-center justify-between md:flex-row md:items-start">
        <p
          class="mb-10 text-center tracking-wide opacity-70 md:mb-0 md:w-2/3 md:text-left">
          Welcome to my workstation and gaming presentation! This is a
          comprehensive overview of my gaming/productivity setup with the
          highest quality components. From a powerful PC with RX 9070xt to a
          professional audio setup - every detail has been carefully selected.
        </p>
        <nav class="flex flex-row gap-4 md:self-end" aria-label="Social media">
          <a
            class="transition duration-300 hover:-translate-y-0.5"
            href="https://www.facebook.com/olkodawid/"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Facebook profile (opens in a new tab)">
            <img
              loading="lazy"
              class="aspect-square h-6"
              :src="facebookIcon"
              alt="Facebook" />
          </a>
          <a
            class="transition duration-300 hover:-translate-y-0.5"
            href="https://www.instagram.com/dawid_olko/"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Instagram profile (opens in a new tab)">
            <img
              loading="lazy"
              class="aspect-square h-6"
              :src="instagramIcon"
              alt="Instagram" />
          </a>
        </nav>
      </div>
      <div class="footer-support">
        <SupportLinks />
      </div>
      <p
        class="mt-16 text-center text-sm font-semibold tracking-wide text-white opacity-60 md:text-start">
        Copyright 2025. My WorkStation Showcase.
      </p>
    </div>
  </footer>
</template>
