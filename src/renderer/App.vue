<template>
  <div id="app">
    <app-titlebar @toggle-todo="toggleTodoList" :todo-visible="currentView === 'todo'" />
    <transition name="slide-left" mode="out-in">
      <app-drawer v-if="drawerOpen" />
    </transition>
    <transition name="fade" mode="out-in">
      <app-timer v-if="currentView === 'timer'" key="timer" />
      <todo-list v-else-if="currentView === 'todo'" key="todo" @close="showTimer" />
    </transition>
    <app-notification-win v-if="os === 'win32' && notifications" />
    <app-notification v-else-if="os !== 'win32' && notifications" />
  </div>
</template>

<script>
import appDrawer from '@/components/drawer/Drawer'
import appNotification from '@/components/notification/Notification'
import appNotificationWin from '@/components/notification/Notification-win'
import appTimer from '@/components/timer/Timer'
import appTitlebar from '@/components/Titlebar'
import TodoList from '@/components/ToDoList'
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
    toggleTodoList() {
      this.currentView = this.currentView === 'timer' ? 'todo' : 'timer'
    },

    showTimer() {
      this.currentView = 'timer'
    }
  },

  created() {
    if (!this.theme || this.theme === 'pomotroid') return
    themer.apply(this.theme)
  },

  mounted() {
    window.addEventListener('keydown', e => {
      if (e.key === 'Escape' && this.currentView === 'todo') {
        this.showTimer()
      }
    })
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
</style>
