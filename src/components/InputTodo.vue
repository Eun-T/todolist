<template>
  <div class="row mb-3">
    <div class="col">
      <div class="input-group">
        <input type="text" class="form-control" v-model="doing" />
        <button class="btn btn-primary" type="button" @click="$emit('add-todo',doing)">추가</button>
      </div>
    </div>
  </div>
</template>
<script>
export default {
  name: 'InputTodo',
  methods: {
    // addTodo(doing) {
    //   todoList.push({id: 100, todo: `${doing}`, completed: false})
    // },
  },
  data() {
    return {
      doing: "",
    };
  },
};
</script>
