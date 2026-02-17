<template>
  <div class="todo-container">
    <div class="todo-header">
      <h2>Todo List</h2>
      <button @click="$emit('close')" class="close-btn" title="Back to Timer">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <line x1="18" y1="6" x2="6" y2="18"></line>
          <line x1="6" y1="6" x2="18" y2="18"></line>
        </svg>
      </button>
    </div>

    <div class="todo-input-wrapper">
      <input
        v-model="newTodo"
        @keyup.enter="addTodo"
        class="todo-input"
        placeholder="Add a new task..."
        ref="todoInput"
      />
      <button @click="addTodo" class="add-btn" :disabled="!newTodo.trim()">
        Add
      </button>
    </div>

    <div class="todo-list">
      <transition-group name="todo-item" tag="div">
        <div
          v-for="todo in todos"
          :key="todo.id"
          class="todo-item"
          :class="{ completed: todo.completed }"
        >
          <input
            type="checkbox"
            :id="`todo-${todo.id}`"
            v-model="todo.completed"
            @change="saveTodos"
            class="todo-checkbox"
          />
          <label :for="`todo-${todo.id}`" class="todo-label">
            {{ todo.text }}
          </label>
          <button @click="removeTodo(todo.id)" class="delete-btn">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polyline points="3 6 5 6 21 6"></polyline>
              <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path>
            </svg>
          </button>
        </div>
      </transition-group>

      <div v-if="todos.length === 0" class="empty-state">
        No tasks yet. Add one above!
      </div>
    </div>

    <div class="todo-footer" v-if="todos.length > 0">
      <span class="todo-count">
        {{ incompleteTodos }} of {{ todos.length }} remaining
      </span>
      <button
        v-if="completedTodos > 0"
        @click="clearCompleted"
        class="clear-completed"
      >
        Clear completed
      </button>
    </div>
  </div>
</template>

<script>
import { createLocalStore } from '@/utils/LocalStore'
import { logger } from '@/utils/logger'

const todoStore = createLocalStore()

export default {
  name: 'TodoList',
  data() {
    return {
      todos: [],
      newTodo: ''
    }
  },
  computed: {
    incompleteTodos() {
      return this.todos.filter(todo => !todo.completed).length
    },
    completedTodos() {
      return this.todos.filter(todo => todo.completed).length
    }
  },
  mounted() {
    this.loadTodos()
    this.$nextTick(() => {
      if (this.$refs.todoInput) {
        this.$refs.todoInput.focus()
      }
    })
  },
  methods: {
    loadTodos() {
      const stored = todoStore.get('todos')
      if (stored && Array.isArray(stored)) {
        this.todos = stored
      } else {
        this.todos = []
      }
    },
    saveTodos() {
      todoStore.set('todos', this.todos)
    },
    addTodo() {
      if (!this.newTodo.trim()) return

      this.todos.push({
        id: Date.now(),
        text: this.newTodo.trim(),
        completed: false
      })

      this.newTodo = ''
      this.saveTodos()
    },
    removeTodo(id) {
      this.todos = this.todos.filter(todo => todo.id !== id)
      this.saveTodos()
    },
    clearCompleted() {
      this.todos = this.todos.filter(todo => !todo.completed)
      this.saveTodos()
    }
  }
}
</script>

<style scoped>
.todo-container {
  width: 100%;
  height: 100%;
  padding: 16px;
  display: flex;
  flex-direction: column;
}

.todo-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.todo-header h2 {
  font-size: 1.1rem;
  font-weight: 300;
  letter-spacing: 0.05em;
  margin: 0;
}

.close-btn {
  background: none;
  border: none;
  color: var(--color-foreground-darker);
  cursor: pointer;
  padding: 4px;
  transition: color 0.2s;
  -webkit-app-region: no-drag;
}

.close-btn:hover {
  color: var(--color-foreground);
}

.todo-input-wrapper {
  display: flex;
  gap: 8px;
  margin-bottom: 12px;
}

.todo-input {
  flex: 1;
  padding: 8px;
  background: var(--color-background-light);
  border: 1px solid var(--color-background-lightest);
  border-radius: 4px;
  color: var(--color-foreground);
  font-size: 13px;
  transition: border-color 0.2s;
  -webkit-app-region: no-drag;
}

.todo-input:focus {
  outline: none;
  border-color: var(--color-foreground-darker);
}

.todo-input::placeholder {
  color: var(--color-foreground-darkest);
}

.add-btn {
  padding: 8px 12px;
  background: var(--color-background-lightest);
  border: none;
  border-radius: 4px;
  color: var(--color-foreground);
  font-size: 13px;
  cursor: pointer;
  transition: background-color 0.2s;
  -webkit-app-region: no-drag;
}

.add-btn:hover:not(:disabled) {
  background: var(--color-foreground-darkest);
}

.add-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.todo-list {
  flex: 1;
  overflow-y: auto;
  margin-bottom: 8px;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px;
  background: var(--color-background-light);
  border-radius: 4px;
  margin-bottom: 4px;
  transition: all 0.2s;
  -webkit-app-region: no-drag;
}

.todo-item:hover {
  background: var(--color-background-lightest);
}

.todo-item.completed {
  opacity: 0.5;
}

.todo-item.completed .todo-label {
  text-decoration: line-through;
  color: var(--color-foreground-darker);
}

.todo-checkbox {
  width: 16px;
  height: 16px;
  cursor: pointer;
  flex-shrink: 0;
}

.todo-label {
  flex: 1;
  cursor: pointer;
  user-select: none;
  word-break: break-word;
  font-size: 13px;
}

.delete-btn {
  background: none;
  border: none;
  color: var(--color-foreground-darkest);
  cursor: pointer;
  padding: 2px;
  opacity: 0;
  transition: opacity 0.2s, color 0.2s;
  flex-shrink: 0;
}

.todo-item:hover .delete-btn {
  opacity: 0.7;
}

.delete-btn:hover {
  opacity: 1;
  color: var(--color-focus-round);
}

.empty-state {
  text-align: center;
  padding: 24px;
  color: var(--color-foreground-darker);
  font-size: 13px;
}

.todo-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 8px;
  border-top: 1px solid var(--color-background-lightest);
}

.todo-count {
  color: var(--color-foreground-darker);
  font-size: 12px;
}

.clear-completed {
  background: none;
  border: none;
  color: var(--color-foreground-darker);
  cursor: pointer;
  font-size: 12px;
  padding: 2px 4px;
  transition: color 0.2s;
  -webkit-app-region: no-drag;
}

.clear-completed:hover {
  color: var(--color-focus-round);
}

/* Transitions */
.todo-item-enter-active,
.todo-item-leave-active {
  transition: all 0.2s;
}

.todo-item-enter {
  opacity: 0;
  transform: translateY(-10px);
}

.todo-item-leave-to {
  opacity: 0;
  transform: translateX(20px);
}

/* Scrollbar styling */
.todo-list::-webkit-scrollbar {
  width: 6px;
}

.todo-list::-webkit-scrollbar-track {
  background: transparent;
}

.todo-list::-webkit-scrollbar-thumb {
  background: var(--color-background-lightest);
  border-radius: 3px;
}

.todo-list::-webkit-scrollbar-thumb:hover {
  background: var(--color-foreground-darkest);
}
</style>
