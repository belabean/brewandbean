<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Brew & Bean | Coffee House</title>
  <meta name="description" content="Brew & Bean — good coffee, good mood. Discover your favourite cup.">
  <meta property="og:title" content="Brew & Bean ☕">
  <meta property="og:description" content="Sip. Relax. Repeat. Discover your favourite cup at Brew & Bean.">
  <meta property="og:image" content="https://belabean.github.io/brewandbean/images.jpeg">
  <meta property="og:url" content="https://belabean.github.io/brewandbean/">
  <meta property="og:type" content="website">
  <meta name="twitter:card" content="summary_large_image">
  <style>
    :root{--coffee:#38271e;--espresso:#241812;--cream:#f7f1e8;--latte:#e8d7c3;--caramel:#a66b3f;--ink:#30231c;--muted:#75665b;--white:#fffdf9}
    *{box-sizing:border-box}
    html{scroll-behavior:smooth;scroll-padding-top:90px}
    body{margin:0;font-family:Georgia,"Times New Roman",serif;background:var(--cream);color:var(--ink);line-height:1.6}
    .topbar{position:sticky;top:0;z-index:10;background:rgba(56,39,30,.97);color:white;box-shadow:0 3px 18px rgba(0,0,0,.14)}
    .nav-wrap{max-width:1120px;margin:auto;padding:14px 22px;display:flex;align-items:center;justify-content:space-between;gap:20px}
    .brand{color:white;text-decoration:none;font-size:1.45rem;font-weight:bold;letter-spacing:.3px;white-space:nowrap}
    .brand span{color:#e5bd91}
    nav{display:flex;flex-wrap:wrap;justify-content:flex-end;gap:8px}
    nav a{color:#fffaf4;text-decoration:none;padding:8px 13px;border-radius:30px;font: .9rem Arial,sans-serif;transition:background .2s,color .2s}
    nav a:hover,nav a:focus{background:#e5bd91;color:var(--espresso)}
    .hero{min-height:540px;display:grid;place-items:center;text-align:center;padding:90px 22px;color:white;background:linear-gradient(rgba(30,18,12,.55),rgba(30,18,12,.66)),url("images.jpeg") center/cover no-repeat,var(--coffee)}
    .hero-content{max-width:760px}
    .eyebrow{color:#f0c99e;text-transform:uppercase;letter-spacing:3px;font:700 .76rem Arial,sans-serif}
    .hero h1{margin:12px 0;font-size:clamp(2.8rem,8vw,5.3rem);line-height:1.05}
    .hero p{max-width:570px;margin:18px auto 28px;color:#f5e9dc;font:1.08rem/1.7 Arial,sans-serif}
    .button{display:inline-block;padding:13px 23px;border-radius:30px;background:#d9ad7e;color:#291b13;text-decoration:none;font:bold .95rem Arial,sans-serif;transition:transform .2s,background .2s}
    .button:hover{transform:translateY(-2px);background:#efc99e}
    section{padding:82px 22px}
    .section-inner{max-width:1080px;margin:auto}
    .section-kicker{color:var(--caramel);text-transform:uppercase;letter-spacing:2.5px;font:bold .75rem Arial,sans-serif;text-align:center}
    .section-title{margin:8px 0 14px;text-align:center;font-size:clamp(2rem,5vw,3rem);line-height:1.15;color:var(--coffee)}
    .section-intro{max-width:650px;margin:0 auto 36px;text-align:center;color:var(--muted);font:1rem/1.8 Arial,sans-serif}
    .about{background:var(--white)}
    .about-grid{display:grid;grid-template-columns:1fr 1fr;align-items:center;gap:42px}
    .about-photo{width:100%;min-height:340px;height:100%;object-fit:cover;border-radius:18px;box-shadow:0 14px 35px rgba(56,39,30,.14)}
    .about-copy h3{margin:0 0 12px;font-size:1.7rem;color:var(--coffee)}
    .about-copy p{color:var(--muted);font:1rem/1.9 Arial,sans-serif}
    .menu-section{background:#eee2d3}
    .menu-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:20px}
    .coffee-card{overflow:hidden;background:var(--white);border-radius:16px;box-shadow:0 8px 24px rgba(56,39,30,.09);transition:transform .2s,box-shadow .2s}
    .coffee-card:hover{transform:translateY(-5px);box-shadow:0 14px 30px rgba(56,39,30,.15)}
    .coffee-card img{display:block;width:100%;height:175px;object-fit:cover}
    .coffee-info{padding:18px}
    .coffee-info h3{margin:0 0 7px;color:var(--coffee);font-size:1.25rem}
    .coffee-info p{min-height:48px;margin:0 0 12px;color:var(--muted);font:.9rem/1.55 Arial,sans-serif}
    .price{color:var(--caramel);font:bold 1.1rem Arial,sans-serif}
    .visit{background:var(--espresso);color:white}
    .visit .section-title{color:white}
    .visit .section-kicker{color:#e5bd91}
    .visit .section-intro{color:#dfd0c2}
    .contact-card{max-width:720px;margin:auto;padding:32px;text-align:center;background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.16);border-radius:18px}
    .contact-card h3{margin-top:0;font-size:1.5rem}
    .contact-card p{color:#e4d7ca;font:1rem/1.8 Arial,sans-serif}
    .contact-note{margin-top:18px;color:#e5bd91!important;font-size:.9rem!important}
    footer{padding:22px;text-align:center;background:#170f0b;color:#d8c8b9;font:.85rem Arial,sans-serif}
    footer p{margin:4px}
    @media(max-width:850px){.menu-grid{grid-template-columns:repeat(2,1fr)}.about-grid{gap:26px}}
    @media(max-width:600px){.nav-wrap{flex-direction:column;gap:8px;padding:12px}nav{justify-content:center;gap:2px}nav a{padding:7px 10px;font-size:.82rem}.hero{min-height:470px;padding:70px 18px}section{padding:62px 17px}.about-grid{grid-template-columns:1fr}.about-photo{min-height:230px;max-height:290px}.menu-grid{grid-template-columns:1fr}.coffee-card img{height:210px}.contact-card{padding:24px 18px}}
  </style>
</head>
<body>
  <header class="topbar">
    <div class="nav-wrap">
      <a class="brand" href="#home">Brew <span>&</span> Bean ☕</a>
      <nav aria-label="Main navigation">
        <a href="#home">Home</a><a href="#about">About Us</a><a href="#menu">Our Menu</a><a href="#contact">Contact</a>
      </nav>
    </div>
  </header>
  <main>
    <section class="hero" id="home">
      <div class="hero-content">
        <div class="eyebrow">A little pause in your day</div>
        <h1>Good Coffee.<br>Good Mood.</h1>
        <p>Slow down, take a sip, and make room for the little moments. Welcome to Brew & Bean.</p>
        <a class="button" href="#menu">Explore Our Menu</a>
      </div>
    </section>
    <section class="about" id="about">
      <div class="section-inner">
        <div class="section-kicker">Our story</div><h2 class="section-title">More Than Just Coffee</h2>
        <p class="section-intro">A cosy corner for coffee lovers, conversations, and everyday moments.</p>
        <div class="about-grid">
          <img class="about-photo" src="images.jpeg" alt="Cappuccino at Brew and Bean">
          <div class="about-copy">
            <h3>Welcome to Brew & Bean</h3>
            <p>We believe every great day begins with a great cup of coffee. Brew & Bean is all about enjoying your favourite coffee, taking a comfortable pause, and making beautiful memories.</p>
            <p>Whether you love a classic hot coffee or a chilled latte, there is a cup waiting for you.</p>
          </div>
        </div>
      </div>
    </section>
    <section class="menu-section" id="menu">
      <div class="section-inner">
        <div class="section-kicker">Made for your mood</div><h2 class="section-title">Our Coffee Menu</h2>
        <p class="section-intro">Find your perfect cup. Choose a classic favourite or try something different.</p>
        <div class="menu-grid">
          <article class="coffee-card"><img src="https://images.unsplash.com/photo-1572442388796-11668a67e53d?w=700" alt="Cappuccino"><div class="coffee-info"><h3>Cappuccino</h3><p>Rich espresso with creamy milk.</p><div class="price">₹149</div></div></article>
          img src="YOUR_UNSPLASH_URL" alt="Cappuccino" style="width:100%;height:180px;object-fit:cover">.
          <article class="coffee-card"><img src="https://images.unsplash.com/photo-1461023058943-07fcbe16d735?w=700" alt="Iced latte"><div class="coffee-info"><h3>Iced Latte</h3><p>Chilled coffee with smooth milk.</p><div class="price">₹169</div></div></article>
          <article class="coffee-card"><img src="https://images.unsplash.com/photo-1514432324607-a09d9b4aefdd?w=700" alt="Americano"><div class="coffee-info"><h3>Americano</h3><p>Strong and classic black coffee.</p><div class="price">₹119</div></div></article>
          <article class="coffee-card"><img src="https://images.unsplash.com/photo-1570968915860-54d5c301fa9f?w=700" alt="Mocha"><div class="coffee-info"><h3>Mocha</h3><p>Chocolate and coffee in one cup.</p><div class="price">₹189</div></div></article>
        </div>
      </div>
    </section>
    <section class="visit" id="contact">
      <div class="section-inner">
        <div class="section-kicker">Come say hello</div><h2 class="section-title">Let's Connect</h2>
        <p class="section-intro">Good coffee. Good mood. Great memories.</p>
        <div class="contact-card">
          <h3>Visit Brew & Bean</h3>
          <p>Have a question, suggestion, or just want to talk coffee?</p>
          <p class="contact-note">Add your real café address, email address, and Instagram link here before publishing.</p>
        </div>
      </div>
    </section>
  </main>
  <footer><p>© 2026 Brew & Bean. All rights reserved.</p><p>Sip. Relax. Repeat. ☕</p></footer>
</body>
</html> 
