<template>
    <div>
        <v-app>
        <!--Navigation -->
        <v-navigation-drawer
        v-model="drawer"



      >
        <v-list>
          <v-list-item
          to =" /Dashboard"
          prepend-avatar=""
            subtitle="beaangelicadizonmanaloto@gmail.com"
            title="Bea Angelica D. Manaloto"
          ></v-list-item>
        </v-list>

        <v-divider></v-divider>

        <v-list density="compact" nav>
          <v-list-item to="/Dashboard" prepend-icon="mdi-folder" title="Dashboards" value="dashboards"></v-list-item>
          <v-list-item to="/Inventory" prepend-icon="mdi mdi-list-box" title="Inventory" value="shared"></v-list-item>
           <v-list-item to="/Category" prepend-icon="mdi mdi-shape" title="Category" value="category"></v-list-item>
          <v-list-item to="/Users" prepend-icon="mdi mdi-account-group" title="Users" value="users"></v-list-item>
        </v-list>
      </v-navigation-drawer>


        <!--Appbar -->
        <v-app-bar :elevation="2">
  <template v-slot:prepend>
    <v-app-bar-nav-icon @click.stop="drawer =! drawer"></v-app-bar-nav-icon>
  </template>

  <v-app-bar-title>Application Bar</v-app-bar-title>
</v-app-bar>
            <v-main>
                <v-container fluid>
                <slot />
                </v-container>
            </v-main>
        </v-app>
    </div>

</template>

    <script  setup>
    const drawer = ref(true)

    </script>