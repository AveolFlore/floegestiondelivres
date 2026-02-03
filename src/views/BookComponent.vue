<script setup>
import BookForm from '@/components/Book/BookForm.vue';
import BookList from '@/components/Book/BookList.vue';
// import BookForm from '@/components/Book/BookForm.vue';
import { computed, ref } from 'vue'

const tabook = ref([
     {
    id: 1,
    title: "Clean Code",
    author: "Robert C. Martin",
    year: 2008,
    category: "Programmation",
    isRead: false,
  },
])
const book = ((book) => {
    // console.log(book);

    tabook.value.push(book)
})
function deleted(id){
 tabook.value= tabook.value.filter((part) =>part.id !=id)

}

const lire = (id) => {
  const book = tabook.value.find(b => b.id === id)
  if (book) book.isRead = !book.isRead
 
}
const totalFoods = computed(() => tabook.value.length)

const luBooks = computed(() =>
  tabook.value.filter(p => p.isRead === true).length
)
</script>
<template>
    <div>
        <h1>Gestion des livres</h1>
        <BookForm @add-book="book" />

        <BookList 
        :books="tabook"
        @delete-book="deleted"
        @toggle-read="lire"
        />
         <div class="stats">
      <p>Total : {{ totalFoods }}</p>
      <p>Actifs : {{ luBooks }}</p>
    </div>
    </div>
</template>
<style scoped>
div {
    width: 865px;
    margin: auto;
}
</style>