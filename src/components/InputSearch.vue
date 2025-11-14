<template>
  <div class="input-search">
    <input
      type="text"
      :value="modelValue"
      @input="$emit('update:modelValue', $event.target.value)"
      @keyup.enter="$emit('submit')"
      placeholder="Tìm kiếm..."
      class="form-control"
    />
  </div>
</template>

<script>
export default {
  name: "InputSearch",
  props: {
    modelValue: String
  },
  emits: ["update:modelValue", "submit"]
};
</script>

<style scoped>
.input-search input {
  width: 100%;
  padding: 8px 12px;
  border-radius: 8px;
  border: 1px solid #ccc;
}
</style>
