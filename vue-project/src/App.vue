<style scoped>
.error{
  color:red;
}
</style>

<template>
  <input type="text" v-model="userName" placeholder="Name">
  <input type="password" v-model="userPass" placeholder="Password">
  <input type="email" v-model="userEmail" placeholder="email">
  <!-- <p>{{ userName }}</p>
  <p>{{ userPass }}</p>
  <p>{{ userEmail }}</p> -->
  <button @click="sendData()">Send</button>
  <!-- <p>{{ users }}</p>-->
  <p className = "error">{{ error }}</p> 

  <div v-if="users.length == 0">
    <h2>No users found</h2>
  </div>

  <!-- v-else-if = "" -->
   <!-- v-else -->


  <!-- <div v-for="(el, index) in users" :key="index">
    <h3>{{ el.name }}</h3>
    <p>{{ el.email }}</p>
  </div>   տեղափոխում ենք User.vues -->
  <!-- <User v-for="(el,index) in users" :key="index" :user="el" @click="deleteUser(index)"/> -->
     <User v-for="(el,index) in users" :key="index" :user="el" :index="index" :deleteUser="deleteUser"/>
</template>

<script>
import User from './components/User.vue'
export default{
  components:{
    User
  },
  data(){
    return{
      users:[],
      userName:'',
      userPass:'',
      userEmail:'',
      error:''
    }
  },
  methods:{
    sendData(){
      if(this.userName === '' || this.userPass === '' || this.userEmail === ''){
        this.error = 'All fields are required'
        return
      }
      this.error = '';

      this.users.push({
        name: this.userName,
        pass: this.userPass,
        email: this.userEmail
      })
    },
    deleteUser(index){
      this.users.splice(index,1);
    }
  }
}

</script>



