<template>
  <div class="page row">

    <!-- CỘT TRÁI -->
    <div class="col-md-6">

      <!-- TIÊU ĐỀ + THANH TÌM KIẾM CHUNG MỘT HÀNG -->
      <div class="d-flex align-items-center justify-content-between mb-3">

  <!-- Ô TÌM KIẾM ĐẨY SÁT QUA PHẢI -->
  <div style="width: 280px;">
    <InputSearch
      v-model="searchText"
      @submit="searchContact"
    />
  </div>
</div>

      <!-- DANH SÁCH DANH BẠ -->
      <ContactList
        :contacts="filteredContacts"
        v-model:activeIndex="activeIndex"
      />

      <!-- NÚT XÓA + THÊM -->
      <div class="mt-3 d-flex justify-content-between">
        <button class="btn btn-sm btn-danger" @click="removeAllContacts">
          <i class="fas fa-trash"></i> Xóa tất cả
        </button>

        <router-link to="/contacts/add" class="btn btn-sm btn-success">
          <i class="fas fa-plus"></i> Thêm mới
        </router-link>
      </div>

    </div>

    <!-- CỘT PHẢI -->
    <div class="col-md-6">
      <div v-if="activeContact">
        <h4>Chi tiết liên hệ</h4>

        <ContactCard :contact="activeContact" />

        <router-link
          :to="{ name: 'contact.edit', params: { id: activeContact._id } }"
          class="btn btn-warning mt-2"
        >
          <i class="fas fa-edit"></i> Chỉnh sửa
        </router-link>
      </div>
    </div>

  </div>
</template>

<script>
import ContactService from "@/services/contact.service";
import ContactList from "@/components/ContactList.vue";
import ContactCard from "@/components/ContactCard.vue";
import InputSearch from "@/components/InputSearch.vue";

export default {
  name: "ContactBook",
  components: { ContactList, ContactCard, InputSearch },
  data() {
    return {
      contacts: [],
      activeIndex: -1,
      searchText: "",
    };
  },
  computed: {
    activeContact() {
      if (this.activeIndex < 0) return null;
      return this.filteredContacts[this.activeIndex];
    },
    filteredContacts() {
      if (!this.searchText) return this.contacts;
      return this.contacts.filter((contact) =>
        contact.name.toLowerCase().includes(this.searchText.toLowerCase())
      );
    },
  },
  methods: {
    async retrieveContacts() {
      try {
        this.contacts = await ContactService.getAll();
      } catch (err) {
        console.error(err);
      }
    },
    async removeAllContacts() {
      if (confirm("Bạn có chắc muốn xóa toàn bộ danh bạ?")) {
        await ContactService.deleteAll();
        this.retrieveContacts();
      }
    },
    searchContact() {
      this.activeIndex = -1;
    },
  },
  mounted() {
    this.retrieveContacts();
  },
};
</script>

<style scoped>
.page {
  padding: 20px;
}
</style>
