<template>
    <section class="hero">
        <div>
            <h2>Hola, soy <span>Sergio Combariza</span></h2>
            <p>Diseñador UX/UI y desarrollador frontend en formación.</p>
        </div>
    </section>

    <section id="proyectos" class="projects">
    <h2>Mis Proyectos</h2>

    <div class="grid">
        <router-link v-for="proyecto in proyectos" :key="proyecto.id" :to="`/project/${proyecto.id}`" class="card">
            <img :src="proyecto.imagen" :alt="proyecto.nombre" />
            <h3>{{ proyecto.nombre }}</h3>
         </router-link>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import projectsData from '../data/projects.json' // 👈 Importa el JSON

const proyectos = ref([])

onMounted(() => {
  // Cargar los proyectos al iniciar
  proyectos.value = projectsData
})
</script>