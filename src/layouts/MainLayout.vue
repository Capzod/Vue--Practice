<template>
  <v-app>

    <!-- Azure Topbar -->
    <Topbar
      @toggle-drawer="toggleDrawer"
      @toggle-notifications="toggleNotifyDrawer"
    />

    <!-- LEFT SIDEBAR -->
    <v-navigation-drawer
      v-model="drawer"
      app
      :permanent="!isMobile"
      :temporary="isMobile"
      width="260"
    >
      <Sidebar :closeDrawer="closeDrawerOnMobile" />
    </v-navigation-drawer>

    <!-- RIGHT NOTIFICATION DRAWER -->
    <v-navigation-drawer
      v-model="notifyDrawer"
      location="right"
      temporary
      width="360"
    >
      <div class="px-4 py-3 text-body-1 font-weight-medium">
        Notifications
      </div>
      <v-divider />
            <p>Your notifications will be visible here</p>
    </v-navigation-drawer>
    

    <!-- MAIN CONTENT -->
    <v-main class="azure-main">
      <v-container fluid>
        <router-view />
      </v-container>
    </v-main>

  </v-app>
</template>


<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import Topbar from './Topbar.vue'
import Sidebar from './Sidebar.vue'

// LEFT SIDEBAR
const drawer = ref(true)
const toggleDrawer = () => { 
  drawer.value = !drawer.value 
}

// RIGHT NOTIFICATION DRAWER
const notifyDrawer = ref(false)
const toggleNotifyDrawer = () => { 
  notifyDrawer.value = !notifyDrawer.value 
}

// MOBILE CHECK (responsive)
const isMobile = ref(false)
const setIsMobile = () => {
  isMobile.value = window.matchMedia('(max-width: 960px)').matches
}

onMounted(() => {
  setIsMobile()
  window.addEventListener('resize', setIsMobile)
})

onUnmounted(() => {
  window.removeEventListener('resize', setIsMobile)
})

// sidebar auto-close on mobile
const closeDrawerOnMobile = () => {
  if (isMobile.value) drawer.value = false
}

</script>

