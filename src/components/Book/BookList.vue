<script setup>
import BookItem from './BookItem.vue'
const emits =defineEmits(['toggle-read', 'delete-book'])

const props= defineProps({
  books: Array
})
console.log(props.books);

function readlivre(e){
    emits('toggle-read',e)
}
function deleteLivre(id){
    emits('delete-book',id)
}

</script>
<template>
  <div>
    <p v-if="books.length === 0">
      Aucun livre dans la bibliothèque 📭
    </p>

    <ul>
      <BookItem
        v-for="(book, index) in books"
        :key="book.id"
        :book="book"
        :index="index"
        @toggle-read="readlivre(book.id)"
        @delete-book="deleteLivre(book.id)"
      />
    </ul>
  </div>
</template>
