<template>
  <div id="app" class="container">
    <div class="card card-body bg-light">
      <div class="title">:: Todolist App</div>
    </div>
    <div class="card card-default panel-borderless">
      전체 리스트 : {{ totalList }}
      <div class="card-body">
        <InputTodo :todoList="todoList" @add-todo="isClicked" />
        <TodoList :todoList="todoList" @add-complete="isCom" @deleteTodo="deletedTodo"/>
      </div>
    </div>
  </div>
</template>

<script>
import TodoList from './components/TodoList.vue';
import InputTodo from './components/InputTodo.vue';
let ts = new Date().getTime();
export default {
  name: 'App',
  computed: {
    totalList() {
      return this.todoList.length
    },
  },
  components: { InputTodo, TodoList },
  methods: {
    isClicked(doing){
      this.todoList.push({id:ts+(this.todoList.length), todo: `${doing}`, completed: false})
      doing = ""
    },
    isCom(isCompleted){
      console.log(isCompleted);
      this.todoList
    },
    deletedTodo(idx){
      let f = this.todoList.findIndex(u => u.id === idx)
      this.todoList.splice(f,1)
      
    }
  },
  data() {
    return {
      todoList: [
        { id: ts, todo: '자전거 타기', completed: false },
        { id: ts + 1, todo: '딸과 공원 산책', completed: true },
        { id: ts + 2, todo: '일요일 애견 카페', completed: false },
        { id: ts + 3, todo: 'Vue 원고 집필', completed: false },
      ],
    };
  },
};
</script>
