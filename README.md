# Ex.05 Restaurant Website
# Date:
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Chola Mandapam | சோழ மண்டபம் — Royal Tamil Fine Dining</title>
  <style>
    /* ==========================================================================
       ROYAL TAMIL EMERALD & TEMPLE GOLD COLOR SCHEME (Include in Lab Report):
       - Deep Banana Leaf Emerald (Primary): #0B2B26
       - Midnight Forest Teal (Dark Surface): #051614
       - Burnished Temple Gold (Luxury Accent): #C89D3C
       - Warm Brass Highlight (Soft Gold): #EAD296
       - Alabaster Sandalwood (Light Background): #F7F3EA
       - Terracotta Kumkum (Heritage Accent): #8C2D19
       - Obsidian Charcoal (Body Text): #181C1B
       ========================================================================== */

    :root {
      --emerald-dark: #051614;
      --emerald-main: #0B2B26;
      --emerald-mid: #14453D;
      --gold: #C89D3C;
      --brass: #EAD296;
      --sandalwood: #F7F3EA;
      --sandalwood-alt: #EFE8D8;
      --kumkum: #8C2D19;
      --ink: #181C1B;
      --muted: #525957;
      --white: #FFFFFF;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "Palatino Linotype", "Book Antiqua", Palatino, Georgia, serif;
      background-color: var(--sandalwood);
      color: var(--ink);
      line-height: 1.7;
    }

    /* ================= NAVIGATION BAR (4 MENUS) ================= */
    header {
      background-color: var(--emerald-dark);
      border-bottom: 1px solid rgba(200, 157, 60, 0.45);
      position: sticky;
      top: 0;
      z-index: 1000;
      padding: 14px 32px;
    }

    .nav-wrap {
      max-width: 1240px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 16px;
    }

    .logo-group {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .logo-emblem {
      width: 44px;
      height: 44px;
      border: 2px solid var(--gold);
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--gold);
      font-weight: bold;
      font-size: 1.25rem;
      transform: rotate(45deg);
    }

    .logo-emblem span {
      transform: rotate(-45deg);
    }

    .logo-text h1 {
      color: var(--gold);
      font-size: 1.45rem;
      letter-spacing: 3px;
      text-transform: uppercase;
      line-height: 1.1;
    }

    .logo-text p {
      color: var(--brass);
      font-size: 0.78rem;
      letter-spacing: 1.5px;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    nav a {
      color: var(--sandalwood);
      text-decoration: none;
      font-size: 0.85rem;
      text-transform: uppercase;
      letter-spacing: 1.8px;
      padding: 9px 18px;
      border: 1px solid transparent;
      transition: all 0.3s ease;
    }

    nav a:hover {
      color: var(--gold);
      border-color: var(--gold);
      background-color: rgba(200, 157, 60, 0.08);
    }

    /* ================= 1. HOME PAGE (ASYMMETRIC SPLIT LUXURY DESIGN) ================= */
    #home {
      background-color: var(--emerald-main);
      color: var(--sandalwood);
      border-bottom: 4px solid var(--gold);
      padding: 70px 32px;
    }

    .hero-split {
      max-width: 1240px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 48px;
      align-items: center;
    }

    .hero-badge {
      display: inline-block;
      border-left: 3px solid var(--gold);
      padding-left: 12px;
      color: var(--brass);
      text-transform: uppercase;
      letter-spacing: 3px;
      font-size: 0.82rem;
      margin-bottom: 18px;
    }

    .hero-content h2 {
      font-size: 3.2rem;
      line-height: 1.15;
      color: var(--white);
      margin-bottom: 12px;
      font-weight: normal;
    }

    .hero-tamil-sub {
      color: var(--gold);
      font-size: 1.35rem;
      margin-bottom: 22px;
      letter-spacing: 1px;
    }

    .hero-content p {
      color: #D5DFDC;
      font-size: 1.06rem;
      margin-bottom: 32px;
      max-width: 580px;
    }

    .hero-cta-row {
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
    }

    .btn-primary {
      background-color: var(--gold);
      color: var(--emerald-dark);
      padding: 14px 30px;
      text-decoration: none;
      font-weight: bold;
      text-transform: uppercase;
      letter-spacing: 1.8px;
      font-size: 0.85rem;
      border: 1px solid var(--gold);
      transition: 0.3s;
    }

    .btn-primary:hover {
      background-color: transparent;
      color: var(--gold);
    }

    .btn-secondary {
      border: 1px solid var(--brass);
      color: var(--brass);
      padding: 14px 30px;
      text-decoration: none;
      text-transform: uppercase;
      letter-spacing: 1.8px;
      font-size: 0.85rem;
      transition: 0.3s;
    }

    .btn-secondary:hover {
      background-color: var(--brass);
      color: var(--emerald-dark);
    }

    .hero-frame {
      position: relative;
      padding: 14px;
      border: 1px solid var(--gold);
      background-color: var(--emerald-dark);
    }

    .hero-frame img {
      width: 100%;
      height: 460px;
      object-fit: cover;
      display: block;
    }

    .hero-caption {
      background-color: var(--emerald-dark);
      color: var(--brass);
      text-align: center;
      padding: 12px;
      font-size: 0.85rem;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      border-top: 1px solid rgba(200, 157, 60, 0.35);
    }

    /* ROYAL EXPERIENCE STRIP */
    .pillars-strip {
      background-color: var(--sandalwood-alt);
      border-bottom: 1px solid #DCD2BE;
      padding: 46px 32px;
    }

    .pillars-container {
      max-width: 1240px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 28px;
    }

    .pillar-item {
      border-left: 3px solid var(--kumkum);
      padding-left: 18px;
    }

    .pillar-item h3 {
      color: var(--emerald-main);
      font-size: 1.15rem;
      margin-bottom: 6px;
    }

    .pillar-item p {
      color: var(--muted);
      font-size: 0.92rem;
    }

    /* ================= SHARED SECTION HEADERS ================= */
    .section-block {
      padding: 85px 32px;
    }

    .container {
      max-width: 1240px;
      margin: 0 auto;
    }

    .heading-center {
      text-align: center;
      margin-bottom: 54px;
    }

    .heading-center span {
      color: var(--kumkum);
      text-transform: uppercase;
      letter-spacing: 3px;
      font-size: 0.82rem;
      font-weight: bold;
    }

    .heading-center h2 {
      color: var(--emerald-main);
      font-size: 2.5rem;
      font-weight: normal;
      margin: 8px 0 12px;
    }

    .ornament-line {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
    }

    .ornament-line::before,
    .ornament-line::after {
      content: "";
      width: 65px;
      height: 1px;
      background-color: var(--gold);
    }

    .ornament-diamond {
      width: 9px;
      height: 9px;
      background-color: var(--gold);
      transform: rotate(45deg);
    }

    /* ================= 2. MENU PAGE (EDITORIAL HORIZONTAL LIST DESIGN — 14 NEW ITEMS) ================= */
    #menu {
      background-color: var(--sandalwood);
    }

    .menu-list-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(520px, 1fr));
      gap: 26px;
    }

    .dish-row {
      display: flex;
      background-color: var(--white);
      border: 1px solid #DFD6C3;
      transition: border-color 0.3s ease, box-shadow 0.3s ease;
    }

    .dish-row:hover {
      border-color: var(--gold);
      box-shadow: 0 10px 26px rgba(11, 43, 38, 0.1);
    }

    .dish-thumb {
      width: 175px;
      min-height: 175px;
      flex-shrink: 0;
      position: relative;
      overflow: hidden;
      background-color: var(--emerald-dark);
    }

    .dish-thumb img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .origin-tag {
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      background-color: rgba(5, 22, 20, 0.88);
      color: var(--brass);
      font-size: 0.7rem;
      text-align: center;
      padding: 4px 6px;
      letter-spacing: 1.2px;
      text-transform: uppercase;
    }

    .dish-details {
      padding: 18px 22px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      flex: 1;
    }

    .dish-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      border-bottom: 1px dashed #D8CEBA;
      padding-bottom: 6px;
      margin-bottom: 6px;
      gap: 10px;
    }

    .dish-header h3 {
      color: var(--emerald-main);
      font-size: 1.14rem;
    }

    .dish-price {
      color: var(--kumkum);
      font-weight: bold;
      font-size: 1.05rem;
      white-space: nowrap;
    }

    .dish-tamil {
      color: #8E6B23;
      font-size: 0.85rem;
      margin-bottom: 8px;
    }

    .dish-details p {
      color: var(--muted);
      font-size: 0.89rem;
      line-height: 1.55;
    }

    /* ================= 3. ADMINISTRATION PAGE (6 PEOPLE — PORTRAIT ARCH CARDS) ================= */
    #administration {
      background-color: var(--sandalwood-alt);
      border-top: 1px solid #DCD2BE;
      border-bottom: 1px solid #DCD2BE;
    }

    .leadership-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 32px;
    }

    .leader-card {
      background-color: var(--white);
      border: 1px solid #DCD2BE;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: 0 8px 22px rgba(5, 22, 20, 0.06);
    }

    .leader-img-box {
      height: 270px;
      overflow: hidden;
      border-bottom: 3px solid var(--gold);
      background-color: var(--emerald-main);
    }

    .leader-img-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: top;
      display: block;
    }

    .leader-info {
      padding: 24px;
      text-align: center;
    }

    .leader-info h3 {
      color: var(--emerald-main);
      font-size: 1.25rem;
      margin-bottom: 4px;
    }

    .leader-role {
      display: inline-block;
      color: var(--kumkum);
      font-size: 0.78rem;
      font-weight: bold;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      margin-bottom: 12px;
    }

    .leader-info p {
      color: var(--muted);
      font-size: 0.9rem;
    }

    /* ================= 4. CONTACT US PAGE ================= */
    #contact {
      background-color: var(--emerald-dark);
      color: var(--sandalwood);
      border-top: 4px solid var(--gold);
    }

    #contact .heading-center span {
      color: var(--brass);
    }

    #contact .heading-center h2 {
      color: var(--gold);
    }

    .contact-wrapper {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 40px;
    }

    .contact-panel {
      background-color: var(--emerald-main);
      border: 1px solid rgba(200, 157, 60, 0.4);
      padding: 36px;
    }

    .contact-panel h3 {
      color: var(--gold);
      font-size: 1.45rem;
      font-weight: normal;
      margin-bottom: 22px;
      border-bottom: 1px solid rgba(200, 157, 60, 0.3);
      padding-bottom: 10px;
    }

    .detail-block {
      margin-bottom: 20px;
    }

    .detail-block strong {
      display: block;
      color: var(--brass);
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 1.8px;
      margin-bottom: 4px;
    }

    .detail-block span {
      color: var(--white);
      font-size: 1rem;
    }

    .booking-form .field {
      margin-bottom: 16px;
    }

    .booking-form label {
      display: block;
      color: var(--brass);
      font-size: 0.82rem;
      text-transform: uppercase;
      letter-spacing: 1.2px;
      margin-bottom: 6px;
    }

    .booking-form input,
    .booking-form select,
    .booking-form textarea {
      width: 100%;
      padding: 12px 14px;
      background-color: var(--sandalwood);
      border: 1px solid var(--gold);
      color: var(--ink);
      font-family: inherit;
      font-size: 0.95rem;
    }

    .reserve-btn {
      width: 100%;
      background-color: var(--gold);
      color: var(--emerald-dark);
      border: none;
      padding: 14px;
      font-weight: bold;
      text-transform: uppercase;
      letter-spacing: 2px;
      cursor: pointer;
      font-family: inherit;
      font-size: 0.9rem;
    }

    .reserve-btn:hover {
      background-color: var(--brass);
    }

    /* ================= FOOTER ================= */
    footer {
      background-color: #030E0D;
      color: var(--brass);
      text-align: center;
      padding: 30px 20px;
      border-top: 1px solid rgba(200, 157, 60, 0.45);
      font-size: 0.9rem;
    }

    .footer-author {
      color: var(--gold);
      font-weight: bold;
      font-size: 1.02rem;
      margin-top: 8px;
      letter-spacing: 1px;
    }

    .footer-scheme {
      color: #8FA39E;
      font-size: 0.8rem;
      margin-top: 8px;
    }

    @media (max-width: 900px) {
      .hero-split,
      .contact-wrapper {
        grid-template-columns: 1fr;
      }
      .menu-list-grid {
        grid-template-columns: 1fr;
      }
      .dish-row {
        flex-direction: column;
      }
      .dish-thumb {
        width: 100%;
        height: 210px;
      }
    }
  </style>
