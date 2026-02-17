<template>
  <div class="Todo-wrapper">
    <div class="Todo-input-row Container">
      <input
        v-model="newTodo"
        @keyup.enter="addTodo"
        class="Todo-input"
        placeholder="Neue Aufgabe..."
        ref="todoInput"
      />
      <div
        class="Todo-add-btn"
        :class="{ 'is-disabled': !newTodo.trim() }"
        @click="addTodo"
        title="Hinzufuegen"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          viewBox="0 0 16 16"
          width="14px"
          height="14px"
        >
          <line
            stroke="var(--color-foreground)"
            stroke-width="2"
            stroke-linecap="round"
            x1="8" y1="2" x2="8" y2="14"
          />
          <line
            stroke="var(--color-foreground)"
            stroke-width="2"
            stroke-linecap="round"
            x1="2" y1="8" x2="14" y2="8"
          />
        </svg>
      </div>
    </div>

    <div class="Todo-list">
      <transition-group name="fade" tag="div">
        <div
          v-for="todo in todos"
          :key="todo.id"
          class="Todo-item Container"
          :class="{ 'is-completed': todo.completed }"
        >
          <div class="Todo-checkbox-wrapper" @click="toggleTodo(todo)">
            <div class="Todo-checkbox" :class="{ 'is-checked': todo.completed }">
              <svg
                v-if="todo.completed"
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 12 12"
                width="10px"
                height="10px"
              >
                <polyline
                  fill="none"
                  stroke="var(--color-background)"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  points="2,6 5,9 10,3"
                />
              </svg>
            </div>
          </div>
          <span class="Todo-text" @click="toggleTodo(todo)">{{ todo.text }}</span>
          <div class="Todo-delete" @click="removeTodo(todo.id)" title="Loeschen">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 12 12"
              width="10px"
              height="10px"
            >
              <line
                stroke="var(--color-background-lightest)"
                stroke-width="2"
                stroke-linecap="round"
                x1="2" y1="2" x2="10" y2="10"
              />
              <line
                stroke="var(--color-background-lightest)"
                stroke-width="2"
                stroke-linecap="round"
                x1="10" y1="2" x2="2" y2="10"
              />
            </svg>
          </div>
        </div>
      </transition-group>

      <p v-if="todos.length === 0" class="Todo-empty">
        Noch keine Aufgaben.
      </p>
    </div>

    <div class="Todo-footer Container" v-if="todos.length > 0">
      <span class="Todo-count">{{ incompleteTodos }}/{{ todos.length }} offen</span>
      <span
        v-if="completedTodos > 0"
        class="Todo-clear TextButton"
        @click="clearCompleted"
      >
        Erledigte entfernen
      </span>
    </div>
  </div>
</template>

<script>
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
      return this.todos.filter(t => !t.completed).length
    },
    completedTodos() {
      return this.todos.filter(t => t.completed).length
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
      const stored = localStorage.getItem('pomotroid-todos')
      if (stored) {
        try {
          this.todos = JSON.parse(stored)
        } catch (e) {
          this.todos = []
        }
      }
    },

    saveTodos() {
      localStorage.setItem('pomotroid-todos', JSON.stringify(this.todos))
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

    toggleTodo(todo) {
      todo.completed = !todo.completed
      this.saveTodos()
    },

    removeTodo(id) {
      this.todos = this.todos.filter(t => t.id !== id)
      this.saveTodos()
    },

    clearCompleted() {
      this.todos = this.todos.filter(t => !t.completed)
      this.saveTodos()
    }
  }
}
</script>

<style lang="scss" scoped>
.Todo-wrapper {
  display: flex;
  flex-direction: column;
  height: calc(100vh - 68px);
}

.Todo-input-row {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
}

.Todo-input {
  flex: 1;
  background: var(--color-background-light);
  border: none;
  border-bottom: 2px solid var(--color-background-lightest);
  color: var(--color-foreground);
  font-family: 'Lato', sans-serif;
  font-size: 14px;
  padding: 8px 0;
  outline: none;
  transition: $transitionDefault;
  -webkit-app-region: no-drag;
  &:focus {
    border-bottom-color: var(--color-short-round);
  }
  &::placeholder {
    color: var(--color-background-lightest);
  }
}

.Todo-add-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border: 1.5px solid var(--color-background-lightest);
  border-radius: 50%;
  cursor: pointer;
  transition: $transitionDefault;
  -webkit-app-region: no-drag;
  &:hover {
    border-color: var(--color-short-round);
    & line {
      stroke: var(--color-short-round);
    }
  }
  &.is-disabled {
    opacity: 0.3;
    pointer-events: none;
  }
}

.Todo-list {
  flex: 1;
  overflow-y: auto;
  padding-bottom: 8px;
}

.Todo-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding-top: 8px;
  padding-bottom: 8px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  transition: $transitionDefault;
  &:hover {
    background-color: var(--color-background-light);
    & .Todo-delete {
      opacity: 1;
    }
  }
  &.is-completed .Todo-text {
    text-decoration: line-through;
    color: var(--color-background-lightest);
  }
}

.Todo-checkbox-wrapper {
  cursor: pointer;
  -webkit-app-region: no-drag;
}

.Todo-checkbox {
  width: 18px;
  height: 18px;
  border: 2px solid var(--color-background-lightest);
  border-radius: 3px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: $transitionDefault;
  &.is-checked {
    background-color: var(--color-short-round);
    border-color: var(--color-short-round);
  }
}

.Todo-text {
  flex: 1;
  font-size: 14px;
  cursor: pointer;
  word-break: break-word;
  transition: $transitionDefault;
  -webkit-app-region: no-drag;
}

.Todo-delete {
  opacity: 0;
  cursor: pointer;
  padding: 4px;
  transition: $transitionDefault;
  -webkit-app-region: no-drag;
  &:hover line {
    stroke: var(--color-focus-round);
  }
}

.Todo-empty {
  text-align: center;
  color: var(--color-background-lightest);
  font-size: 14px;
  padding: 40px 0;
}

.Todo-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 8px;
  padding-bottom: 12px;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
}

.Todo-count {
  color: var(--color-background-lightest);
  font-size: 12px;
}

.Todo-clear {
  font-size: 12px;
  cursor: pointer;
  -webkit-app-region: no-drag;
}
</style>
