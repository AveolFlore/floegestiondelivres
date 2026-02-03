        <script setup>
        defineProps({
            users: Array
        })
</script>
<template>
    <div class="container">
        <h2>Liste des utilisateurs</h2>

        <div v-for="(user, index) in users" :key="index" class="card">
            <div class="flex">

              <div>
                  <p>
                    <strong>{{ user.name }}</strong> <br>
                </p>
                <span>{{ user.tech }}</span>
              </div>
                <p>{{ user.score }}</p>
            </div>
        </div>
    </div>
</template>

<style scoped> 
.container{
    background-color: white;
    width: 800px;
    border-radius: 18px;
    padding-inline: 22px;
    padding-block: 50px;
    margin-block: 25px;
    margin-inline: 45px;
}
.flex{
    margin-bottom: 10px;
    display: flex;
    justify-content: space-between;
    padding-inline: 10px;
    padding-bottom: 10px;
   background-color: rgb(204, 203, 203);
    border-radius: 10px;
}
</style>