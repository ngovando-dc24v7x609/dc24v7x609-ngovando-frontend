<template>
  <div class="contact-edit-page">

    <h2 class="text-center mb-4">SỬA THÔNG TIN LIÊN HỆ</h2>

    <div class="form-wrapper shadow-sm p-4 rounded">
      <ContactForm
        v-if="contact"
        :contact="contact"
        @submit="updateContact"
        @delete="deleteContact"
      />
    </div>

  </div>
</template>

<script>
import ContactForm from "@/components/ContactForm.vue";
import ContactService from "../services/contact.service.js";

export default {
  name: "ContactEdit",
  components: { ContactForm },

  data() {
    return {
      contact: null,
    };
  },

  async created() {
    const id = this.$route.params.id;
    try {
      this.contact = await ContactService.get(id);
    } catch (error) {
      console.error("Lỗi khi tải contact:", error);
    }
  },

  methods: {
    async updateContact(updatedContact) {
      try {
        await ContactService.update(this.$route.params.id, updatedContact);
        alert("Cập nhật thành công!");
        this.$router.push("/");
      } catch (error) {
        console.error("Cập nhật thất bại:", error);
      }
    },

    async deleteContact(id) {
      if (confirm("Bạn có chắc muốn xóa không?")) {
        await ContactService.delete(id);
        alert("Đã xóa!");
        this.$router.push("/");
      }
    }
  },
};
</script>

<style scoped>
.contact-edit-page {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 40px;
}

.form-wrapper {
  width: 450px;
  background: white;
  border: 1px solid #ddd;
}
</style>
