<template>
  <form @submit.prevent="handleSubmit">
    <div class="mb-3">
      <label class="form-label">Tên</label>
      <input v-model="localContact.name" class="form-control" required />
    </div>

    <div class="mb-3">
      <label class="form-label">E-mail</label>
      <input v-model="localContact.email" type="email" class="form-control" />
    </div>

    <div class="mb-3">
      <label class="form-label">Địa chỉ</label>
      <input v-model="localContact.address" class="form-control" />
    </div>

    <div class="mb-3">
      <label class="form-label">Điện thoại</label>
      <input v-model="localContact.phone" class="form-control" />
    </div>

    <div class="mb-3 form-check">
      <input v-model="localContact.favorite" type="checkbox" class="form-check-input" id="fav"/>
      <label for="fav" class="form-check-label">Liên hệ yêu thích</label>
    </div>

    <button type="submit" class="btn btn-primary me-2">Lưu</button>

    <button 
      v-if="localContact._id"
      type="button"
      class="btn btn-danger me-2"
      @click="$emit('delete', localContact._id)"
    >
      Xóa
    </button>

    <router-link to="/" class="btn btn-secondary">Thoát</router-link>
  </form>
</template>

<script>
export default {
  name: "ContactForm",
  props: {
    contact: {
      type: Object,
      required: true,
    },
  },

  data() {
    return {
      localContact: { ...this.contact }, // copy tránh sửa trực tiếp props
    };
  },

  methods: {
    handleSubmit() {
      this.$emit("submit", this.localContact);  // ✔ Gửi dữ liệu về ContactEdit.vue
    },
  },
};
</script>
