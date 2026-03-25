<template>
  <div class="row">
    <div class="col">
      <ul class="list-group">
        <TodoListItem @delete-todo="deleteTodo" @add-complete="isComplete" v-for="(list, i) in todoList" :key="i" :todoList="list, i"/>
      </ul>
    </div>
  </div>
</template>
<script>
import TodoListItem from './TodoListItem.vue';

export default {
  name: 'TodoList',
  props: ['todoList'],
  components: {
    TodoListItem
  },
  methods: {
    isComplete(isCompleted){
      // console.log(isCompleted);
      this.$emit('add-complete',isCompleted)
    },
    deleteTodo(id){
      // console.log(id)
      this.$emit('delete-todo',id)
    }
  },
};
</script>
