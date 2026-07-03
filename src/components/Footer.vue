<template>
  <footer class="footer">

    <div class="footer-content">

      <h2>🌸 Bloom Florist</h2>

      <p>
        Menyediakan bunga segar berkualitas untuk berbagai momen spesial.
      </p>

      <div class="menu">

        <a href="#">Home</a>
        <a href="#">Flowers</a>
        <a href="#">About</a>
        <a href="#">Contact</a>

      </div>

      <hr>

      <p class="copyright">
        © 2026 Bloom Florist. All Rights Reserved.
      </p>

    </div>

  </footer>
</template>

<style scoped>

.footer{
    background:#d63384;
    color:white;
    margin-top:50px;
    padding:40px 20px;
}

.footer-content{
    max-width:1000px;
    margin:auto;
    text-align:center;
}

.footer h2{
    margin-bottom:15px;
}

.footer p{
    margin:10px 0;
}

.menu{
    margin:25px 0;
    display:flex;
    justify-content:center;
    gap:30px;
    flex-wrap:wrap;
}

.menu a{
    color:white;
    text-decoration:none;
    font-weight:bold;
    transition:.3s;
}

.menu a:hover{
    color:#ffe4ef;
}

hr{
    border:0;
    border-top:1px solid rgba(255,255,255,.3);
    margin:20px 0;
}

.copyright{
    font-size:14px;
}

</style>