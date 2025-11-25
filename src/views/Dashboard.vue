Clean spacing

<template>
  <div class="dashboard">

    <!--  OVERVIEW METRICS   -->
    <h2 class="title">Overview</h2>
    <v-row dense class="mt-4">
      <v-col cols="12" md="3" v-for="m in metrics" :key="m.title">
        <v-card class="metric-card" elevation="1">
          <v-icon size="32" :color="m.color">{{ m.icon }}</v-icon>
          <h3 class="metric-title">{{ m.title }}</h3>
          <p class="metric-value">{{ m.value }}</p>
        </v-card>
      </v-col>
    </v-row>


    <!--    SYSTEM INSIGHTS  -->
    <h2 class="title mt-10">System Insights</h2>
    <v-row dense class="mt-3">
      <v-col cols="12" md="6">
        <v-card class="pa-5 insight-card" elevation="1">
          <h3 class="subhead">User Activity</h3>

          <div class="insight-center">
            <v-progress-circular 
              :model-value="72"
              size="120"
              width="12"
              color="#0078D4"
            ></v-progress-circular>
          </div>

          <p class="insight-label mt-4 text-center">
            <strong>72%</strong> weekly active usage
          </p>
        </v-card>
      </v-col>

      <v-col cols="12" md="6">
        <v-card class="pa-5 insight-card" elevation="1">
          <h3 class="subhead">Storage Usage</h3>

          <v-progress-linear
            height="12"
            :model-value="50"
            color="#4CAF50"
            rounded
            class="mt-4"
          ></v-progress-linear>

          <p class="insight-label mt-4">
            <strong>58%</strong> of storage capacity used
          </p>
        </v-card>
      </v-col>
    </v-row>

<!-- QUICK ACTIONS -->
<h2 class="title mt-10">Quick Actions</h2>

<v-row dense class="mt-2">
  <v-col cols="6" md="3" v-for="a in actions" :key="a.label">

    <v-card 
      class="action-card"
      elevation="1"
      :style="a.label === 'Create Resource' ? 'background:#0078D4; color:white;' : ''"
      :to="a.route"
       link
       >
      <v-icon 
        size="32" 
        :color="a.label === 'Create Resource' ? 'white' : ''"
      >
        {{ a.icon }}
      </v-icon>

      <span class="action-label">{{ a.label }}</span>
    </v-card>

  </v-col>
</v-row>



    <!--   RECENT ACTIVITY   -->
    <h2 class="title mt-10">Recent Activity</h2>
    <v-card elevation="1" class="mt-3 pa-4">
      <v-table>
        <thead>
          <tr>
            <th>User</th>
            <th>Action</th>
            <th>Time</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="r in recent" :key="r.user">
            <td>{{ r.user }}</td>
            <td>{{ r.action }}</td>
            <td>{{ r.time }}</td>
          </tr>
        </tbody>
      </v-table>
    </v-card>



    <!--      SYSTEM LOGS    -->
    <h2 class="title mt-10">System Logs</h2>
    <v-card class="mt-3 pa-4" elevation="1">
      <v-table>
        <thead>
          <tr>
            <th>Event</th>
            <th>Severity</th>
            <th>Time</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="log in logs" :key="log.event">
            <td>{{ log.event }}</td>
            <td>
              <v-chip :color="log.color" size="small">{{ log.tag }}</v-chip>
            </td>
            <td>{{ log.time }}</td>
          </tr>
        </tbody>
      </v-table>
    </v-card>

  </div>
</template>

<script setup>
const metrics = [
  { title: "Users", value: "7", icon: "mdi-account-group", color: "#0078D4" },
  { title: "Pages", value: "5", icon: "mdi-file-document-outline", color: "#4CAF50" },
  { title: "Active", value: "29", icon: "mdi-check-circle", color: "#673AB7" },
  { title: "Errors", value: "0", icon: "mdi-alert-circle", color: "#E53935" }
]

const actions = [
  { label: "Create Resource", icon: "mdi-plus-circle-outline", route: "/create-resource" },
  { label: "Add Page", icon: "mdi-file-plus", route: "/add-page" },
  { label: "Upload Data", icon: "mdi-upload", route: "/upload" },
  { label: "Settings", icon: "mdi-cog", route: "/settings" }
]


const recent = [
  { user: "User1", action: "Logged in", time: "2 min ago" },
  { user: "User2", action: "Edited homepage", time: "12 min ago" },
  { user: "User3", action: "Updated module", time: "1 hr ago" },
]

const logs = [
  { event: "Server restarted", tag: "Info", color: "blue", time: "5m ago" },
  { event: "High CPU usage", tag: "Warning", color: "orange", time: "30m ago" },
  { event: "DB connection lost", tag: "Error", color: "red", time: "1h ago" },
]
</script>

<style scoped>
.dashboard {
  padding: 20px;
}

.title {
  font-size: 22px;
  font-weight: 600;
}

.metric-card {
  padding: 20px;
  border-radius: 12px;
  text-align: center;
}

.metric-title {
  margin-top: 8px;
  font-size: 15px;
}

.metric-value {
  font-size: 28px;
  font-weight: bold;
  color: #333;
}

.insight-card {
  border-radius: 12px;
}

.insight-center {
  display: flex;
  justify-content: center;
  margin-top: 20px;
}

.subhead {
  font-size: 16px;
  font-weight: 600;
}

.insight-label {
  font-size: 14px;
  color: #555;
}

.action-card {
  padding: 20px;
  text-align: center;
  border-radius: 12px;
  cursor: pointer;
}

.action-card:hover {
  background: #eef4fb;
}

.action-label {
  display: block;
  margin-top: 8px;
  font-size: 14px;
  font-weight: 500;
}
</style>
