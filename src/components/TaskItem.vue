<script setup>
import { defineProps, defineEmits } from 'vue';


const props = defineProps({
task: {
type: Object,
required: true
}
});

const emit = defineEmits(['remove']);

const removeTask = () => {
emit('remove', props.task.id);
};
</script>

<template>
<div class="item-tarefa">
  <span class="texto-tarefa">{{ task.text }}</span>
  <button @click="removeTask" class="remover">Remover</button>
</div>
</template>

<style scoped>

.item-tarefa {
display: flex;
justify-content: space-between;
align-items: center;
padding: 10px 15px;
margin-bottom: 8px;
background-color: #f5f5f5;
border-radius: 6px;
box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
border-left: 6px solid #7c3aed;
transition: background-color 0.2s;
}

.item-tarefa:hover {
background-color: #e0e7ff;
}

.texto-tarefa {
flex-grow: 1;
font-size: 1.1em;
color: #18181b;
}

.remover {
background-color: #ef4444;
color: white;
border: none;
padding: 6px 12px;
border-radius: 4px;
cursor: pointer;
font-weight: 600;
transition: background-color 0.2s;
}

.remover:hover {
background-color: #7c3aed;
color: white;
}
</style>