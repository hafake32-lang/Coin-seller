# Coin-seller
<!DOCTYPE html>
<html lang="ur">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LAYAM - Virtual Coin Shop</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #0d1b2a, #1b263b);
    color: #fff;
    text-align: center;
}

/* HEADER */
header {
    padding: 20px;
    background: #0d1b2a;
    box-shadow: 0 2px 10px rgba(0,0,0,0.5);
}

.logo {
    font-size: 30px;
    font-weight: bold;
    color: #4CAF50;
}

.logo span {
    font-size: 35px;
}

/* MAIN */
main {
    padding: 30px 15px;
}

h1 {
    margin-bottom: 25px;
}

/* CARD STYLE */
.card {
    background: #1b263b;
    margin: 15px auto;
    padding: 20px;
    border-radius: 12px;
    max-width: 400px;
    box-shadow: 0 5px 15px rgba(0,0,0,0.4);
    transition: transform 0.2s;
}

.card:hover {
    transform: scale(1.03);
}

.price {
    font-size: 22px;
    font-weight: bold;
    color: #4CAF50;
}

.coins {
    font-size: 18px;
    margin: 10px 0;
}

/* BUTTON */
.btn {
    display: inline-block;
    padding: 12px 20px;
    background: #25D366;
    color: white;
    border-radius: 6px;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
}

.btn:hover {
    background: #1da851;
}

/* FOOTER */
footer {
    margin-top: 30px;
    padding: 20px;
    background: #0d1b2a;
    font-size: 14px;
}

.payment {
    margin-top: 10px;
    line-height: 1.8;
}
</style>

</head>

<body>

<header>
    <div class="logo"><span>🦜</span> LAYAM</div>
</header>

<main>

<h1>Virtual Coin Packages</h1>

<!-- PACKAGE 1 -->
<div class="card">
    <div class="price">RS 500</div>
    <div class="coins">8,000 COINS</div>
    <a href="https://wa.me/YOUR_NUMBER?text=RS%20500%20package%20chahiye" class="btn">WhatsApp Order</a>
</div>

<!-- PACKAGE 2 -->
<div class="card">
    <div class="price">RS 1,000</div>
    <div class="coins">17,000 COINS</div>
    <a href="https://wa.me/YOUR_NUMBER?text=RS%201000%20package%20chahiye" class="btn">WhatsApp Order</a>
</div>

<!-- PACKAGE 3 -->
<div class="card">
    <div class="price">RS 2,000</div>
    <div class="coins">35,000 COINS</div>
    <a href="https://wa.me/YOUR_NUMBER?text=RS%202000%20package%20chahiye" class="btn">WhatsApp Order</a>
</div>

<!-- PACKAGE 4 -->
<div class="card">
    <div class="price">RS 5,000</div>
    <div class="coins">90,000 COINS</div>
    <a href="https://wa.me/YOUR_NUMBER?text=RS%205000%20package%20chahiye" class="btn">WhatsApp Order</a>
</div>

</main>

<footer>
    <strong>Payment Methods</strong>

    <div class="payment">
        EasyPaisa: YOUR NUMBER <br>
        JazzCash: YOUR NUMBER <br>
        Hadi ID: YOUR ID <br><br>
        Contact on WhatsApp for details
    </div>
</footer>

</body>
</html>
