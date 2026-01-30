<script setup>
import { computed, ref } from 'vue'
// const emits = defineEmits(['add-book'])
const emits = defineEmits(['add-book'])

const title = ref('')
const author = ref('')
const year = ref('')
const category = ref('')


const submit = () => {
  const newBook = ref( {
        id: Date.now(),
    title: title.value,
    author: author.value,
    year: year.value,
    category: category.value
  })
  console.log(newBook);
  
  emits('add-book',newBook.value)
  title.value = ''
  author.value = ''
  year.value = ''
  category.value = ''
}

</script>

<template>
<div class="bookContainer">
    <form @submit.prevent="submit">
    <input v-model="title" placeholder="Titre" required />
    <input v-model="author" placeholder="Auteur" required />
    <input v-model="year" type="number" placeholder="Année" />
    <input v-model="category" placeholder="Catégorie" />
    <button >Ajouter</button>
  </form>

</div>

</template>

<style scoped>
input{
  margin: 10px;
  padding-block: 10px;
  padding-inline: 5px;
}
</style>