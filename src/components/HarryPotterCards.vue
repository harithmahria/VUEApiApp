<script setup>
import axios from "axios"
import { ref, onMounted, computed } from "vue"
import Card from "./Card.vue"

const characters = ref([])
const page = ref(1)
const perPage = 6 // aantal kaarten per pagina

onMounted(async () => {
  const response = await axios.get("https://hp-api.onrender.com/api/characters")
  characters.value = response.data
})

// bereken welke karakters we tonen op basis van de pagina
const paginatedCharacters = computed(() => {
  const start = (page.value - 1) * perPage
  const end = start + perPage
  return characters.value.slice(start, end)
})

// totaal aantal pagina’s (voor later handig)
const totalPages = computed(() => Math.ceil(characters.value.length / perPage))
</script>

<template>
  <div class="container">
    <h1>Harry Potter Characters 🪄</h1>

    <div class="cards">
      <Card
        v-for="character in paginatedCharacters"
        :key="character.name"
        :image="character.image"
        :name="character.name"
        :occupation="[character.house, character.ancestry]"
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
  margin-top: 100px;
}

.cards {
  max-width: 1000px;
  margin: 20px auto;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
}

.button-container {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 15px;
  margin-top: 30px;
}

.button-container button {
  border: none;
  background: #00bcd4;
  color: white;
  font-weight: bold;
  width: 90px;
  height: 40px;
  border-radius: 10px;
  cursor: pointer;
  transition: 0.2s;
}

.button-container button:hover {
  background: #0097a7;
}

.button-container button:disabled {
  background: gray;
  cursor: not-allowed;
}
</style>
