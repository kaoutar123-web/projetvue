<script setup>
import { ref } from 'vue'

const nouvelleTache = ref('')

const emit = defineEmits(['demanderAjoutTache'])

function soumettre() {
  const libelle = nouvelleTache.value.trim()
  if (libelle === '') return
  emit('demanderAjoutTache', libelle)
  nouvelleTache.value = ''
}
</script>

<template>
  <form class="formulaire" @submit.prevent="soumettre">
    <label for="nouvelle-tache">Nouvelle tâche</label>
    <input id="nouvelle-tache" type="text" v-model="nouvelleTache" />
    <button type="submit" :disabled="nouvelleTache.trim() === ''">Ajouter</button>
  </form>
</template>

<style scoped>
.formulaire {
  display: flex;
  gap: 0.5rem;
  align-items: center;
  margin-bottom: 1rem;
}
button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>