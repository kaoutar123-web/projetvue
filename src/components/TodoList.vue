<script setup>
import TodoItem from './TodoItem.vue'

defineProps({
  taches: { type: Array, required: true },
  peutUtiliserTriManuel: { type: Boolean, required: true },
})

defineEmits([
  'demanderSuppression',
  'demanderChangementStatut',
  'demanderMontee',
  'demanderDescente',
])
</script>

<template>
  <ul class="liste">
    <TodoItem
      v-for="(tache, index) in taches"
      :key="tache.id"
      :id="tache.id"
      :libelle="tache.libelle"
      :terminee="tache.terminee"
      :peut-utiliser-tri-manuel="peutUtiliserTriManuel"
      :peut-monter="index > 0"
      :peut-descendre="index < taches.length - 1"
      @demander-suppression="(id) => $emit('demanderSuppression', id)"
      @demander-changement-statut="(id) => $emit('demanderChangementStatut', id)"
      @demander-montee="(id) => $emit('demanderMontee', id)"
      @demander-descente="(id) => $emit('demanderDescente', id)"
    />
  </ul>
</template>

<style scoped>
.liste {
  list-style: none;
  padding: 0;
}
</style>