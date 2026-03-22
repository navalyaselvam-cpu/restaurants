# restaurants<!DOCTYPE html>
<html>
<head>
    <title>Delicious Bites</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: linear-gradient(to right, #ff9966, #ff5e62);
        }

        header {
            background-color: black;
            color: white;
            padding: 15px;
            text-align: center;
        }

        nav {
            background-color: #333;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 15px;
            text-decoration: none;
            font-size: 18px;
        }

        nav a:hover {
            color: yellow;
        }

        section {
            padding: 40px;
            text-align: center;
            color: white;
        }

        .menu {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
        }

        .item {
            background: white;
            color: black;
            margin: 15px;
            padding: 15px;
            border-radius: 10px;
            width: 200px;
            box-shadow: 2px 2px 10px black;
        }

        .item img {
            width: 100%;
            border-radius: 10px;
        }

        button {
            background: green;
            color: white;
            padding: 10px;
            border: none;
            margin-top: 10px;
            cursor: pointer;
        }

        button:hover {
            background: darkgreen;
        }

        footer {
            background: black;
            color: white;
            text-align: center;
            padding: 10px;
        }
    </style>
</head>

<body>

<header>
    <h1>🍴 Delicious Bites Restaurant</h1>
    <p>Welcome to Taste Heaven</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#contact">Contact</a>
</nav>

<section id="home">
    <h2>Welcome</h2>
    <p>Enjoy the best food with amazing taste and quality.</p>
</section>

<section id="menu">
    <h2>Our Menu</h2>

    <div class="menu">
        <div class="item">
            <img src="https://via.placeholder.com/200" alt="Pizza">
            <h3>Pizza</h3>
            <p>₹199</p>
            <button onclick="order('Pizza')">Order</button>
        </div>

        <div class="item">
            <img src="https://via.placeholder.com/200" alt="Burger">
            <h3>Burger</h3>
            <p>₹99</p>
            <button onclick="order('Burger')">Order</button>
        </div>

        <div class="item">
            <img src="https://via.placeholder.com/200" alt="Pasta">
            <h3>Pasta</h3>
            <p>₹149</p>
            <button onclick="order('Pasta')">Order</button>
        </div>
    </div>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>Email: restaurant@gmail.com</p>
    <p>Phone: 9876543210</p>
</section>

<footer>
    <p>© 2026 Delicious Bites</p>
</footer>

<script>
    function order(item) {
        alert(item + " ordered successfully!");
    }
</script>

</body>
</html>
