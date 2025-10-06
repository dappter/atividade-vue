<script setup>
import { ref } from 'vue';
import TaskList from './components/TaskList.vue';

const newTaskText = ref('');
const tasks = ref([
  { id: 1, text: 'Exemplo de Tarefa' }
]);
let nextId = tasks.value.length + 1;

const addTask = () => {
  if (newTaskText.value.trim() === '') {
    alert('Por favor, digite o nome da tarefa.');
    return;
  }

  const newTask = {
    id: nextId++,
    text: newTaskText.value.trim()
  };

  tasks.value.push(newTask);
  newTaskText.value = '';
};

const removeTask = (taskId) => {
  if (confirm('Tem certeza que deseja remover esta tarefa?')) {
    tasks.value = tasks.value.filter(task => task.id !== taskId);
  }
};
</script>

<template>
  <div id="todo-app">
    <header class="header">
      <h1>Lista de Tarefas (Todo-Vue)</h1>
    </header>

    <div class="form">
      <input 
        type="text" 
        v-model="newTaskText" 
        @keyup.enter="addTask" 
        placeholder="Adicionar nova tarefa..."
        class="input"
      >

      <button @click="addTask" class="add">Adicionar</button>
    </div>

    <TaskList :tasks="tasks" @remove-task="removeTask" />

  </div>
</template>

<style>

#todo-app {
  width: 1000px;
  margin: 0px auto;
  padding: 25px;
  background: black;
  border-radius: 12px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
  font-family: sans-serif;
}

.header h1 {
  text-align: center;
  color: white;
  margin-bottom: 25px;
  font-weight: 700;
  font-family: 'Times New Roman', Times, serif;
}

.form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.input {
  flex-grow: 1;
  padding: 10px 15px;
  border: 2px solid white;
  border-radius: 8px;
  font-size: 1em;
  outline: none;
  transition: border-color 0.2s;
}

.input:focus {
  border-color: blue;
}

.add {
  background-color: greenyellow;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  transition: background-color 0.2s;
}

.add:hover {
  background-color: white;
  color: greenyellow;
}
</style>