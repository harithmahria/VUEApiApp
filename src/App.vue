<script setup>
import SuperHeroCards from "./components/HarryPotterCardsSuspense.vue";
import Hero from "./components/Hero.vue";
import { ref } from "vue";
import RickandmortyCards from "./components/rickandmortyCards.vue";
import HarryPotterCards from "./components/HarryPotterCards.vue";

const isHarryPotter = ref(true)

</script>

<template>
  <main>
    <Hero :isHarryPotter="isHarryPotter"
    @selectShow="isHarryPotter = !isHarryPotter"
    />

    <KeepAlive>
  <Component :is="isHarryPotter ? HarryPotterCards : RickandmortyCards" />
</KeepAlive>

  </main>
</template>

<style scoped>
.cards{
  height: 700px;
  background-color: rgb(27, 26, 26);
  display: flex;
  justify-content: center;
  align-items: center;
}

</style>
