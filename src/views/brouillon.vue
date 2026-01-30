<!-- BookForm -->
 <template>
  <form @submit.prevent="submit">
    <input v-model="title" placeholder="Titre" required />
    <input v-model="author" placeholder="Auteur" required />
    <input v-model="year" type="number" placeholder="Année" />
    <input v-model="category" placeholder="Catégorie" />
    <button>Ajouter</button>
  </form>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-book'])

const title = ref('')
const author = ref('')
const year = ref('')
const category = ref('')

const submit = () => {
  emit('add-book', {
    title: title.value,
    author: author.value,
    year: year.value,
    category: category.value
  })

  title.value = ''
  author.value = ''
  year.value = ''
  category.value = ''
}
</script>



<!-- item -->

<template>
  <li :class="{ read: book.isRead }">
    <strong>{{ index + 1 }}.</strong>
    {{ book.title }} — {{ book.author }}

    <span class="badge">
      {{ book.isRead ? 'Lu' : 'À lire' }}
    </span>

    <button @click="$emit('toggle-read')">
      📖
    </button>

    <button @click="$emit('delete-book')">
      ❌
    </button>
  </li>
</template>

<script setup>
defineProps({
  book: Object,
  index: Number
})

defineEmits(['toggle-read', 'delete-book'])
</script>

<style scoped>
.read {
  background: #d4edda;
  text-decoration: line-through;
}

li {
  padding: 10px;
  margin: 5px 0;
  background: #f8f9fa;
}
.badge {
  margin-left: 10px;
  font-size: 12px;
}
</style>


<!-- list  -->


<template>
  <div>
    <p v-if="books.length === 0">
      Aucun livre dans la bibliothèque 📭
    </p>

    <ul v-else>
      <BookItem
        v-for="(book, index) in books"
        :key="book.id"
        :book="book"
        :index="index"
        @toggle-read="$emit('toggle-read', book.id)"
        @delete-book="$emit('delete-book', book.id)"
      />
    </ul>
  </div>
</template>

<script setup>
import BookItem from './BookItem.vue'

defineProps({
  books: Array
})

defineEmits(['toggle-read', 'delete-book'])
</script>
