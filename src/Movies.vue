<template>
  <ul align="center">
    <li v-for="(title,rating) in titles" :key="rating">
      {{ title }}
      <p v-if="rating =  titles ">Top rated</p>
      <p v-else>Low Rating Movie</p>
    </li><
  </ul>
</template>

<script>
export default{
  data(){
    return{
      titles :['Titanic' + '5', 'Waterworld' + '3' , 'Zombieland' + '5']
    }
  }
}
</script>
