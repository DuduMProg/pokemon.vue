<template>
  <div v-if="pokemon" class="details" :style="{ background: bgColor }">
    
    <button @click="$router.back()">⬅ Voltar</button>

    <h2>{{ pokemon.name.toUpperCase() }} (#{{ pokemon.id }})</h2>

    <img :src="pokemon.sprites.other['official-artwork'].front_default" />

    <p><strong>Altura:</strong> {{ pokemon.height / 10 }} m</p>
    <p><strong>Peso:</strong> {{ pokemon.weight / 10 }} kg</p>

    <div>
      <span class="type" v-for="t in pokemon.types" :key="t.type.name">
        {{ t.type.name }}
      </span>
    </div>

    <h3>Status</h3>
    <ul>
      <li v-for="s in pokemon.stats" :key="s.stat.name">
        <strong>{{ s.stat.name }}:</strong> {{ s.base_stat }}
      </li>
    </ul>

  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const pokemon = ref(null)

const typeColors = {
  grass: "#4CAF50",
  poison: "#9C27B0",
  fire: "#F44336",
  water: "#2196F3",
  electric: "#FFEB3B",
  bug: "#8BC34A",
  normal: "#9E9E9E",
  ground: "#795548",
  fairy: "#E91E63",
  fighting: "#FF5722",
  psychic: "#673AB7",
  rock: "#607D8B",
  ghost: "#3F51B5",
  ice: "#00BCD4",
  dragon: "#3F51B5"
}

const bgColor = computed(() => {
  if (!pokemon.value) return "#333"
  return typeColors[pokemon.value.types[0].type.name]
})

onMounted(async () => {
  const res = await fetch(`https://pokeapi.co/api/v2/pokemon/${route.params.id}`)
  pokemon.value = await res.json()
})
</script>