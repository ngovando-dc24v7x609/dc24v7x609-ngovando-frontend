<template>
  <div class="home">
    <h2>Trang chủ</h2>
    <p>Chào mừng bạn đến với ứng dụng Danh bạ!</p>

    <router-link to="/" class="btn btn-primary mt-3">
      Đi đến danh bạ
    </router-link>
  </div>
</template>

<script>
export default {
  name: "HomeView",
};
</script>

<style scoped>
.home {
  padding: 20px;
}
</style>

