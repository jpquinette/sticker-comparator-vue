

<template>
  <div id="app">
    <h1>Sticker Comparator</h1>
    <UserComparison/>
  </div>
</template>

<script>
import UserComparison from './components/UserComparison.vue';

export default {
  name: "App",
  components: {UserComparison}
}
</script>