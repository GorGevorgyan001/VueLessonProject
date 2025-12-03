<style scoped>
h3{
  font-weight: lighter;
}
p{
  color: red;
}
</style>

<template>
  <h3>{{ info }}</h3>
  <p>{{someInfo}}</p>


  <button type="button" @click="this.info = 'Some new'">Send</button>
</template>

<script>
export default{
  data(){
    return{
      info: 'Title',
      someInfo: 'Some info'
    }
  }
}

</script>



