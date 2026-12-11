<script setup>
defineProps({
  id: { type: Number, required: true },
  libelle: { type: String, required: true },
  terminee: { type: Boolean, required: true },
  peutUtiliserTriManuel: { type: Boolean, required: true },
  peutMonter: { type: Boolean, required: true },
  peutDescendre: { type: Boolean, required: true },
})

defineEmits([
  'demanderSuppression',
  'demanderChangementStatut',
  'demanderMontee',
  'demanderDescente',
])
</script>

<template>
  <li class="tache">
    <span class="libelle" :class="{ terminee: terminee }">{{ libelle }}</span>
    <button
      type="button"
      aria-label="Monter la tâche"
      :disabled="!peutUtiliserTriManuel || !peutMonter"
      @click="$emit('demanderMontee', id)"
    >⬆</button>
    <button
      type="button"
      aria-label="Descendre la tâche"
      :disabled="!peutUtiliserTriManuel || !peutDescendre"
      @click="$emit('demanderDescente', id)"
    >⬇</button>
    <button
      type="button"
      aria-label="Changer l'état de la tâche"
      @click="$emit('demanderChangementStatut', id)"
    >✔</button>
    <button type="button" @click="$emit('demanderSuppression', id)">🗑 Supprimer</button>
  </li>
</template>

<style scoped>
.tache {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}
.libelle {
  flex: 1;
}
.libelle.terminee {
  text-decoration: line-through;
  color: #888;
}
button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
</style>