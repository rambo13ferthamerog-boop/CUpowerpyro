<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>CU POWER FEUERWERK</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #080808;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  background: #080808;
  border-bottom: 1px solid #c9a13d;
  padding: 25px 15px;
  text-align: center;
}

.logo {
  color: #d6ad46;
  font-size: 35px;
  font-weight: bold;
  letter-spacing: 5px;
}

.subtitle {
  letter-spacing: 6px;
  margin-top: 8px;
}

nav {
  margin-top: 25px;
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 22px;
}

nav a {
  color: #d6ad46;
  text-decoration: none;
  font-size: 14px;
}

nav a:hover {
  color: white;
}

.hero {
  text-align: center;
  padding: 110px 20px;
  background: linear-gradient(135deg,#191919,#080808);
}

.hero h1 {
  color: #d6ad46;
  font-size: clamp(32px, 7vw, 55px);
  letter-spacing: 3px;
}

.hero p {
  margin-top: 18px;
  color: #bbb;
}

section {
  padding: 65px 20px;
  max-width: 1100px;
  margin: auto;
  scroll-margin-top: 20px;
}

.section-title {
  color: #d6ad46;
  text-align: center;
  font-size: 30px;
  letter-spacing: 3px;
  margin-bottom: 35px;
}

.product-grid {
  display: grid;
  grid-template-columns:
    repeat(auto-fit, minmax(220px, 1fr));
  gap: 25px;
}

.product-card {
  background: #111;
  border: 1px solid #b89032;
  border-radius: 12px;
  padding: 18px;
  text-align: center;
  transition: 0.3s;
}

.product-card:hover {
  border-color: #ffe09a;
  transform: translateY(-4px);
}

.product-card img {
  width: 100%;
  height: 210px;
  object-fit: contain;
  background: white;
  border-radius: 8px;
}

.product-card h3 {
  color: #d6ad46;
  margin-top: 18px;
  font-size: 20px;
  letter-spacing: 1px;
}

.product-card p {
  color: #aaa;
  margin-top: 10px;
  font-size: 13px;
}

.contact-box {
  background: #111;
  border: 1px solid #b89032;
  border-radius: 12px;
  padding: 40px 20px;
  text-align: center;
}

.contact-box h3 {
  color: #d6ad46;
  font-size: 26px;
  margin-bottom: 15px;
}

footer {
  border-top: 1px solid #b89032;
  padding: 30px;
  text-align: center;
  color: #888;
}

footer span {
  color: #d6ad46;
}

</style>
</head>

<body>

<header>

  <div class="logo">CU POWER</div>
  <div class="subtitle">FEUERWERK</div>

  <nav>
    <a href="#start">START</a>
    <a href="#single">SINGLE SHOT</a>
    <a href="#boeller">BÖLLER</a>
    <a href="#kontakt">KONTAKT</a>
  </nav>

</header>

<!-- STARTSEITE -->

<div class="hero" id="start">
  <h1>CU POWER FEUERWERK</h1>
  <p>BLACK • GOLD • POWER</p>
  <p>Willkommen bei CU Power Feuerwerk!</p>
</div>

<!-- SINGLE SHOT -->

<section id="single">

  <h2 class="section-title">SINGLE SHOT</h2>

  <div class="product-grid">

    <div class="product-card">
      <img src="IMG_5074.jpeg"
           alt="Flashing Thunder">

      <h3>FLASHING THUNDER</h3>
      <p>Produktgalerie</p>
    </div>

    <div class="product-card">
      <img src="IMG_5075.jpeg"
           alt="Flash Bang">

      <h3>FLASH BANG</h3>
      <p>Produktgalerie</p>
    </div>

  </div>

</section>

<!-- BÖLLER -->

<section id="boeller">

  <h2 class="section-title">BÖLLER</h2>

  <div class="product-grid">

    <div class="product-card">
      <img src="IMG_5073.jpeg"
           alt="Honey Badger">

      <h3>HONEY BADGER</h3>
      <p>Produktgalerie</p>
    </div>

    <div class="product-card">
      <img src="IMG_5072.png"
           alt="Killer Bull Dog">

      <h3>KILLER BULL DOG</h3>
      <p>Produktgalerie</p>
    </div>

  </div>

</section>

<!-- KONTAKT -->

<section id="kontakt">

  <h2 class="section-title">KONTAKT</h2>

  <div class="contact-box">
    <h3>TONI URBAN</h3>
    <p>Ansprechpartner</p>
    <p style="color:#d6ad46; margin-top:15px;">
      CU POWER FEUERWERK
    </p>
  </div>

</section>

<footer>
  <p><span>CU POWER FEUERWERK</span></p>
  <p style="margin-top:10px;">
    © 2026 – BLACK & GOLD
  </p>
</footer>

</body>
</html>
