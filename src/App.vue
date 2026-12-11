<script setup>
import { ref, computed, watch } from 'vue'
import TodoForm from './components/TodoForm.vue'
import TodoList from './components/TodoList.vue'

const CLE_LOCALSTORAGE_TACHES = 'todolist:taches'
const CLE_LOCALSTORAGE_PROCHAIN_ID = 'todolist:prochainId'

const taches = ref([
  { id: 1, libelle: 'Apprendre Vue', terminee: false, ordre: 1 },
  { id: 2, libelle: 'Créer la todoliste', terminee: false, ordre: 2 },
  { id: 3, libelle: 'Tester le projet', terminee: false, ordre: 3 },
])
const triCritere = ref('manuel')
const prochainId = ref(4)

// ---------- Propriétés calculées ----------
const nombreTotalTaches = computed(() => {
  return taches.value.length
})

const nombreTachesTerminees = computed(() => {
  return taches.value.filter((t) => t.terminee === true).length
})

const aDesTaches = computed(() => {
  return taches.value.length > 0
})

const peutUtiliserTriManuel = computed(() => {
  return triCritere.value === 'manuel'
})

const tachesTriees = computed(() => {
  const critere = triCritere.value
  return taches.value.toSorted((a, b) => {
    switch (critere) {
      case 'creation':
        return a.id - b.id
      case 'libelleAsc':
        return a.libelle.localeCompare(b.libelle, 'fr')
      case 'libelleDesc':
        return b.libelle.localeCompare(a.libelle, 'fr')
      case 'terminee':
        if (a.terminee === b.terminee) return a.libelle.localeCompare(b.libelle, 'fr')
        return a.terminee ? 1 : -1
      case 'manuel':
      default:
        return a.ordre - b.ordre
    }
  })
})

// ---------- Fonctions métier : elles ne modifient que les données réactives ----------
function ajouterTache(libelle) {
  taches.value.push({
    id: prochainId.value,
    ordre: prochainId.value,
    libelle,
    terminee: false,
  })
  prochainId.value++
}

function basculerTerminee(id) {
  const tache = taches.value.find((t) => t.id === id)
  if (!tache) return
  tache.terminee = !tache.terminee
}

function supprimerTache(id) {
  taches.value = taches.value.filter((t) => t.id !== id)
}

function deplacer(id, decalage) {
  if (!peutUtiliserTriManuel.value) return
  const position = tachesTriees.value.findIndex((t) => t.id === id)
  if (position === -1) return
  const voisine = tachesTriees.value[position + decalage]
  if (!voisine) return

  const tache = taches.value.find((t) => t.id === id)
  const tacheVoisine = taches.value.find((t) => t.id === voisine.id)
  if (!tache || !tacheVoisine) return

  const temp = tache.ordre
  tache.ordre = tacheVoisine.ordre
  tacheVoisine.ordre = temp
}

function monter(id) {
  deplacer(id, -1)
}

function descendre(id) {
  deplacer(id, 1)
}

// ---------- Restauration depuis le localStorage ----------
function tachesValides(donnees) {
  if (!Array.isArray(donnees)) return false
  const ids = new Set()
  const ordres = new Set()
  for (const t of donnees) {
    if (typeof t !== 'object' || t === null) return false
    if (typeof t.libelle !== 'string' || t.libelle.trim().length === 0) return false
    if (typeof t.terminee !== 'boolean') return false
    if (!Number.isInteger(t.id) || t.id <= 0) return false
    if (!Number.isInteger(t.ordre) || t.ordre <= 0) return false
    if (ids.has(t.id) || ordres.has(t.ordre)) return false
    ids.add(t.id)
    ordres.add(t.ordre)
  }
  return true
}

function restaurerTaches() {
  try {
    const texteTaches = localStorage.getItem(CLE_LOCALSTORAGE_TACHES)
    if (texteTaches === null) return
    const donnees = JSON.parse(texteTaches)
    if (!tachesValides(donnees)) return

    taches.value = donnees
    const maxTrouve = donnees.reduce((m, t) => Math.max(m, t.id, t.ordre), 0)

    const texteId = localStorage.getItem(CLE_LOCALSTORAGE_PROCHAIN_ID)
    const idEnregistre = texteId === null ? NaN : Number(texteId)
    if (Number.isInteger(idEnregistre) && idEnregistre > maxTrouve) {
      prochainId.value = idEnregistre
    } else {
      prochainId.value = maxTrouve + 1
    }
  } catch (erreur) {
    console.error('Impossible de restaurer les tâches :', erreur)
  }
}

restaurerTaches()

// ---------- Observateurs : sauvegarde automatique ----------
// deep: true car taches est un ref([]) : les changements internes
// (ajout, suppression, terminee, ordre) doivent aussi déclencher le rappel.
watch(
  taches,
  (nouvellesTaches) => {
    try {
      localStorage.setItem(CLE_LOCALSTORAGE_TACHES, JSON.stringify(nouvellesTaches))
    } catch (erreur) {
      console.error("Impossible d'enregistrer les tâches :", erreur)
    }
  },
  { deep: true },
)

// prochainId est un simple nombre : pas besoin de deep.
// Il ne change qu'à l'ajout d'une tâche, pas à un changement d'état.
watch(prochainId, (nouvelId) => {
  try {
    localStorage.setItem(CLE_LOCALSTORAGE_PROCHAIN_ID, JSON.stringify(nouvelId))
  } catch (erreur) {
    console.error("Impossible d'enregistrer le prochain identifiant :", erreur)
  }
})
</script>

<template>
  <h2>Exo Synthèse</h2>

  <TodoForm @demander-ajout-tache="ajouterTache" />

  <div class="tri">
    <label for="tri">Trier par : </label>
    <select id="tri" v-model="triCritere">
      <option value="manuel">Ordre personnalisé</option>
      <option value="creation">Ordre de création</option>
      <option value="libelleAsc">Libellé A→Z</option>
      <option value="libelleDesc">Libellé Z→A</option>
      <option value="terminee">Non terminées d'abord</option>
    </select>
    <p class="aide">Les flèches ⬆ et ⬇ sont disponibles en mode « Ordre personnalisé ».</p>
  </div>

  <p>Total : {{ nombreTotalTaches }} — Terminées : {{ nombreTachesTerminees }}</p>

  <TodoList
    v-if="aDesTaches"
    :taches="tachesTriees"
    :peut-utiliser-tri-manuel="peutUtiliserTriManuel"
    @demander-suppression="supprimerTache"
    @demander-changement-statut="basculerTerminee"
    @demander-montee="monter"
    @demander-descente="descendre"
  />
  <p v-else>Aucune tâche à afficher</p>
</template>

<style scoped>
.tri {
  margin-bottom: 1rem;
}
.aide {
  font-size: 0.85rem;
  color: #666;
}
</style>