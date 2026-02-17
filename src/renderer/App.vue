<template>
  <div id="app">
    <app-titlebar />
    <transition name="slide-left" mode="out-in">
      <app-drawer v-if="drawerOpen" />
    </transition>
    <transition name="slide" mode="out-in">
      <app-timer v-if="currentView === 'timer'" key="timer" />
      <todo-list v-else-if="currentView === 'todo'" key="todo" @close="showTimer" />
    </transition>
    <app-notification-win v-if="os === 'win32' && notifications" />
    <app-notification v-else-if="os !== 'win32' && notifications" />

    <!-- Todo toggle button -->
    <button
      v-if="currentView === 'timer'"
      @click="showTodoList"
      class="todo-toggle-btn"
      title="Todo List"
    >
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M9 11l3 3L22 4"></path>
        <path d="M21 12v7a2 2 0 01-2 2H5a2 2 0 01-2-2V5a2 2 0 012-2h11"></path>
      </svg>
    </button>
  </div>
</template>

<script>
import appDrawer from '@/components/drawer/Drawer'
import appNotification from '@/components/notification/Notification'
import appNotificationWin from '@/components/notification/Notification-win'
import appTimer from '@/components/timer/Timer'
import appTitlebar from '@/components/Titlebar'
import TodoList from './components/ToDoList.vue'
import themer from '@/utils/Themer'

export default {
  name: 'pomotroid',

  components: {
    appDrawer,
    appNotification,
    appNotificationWin,
    appTimer,
    appTitlebar,
    TodoList
  },

  data() {
    return {
      currentView: 'timer'
    }
  },

  computed: {
    // store getters
    drawerOpen() {
      return this.$store.getters.drawerOpen
    },

    alwaysOnTop() {
      return this.$store.getters.alwaysOnTop
    },

    notifications() {
      return this.$store.getters.notifications
    },

    os() {
      return this.$store.getters.os
    },

    theme() {
      return this.$store.getters.theme
    }
  },

  methods: {
    showTodoList() {
      this.currentView = 'todo'
    },
    showTimer() {
      this.currentView = 'timer'
    },
    handleKeydown(e) {
      if (e.key === 'ArrowRight' && this.currentView === 'timer') {
        this.showTodoList()
      } else if ((e.key === 'ArrowLeft' || e.key === 'Escape') && this.currentView === 'todo') {
        this.showTimer()
      }
    }
  },

  created() {
    if (!this.theme || this.theme === 'pomotroid') return
    themer.apply(this.theme)
  },

  mounted() {
    window.addEventListener('keydown', this.handleKeydown)
  },

  beforeDestroy() {
    window.removeEventListener('keydown', this.handleKeydown)
  }
}
</script>

<style lang="scss">
#app {
  animation: fade-in 0.5s ease forwards;
  position: relative;
  overflow: hidden;
  height: 100vh;
}

.todo-toggle-btn {
  position: absolute;
  bottom: 12px;
  left: 12px;
  background: var(--color-background-light);
  border: 1px solid var(--color-background-lightest);
  border-radius: 4px;
  padding: 6px;
  color: var(--color-foreground-darker);
  cursor: pointer;
  transition: all 0.2s;
  z-index: 10;
  -webkit-app-region: no-drag;
}

.todo-toggle-btn:hover {
  color: var(--color-foreground);
  border-color: var(--color-foreground-darker);
}

.slide-enter-active,
.slide-leave-active {
  transition: transform 0.3s ease, opacity 0.3s ease;
}

.slide-enter {
  opacity: 0;
  transform: translateX(30px);
}

.slide-leave-to {
  opacity: 0;
  transform: translateX(-30px);
}
</style>
