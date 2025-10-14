<script setup lang="ts">
import HelloWorld from './components/HelloWorld.vue'
import Logo from './components/Logo.vue'
import { ref } from 'vue';
import { gsap } from "gsap";
import { MorphSVGPlugin } from "gsap/MorphSVGPlugin";

import { onMounted } from 'vue'

gsap.registerPlugin(MorphSVGPlugin);

const isLeftSide = ref(false);

function handleVideoClick(event: Event) {
  event.preventDefault();

  isLeftSide.value = !isLeftSide.value;

  if (isLeftSide.value) {
    document.body.style.backgroundColor = '#1d1d1d';
  } else {
    document.body.style.backgroundColor = '#e22524';
  }
}

onMounted(() => {
  const svgElement = document.querySelector('.logo svg');

  // draw the svg path
  const paths = svgElement?.querySelectorAll('path');

  console.log(paths);


  paths?.forEach((path) => {
    const length = path.getTotalLength();
    path.style.strokeDasharray = length.toString();
    path.style.strokeDashoffset = length.toString();
    gsap.to(path.style, { strokeDashoffset: 0, duration: 2, ease: "power1.inOut" });
  });
});
</script>

<template>
  <div class="menu">
    <ul class="menu-list">
      <li>
        <a href="#" @click="handleVideoClick">VIDEOS</a>
      </li>
      <li>
        <a href="#" target="_blank">TIENDA</a>
      </li>
      <li>
        <a href="#" target="_blank">BLOG</a>
      </li>
      <li>
        <a href="#" target="_blank">NOSOTROS</a>
      </li>
      <li>
        <a href="#" target="_blank">MUSICA</a>
      </li>
    </ul>
  </div>

  <div class="logo" :class="{'left-side': isLeftSide}">
    <Logo  />
  </div>

  <div></div>
</template>

<style>
:root {
  --primary-color: #e22524;
  --secondary-color: #1d1d1d;
  --bg-color: var(--secondary-color);
  --text-color: rgba(255, 255, 255, 0.87);
}

body {
  background-color: var(--bg-color);
  transition: background-color cubic-bezier(0.77, 0, 0.175, 1) 1s;
}

.logo {
  width: 50%;
  margin: 0 auto;
  position: absolute;
  top: 50%;
  left: 50%;
  right: 0;
  transform: translate(-50%, -50%);
  z-index: 10;
  transition: all cubic-bezier(0.77, 0, 0.175, 1) 1s;
}

.logo.left-side {
  width: 100%;
  transform: translate(5%, -50%);
}

.menu {
  position: fixed;
  top: 50%;
  right: 0;
  transform: translateY(-50%);
  z-index: 20;
}

.menu-list {
  display: flex;
  flex-direction: column;
  justify-content: center;
  list-style: none;
  padding: 0;
  margin: 0 20px 0 0;
  text-align: right;
}

.menu-list a {
  display: block;
  padding: 10px;
  color: white;
  font-weight: bold;
  text-decoration: none;
  text-align: right;
  font-size: 36px;
  transition: transform 0.3s ease;
}

.menu-list a:hover {
  transform: scale(1.1);
}

svg {
  border-radius: 50%;
}
</style>
