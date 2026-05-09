<script setup>
import { computed, inject, ref } from "vue";

const tasks = inject("tasks");
const addTask = inject("addTask");
const deleteTask = inject("deleteTask");
const toggleTask = inject("toggleTask");

const showForm = ref(false);
const input = ref("");
const showCompleted = ref(false);

const validate = (text) => text.length >= 3;

const filteredTasks = computed(() => {
	return showCompleted.value ? tasks.filter((t) => t.completed) : tasks;
});

const submit = () => {
	if (!validate(input.value)) return;
	addTask(input.value);
	input.value = "";
};
</script>

<template>
	<button @click="showForm = !showForm">Toggle Form</button>

	<div v-if="showForm">
		<input v-model="input" placeholder="Task name" />
		<button @click="submit">Add</button>
	</div>

	<button @click="showCompleted = !showCompleted">Show Completed</button>

	<div v-if="filteredTasks.length === 0">No tasks available</div>

	<div
		v-for="task in filteredTasks"
		:key="task.id"
		:style="{
			backgroundColor: task.completed ? 'lightgreen' : '',
			border: task.completed ? '2px solid red' : '',
		}"
	>
		<span>
			{{ task.name }}
		</span>
		<button @click="toggleTask(task.id)">Mark as completed</button>
		<button @click="deleteTask(task.id)">Delete</button>
	</div>
</template>
