<template>
  <li class="list-group-item d-flex justify-content-between align-items-center">
    <div>
      <strong>{{ contact.name }}</strong><br />
      <small>{{ contact.email }}</small><br />
      <small>{{ contact.phone }}</small>
    </div>
    <div>
      <button class="btn btn-sm btn-danger" @click="$emit('delete', contact.id)">Xóa</button>
    </div>
  </li>
</template>

<script>
export default {
  name: "ContactCard",
  props: {
    contact: {
      type: Object,
      required: true,
    },
  },
};
</script>

<style scoped>
.list-group-item {
  padding: 12px;
  border-radius: 8px;
  margin-bottom: 8px;
}
</style>

