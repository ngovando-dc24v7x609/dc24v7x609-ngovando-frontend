<template>
  <nav class="navbar navbar-dark bg-dark px-3 d-flex justify-content-between">
    <!-- Logo + Title -->
    <div class="d-flex align-items-center">
      <span class="navbar-brand mb-0 h1 text-white">📒 Quản Lý Danh Bạ</span>
    </div>
<div style="width: 260px;">
      <InputSearch
        v-model="searchText"
        @submit="emitSearch"
      />
    </div>
    <!-- Menu bên phải -->
    <div class="d-flex align-items-center">
      <router-link to="/" class="text-white me-3 nav-link-custom">Danh bạ</router-link>
      <router-link to="/add" class="text-white nav-link-custom">Thêm liên hệ</router-link>
    </div>
  </nav>
</template>

<script>
export default {
  name: "AppHeader",
};
</script>

<style scoped>
.nav-link-custom {
  font-size: 16px;
  color: white;
  text-decoration: none;
  opacity: 0.9;
}
.nav-link-custom:hover {
  opacity: 1;
  text-decoration: underline;
}
</style>
