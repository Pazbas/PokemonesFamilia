<template>
  <div class="col-12 col-sm-6 col-md-4 col-lg-3">
    <div class="card bg-light shadow-sm border-0 h-100">
      <img :src="imagen" :alt="nombre" class="card-img-top p-3" />
      <div class="card-body text-center">
        <h5 class="card-title text-capitalize fw-bold text-primary">{{ nombre }}</h5>
        <p class="card-text text-muted">{{ descripcion }}</p>
      </div>
      <div class="card-footer text-center bg-transparent border-0">
        <button class="btn btn-warning btn-sm">Ver más</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from 'vue'

const props = defineProps({
  nombre: String,
  descripcion: String,
  imagen: String
})
</script>

<style scoped>
.card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  border-radius: 15px;
}

.card:hover {
  transform: translateY(-8px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.3);
}

.card-img-top {
  width: 120px;
  height: 120px;
  object-fit: contain;
  margin: 0 auto;
}
</style>
