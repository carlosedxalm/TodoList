<template>
  <div class="min-h-screen bg-gray-100 flex flex-col items-center p-6">
    <h1 class="text-3xl font-bold mb-4">To Do List</h1>

    <div class="flex gap-2 mb-6">
      <input v-model="newTask" placeholder="Digite uma tarefa" class="border rounded p-2 w-64" />
      <button @click="addTodo" class="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600">Adicionar</button>
    </div>

    <ul class="w-80">
      <li v-for="todo in todos" :key="todo.id" class="bg-white p-2 mb-2 rounded shadow flex justify-between items-center">
        <div class="flex items-center">
          <input type="checkbox" :checked="todo.completed" @change="toggleCompleted(todo)" class="mr-2" />
          <span :class="{ 'line-through text-gray-400': todo.completed }">{{ todo.title }}</span>
        </div>
        <button @click="deleteTodo(todo.id)" class="text-red-500 hover:underline">X</button>
      </li>
    </ul>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  data() {
    return {
      todos: [],
      newTask: ''
    };
  },
  methods: {
    async getTodos() {
      try {
        const res = await axios.get('http://localhost:3000/todos');
        this.todos = res.data;
      } catch (err) {
        console.error('Erro ao buscar tarefas:', err);
      
      }
    },
    async addTodo() {
      if (!this.newTask.trim()) return;
      try {
        await axios.post('http://localhost:3000/todos', { title: this.newTask.trim() });
        this.newTask = '';
        await this.getTodos();
      } catch (err) {
        console.error('Erro ao adicionar tarefa:', err);
      }
    },

    async toggleCompleted(todo) {
      try {
        const updated = todo.completed ? 0 : 1;
        await axios.put(`http://localhost:3000/todos/${todo.id}`, { completed: updated });
        await this.getTodos();
      } catch (err) {
        console.error('Erro ao atualizar tarefa:', err);
      }
    },

    async deleteTodo(id) {
      try {
        await axios.delete(`http://localhost:3000/todos/${id}`);
        await this.getTodos();
      } catch (err) {
        console.error('Erro ao deletar tarefa:', err);
      }
    }
  },
  
  mounted() {
    this.getTodos();
  }
};
</script>
