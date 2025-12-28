<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>Shoe Closet | Premium Sneakers & Boots</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;800&display=swap" rel="stylesheet">
<style>
  *{box-sizing:border-box;}
  body{margin:0;font-family:'Poppins',sans-serif;background:#000;color:#fff;}
  header{background:#111;padding:1.2rem 0;text-align:center;font-weight:800;
    font-size:1.8rem;letter-spacing:1px;color:#FFD700;box-shadow:0 4px 10px rgba(255,215,0,.25);}
  nav{text-align:center;margin-top:.4rem;}
  nav a{color:#ccc;text-decoration:none;margin:0 .8rem;font-weight:600;}
  nav a:hover{color:#FFD700;}
  .hero{background:linear-gradient(135deg,#050505,#1a1a1a);text-align:center;padding:3rem 1.5rem;}
  .hero h1{color:#FFD700;margin-bottom:.3rem;font-size:2.4rem;}
  .hero p{color:#ddd;}
  .grid{display:grid;gap:2rem;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));padding:2.5rem;}
  .card{background:#111;border-radius:15px;padding:1.3rem;text-align:center;
    box-shadow:0 3px 10px rgba(255,215,0,.1);transition:.3s;}
  .card:hover{transform:translateY(-4px);box-shadow:0 6px 14px rgba(255,215,0,.15);}
  .card img{width:100%;max-width:260px;height:220px;object-fit:cover;border-radius:10px;}
  .name{margin-top:1rem;font-weight:600;color:#FFD700;}
  .price{color:#FFD700;margin:.4rem 0;}
  select{padding:.6rem;border-radius:25px;border:none;font-size:.9rem;}
  .cta{background:#FFD700;color:#000;border:none;padding:.7rem 1.4rem;border-radius:30px;
    margin-top:.9rem;cursor:pointer;font-weight:600;transition:.3s;}
  .cta:hover{background:#ffc800;transform:scale(1.05);}
  footer{text-align:center;padding:1.5rem;background:#111;color:#ccc;font-size:.85rem;}
</style>
</head>
<body>

<header>👟 SHOE CLOSET 👟</header>
<nav>
  <a href="#">Home</a>
  <a href="#">Men’s</a>
  <a href="#">Women’s</a>
  <a href="#">Contact</a>
</nav>

<section class="hero">
  <h1>Step Into Your Greatness</h1>
  <p>Exclusive releases & street‑ready classics — secure your pair today.</p>
</section>

<section class="grid">
  <!-- Jordan -->
  <div class="card">
    <img src="https://images.stockx.com/images/Air-Jordan-11-Retro-Gamma-Blue-Product.jpg" alt="Air Jordan Gamma 11s">
    <div class="name">Air Jordan Gamma 11s</div>
    <div class="price">$210 USD</div>
    <select>
      <option>Men 6 / Women 8</option><option>Men 7 / Women 9</option><option>Men 8 / Women 10</option>
      <option>Men 9 / Women 11</option><option>Men 10 / Women 12</option><option>Men 11 / Women 13</option>
    </select><br>
    <button class="cta" onclick="buy('price_id_jordan')">BUY NOW</button>
  </div>

  <!-- Timberlands -->
  <div class="card">
    <img src="https://images.stockx.com/images/Timberland-6-Inch-Premium-Boot-Wheat-Product.jpg" alt="Timberland Wheat">
    <div class="name">Timberland 6” Boot (Wheat)</div><div class="price">$164 USD</div>
    <select>
      <option>Men 6 / Women 8</option><option>Men 7 / Women 9</option><option>Men 8 / Women 10</option>
      <option>Men 9 / Women 11</option><option>Men 10 / Women 12</option><option>Men 11 / Women 13</option>
    </select><br><button class="cta" onclick="buy('price_id_boot1')">BUY NOW</button>
  </div>

  <div class="card">
    <img src="https://images.stockx.com/images/Timberland-6-Inch-Premium-Boot-Black-Product.jpg" alt="Timberland Black">
    <div class="name">Timberland 6” Boot (Black)</div><div class="price">$164 USD</div>
    <select>
      <option>Men 6 / Women 8</option><option>Men 7 / Women 9</option><option>Men 8 / Women 10</option>
      <option>Men 9 / Women 11</option><option>Men 10 / Women 12</option><option>Men 11 / Women 13</option>
    </select><br><button class="cta" onclick="buy('price_id_boot2')">BUY NOW</button>
  </div>

  <div class="card">
    <img src="https://images.stockx.com/images/Timberland-6-Inch-Premium-Boot-Grey-Product.jpg" alt="Timberland Grey">
    <div class="name">Timberland 6” Boot (Grey)</div><div class="price">$164 USD</div>
    <select>
      <option>Men 6 / Women 8</option><option>Men 7 / Women 9</option><option>Men 8 / Women 10</option>
      <option>Men 9 / Women 11</option><option>Men 10 / Women 12</option><option>Men 11 / Women 13</option>
    </select><br><button class="cta" onclick="buy('price_id_boot3')">BUY NOW</button>
  </div>

  <div class="card">
    <img src="https://images.stockx.com/images/Timberland-6-Inch-Premium-Boot-Red-Product.jpg" alt="Timberland Red">
    <div class="name">Timberland 6” Boot (Red)</div><div class="price">$164 USD</div>
    <select>
      <option>Men 6 / Women 8</option><option>Men 7 / Women 9</option><option>Men 8 / Women 10</option>
      <option>Men 9 / Women 11</option><option>Men 10 / Women 12</option><option>Men 11 / Women 13</option>
    </select><br><button class="cta" onclick="buy('price_id_boot4')">BUY NOW</button>
  </div>

  <!-- Air Force 1 White -->
  <div class="card">
    <img src="https://static.nike.com/a/images/t_PDP_1280_v1/f_auto,q_auto:eco/a57872c4-35f5-4020-90e6-4fe3f6952de2/air-force-1-07-mens-shoes-jBrhbr.png" alt="Nike Air Force 1 Low White">
    <div class="name">Nike Air Force 1 Low (White)</div>
    <div class="price">$80 USD</div>
    <select>
      <option>Men 6 / Women 8</option><option>Men 7 / Women 9</option><option>Men 8 / Women 10</option>
      <option>Men 9 / Women 11</option><option>Men 10 / Women 12</option><option>Men 11 / Women 13</option>
    </select><br>
    <button class="cta" onclick="buy('price_id_whiteaf1')">BUY NOW</button>
  </div>

  <!-- Air Force 1 Black -->
  <div class="card">
    <img src="https://static.nike.com/a/images/t_PDP_1280_v1/f_auto,q_auto:eco/9132e69b-22b0-4de5-a6bf-21460f532912/air-force-1-07-mens-shoes-jBrhbr.png" alt="Nike Air Force 1 Low Black">
    <div class="name">Nike Air Force 1 Low (Black)</div>
    <div class="price">$80 USD</div>
    <select>
      <option>Men 6 / Women 8</option><option>Men 7 / Women 9</option><option>Men 8 / Women 10</option>
      <option>Men 9 / Women 11</option><option>Men 10 / Women 12</option><option>Men 11 / Women 13</option>
    </select><br>
    <button class="cta" onclick="buy('price_id_blackaf1')">BUY NOW</button>
  </div>
</section>

<footer>© 2024 Shoe Closet | All Rights Reserved | Powered by Stripe Checkout</footer>

<script src="https://js.stripe.com/v3/"></script>
<script>
  const stripe = Stripe("pk_test_yourPublishableKeyHere");
  function buy(priceId){
    stripe.redirectToCheckout({
      shippingAddressCollection:{allowedCountries:['US','CA']},
      lineItems:[{price:priceId,quantity:1}],
      mode:"payment",
      successUrl:window.location.origin + "/success.html",
      cancelUrl:window.location.origin + "/cancel.html",
    });
  }
</script>
</body>
</html>
