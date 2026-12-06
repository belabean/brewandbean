# brewandbean
Coffee

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Brew & Bean | Coffee House</title>
<meta property="og:title" content="Brew & Bean ☕">
<meta property="og:description" content="Sip. Relax. Repeat.">
<meta property="og:image" content="https://belabean.github.io/brewandbean/images.jpeg">
<meta property="og:url" content="https://belabean.github.io/brewandbean/">
<meta property="og:type" content="website">
<meta name="twitter:card" content="summary_large_image">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: Georgia, serif;
  background: #f5eee4;
  color: #39251d;
}

header {
  background: #39251d;
  color: white;
  padding: 22px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
}

nav a {
  color: white;
  text-decoration: none;
  margin: 8px;
}

.hero {
  min-height: 500px;
  background:
    linear-gradient(#0007,#0007),
    url("https://images.unsplash.com/photo-1442512595331-e89e73853f31?w=1400")
    center/cover;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  color: white;
  padding: 30px;
}

.hero h1 {
  font-size: clamp(38px,7vw,65px);
  margin-bottom: 18px;
}

.hero p {
  margin-bottom: 25px;
  font-size: 19px;
}

.btn {
  background: #a66b43;
  color: white;
  padding: 14px 28px;
  text-decoration: none;
  border-radius: 5px;
}

section {
  padding: 65px 8%;
  text-align: center;
}

h2 {
  font-size: 34px;
  margin-bottom: 20px;
}

.about p {
  max-width: 650px;
  margin: auto;
  line-height: 1.8;
}

.menu {
  background: #e9ddce;
}

.items {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 25px;
  margin-top: 30px;
}

.coffee {
  background: #fffaf4;
  width: 250px;
  padding: 15px;
  border-radius: 10px;
  box-shadow: 0 4px 12px #0001;
}

.coffee img {
  width: 100%;
  height: 180px;
  object-fit: cover;
  border-radius: 8px;
}

.coffee h3 {
  margin: 15px 0 8px;
}

.price {
  color: #a66b43;
  font-weight: bold;
  margin-top: 12px;
}

.contact {
  background: #dfcbb6;
  line-height: 2;
}

footer {
  background: #39251d;
  color: white;
  text-align: center;
  padding: 25px;
}

@media(max-width:600px) {
  header {
    justify-content: center;
    text-align: center;
  }
  nav a {
    display: inline-block;
  }
}
</style>
</head>

<body>

<header>
  <h2>BREW & BEAN ☕</h2>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#menu">Menu</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<div class="hero" id="home">
  <h1>Life Begins After Coffee.</h1>
  <p>Freshly brewed happiness in every cup.</p>
  <a href="#menu" class="btn">Explore Our Menu</a>
</div>

<section class="about" id="about">
  <h2>Our Story</h2>
  <p>
    Welcome to Brew & Bean, a little corner for
    coffee lovers. We believe every cup should
    bring comfort, happiness and a moment to
    slow down. Great coffee, good conversations
    and beautiful memories start here.
  </p>
</section>

<section class="menu" id="menu">
  <h2>Our Coffee Menu</h2>
  <p>Find your perfect cup.</p>

  <div class="items">

    <div class="coffee">
      <img src="https://images.unsplash.com/photo-1572442388796-11668a67e53d?w=500" alt="Cappuccino">
      <h3>Cappuccino</h3>
      <p>Rich espresso with creamy milk foam.</p>
      <p class="price">₹149</p>
    </div>

    <div class="coffee">
      <img src="https://images.unsplash.com/photo-1461023058943-07fcbe16d735?w=500" alt="Iced Latte">
      <h3>Iced Latte</h3>
      <p>Chilled coffee with smooth milk.</p>
      <p class="price">₹169</p>
    </div>

    <div class="coffee">
      <img src="https://images.unsplash.com/photo-1514432324607-a09d9b4aefdd?w=500" alt="Americano">
      <h3>Americano</h3>
      <p>Strong and classic black coffee.</p>
      <p class="price">₹119</p>
    </div>

    <div class="coffee">
      <img src="https://images.unsplash.com/photo-1578314675249-a6910f80cc4e?w=500" alt="Mocha">
      <h3>Mocha</h3>
      <p>Chocolate and coffee in one cup.</p>
      <p class="price">₹189</p>
    </div>

  </div>
</section>

<section class="contact" id="contact">
  <h2>Visit Our Coffee House</h2>
  <p>Good coffee. Good mood. Great memories.</p>
  <p>Email: hello@brewandbean.example</p>
  <p>Opening Hours: 9 AM – 9 PM</p>
</section>

<footer>
  <h3>BREW & BEAN ☕</h3>
  <p>Made with love for coffee lovers.</p>
  <p>© 2026 Brew & Bean</p>
</footer>

</body>
</html>
