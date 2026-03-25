<template>
  <li class="list-group-item">
    <input
      type="checkbox"
      class="pointer me-3"
      @change="onChange"
    />
    <span></span>
    <span class="pointer"> {{ todoList.todo }} </span>
    <span class="float-end badge bg-secondary pointer">삭제</span>
  </li>
</template>
<script>
export default {
  name: 'TodoListItem',
  data() {
    return {
      isCompleted: true,
    };
  },
  methods: {
    onChange(e) {
      this.isCompleted = e.target.checked;
      console.log(this.isCompleted);
      this.$emit('add-complete',this.isCompleted)
    },
  },
  props: ['todoList'],
};
</script>
