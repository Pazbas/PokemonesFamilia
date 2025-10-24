
<template>
  <div class="container mt-5">
    <div class="row g-4 justify-content-center">
      <PersonajeItem 
        v-for="p in personajes" 
        :key="p.id" 
        :nombre="p.nombre" 
        :descripcion="p.descripcion" 
        :imagen="p.imagen" 
      />
    </div>
  </div>
</template>

<script setup>
import { defineProps } from 'vue'
import PersonajeItem from './PersonajeItem.vue'

const props = defineProps({
  personajes: {
    type: Array,
    required: true
  }
})
</script>
