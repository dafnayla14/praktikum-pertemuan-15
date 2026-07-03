<template>
  <section class="container">

    <h2>🌸 Koleksi Bunga Terlaris 🌸</h2>

    <p class="subtitle">
      Temukan bunga segar terbaik untuk orang tersayang 💐
    </p>

    <div class="card-container">

      <div
        class="card"
        v-for="item in flowers"
        :key="item.id"
      >

        <img :src="item.gambar" :alt="item.nama" />

        <div class="content">

          <h3>🌷 {{ item.nama }}</h3>

          <p class="harga">
            {{ item.harga }}
          </p>

          <p class="seller">
            💖 Bloom Florist
          </p>

          <button>
            💐 Pesan Sekarang
          </button>

        </div>

      </div>

    </div>

  </section>
</template>