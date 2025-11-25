<template>
  <div class="users-page">

    <!-- PAGE HEADER -->
    <div class="users-header">
      <v-icon size="40" color="#0078D4">mdi-account-circle</v-icon>

      <div class="ml-3">
        <h2 class="title">Users</h2>
        <p class="subtitle">Manage users</p>
      </div>
    </div>

    <!-- CONTENT CONTAINER -->
    <v-card elevation="1" class="content-box mt-6">

      <!-- TOP ACTION BAR -->
      <div class="action-bar">
        <v-btn color="#0078D4" variant="flat" class="search-btn">
          <v-icon left>mdi-magnify</v-icon>
          Search Users
        </v-btn>
      </div>

      <!-- USER TABLE -->
      <v-table class="mt-4 azure-table">

        <thead>
          <tr>
            <th class="table-head">ID</th>
            <th class="table-head">Name</th>
            <th class="table-head">Email</th>
            <th class="table-head">Last Login</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="user in users" :key="user.id" @click="$router.push(`/user/${user.id}`)">
  <td>{{ user.id }}</td>
  <td>{{ user.name }}</td>
  <td>{{ user.email }}</td>
  <td>{{ user.lastLogin }}</td>
</tr>
        </tbody>

      </v-table>

    </v-card>

  </div>
</template>

<script setup>
const users = [
  { id: 1, name: "User1", email: "User@example.com", lastLogin: "2025-02-23" },
  { id: 2, name: "User2", email: "User@example.com", lastLogin: "2025-02-18" },
  { id: 3, name: "User3", email: "User@example.com", lastLogin: "2025-02-10" },
  { id: 4, name: "User1", email: "User@example.com", lastLogin: "2025-02-23" },
  { id: 5, name: "User2", email: "User@example.com", lastLogin: "2025-02-18" },
  { id: 6, name: "User3", email: "User@example.com", lastLogin: "2025-02-10" },
  { id: 7, name: "User1", email: "User@example.com", lastLogin: "2025-02-23" },
  { id: 8, name: "User2", email: "User@example.com", lastLogin: "2025-02-18" },
  { id: 9, name: "User3", email: "User@example.com", lastLogin: "2025-02-10" },
  { id: 10, name: "User1", email: "User@example.com", lastLogin: "2025-02-23" },
  { id: 11, name: "User2", email: "User@example.com", lastLogin: "2025-02-18" },
  { id: 12, name: "User3", email: "User@example.com", lastLogin: "2025-02-10" },

]
</script>

<style scoped>
.users-page {
  padding: 20px;
}

.users-header {
  display: flex;
  align-items: center;
}

.title {
  font-size: 22px;
  font-weight: 600;
  margin: 0;
}

.subtitle {
  font-size: 14px;
  margin-top: 2px;
  color: #666;
}

.content-box {
  padding: 20px;
  border-radius: 12px;
}

.action-bar {
  display: flex;
  justify-content: flex-end;
}

.search-btn {
  text-transform: none;
  color: white !important;
  border-radius: 6px;
}

.table-head {
  text-align: left;
  font-size: 14px;
  font-weight: 600;
  color: #444;
}

.azure-table tbody tr:hover {
  background: #eef4fb;
}
</style>
