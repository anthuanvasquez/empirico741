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

  const logoElement = document.querySelector('.logo');

  isLeftSide.value = !isLeftSide.value;

  if (!isLeftSide.value) {
    // Animación de flip rotation antes de mover el logo
    // gsap.to(logoElement, {
    //   rotationY: 360,
    //   duration: 0.8,
    //   transform: 'translate(-10%, -50%)',
    //   ease: "power2.inOut",
    //   onComplete: () => {
    //     // Después del flip, aplicar la transición de posición
    //     isLeftSide.value = true;
    //     // document.body.style.backgroundColor = '#1d1d1d';
    //   }
    // });
  } else {
    // Si ya está en left-side, hacer flip de vuelta y regresar al centro
    // gsap.to(logoElement, {
    //   rotationY: -360,
    //   transform: 'translate(-50%, -50%)',
    //   duration: 0.8,
    //   ease: "power2.inOut",
    //   onComplete: () => {
    //     // Después del flip, regresar al centro
    //     isLeftSide.value = false;
    //     // document.body.style.backgroundColor = '#e22524';
    //   }
    // });
  }
}

onMounted(() => {
  const svgElement = document.querySelector('.logo svg');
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

  <div class="player">
    <iframe width="720" height="380" src="https://www.youtube.com/embed/rgFAQwEnrI8?si=leYP5gTwdeo3jzND&amp;controls=0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

    <div class="player-thumbs">
      <img src="https://placehold.co/600x400" alt="">
      <img src="https://placehold.co/600x400" alt="">
      <img src="https://placehold.co/600x400" alt="">
      <img src="https://placehold.co/600x400" alt="">
    </div>
  </div>
</template>

<style>
@import url('https://fonts.cdnfonts.com/css/krisha');

:root {
  --primary-color: #e22524;
  --secondary-color: #1d1d1d;
  --bg-color: var(--secondary-color);
  --text-color: rgba(255, 255, 255, 0.87);
  --font-family: 'Krisha', sans-serif;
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
  transform: translate(-50%, -50%) rotateX(0deg);
  z-index: 10;
  transition: all ease 2s;
  transform-style: preserve-3d;
  perspective: 800px;
  /* box-shadow: 0 0 80px var(--primary-color); */
  border-radius: 50%;
}

svg {
  border-radius: 50%;
}

.logo.left-side {
  width: 80%;
  transform: translate(10%, -50%) rotateY(360deg);
  z-index: 5; /* Para que quede debajo del menú */
}

.logo.left-side path,
.logo.left-side rect {
  vsisibility: hidden;
}

.menu {
  position: fixed;
  top: 50%;
  right: 0;
  transform: translateY(-50%);
  z-index: 20;
  font-family: var(--font-family);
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
  padding: 5px 0;
  color: white;
  font-weight: bold;
  text-decoration: none;
  text-align: right;
  font-size: 56px;
  transition: transform 0.3s ease;
  letter-spacing: 1px;
}

.menu-list a:hover {
  transform: scale(1.1);
}

.player {
  position: fixed;
  top: 50%;
  transform: translateY(-50%);
  left: 0;
  color: white;
  font-family: var(--font-family);
  font-size: 24px;
  margin-left: 40px;
}

.player-thumbs {
  display: grid;
  margin-top: 20px;
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  gap: 15px;
}

.player-thumbs img {
  max-width: 100%;
  height: auto;
  border: 2px solid var(--primary-color);
  border-radius: 8px;
  cursor: pointer;
  transition: transform 0.3s ease;
}
</style>
