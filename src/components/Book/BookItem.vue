<script setup>
  const emits =defineEmits(['toggle-read', 'delete-book'])
defineProps({
  book: Object,
  index: Number
})

function readToggle(id) {
  emits('toggle-read',id)
}

function deleteToggle(id) {
  emits('delete-book',id)
}
</script>
<template>
   <li>
    <strong>{{ index + 1 }}.</strong>
    {{ book.title }} — {{ book.author }}

    <span class="badge">
      {{ book.isRead ? 'Lu' : 'À lire' }}
    </span>

    <button @click="readToggle(book.id)">
      📖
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
  padding: 10px;
  margin: 5px 0;
  background: #f8f9fa;
}
.badge {
  margin-left: 10px;
  font-size: 12px;
}
</style>