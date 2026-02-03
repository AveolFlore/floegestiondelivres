<script setup>
import { ref, computed } from "vue";
import Home from "./views/Home.vue";
import Setting from "./views/Setting.vue";
import Reports from "./views/Reports.vue";
import Orders from "./views/Orders.vue";
import BookComponent from "./views/BookComponent.vue";
import FormUsers from "./views/FormUsers.vue";
import Users from "./views/Users.vue";




const composants = [
  { name: "Home", component: "Homecomponents" },
  { name: "Books", component: "Bookcomponents" },
  { name: "Users", component: "Userscomponents" },
  { name: "FormUser", component: "Formcomponents" },
  { name: "Orders", component: "Orderscomponents" },
  { name: "Rapports", component: "Rapportscomponents" },
  { name: "Settings", component: "Settignscomponents" },
];

const letitre = ref("Dashboard");
function open(e) {
  // console.log("hola");
  view.value = e;
}
const view = ref("");
const users = ref([])
const goToList = (user) => {
  console.log(user);
  
  users.value.push(user)
  
  view.value = 'Users'
}
console.log(users.value);
</script>
 
<template>
  <div id="parents">
    <div id="aside-bar">
      
      <div id="element" v-for="(item, index) in composants" :key="item">
        <ul>
          <li @click="open(item.name)">{{ item.name }}</li>
        </ul>
      </div>
    </div>
    <div id="view">
      <Home v-if="view == 'Home'" />
      <Reports v-if="view == 'Rapports'" />
      <Orders v-if="view == 'Orders'" />
      <Setting v-if="view == 'Settings'" />
      <FormUsers v-if="view == 'FormUser'"  @added="goToList" />
      <Users v-if="view == 'Users'"  :users="users" />
      <BookComponent 
      v-if="view =='Books'"/>

    </div>
  </div>
</template>
<style scoped>

#parents {
  display: flex;
}
#aside-bar {
  width: 40vw;
  height: 100vh;
  background-color: rgb(2, 25, 63);
}
#view {
  width: 70vw;
  background-color: gainsboro;
}
ul {
  display: flex;
  flex-direction: column;
  gap: 15px;
}
li {
  font-size: 18px;
  list-style: none;
  width: 70%;
  margin: auto;
  padding: 15px;
  border-radius: 5px;
  background-color: white;
  cursor: pointer;
 
}
li:hover{
  background-color: rgb(68, 121, 122);
}
</style>
 
 





