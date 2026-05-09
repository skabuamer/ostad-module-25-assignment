<script setup>
import { provide, reactive } from "vue";
import TaskList from "./components/TaskList.vue";

const tasks = reactive(JSON.parse(localStorage.getItem("tasks")) || []);

const save = () => {
	localStorage.setItem("tasks", JSON.stringify(tasks));
};

const addTask = (name) => {
	if (name.length < 3) return;
	tasks.push({ id: Date.now(), name, completed: false });
	save();
};

const deleteTask = (id) => {
	const index = tasks.findIndex((t) => t.id === id);
	tasks.splice(index, 1);
	save();
};

const toggleTask = (id) => {
	const task = tasks.find((t) => t.id === id);
	task.completed = !task.completed;
	save();
};

provide("tasks", tasks);
provide("addTask", addTask);
provide("deleteTask", deleteTask);
provide("toggleTask", toggleTask);
</script>

<template>
	<TaskList />
</template>
