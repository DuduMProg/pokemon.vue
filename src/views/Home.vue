<template>
  <div>
    <h1>Pokedex DO DUDU</h1>

    <div class="controls">
      <input v-model="search" placeholder="Buscar por nome" />
      
      <select v-model="type">
        <option value="">Filtrar por tipo</option>
        <option v-for="t in types" :key="t">{{ t }}</option>
      </select>
    </div>

    <div id="pokedex">
      <PokemonCard
        v-for="p in filteredPokemons"
        :key="p.id"
        :pokemon="p"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import PokemonCard from '../components/PokemonCard.vue'

const pokemons = ref([])
const search = ref('')
const type = ref('')

const types = [
  "grass","poison","fire","water","electric","bug",
  "normal","ground","fairy","fighting","psychic",
  "rock","ghost","ice","dragon"
]

const filteredPokemons = computed(() => {
  return pokemons.value.filter(p => {
    const matchName = p.name.includes(search.value.toLowerCase())
    const matchType = type.value === "" || p.types.some(t => t.type.name === type.value)
    return matchName && matchType
  })
})

onMounted(async () => {
  const res = await fetch('https://pokeapi.co/api/v2/pokemon?limit=151')
  const data = await res.json()

  const promises = data.results.map(p =>
    fetch(p.url).then(r => r.json())
  )

  pokemons.value = await Promise.all(promises)
})
</script>