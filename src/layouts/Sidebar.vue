<template>
  <div class="sidebar-root">
    <v-list nav density="comfortable">

      <!-- Section 1 -->
      <v-list-subheader class="sidebar-header">MAIN</v-list-subheader>

      <v-list-item :to="{ name: 'Dashboard' }" prepend-icon="mdi-view-dashboard-outline">
        <v-list-item-title>Dashboard</v-list-item-title>
      </v-list-item>

        <!-- Section 2 -->
      <v-list-subheader class="sidebar-header">USERS</v-list-subheader>

      <v-list-item :to="{ name: 'Groups' }" prepend-icon="mdi-account-group">
  <v-list-item-title>Groups</v-list-item-title>
</v-list-item>


      <v-list-item :to="{ name: 'Users' }" prepend-icon="mdi-account-outline">
        <v-list-item-title>Users</v-list-item-title>
      </v-list-item>


      <!-- Section 3 -->
      <v-list-subheader class="sidebar-header">SITE</v-list-subheader>

      
<v-list-item :to="{ name: 'Resources' }" prepend-icon="mdi-database-outline">
  <v-list-item-title>Resources</v-list-item-title>
</v-list-item>   


      <v-list-item prepend-icon="mdi-cog-outline">
        <v-list-item-title>General</v-list-item-title>
      </v-list-item>

      <v-list-item prepend-icon="mdi-translate">
        <v-list-item-title>Locale</v-list-item-title>
      </v-list-item>

      <v-list-item prepend-icon="mdi-compass-outline">
        <v-list-item-title>Navigation</v-list-item-title>
      </v-list-item>

      <v-list-item prepend-icon="mdi-file-document-outline">
        <v-list-item-title>Pages</v-list-item-title>
      </v-list-item>

      <v-list-item prepend-icon="mdi-tag-outline">
        <v-list-item-title>Tags</v-list-item-title>
      </v-list-item>

      <v-list-item prepend-icon="mdi-palette-outline">
        <v-list-item-title>Theme</v-list-item-title>
      </v-list-item>

    
      <!-- Section 4 -->
      <v-list-subheader class="sidebar-header">MODULES</v-list-subheader> 

      <v-list-item prepend-icon="mdi-chart-line">
        <v-list-item-title>Analytics</v-list-item-title>
      </v-list-item>

      <v-list-item prepend-icon="mdi-shield-account-outline">
        <v-list-item-title>Authentication</v-list-item-title>
      </v-list-item>

      <v-list-item prepend-icon="mdi-comment-text-outline">
        <v-list-item-title>Comments</v-list-item-title>
      </v-list-item>

      <v-list-item :to="{ name: 'Settings' }" prepend-icon="mdi-cog-outline">
  <v-list-item-title>Settings</v-list-item-title>
</v-list-item>

    </v-list>
  </div>
</template>

<script setup>
defineProps({
  closeDrawer: {
    type: Function,
    default: () => {}
  }
})
</script>

<style scoped>
.sidebar-root {
  padding-top: 8px;
}

.sidebar-header {
  font-size: 11px;
  font-weight: 600;
  opacity: 0.6;
  letter-spacing: 0.5px;
  margin-top: 12px;
  margin-bottom: 4px;
  padding-left: 12px;
}

/* Make list items clean */
:deep(.v-list-item) {
  border-radius: 6px;
  margin: 2px 6px;
}

/* Hover style */
:deep(.v-list-item:hover) {
  background: #e9eef6;
}

/* Icon style */
:deep(.v-list-item .v-icon) {
  color: #4c4c4c;
}

/* Text style */
:deep(.v-list-item-title) {
  font-size: 14px;
  font-weight: 500;
  color: #2d2d2d;
}
</style>
