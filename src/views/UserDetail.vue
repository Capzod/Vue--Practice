<template>
  <div class="details-page">

    <h2 class="title">User Details</h2>
    <p class="subtitle">Information for selected user</p>

    <v-card class="mt-6 pa-6" elevation="1">
      <div class="user-header">
        <v-avatar size="60">
          <v-icon size="60" color="#0078D4">mdi-account-circle</v-icon>
        </v-avatar>

        <div class="ml-4">
          <h3 class="uname">User</h3>
          <p class="uemail">User@example.com</p>
        </div>
      </div>

      <v-divider class="my-4"></v-divider>

      <v-row>
        <v-col cols="12" sm="6">
          <strong>ID:</strong> 1
        </v-col>

        <v-col cols="12" sm="6">
          <strong>Role:</strong> Admin
        </v-col>

        <v-col cols="12" sm="6">
          <strong>Last Login:</strong> 2025-02-23
        </v-col>

        <v-col cols="12" sm="6">
          <strong>Status:</strong> Active
        </v-col>
      </v-row>

      <v-btn 
        color="#0078D4"
        class="mt-6"
        variant="flat"
      >
        Edit User
      </v-btn>

    </v-card>

  </div>
</template>

<script setup>
</script>

<style scoped>
.details-page {
  padding: 20px;
}

.title {
  font-size: 22px;
  font-weight: 600;
}

.subtitle {
  color: #666;
  font-size: 14px;
}

.uname {
  font-size: 18px;
  font-weight: 600;
}

.uemail {
  font-size: 14px;
  color: #666;
}
</style>
