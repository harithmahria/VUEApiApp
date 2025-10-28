<script setup>
import axios from "axios"
import { ref, onMounted, watch } from "vue"
import Card from "./Card.vue"

const characters = ref([])
const page = ref(1) // start bij pagina 1

// Functie om data op te halen
async function fetchCharacters() {
  try {
    const res = await axios.get(`https://rickandmortyapi.com/api/character?page=${page.value}`)
    // Neem alleen de eerste 8 personages van de pagina
    characters.value = res.data.results.slice(0, 8)
  } catch (error) {
    console.error("API error:", error)
  }
}

// Eerste keer laden
onMounted(fetchCharacters)

// Elke keer dat "page" verandert, opnieuw laden
watch(page, fetchCharacters)
</script>

<template>
  <div class="container">
    <h1>Rick and Morty Characters (Page {{ page }})</h1>

    <div class="cards">
      <Card
        v-for="character in characters"
        :key="character.id"
        :image="character.image"
        :name="character.name"
        :occupation="[character.species, character.status]"
      />
    </div>

    <div class="button-container">
      <button @click="page = Math.max(page - 1, 1)">BACK</button>
      <button @click="page++">NEXT</button>
    </div>
  </div>
</template>

<style scoped>
.container {
  background-color: rgb(27, 26, 26);
  padding: 30px;
  min-height: 100vh;
  color: white;
  text-align: center;
}

.cards {
  max-width: 1000px;
  margin: 20px auto;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
}

.button-container {
  display: flex;
  justify-content: center;
  padding-top: 30px;
  gap: 15px;
}

.button-container button {
  border: none;
  background: #00bcd4;
  color: white;
  font-weight: bold;
  width: 80px;
  height: 40px;
  border-radius: 10px;
  cursor: pointer;
  transition: 0.2s;
}

.button-container button:hover {
  background: #0097a7;
}
</style>
    