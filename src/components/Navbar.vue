<template>
  <nav class="navbar">

    <h2>🌸 Bloom Florist</h2>

    <ul>
      <li>Home</li>
      <li>Flowers</li>
      <li>About</li>
      <li>Contact</li>
    </ul>

  </nav>
</template>

<style scoped>
.navbar{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:18px 40px;
    background:#d63384;
    color:white;
}

.navbar h2{
    margin:0;
}

ul{
    display:flex;
    list-style:none;
    gap:25px;
    margin:0;
    padding:0;
}

li{
    cursor:default;
    font-weight:bold;
}
</style>