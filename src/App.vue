<template>
  <div>
    <h1>Praktikum Web Service</h1>

    <nav>
      <router-link to="/">Daftar User</router-link> |
      <router-link to="/create">Tambah User</router-link>
    </nav>

    <hr>

    <router-view />
  </div>
</template>