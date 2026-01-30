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
</script>
<template>
    <div>
        <h1>Gestion des livres</h1>
        <BookForm @add-book="book" />




        <BookList 
        :books="tabook"
        @delete-book="deleted"
        />
    </div>
</template>
<style scoped>
div {
    width: 865px;
    margin: auto;
}
</style>