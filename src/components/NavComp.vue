<template>
  <nav class="navbar navbar-expand-lg bg-primary">
    <div class="container justify-content-evenly">
            <router-link to="/" class="nav-link" ><span class="material-icons-round">home</span></router-link>

            <router-link to="/about" class="nav-link"><span class="material-icons-round">info</span></router-link>

            <router-link to="/post" class="nav-link"><span class="material-icons-round">featured_play_list</span></router-link>
    </div>
  </nav>
</template>

<script>  

export default {
  name: 'NavComp'
}
</script>
<style scoped>
  .material-icons-round {
    color: white;
    font-size: 1.4em;
    background-color: rgb(218, 218, 218, 0.158);
    padding: 0.3em;
    border-radius: 50% ;
    margin: 0.5em;
  } 
 
  </style>
