<template>
  <div id="app">
    <AppHeader @search="searchText = $event" />

    <div class="container mt-4">
      <router-view :searchText="searchText"></router-view>
    </div>
  </div>
</template>

<script>
import AppHeader from "@/components/AppHeader.vue";

export default {
  components: { AppHeader },
  data() {
    return {
      searchText: ""
    };
  }
};
</script>
