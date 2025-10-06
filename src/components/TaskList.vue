<script setup>
import { defineProps, defineEmits } from 'vue';
import TaskItem from './TaskItem.vue';


const props = defineProps({
tasks: {
type: Array,
default: () => []
}
});

const emit = defineEmits(['remove-task']);

const handleRemoveTask = (taskId) => {
emit('remove-task', taskId);
};
</script>

<template>
  <div class="conteiner">
    <h3 v-if="tasks.length === 0" class="sem-tarefa">Nenhuma tarefa adicionada.</h3>
    <div v-else class="div-tarefa">
      <TaskItem
        v-for="task in tasks"
        :key="task.id"
        :task="task"
        @remove="handleRemoveTask"
      />
    </div>
  </div>
</template>

<style scoped>
.conteiner {
margin-top: 20px;
}

.sem-tarefa {
text-align: center;
color: grey;
font-style: italic;
}

.div-tarefa {
display: flex;
flex-direction: column;
gap: 5px;
}
</style>