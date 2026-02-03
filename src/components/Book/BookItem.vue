<script setup>
import { ref } from 'vue'

const emits = defineEmits(['toggle-read', 'delete-book'])
// const isRead = ref(true)
defineProps({
  book: Object,
  index: Number
})

function readToggle(id) {
  emits('toggle-read', id)
}

function deleteToggle(id) {
  emits('delete-book', id)
}
</script>
<template>
  <li>
    <strong>{{ index + 1 }}.</strong>
    <p :class="[book.isRead ? 'read' : '']">{{ book.title }} — {{ book.author }}</p>

    <span class="badge" :class="{ read: isRead }">
      {{ book.isRead ? 'Lu' : 'À lire' }}
    </span>

    <button @click="readToggle(book.id)">
      📖{{ book.isRead ? 'Marquer non lu' : 'marquer lu' }}
    </button>

    <button @click="deleteToggle(book.id)">
      ❌
    </button>
  </li>
</template>
<style scoped>
.read {
  background: #d4edda;
  text-decoration: line-through;
}

li {
  display: flex;
  justify-content: space-around;
  align-items: center;
  padding: 10px;
  margin: 5px 0;
  background: #f8f9fa;
}

.badge {
  margin-left: 10px;
  font-size: 12px;
}
</style>