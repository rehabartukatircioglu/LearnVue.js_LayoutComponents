<script setup>
/*
Sayfada Header ile alakalı bişey olmadığı için sayfadan emoji kayboldu. Kullanmak için header komponentini çağırman lazım
*/
/*
Seperate the <main> and <footer> elements into <Main/> and <Footer/> components and use them in App.vue
Create tha component file in /components
Set up the script/template/style skeleton
Pull relevant JS, HTML and CSS into the component
Use component in App.vue template
*/
import Header from "@/components/Header.vue"; //"Header", component adına refer ediyor. Çağırdığın için şimdi kullanabilirsin.
import Main from "@/components/Main.vue";
import Footer from "@/components/Footer.vue";
</script>

<!-- yukarıda eklediğin componentleri burada çağır. Header, Main ve Footer child component -->
<template>
  <Header />
  <Main />
  <Footer />
</template>

<style scoped></style>
