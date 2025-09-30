<script setup>
import { ref, computed } from 'vue';
import data from './data.json';

const search = ref('');
const sortField = ref('classement');
const sortOrder = ref('asc');

const runners = ref(data);

const sortBy = field => {
  if (sortField.value === field) {
    sortOrder.value = sortOrder.value === 'asc' ? 'desc' : 'asc';
  } else {
    sortField.value = field;
    sortOrder.value = 'asc';
  }
};

const filteredRunners = computed(() => {
  let filtered = runners.value.filter(runner => {
    const searchTerm = search.value.toLowerCase();
    return (
      runner.nom.toLowerCase().includes(searchTerm) ||
      runner.prenom.toLowerCase().includes(searchTerm)
    );
  });

  filtered.sort((a, b) => {
    let aVal = a[sortField.value];
    let bVal = b[sortField.value];

    if (sortField.value === 'classement') {
      aVal = parseInt(aVal);
      bVal = parseInt(bVal);
    }

    if (sortOrder.value === 'asc') {
      return aVal > bVal ? 1 : -1;
    } else {
      return aVal < bVal ? 1 : -1;
    }
  });

  return filtered;
});
</script>

<template>
  <div>
    <h1>Résultats des coureurs</h1>
    <input
      type="text"
      v-model="search"
      placeholder="Rechercher par nom ou prénom..."
    />

    <table>
      <thead>
        <tr>
          <th @click="sortBy('nom')">Nom</th>
          <th @click="sortBy('prenom')">Prénom</th>
          <th @click="sortBy('categorie')">Catégorie</th>
          <th @click="sortBy('classement')">Classement</th>
          <th @click="sortBy('temps')">Temps</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="runner in filteredRunners" :key="runner.nom + runner.prenom">
          <td>{{ runner.nom }}</td>
          <td>{{ runner.prenom }}</td>
          <td>{{ runner.categorie }}</td>
          <td>{{ runner.classement }}</td>
          <td>{{ runner.temps }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped></style>
