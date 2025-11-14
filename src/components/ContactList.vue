<template>
  <div>
    <h4>Danh bạ</h4>
    <ul class="list-group">
      <li
        v-for="(contact, index) in contacts"
        :key="index"
        class="list-group-item d-flex justify-content-between align-items-center"
        :class="{ active: index === activeIndex }"
        @click="$emit('update:activeIndex', index)"
      >
        <div>
          <strong>{{ contact.name }}</strong><br />
          <small>{{ contact.email }}</small>
        </div>
        <div>
          <button class="btn btn-sm btn-warning mr-2" @click.stop="$emit('edit', contact)">
            <i class="fas fa-edit"></i>
          </button>
          <button class="btn btn-sm btn-danger" @click.stop="$emit('delete', contact)">
            <i class="fas fa-trash"></i>
          </button>
        </div>
      </li>
    </ul>

    <p v-if="contacts.length === 0" class="text-muted mt-3">
      Chưa có liên hệ nào.
    </p>
  </div>
</template>

<script>
export default {
  name: "ContactList",
  props: {
    contacts: {
      type: Array,
      default: () => [],
    },
    activeIndex: {
      type: Number,
      default: -1,
    },
  },
};
</script>

<style>
.list-group-item.active {
  background-color: #007bff;
  color: white;
}
</style>
