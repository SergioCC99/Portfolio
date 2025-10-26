<template>
  <section v-if="proyecto" class="detalle">
    <img :src="proyecto.imagen" :alt="proyecto.nombre" class="imagen-detalle" />
    <div class="info">
      <h2>{{ proyecto.nombre }}</h2>
      <p>{{ proyecto.subtitulo }}</p>
      <p>{{ proyecto.detalle }}</p>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import projectsData from '../data/projects.json'

const route = useRoute()
const proyecto = ref(null)

onMounted(() => {
  const id = parseInt(route.params.id)
  proyecto.value = projectsData.find(p => p.id === id)
})
</script>