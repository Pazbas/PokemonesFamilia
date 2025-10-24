<template>
  <div class="app-container">
    <div class="overlay">
      <h1 class="text-light text-center mt-4">🌟 Lista de Personajes Pokémon 🌟</h1>
      <PersonajeList :personajes="personajes" />
    </div>
  </div>
</template>

<script setup>
import PersonajeList from './components/PersonajeList.vue'


import pikachuImg from '/src/images/pikachu.jpg'
import kakunaImg from '/src/images/kakuna.jpg'
import beedrillImg from '/src/images/beedrill.jpg'
import metapodImg from '/src/images/metapod.jpg'
import rattataImg from '/src/images/rattata.jpg'

const personajes = [
  { id: '1', nombre: 'pikachu', descripcion: 'Un Pokemon muy amigable y simpático.', imagen: pikachuImg },
  { id: '2', nombre: 'kakuna', descripcion: 'Un Pokemon que se prepara para evolucionar.', imagen: kakunaImg },
  { id: '3', nombre: 'beedrill', descripcion: 'Un Pokemon insecto con un aguijón venenoso.', imagen: beedrillImg },
  { id: '4', nombre: 'metapod', descripcion: 'Su caparazón lo protege mientras evoluciona.', imagen: metapodImg },
  { id: '5', nombre: 'rattata', descripcion: 'Un Pokemon roedor muy rápido.', imagen: rattataImg }
]
</script>

<style scoped>
.app-container {
  background-image: url('/src/images/fondo.jpg'); 
  background-size: cover;
  background-position: center;
  min-height: 100vh;
  padding: 30px;
}

.overlay {
  background-color: rgba(0, 0, 0, 0.6);
  min-height: 100vh;
  padding-bottom: 50px;
}
</style>
