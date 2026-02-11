<template>
  <div id="app">
    <nav>
      <router-link to="/">Home</router-link> |
      <router-link to="/about">About</router-link> |
      
      <router-link to="/student">จัดการนักเรียน</router-link>
    </nav>
    
    <router-view/>
  </div>
</template>

<style>
/* ตกแต่งเมนูเล็กน้อย (ถ้าต้องการ) */
nav {
  padding: 30px;
  text-align: center;
}
nav a {
  font-weight: bold;
  color: #2c3e50;
  text-decoration: none;
  margin: 0 10px;
}
nav a.router-link-exact-active {
  color: #42b983;
}
</style>