</head>
<body>

  <!-- ================= HEADER & 4 MENUS ================= -->
  <header>
    <div class="nav-wrap">
      <div class="logo-group">
        <div class="logo-emblem"><span>சோ</span></div>
        <div class="logo-text">
          <h1>Chola Mandapam</h1>
          <p>சோழ மண்டபம் • Royal Tamil Gastronomy</p>
        </div>
      </div>
      <nav aria-label="Main Menu">
        <ul>
          <li><a href="#home">Home</a></li>
          <li><a href="#menu">Menu</a></li>
          <li><a href="#administration">Administration</a></li>
          <li><a href="#contact">Contact Us</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- ================= 1. HOME PAGE SECTION ================= -->
  <section id="home">
    <div class="hero-split">
      <div class="hero-content">
        <span class="hero-badge">Thanjavur &amp; Chennai • Since 1994</span>
        <h2>Where Chola Dynasty Grandeur Meets Sacred Tamil Flavors</h2>
        <div class="hero-tamil-sub">மன்னர் காலத்து அறுசுவை விருந்து</div>
        <p>
          Step into an architectural sanctuary inspired by the Brihadeeswarar stone pillared halls. At Chola Mandapam, heirloom grains, coastal catch from the Coromandel shore, and hand-roasted Chettinad spices are plated in pure Kumbakonam brassware.
        </p>
        <div class="hero-cta-row">
          <a href="#menu" class="btn-primary">View Royal Menu</a>
          <a href="#contact" class="btn-secondary">Book Private Mandapam</a>
        </div>
      </div>

      <div class="hero-frame">
        <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=1000&q=80" alt="Chola Mandapam Luxury Dining Hall">
        <div class="hero-caption">The Grand Navaratri Dining Pavilion • Chennai</div>
      </div>
    </div>
  </section>

  <!-- CULINARY PILLARS -->
  <div class="pillars-strip">
    <div class="pillars-container">
      <div class="pillar-item">
        <h3>Kumbakonam Kansa Brassware</h3>
        <p>Every royal thali and filter kaapi is served in handcrafted bell-metal vessels renowned for Ayurvedic purity.</p>
      </div>
      <div class="pillar-item">
        <h3>Heirloom Delta Grains</h3>
        <p>We harvest Mappillai Samba, Kavuni black rice, and Seeraga Samba directly from Cauvery delta farms.</p>
      </div>
      <div class="pillar-item">
        <h3>Live Carnatic Veena Evenings</h3>
        <p>Dine under hand-carved teak pillars accompanied by acoustic Thanjavur Veena recitals every evening.</p>
      </div>
    </div>
  </div>

  <!-- ================= 2. MENU PAGE SECTION (14 DIFFERENT TAMIL RECIPES) ================= -->
  <section id="menu" class="section-block">
    <div class="container">
      <div class="heading-center">
        <span>Chola Royal Kitchen</span>
        <h2>Curated Tamil Delicacies (14 Signature Dishes)</h2>
        <div class="ornament-line"><div class="ornament-diamond"></div></div>
      </div>

      <div class="menu-list-grid">
        <!-- Recipe 1 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1596797038530-2c107229654b?auto=format&fit=crop&w=600&q=80" alt="Ambur Star Mutton Biryani">
            <div class="origin-tag">Ambur</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Ambur Royal Mutton Dum Biryani</h3>
              <span class="dish-price">₹580</span>
            </div>
            <div class="dish-tamil">ஆம்பூர் மட்டன் தம் பிரியாணி</div>
            <p>Wood-fired seeraga samba rice layered with tender goat meat marinated in soaked red chilli paste, curd, and mint, served with kathirikai thokku.</p>
          </div>
        </article>

        <!-- Recipe 2 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1610057099443-fde8c4d50f91?auto=format&fit=crop&w=600&q=80" alt="Madurai Nei Mutton Chukka">
            <div class="origin-tag">Madurai</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Madurai Nei Mutton Chukka</h3>
              <span class="dish-price">₹540</span>
            </div>
            <div class="dish-tamil">மதுரை நெய் மட்டன் சுக்கா</div>
            <p>Succulent boneless lamb cubes slow-roasted in farm-churned cow ghee with pearl onions, crushed fennel, and crisp curry leaves.</p>
          </div>
        </article>

        <!-- Recipe 3 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1559847844-5315695dadae?auto=format&fit=crop&w=600&q=80" alt="Rameswaram Eral Thokku">
            <div class="origin-tag">Rameswaram</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Rameswaram Island Eral Thokku</h3>
              <span class="dish-price">₹640</span>
            </div>
            <div class="dish-tamil">ராமேஸ்வரம் இறால் தொக்கு</div>
            <p>Wild-caught Palk Bay tiger prawns simmered in a rich caramelized tomato, ginger, and roasted coriander masala.</p>
          </div>
        </article>

        <!-- Recipe 4 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?auto=format&fit=crop&w=600&q=80" alt="Chettinad Kavuni Arisi Risotto">
            <div class="origin-tag">Chettinad</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Chettinad Kavuni Arisi Paal Pongal</h3>
              <span class="dish-price">₹320</span>
            </div>
            <div class="dish-tamil">கவுனி அரிசி பால் பொங்கல்</div>
            <p>Royal black forbidden rice slow-cooked in thick coconut milk, organic palm jaggery, ghee-fried cashews, and edible gold leaf.</p>
          </div>
        </article>

        <!-- Recipe 5 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?auto=format&fit=crop&w=600&q=80" alt="Ennai Kathirikai Kuzhambu">
            <div class="origin-tag">Thanjavur</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Thanjavur Ennai Kathirikai Kuzhambu</h3>
              <span class="dish-price">₹360</span>
            </div>
            <div class="dish-tamil">எண்ணெய் கத்திரிக்காய் குழம்பு</div>
            <p>Baby purple brinjals stuffed with roasted sesame, peanuts, and tamarind spice paste, braised in cold-pressed gingelly oil.</p>
          </div>
        </article>

        <!-- Recipe 6 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8?auto=format&fit=crop&w=600&q=80" alt="Nagercoil Nendran Chips and Avial">
            <div class="origin-tag">Nagercoil</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Nagercoil Royal Coconut Avial</h3>
              <span class="dish-price">₹340</span>
            </div>
            <div class="dish-tamil">நாகர்கோவில் தேங்காய் அவியல்</div>
            <p>Country drumsticks, ash gourd, and raw plantains folded into freshly ground coconut-cumin paste and pure coconut oil.</p>
          </div>
        </article>

        <!-- Recipe 7 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?auto=format&fit=crop&w=600&q=80" alt="Chicken 65 Buhari Style">
            <div class="origin-tag">Madras</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Madras 1965 Heritage Kozhi Fry</h3>
              <span class="dish-price">₹430</span>
            </div>
            <div class="dish-tamil">சென்னை பாரம்பரிய சிக்கன் 65</div>
            <p>Crispy spiced boneless chicken morsels tossed with tempered green chillies, garlic cloves, and aromatic curry leaves.</p>
          </div>
        </article>

        <!-- Recipe 8 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=600&q=80" alt="Tirunelveli Sodhi Kuzhambu with Idiyappam">
            <div class="origin-tag">Tirunelveli</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Tirunelveli Mappillai Sodhi &amp; Idiyappam</h3>
              <span class="dish-price">₹350</span>
            </div>
            <div class="dish-tamil">திருநெல்வேலி சொதி &amp; இடியாப்பம்</div>
            <p>Delicate steamed string hoppers paired with creamy moong dal and coconut milk stew finished with fresh lime juice.</p>
          </div>
        </article>

        <!-- Recipe 9 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1574484284002-952d92456975?auto=format&fit=crop&w=600&q=80" alt="Thoothukudi Kari Meen Pollichathu">
            <div class="origin-tag">Thoothukudi</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Thoothukudi Banana-Leaf Grilled Pomfret</h3>
              <span class="dish-price">₹680</span>
            </div>
            <div class="dish-tamil">வாழை இலை வவ்வால் மீன் வறுவல்</div>
            <p>Whole silver pomfret marinated in coastal red chilli-tamarind paste, wrapped in wilted banana leaf and seared on cast iron.</p>
          </div>
        </article>

        <!-- Recipe 10 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1565299507177-b0ac66763828?auto=format&fit=crop&w=600&q=80" alt="Kal Dosa with Vadacurry">
            <div class="origin-tag">Saidapet</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Saidapet Kal Dosa &amp; Heritage Vadacurry</h3>
              <span class="dish-price">₹290</span>
            </div>
            <div class="dish-tamil">கல் தோசை &amp; சைதாப்பேட்டை வடகறி</div>
            <p>Soft, spongy fermented rice dosas served alongside Chennai's iconic steamed lentil-fritter curry infused with fennel and mint.</p>
          </div>
        </article>

        <!-- Recipe 11 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1606491956689-2ea866880c84?auto=format&fit=crop&w=600&q=80" alt="Thayir Sadam with Pomegranate">
            <div class="origin-tag">Srirangam</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Srirangam Temple Baghalamukhi Thayir Sadam</h3>
              <span class="dish-price">₹240</span>
            </div>
            <div class="dish-tamil">ஸ்ரீரங்கம் கோவில் தயிர் சாதம்</div>
            <p>Mashed ponni rice folded with creamy farm curd, ginger, pomegranate jewels, green grapes, and roasted mor milagai.</p>
          </div>
        </article>

        <!-- Recipe 12 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1589119908995-c6837fa14848?auto=format&fit=crop&w=600&q=80" alt="Srivilliputhur Palkova">
            <div class="origin-tag">Srivilliputhur</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Srivilliputhur Slow-Reduced Palkova</h3>
              <span class="dish-price">₹260</span>
            </div>
            <div class="dish-tamil">ஸ்ரீவில்லிபுத்தூர் பாரம்பரிய பால்கோவா</div>
            <p>Rich, grainy milk fudge simmered for six hours in a heavy brass kadai with organic cane sugar and saffron strands.</p>
          </div>
        </article>

        <!-- Recipe 13 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1551024709-8f23befc6f87?auto=format&fit=crop&w=600&q=80" alt="Madurai Jigarthanda">
            <div class="origin-tag">Madurai</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Royal Madurai Nannari Jigarthanda</h3>
              <span class="dish-price">₹210</span>
            </div>
            <div class="dish-tamil">மதுரை பாரம்பரிய ஜிகர்தண்டா</div>
            <p>Chilled elixir crafted with almond gum (badam pisin), wild sarsaparilla root syrup, thickened basundi milk, and malai kulfi.</p>
          </div>
        </article>

        <!-- Recipe 14 -->
        <article class="dish-row">
          <div class="dish-thumb">
            <img src="https://images.unsplash.com/photo-1544787219-7f47ccb76574?auto=format&fit=crop&w=600&q=80" alt="Sukku Malli Karupatti Coffee">
            <div class="origin-tag">Chettinad</div>
          </div>
          <div class="dish-details">
            <div class="dish-header">
              <h3>Sukku Malli Karupatti Kaapi</h3>
              <span class="dish-price">₹170</span>
            </div>
            <div class="dish-tamil">சுக்கு மல்லி கருப்பட்டி காபி</div>
            <p>Digestive herbal brew steeped with dry ginger, roasted coriander seeds, tulsi, black pepper, and Tirunelveli palm jaggery.</p>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- ================= 3. ADMINISTRATION PAGE SECTION (6 DIFFERENT PEOPLE) ================= -->
  <section id="administration" class="section-block">
    <div class="container">
      <div class="heading-center">
        <span>Governance &amp; Artisans</span>
        <h2>Chola Mandapam Administration Board</h2>
        <div class="ornament-line"><div class="ornament-diamond"></div></div>
      </div>

      <div class="leadership-grid">
        <!-- Person 1 -->
        <article class="leader-card">
          <div class="leader-img-box">
            <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=500&q=80" alt="Rajarajan Thirunavukkarasu">
          </div>
          <div class="leader-info">
            <h3>Rajarajan Thirunavukkarasu</h3>
            <span class="leader-role">Chairman &amp; Chief Patron</span>
            <p>Culinary historian from Thanjavur dedicated to reviving 11th-century Chola temple kitchen manuscripts and royal banquets.</p>
          </div>
        </article>

        <!-- Person 2 -->
        <article class="leader-card">
          <div class="leader-img-box">
            <img src="https://images.unsplash.com/photo-1595273670150-bd0c3c392e46?auto=format&fit=crop&w=500&q=80" alt="Chef Gowri Shankar">
          </div>
          <div class="leader-info">
            <h3>Chef Gowri Shankar</h3>
            <span class="leader-role">Grand Master Chef (Samayal Kalai)</span>
            <p>Thirty years of mastery over Ambur dum biryani, coastal Coromandel seafood, and traditional wood-fired brass cookery.</p>
          </div>
        </article>

        <!-- Person 3 -->
        <article class="leader-card">
          <div class="leader-img-box">
            <img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?auto=format&fit=crop&w=500&q=80" alt="Padmavathi Krishnamurthy">
          </div>
          <div class="leader-info">
            <h3>Padmavathi Krishnamurthy</h3>
            <span class="leader-role">Director of Hospitality &amp; Etiquette</span>
            <p>Designs bespoke Virundhombal service standards, training staff in traditional Tamil welcome rituals and Sommelier pairings.</p>
          </div>
        </article>

        <!-- Person 4 -->
        <article class="leader-card">
          <div class="leader-img-box">
            <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=500&q=80" alt="Senthilnathan Palaniappan">
          </div>
          <div class="leader-info">
            <h3>Senthilnathan Palaniappan</h3>
            <span class="leader-role">Chief Executive Officer</span>
            <p>Leads luxury dining operations across Chennai and Thanjavur while maintaining zero-plastic sustainable kitchen ecosystems.</p>
          </div>
        </article>

        <!-- Person 5 -->
        <article class="leader-card">
          <div class="leader-img-box">
            <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=500&q=80" alt="Nandhini Parthasarathy">
          </div>
          <div class="leader-info">
            <h3>Nandhini Parthasarathy</h3>
            <span class="leader-role">Head of Confectionery &amp; Herbal Elixirs</span>
            <p>Curates our Srivilliputhur palkova, Madurai jigarthanda, and authentic palm-jaggery digestive beverages.</p>
          </div>
        </article>

        <!-- Person 6 -->
        <article class="leader-card">
          <div class="leader-img-box">
            <img src="https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?auto=format&fit=crop&w=500&q=80" alt="Vigneshwaran Subbiah">
          </div>
          <div class="leader-info">
            <h3>Vigneshwaran Subbiah</h3>
            <span class="leader-role">Director of Delta Farm Partnerships</span>
            <p>Directly oversees heirloom paddy cultivation and organic spice estates in Pollachi, Kumbakonam, and Bodinayakanur.</p>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- ================= 4. CONTACT US PAGE SECTION ================= -->
  <section id="contact" class="section-block">
    <div class="container">
      <div class="heading-center">
        <span>Royal Concierge</span>
        <h2>Contact Us &amp; Mandapam Reservations</h2>
        <div class="ornament-line"><div class="ornament-diamond"></div></div>
      </div>

      <div class="contact-wrapper">
        <div class="contact-panel">
          <h3>Chola Mandapam Sanctuary</h3>

          <div class="detail-block">
            <strong>Address</strong>
            <span>
              No. 18, Chola Avenue, Boat Club Road,<br>
              Raja Annamalai Puram, Chennai – 600028, Tamil Nadu, India
            </span>
          </div>

          <div class="detail-block">
            <strong>Phone &amp; Royal Desk</strong>
            <span>+91 44 2495 7711 / +91 98409 33210</span>
          </div>

          <div class="detail-block">
            <strong>E-Mail</strong>
            <span>concierge@cholamandapam.in</span>
          </div>

          <div class="detail-block">
            <strong>Hours of Service</strong>
            <span>
              Afternoon Royal Thali: 12:00 PM – 3:30 PM<br>
              Evening Veena Dinner: 7:00 PM – 11:30 PM
            </span>
          </div>
        </div>

        <form class="contact-panel booking-form" action="#contact">
          <h3>Reserve Your Dining Pavilion</h3>
          <div class="field">
            <label for="name">Guest Name</label>
            <input type="text" id="name" name="name" placeholder="Enter your full name" required>
          </div>
          <div class="field">
            <label for="phone">Contact Phone</label>
            <input type="tel" id="phone" name="phone" placeholder="+91 98XXX XXXXX" required>
          </div>
          <div class="field">
            <label for="dining-hall">Dining Preference</label>
            <select id="dining-hall" name="dining-hall">
              <option>Grand Navaratri Main Hall</option>
              <option>Private Thanjavur Brass Pavilion</option>
              <option>Courtyard Veena Terrace</option>
            </select>
          </div>
          <div class="field">
            <label for="message">Date, Time &amp; Special Requests</label>
            <textarea id="message" name="message" rows="3" placeholder="e.g., Sunday 8:00 PM, 6 Guests"></textarea>
          </div>
          <button type="submit" class="reserve-btn">Request Table Confirmation</button>
        </form>
      </div>
    </div>
  </section>

  <!-- ================= FOOTER WITH YOUR NAME ================= -->
  <footer>
    <p>&copy; 2026 Chola Mandapam (சோழ மண்டபம்) — Luxury Tamil Culinary Heritage. All Rights Reserved.</p>
    <p class="footer-author">Designed &amp; Developed by: JARKKESH KUMAR S</p>
    <p class="footer-scheme">
      Color Scheme: Deep Banana Leaf Emerald (#0B2B26), Midnight Forest Teal (#051614), Burnished Temple Gold (#C89D3C), Alabaster Sandalwood (#F7F3EA) &amp; Terracotta Kumkum (#8C2D19)
    </p>
  </footer>

</body>
</html>
# OUTPUT:


<img width="1912" height="1078" alt="Screenshot 2026-12-11 084536" src="https://github.com/user-attachments/assets/fa196d84-4b1a-4ea7-ae88-ae26530e8206" />
<img width="1893" height="1078" alt="Screenshot 2026-12-11 084528" src="https://github.com/user-attachments/assets/b8d96989-fb73-4afc-b83d-13ab6dd775cf" />
<img width="1915" height="1078" alt="Screenshot 2026-12-11 084520" src="https://github.com/user-attachments/assets/ff79c7d3-cd45-40df-b70d-40f4c75b8d83" />
<img width="1917" height="1078" alt="Screenshot 2026-12-11 084513" src="https://github.com/user-attachments/assets/c6c0b7a5-48dc-4e65-8a35-b7535a649255" />
<img width="1917" height="1070" alt="Screenshot 2026-12-11 084507" src="https://github.com/user-attachments/assets/67d6db14-db66-4e99-83f6-be31e4f2e23c" />
<img width="1917" height="1078" alt="Screenshot 2026-12-11 084459" src="https://github.com/user-attachments/assets/9d8c0a11-7865-46fd-b28a-3702d23ca885" />
<img width="1917" height="1071" alt="Screenshot 2026-12-11 084452" src="https://github.com/user-attachments/assets/a250447c-5519-44e1-972e-1ef93ca63cb8" />
<img width="1916" height="1077" alt="Screenshot 2026-12-11 084441" src="https://github.com/user-attachments/assets/1f941c92-82e2-4af6-ab37-995288735f39" />


# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
