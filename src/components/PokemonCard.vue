<template>
  <div class="card" :style="{ background: color }" @click="goToDetails">
    <h3>{{ pokemon.id }} - {{ pokemon.name }}</h3>
    <img :src="pokemon.sprites.front_default" />

    <div>
      <span class="type" v-for="t in pokemon.types" :key="t.type.name">
        {{ t.type.name }}
      </span>
    </div>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'

const props = defineProps(['pokemon'])
const router = useRouter()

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



import { computed } from 'vue'

const color = computed(() => {
  return props.pokemon?.types?.[0]?.type?.name
    ? typeColors[props.pokemon.types[0].type.name]
    : "#333"
})


//abrir em outra pag
function goToDetails() {
  window.open(`/pokemon/${props.pokemon.id}`, '_blank')
}
</script>