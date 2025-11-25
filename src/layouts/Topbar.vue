<template>
  <v-app-bar
    flat
    height="50"
    class="azure-topbar"
  >
    <!-- LEFT: HAMBURGER + PROJECT NAME -->
    <v-btn icon color="white" @click="$emit('toggle-drawer')">
  <v-icon color="white">mdi-menu</v-icon>
</v-btn>

    <div class="text-body-10 font-weight-bold mr-6 ml-5" style="color: white;">
      EigenSecure
    </div>

    <!-- CENTER: SEARCH BAR -->
    <div class="search-wrapper">
      <v-text-field
        density="compact"
        variant="solo"
        rounded
        placeholder="Search"
        hide-details
        prepend-inner-icon="mdi-magnify"
        class="azure-search"
      ></v-text-field>
    </div>

    <v-spacer />

    <!-- RIGHT: ACTION ICONS -->
    <v-btn icon color="white" @click="$emit('toggle-notifications')">
  <v-icon color="white">mdi-bell-outline</v-icon>
</v-btn>

    <v-btn icon @click="$router.push('/settings')">
  <v-icon color="white">mdi-cog-outline</v-icon>
</v-btn>

    <v-avatar size="28" class="ml-2">
      <img src="https://avatars.githubusercontent.com/u/9919?v=4" />
    </v-avatar>

  </v-app-bar>
</template>

<script setup>
</script>

<style scoped>
.azure-topbar {
  background: #0078D4 !important;
  border-bottom: 1px solid #005fa3;
}

.azure-topbar :deep(.v-icon) {
  color: white !important;
}


.search-wrapper {
  width: 480px;
  
}

.azure-search :deep(.v-field) {
  background-color: #f3f3f3 !important;
  border-radius: 6px !important;
  box-shadow: none !important;
}

.azure-main {
  background: #f3f3f3;
}
</style>
