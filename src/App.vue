<script setup>
import { onMounted, ref } from 'vue';
import Button from './components/Button.vue';
import Card from './components/Card.vue';
import Checkbox from './components/Checkbox.vue';
import Modal from './components/Modal.vue';
import axios from 'axios';


const newTodo = ref('');
const modalTodo = ref('');
const isModalOpen = ref(false);
const editingId = ref(null);
const editText = ref('');

// const addTodo = () => {
//   if (newTodo.value.trim()) {
//     todos.value.push({
//       id: Date.now(),
//       text: newTodo.value,
//       completed: false
//     });
//     newTodo.value = '';
//   }
// };

// const deleteTodo = (id) => {
//   todos.value = todos.value.filter(todo => todo.id !== id);
// };

const startEdit = (todo) => {
  editingId.value = todo.id;
  editText.value = todo.title;
};

const cancelEdit = () => {
  editingId.value = null;
  editText.value = '';
};

// const updateTodo = (id) => {
//   if (editText.value.trim()) {
//     const todo = todos.value.find(t => t.id === id);
//     if (todo) {
//       todo.text = editText.value;
//     }
//     cancelEdit();
//   }
// };

  const todoList = ref(null);

  async function displayList () {
    const apiLink = await axios.get('http://todo-api.test/api/v1/todos/')
    todoList.value = apiLink.data
  }

  onMounted(function(){
     displayList()
  }) 

  const addTodo = async () => {
    const response = await axios.post('http://todo-api.test/api/v1/todos/',{
       "title": newTodo.value,
    })

    displayList();
  }

  const openModal = () => {
    isModalOpen.value = true;
    modalTodo.value = '';
  }

  const addTodoFromModal = async () => {
    if (modalTodo.value.trim()) {
      await axios.post('http://todo-api.test/api/v1/todos/',{
        "title": modalTodo.value,
      })
      isModalOpen.value = false;
      modalTodo.value = '';
      displayList();
    }
  }

  const deleteTodo = async (id) => {
    const apiLink = await axios.delete(`http://todo-api.test/api/v1/todos/${id}`)
    displayList();
  }

  const updateTodo = async (id) => {
    const apiLink = await axios.put(`http://todo-api.test/api/v1/todos/${id}`, {
      "title": editText.value
    })
    cancelEdit();
    displayList();
  }

</script>

<template>
  <div class="min-h-screen bg-gray-100 py-8 px-4">
    <div class="max-w-2xl mx-auto">
      <h1 class="text-4xl font-bold text-gray-900 mb-8 text-center">Todo App</h1>
      
      <Card class="mb-6">
        <div class="flex gap-2">
          <input
            v-model="newTodo"
            @keyup.enter="addTodo"
            type="text"
            placeholder="Add a new todo..."
            class="flex-1 px-4 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
          <Button @click="addTodo" variant="primary">Add</Button>
          <Button @click="openModal" variant="success">Add with Modal</Button>
        </div>
      </Card>

      <Modal v-model="isModalOpen" title="Add New Todo">
        <div class="space-y-4">
          <input
            v-model="modalTodo"
            @keyup.enter="addTodoFromModal"
            type="text"
            placeholder="Enter todo text..."
            class="w-full px-4 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            autofocus
          />
        </div>
        <template #footer>
          <div class="flex justify-end gap-2">
            <Button @click="isModalOpen = false" variant="secondary">Cancel</Button>
            <Button @click="addTodoFromModal" variant="primary">Add Todo</Button>
          </div>
        </template>
      </Modal>

      <div class="space-y-3">
        <Card v-for="todo in todoList" :key="todo.id" hoverable>
          <div v-if="editingId === todo.id" class="flex items-center gap-2">
            <input
              v-model="editText"
              @keyup.enter="updateTodo(todo.id)"
              @keyup.esc="cancelEdit"
              type="text"
              class="flex-1 px-4 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              autofocus
            />
            <Button @click="updateTodo(todo.id)" variant="success">Update</Button>
            <Button @click="cancelEdit" variant="secondary">Cancel</Button>
          </div>
          <div v-else class="flex items-center justify-between">
            <Checkbox
              v-model="todo.completed"
              :label="todo.title"
              :class="{ 'line-through opacity-60': todo.completed }"
            />
            <div class="flex gap-2">
              <Button @click="startEdit(todo)" variant="secondary">Edit</Button>
              <Button @click="deleteTodo(todo.id)" variant="danger">Delete</Button>
            </div>
          </div>
        </Card>
      </div>

      <Card v-if="!todoList" class="text-center text-gray-500">
        No todos yet. Add one above!
      </Card>
    </div>
  </div>
</template>
