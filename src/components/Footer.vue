<script setup>
import { ref } from "vue";
const year = ref("2026"); //aşağıda yılı kullandığı için bunu da alman lazım. ref kullanıyorsan import ref satırını da öncesine eklemen lazım
</script>

<template>
  <footer>
    <p>&copy; {{ year }}</p>
  </footer>
</template>

<style scoped>
footer {
  position: fixed;
  bottom: 0;
  padding-bottom: 20px;
}

footer p {
  color: blue;
}
</style>
