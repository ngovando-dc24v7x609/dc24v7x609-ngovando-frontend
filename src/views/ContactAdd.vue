<template>
  <div class="container mt-4">
    <h3 class="mb-3">Thêm danh bạ</h3>

    <form @submit.prevent="submitForm" class="form">
      <div class="mb-3">
        <label class="form-label">Tên:</label>
        <input v-model="contact.name" class="form-control" required />
      </div>

      <div class="mb-3">
        <label class="form-label">Email:</label>
        <input v-model="contact.email" type="email" class="form-control" required />
      </div>

      <div class="mb-3">
        <label class="form-label">Số điện thoại:</label>
        <input v-model="contact.phone" class="form-control" required />
      </div>

      <div class="mb-3">
        <label class="form-label">Địa chỉ:</label>
        <input v-model="contact.address" class="form-control" />
      </div>

      <button type="submit" class="btn btn-primary me-2">Lưu</button>
      <router-link to="/" class="btn btn-secondary">Hủy</router-link>
    </form>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "ContactAdd",
  data() {
    return {
      contact: {
        name: "",
        email: "",
        phone: "",
        address: "",
      },
    };
  },
  methods: {
    async submitForm() {
      try {
        // Gửi yêu cầu POST qua proxy (/api => localhost:3000)
        await axios.post("/api/contacts", this.contact);

        alert("Thêm contact thành công!");
        this.$router.push("/");
      } catch (error) {
        console.error("Lỗi khi thêm contact:", error);
        alert("Có lỗi xảy ra khi thêm contact.");
      }
    },
  },
};
</script>

<style scoped>
.container {
  max-width: 500px;
}
</style>
