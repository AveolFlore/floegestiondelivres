      <script setup>
      import { ref } from 'vue'
      
      const emit = defineEmits(['added'])
      
      const name = ref('')
      const tech = ref('')
      const score = ref('')
      
      const submit = () => {
        emit('added', {
          name: name.value,
          tech: tech.value,
          score: score.value + ' / 100'
        })
      
        name.value = ''
        tech.value = ''
        score.value = ''
      }
      </script>
<template>
  <form @submit.prevent="submit">
    <input v-model="name" placeholder="Nom" required />
    <input v-model="tech" placeholder="Technologie" required />

    <!-- 🔥 SCORE SAISI PAR LE USER -->
    <input
      v-model="score"
      type="number"
      placeholder="Score sur 100"
      min="0" 
      max="100"
      required
    />

    <button>Ajouter</button>
  </form>
</template>
<style scoped>
form{
    padding-top: 60px;
    border-radius: 15px;
    display: flex;
    flex-direction: column;
    margin: auto;
    margin-block: 90px;
    height: 300px;
    width: 500px;
    background-color: white;
    box-shadow: 5px 5px 15px rgba(0,0,0,0.3);
}
input{
    margin-inline: 20px;
    margin-block: 5px;
    margin-bottom: 5px;
    padding: 15px;
    border-radius: 8px;
    border: 1px solid gray;
}
button{
       margin-inline: 20px;
    margin-block: 5px;
    margin-bottom: 5px;
    padding: 15px;
    border-radius: 8px;
    border: 1px solid gray;
}
</style>

