<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Toffee Chips Biscuit Co. - Premium Wholesale Biscuits</title>
  <style>
    /* Reset & base */
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html,body { height: 100%; }
    body {
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.6;
      color: #333;
      background: #f8f4e6;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      padding-top: 80px; /* reserve space for fixed header */
    }
    .container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }

    /* Header */
    header {
      background: linear-gradient(135deg, #8B4513 0%, #D2691E 100%);
      color: white;
      padding: 1rem 0;
      position: fixed;
      width: 100%;
      top: 0;
      left: 0;
      z-index: 1000;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    nav.container { display:flex; align-items:center; justify-content:space-between; gap:1rem; }
    .logo { font-size:1.25rem; font-weight:700; letter-spacing:0.5px; }
    .nav-links { display:flex; gap:1.5rem; list-style:none; align-items:center; }
    .nav-links a { color:white; text-decoration:none; transition:color .2s; font-weight:600; }
    .nav-links a:hover { color:#FFD700; }
    .cta-button {
      background:#FFD700; color:#8B4513; padding:.6rem 1rem; border-radius:22px; text-decoration:none;
      font-weight:700; display:inline-block;
    }

    /* Mobile nav toggle */
    .nav-toggle { display:none; background:transparent; border:none; color:white; font-size:1.2rem; }
    @media (max-width:800px){
      .nav-links { display:none; position:absolute; right:20px; top:64px; background:rgba(255,255,255,0.98); color:#8B4513;
                   flex-direction:column; padding:1rem; border-radius:8px; box-shadow:0 6px 20px rgba(0,0,0,0.12); min-width:160px; }
      .nav-links a { color:#8B4513; padding:.4rem 0; }
      .nav-links.show { display:flex; }
      .nav-toggle { display:block; }
    }

    /* Hero */
    .hero {
      min-height: calc(100vh - 80px);
      display:flex; align-items:center; justify-content:center; text-align:center;
      color: white; padding:4rem 1rem;
      background:
        linear-gradient(rgba(139,69,19,0.78), rgba(210,105,30,0.78)),
        url('data:image/svg+xml,%3Csvg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"%3E%3Crect fill="%23f8f4e6" width="1200" height="600"/%3E%3Ccircle fill="%23D2691E" cx="200" cy="200" r="80"/%3E%3Ccircle fill="%238B4513" cx="800" cy="250" r="60"/%3E%3Ccircle fill="%23FF8C00" cx="1000" cy="150" r="40"/%3E%3C/svg%3E');
      background-size: cover; background-position:center;
      box-shadow: inset 0 40px 60px rgba(0,0,0,0.18);
      border-bottom-left-radius: 20px;
      border-bottom-right-radius: 20px;
    }
    .hero .hero-inner { max-width:900px; }
    .hero h1 { font-size:2.6rem; margin-bottom:.6rem; text-shadow:2px 2px 6px rgba(0,0,0,0.45); }
    .hero p { font-size:1rem; margin-bottom:1.2rem; opacity:0.95; max-width:700px; margin-left:auto; margin-right:auto; }

    .hero .actions { display:flex; gap:1rem; justify-content:center; flex-wrap:wrap; }
    .btn-outline { background:transparent; border:2px solid rgba(255,255,255,0.85); color:white; padding:.6rem 1rem; border-radius:22px; text-decoration:none; font-weight:700; }
    .btn-primary { background:#FFD700; color:#8B4513; padding:.6rem 1rem; border-radius:22px; text-decoration:none; font-weight:700; }

    /* Sections */
    section { padding:4rem 0; }
    .section-title { text-align:center; font-size:1.9rem; margin-bottom:2rem; color:#8B4513; }

    /* Products */
    .products-grid {
      display:grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap:1.5rem;
      margin-top:1.5rem;
    }
    .product-card {
      background:white; border-radius:12px; padding:1.5rem; text-align:center;
      box-shadow: 0 10px 30px rgba(0,0,0,0.06); transition: transform .25s, box-shadow .25s;
    }
    .product-card:hover { transform: translateY(-8px); box-shadow: 0 20px 40px rgba(0,0,0,0.12); }
    .product-image {
      width:140px; height:140px; margin:0 auto 1rem; border-radius:50%;
      display:flex; align-items:center; justify-content:center; overflow:hidden;
      background: radial-gradient(circle at 30% 30%, #fff7e6 0%, #f2d1b0 45%, #D2691E 100%);
      box-shadow: inset 0 -12px 30px rgba(0,0,0,0.08);
    }
    .product-name { font-weight:700; color:#333; margin-bottom:.4rem; }
    .product-desc { font-size:.95rem; color:#666; margin-bottom:.8rem; }
    .product-price { font-weight:800; color:#8B4513; margin-bottom:.6rem; }

    /* Footer */
    footer { background:#fff; padding:2rem 0; border-top:1px solid #eee; color:#555; }
    .footer-grid { display:flex; gap:2rem; flex-wrap:wrap; align-items:center; justify-content:space-between; }
    .socials a { color:#8B4513; margin-right:.8rem; text-decoration:none; font-weight:700; }

    @media (max-width:520px){
      .hero h1 { font-size:1.75rem; }
      .hero p { font-size:.95rem; }
    }
  </style>
</head>
<body>
  <header>
    <nav class="container" aria-label="Main navigation">
      <div class="logo">Toffee Chips Biscuit Co.</div>

      <button class="nav-toggle" id="navToggle" aria-expanded="false" aria-controls="mainNav">☰</button>

      <ul class="nav-links" id="mainNav">
        <li><a href="#products">Products</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#contact">Contact</a></li>
        <li><a class="cta-button" href="#contact">Order Now</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section class="hero" aria-labelledby="hero-heading">
      <div class="hero-inner container">
        <h1 id="hero-heading">Premium Wholesale Biscuits & Cookies — Freshly Baked</h1>
        <p>We supply bakeries, cafes, and retailers with high-quality biscuits made from premium ingredients. Flexible MOQ, consistent packaging, and fast dispatch for B2B partners.</p>
        <div class="actions">
          <a class="btn-primary" href="#contact">Request a Quote</a>
          <a class="btn-outline" href="#products">View Products</a>
        </div>
      </div>
    </section>

    <section id="products" aria-labelledby="products-title" class="container">
      <h2 id="products-title" class="section-title">Our Products</h2>

      <div class="products-grid" role="list">
        <article class="product-card" role="listitem">
          <div class="product-image" aria-hidden="true">
            <!-- decorative circle — replace with real image if available -->
            <svg width="80" height="80" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
              <circle cx="50" cy="50" r="45" fill="#FFD89B"/>
              <g fill="#8B4513" opacity="0.9"><circle cx="38" cy="38" r="4"/><circle cx="60" cy="44" r="3.6"/><circle cx="48" cy="62" r="3.2"/></g>
            </svg>
          </div>
          <div class="product-name">Toffee Chips Classic</div>
          <div class="product-desc">Crunchy biscuit with toffee chips — 12 months shelf life.</div>
          <div class="product-price">Wholesale from $1.25 / pack</div>
          <a class="btn-outline" href="#contact">Get Sample</a>
        </article>

        <article class="product-card" role="listitem">
          <div class="product-image" aria-hidden="true">
            <svg width="80" height="80" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
              <circle cx="50" cy="50" r="45" fill="#FFF7E8"/>
              <g fill="#D2691E" opacity="0.95"><circle cx="35" cy="40" r="5"/><circle cx="65" cy="54" r="4.2"/></g>
            </svg>
          </div>
          <div class="product-name">Chocolate Chip Deluxe</div>
          <div class="product-desc">Made with Belgian chocolate chunks for a rich taste.</div>
          <div class="product-price">Wholesale from $1.45 / pack</div>
          <a class="btn-outline" href="#contact">Request Pricing</a>
        </article>

        <article class="product-card" role="listitem">
          <div class="product-image" aria-hidden="true">
            <svg width="80" height="80" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
              <circle cx="50" cy="50" r="45" fill="#FFE4C4"/>
              <g fill="#8B4513" opacity="0.9"><rect x="30" y="32" width="10" height="6" rx="2"/><rect x="55" y="48" width="10" height="6" rx="2"/></g>
            </svg>
          </div>
          <div class="product-name">Oaty Crunch</div>
          <div class="product-desc">High-fiber oat biscuit popular with cafés.</div>
          <div class="product-price">Wholesale from $1.10 / pack</div>
          <a class="btn-outline" href="#contact">Order Now</a>
        </article>
      </div>
    </section>

    <section id="about" class="container" aria-labelledby="about-title">
      <h2 id="about-title" class="section-title">About Us</h2>
      <p style="max-width:800px; margin:0 auto; color:#555;">
        Toffee Chips Biscuit Co. is a family-owned manufacturer focused on supplying consistent, delicious biscuits to businesses. We follow strict quality controls and can co-pack or private-label for large orders.
      </p>
    </section>

    <section id="contact" class="container" aria-labelledby="contact-title">
      <h2 id="contact-title" class="section-title">Contact & Orders</h2>
      <p style="text-align:center; max-width:800px; margin:0 auto 1rem; color:#555;">
        For MOQ, pricing, and samples please contact our sales team.
      </p>

      <div style="display:flex; gap:1rem; justify-content:center; flex-wrap:wrap;">
        <a class="btn-primary" href="mailto:sales@toffeechips.example">Email Sales</a>
        <a class="btn-outline" href="tel:+1234567890">Call Us</a>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-grid">
      <div>© <strong>Toffee Chips Biscuit Co.</strong> — All rights reserved.</div>
      <div class="socials">
        <a href="#" aria-label="Instagram">Instagram</a>
        <a href="#" aria-label="LinkedIn">LinkedIn</a>
      </div>
    </div>
  </footer>

  <script>
    // Mobile nav toggle
    (function(){
      const toggle = document.getElementById('navToggle');
      const nav = document.getElementById('mainNav');
      toggle.addEventListener('click', () => {
        const isOpen = nav.classList.toggle('show');
        toggle.setAttribute('aria-expanded', isOpen ? 'true' : 'false');
      });

      // Smooth scroll for anchor links
      document.querySelectorAll('a[href^="#"]').forEach(a=>{
        a.addEventListener('click', function(e){
          const target = document.querySelector(this.getAttribute('href'));
          if(target){
            e.preventDefault();
            target.scrollIntoView({ behavior: 'smooth', block: 'start' });
            // close mobile menu after click
            if(nav.classList.contains('show')) { nav.classList.remove('show'); toggle.setAttribute('aria-expanded','false'); }
          }
        });
      });
    })();
  </script>
</body>
</html>
