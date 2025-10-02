<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>NADA NAILS â€” Beauty Salon</title>
  <meta name="description" content="NADA NAILS in Duhok: gel extensions, gel polish, and lash extensions. Open Satâ€“Thu, 10:00â€“20:00. Book your appointment on WhatsApp.">
  <meta name="theme-color" content="#ff4d88">

  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" crossorigin>
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500&family=Poppins:wght@300;400;500&family=Playfair+Display:wght@600&display=swap" rel="stylesheet">
  <!-- Font Awesome (CDN) -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

  <style>
    :root {
      --pink: #ff4d88;
      --dark-pink: #ff3a74;
      --pink-grad: linear-gradient(135deg, #ff4d88, #ff99cc);
      --light-pink: #fff0f5;
      --dark: #222;
      --white: #fff;
      --open-green: #6fdc6f;
      --closed-red: #ff7b7b;
      --shadow-soft: 0 4px 10px rgba(0,0,0,0.05);
    }

    * {margin:0; padding:0; box-sizing:border-box;}
    html { scroll-behavior: smooth; }
    body {
      font-family:'Poppins', sans-serif;
      background: var(--light-pink);
      color: var(--dark);
      line-height: 1.7;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    @media (prefers-reduced-motion: reduce) {
      * { animation: none !important; transition: none !important; scroll-behavior: auto !important; }
    }

    /* Navbar */
    nav[aria-label="Primary"] {
      background: linear-gradient(135deg, rgba(255,77,136,0.85), rgba(255,153,204,0.85));
      backdrop-filter: blur(6px);
      padding: 15px;
      text-align: center;
      position: fixed;
      top: 0; left: 0; width: 100%;
      z-index: 1000;
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: 500;
      transition: 0.3s ease;
    }
    nav a:hover, nav a:focus-visible { color: #ffe6f0; }
    .book-now-link {
      background: rgba(255,255,255,0.3);
      backdrop-filter: blur(6px);
      padding: 6px 16px;
      border-radius: 25px;
      font-size: 0.9rem;
      font-weight: 600;
      margin-left: 12px;
      text-decoration: none;
      color: var(--pink);
      border: 1px solid rgba(255,255,255,0.5);
      transition: all 0.3s ease;
    }
    .book-now-link:hover, .book-now-link:focus-visible {
      background: rgba(255,255,255,0.5);
      color: #d93670;
      transform: scale(1.05);
    }

    /* Hero */
    header {
      background: var(--pink-grad);
      color: var(--white);
      text-align: center;
      padding: 100px 20px 90px;
    }
    header h1 { font-family: 'Playfair Display', serif; font-size: 3.5rem; margin-bottom: 10px; }
    header p { font-size: 1.2rem; letter-spacing: 1px; }

    /* Highlight Section */
    .highlight-section {
      background: var(--light-pink);
      padding: 60px 20px;
      text-align: center;
      max-width: 1000px;
      margin: auto;
    }
    .highlight-content h2 {
      font-family:'Montserrat',sans-serif;
      font-size:1.7rem;
      font-weight:400;
      letter-spacing:0.5px;
      margin-bottom:30px;
      color: var(--dark);
    }
    .stats {
      display:flex;
      justify-content:center;
      gap:30px;
      flex-wrap: wrap;
      font-family:'Montserrat',sans-serif;
    }
    .stat-box {
      background:#fff;
      padding:15px 25px;
      border-radius:12px;
      box-shadow: var(--shadow-soft);
      text-align:center;
      min-width: 180px;
    }
    .stat-box h3 { font-size:1.6rem; font-weight:400; margin:0; color:var(--pink); }
    .stat-box p { margin:5px 0 0; font-size:0.9rem; font-weight:300; color:#555; }

    /* Sections */
    section { padding:80px 20px; max-width:1000px; margin:auto; scroll-margin-top: 80px; }
    h2 {
      text-align:center;
      font-family:'Playfair Display', serif;
      color: var(--pink);
      margin-bottom:40px;
      font-size:2.2rem;
    }
    #about p { text-align:center; max-width:700px; margin:auto; font-size:1.1rem; }

    /* Services */
    .services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 35px;
      max-width: 1000px; margin: auto;
    }
    .service-box {
      background:#ffd6e6;
      border-radius:18px;
      padding:40px 25px;
      text-align:center;
      transition:all 0.3s ease;
    }
    .service-box:hover, .service-box:focus-within {
      transform:translateY(-8px);
      box-shadow:0 10px 20px rgba(255,77,136,0.25);
      background:#ffc1da;
    }
    .icon-circle {
      width:70px; height:70px; margin:0 auto 20px;
      border-radius:50%; background:var(--pink-grad);
      display:flex; align-items:center; justify-content:center;
      color:white; font-size:2rem;
    }
    .service-box h3 { color:var(--dark-pink); font-size:1.4rem; margin-bottom:12px; }
    .service-box p { font-size:1rem; color:#333; line-height:1.55; }

    /* Contact */
    .contact-grid {
      display:grid;
      grid-template-columns: repeat(auto-fit,minmax(200px,1fr));
      gap:20px; max-width:900px; margin:auto;
    }
    .contact-box {
      aspect-ratio:1/1;
      background:var(--white);
      border-radius:12px;
      display:flex; flex-direction:column; justify-content:center; align-items:center;
      padding:20px; text-align:center; transition:all 0.3s;
      cursor:pointer; overflow:hidden; position:relative;
      text-decoration: none; color: inherit; box-shadow: var(--shadow-soft);
    }
    .contact-box:hover { transform:translateY(-5px); }
    .contact-box:focus-visible { outline: none; box-shadow: 0 0 0 3px rgba(255,77,136,0.35); transform: none; }
    .contact-box i { font-size:2.5rem; color:var(--pink); margin-bottom:12px; }
    .contact-box h3 { color:var(--pink); margin:0 0 8px; font-size:1.2rem; }
    .contact-box p { margin:0; font-size:0.95rem; color:#333; line-height:1.4; }
    .content-wrapper { transition:opacity 0.2s ease; }
    .fade-out { opacity:0; }
    .status-msg {
      position:absolute; inset:0;
      display:flex; justify-content:center; align-items:center;
      font-size:1.2rem; font-weight:700;
      opacity:0; transition:opacity 0.2s ease; border-radius:12px;
    }
    .status-open { background:var(--open-green); color:#fff; }
    .status-closed { background:var(--closed-red); color:#fff; }
    .show { opacity:1; }

    /* Socials */
    .socials { text-align:center; margin:30px 0; }
    .socials h3 { font-size:1.4rem; color:var(--pink); margin-bottom:15px; font-family:'Playfair Display', serif; }
    .socials a { display:inline-block; margin:0 14px; font-size:2rem; color:var(--pink); transition:0.3s; }
    .socials a:hover, .socials a:focus-visible { color:#d93670; transform:scale(1.2) rotate(5deg); outline: none; }

    /* Footer */
    .footer-section {
      background:#ffd6e6; padding:40px 20px;
      display:grid; grid-template-columns:1fr 1fr 1fr; gap:20px;
      max-width:1000px; margin:auto;
    }
    .footer-section h4 { color:var(--pink); margin-bottom:12px; font-family:'Playfair Display', serif; }
    .footer-section p, .footer-section li { font-size:0.95rem; color:#333; margin:6px 0; list-style:none; }
    .footer-section ul { padding:0; }
    .footer-section a { color:#333; text-decoration:none; transition:.3s; }
    .footer-section a:hover, .footer-section a:focus-visible { color:var(--pink); }
    footer { text-align:center; padding:15px; font-size:0.9rem; color:#555; background:#ffe6f0; }

    @media (max-width: 600px) {
      header h1 { font-size: 2.6rem; }
    }
  </style>
</head>
<body id="top">

  <!-- Nav -->
  <nav aria-label="Primary">
    <a href="#top">Home</a>
    <a href="#services">Services</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
    <a href="https://wa.me/9647509332141?text=Hi!%20I%20want%20to%20book%20an%20appointment%20%F0%9F%92%95"
       target="_blank" rel="noopener" class="book-now-link">Book Now</a>
  </nav>

  <!-- Hero -->
  <header>
    <h1>NADA NAILS</h1>
    <p>Nails âœ¦ Lashes âœ¦ Beauty âœ¦ Confidence</p>
  </header>

  <!-- Highlight Section -->
  <section class="highlight-section" aria-labelledby="highlight-title">
    <div class="highlight-content">
      <h2 id="highlight-title">Transform your look with our expert nail and lash services.<br>
        Professional quality, stunning results, and exceptional care in every appointment.</h2>
      <div class="stats" aria-label="Key numbers">
        <div class="stat-box"><h3>1000+</h3><p>Happy Clients</p></div>
        <div class="stat-box"><h3>5+</h3><p>Years Experience</p></div>
      </div>
    </div>
  </section>

  <!-- Services -->
  <section id="services">
    <h2>Our Services</h2>
    <div class="services">
      <div class="service-box" tabindex="0">
        <div class="icon-circle" aria-hidden="true"><i class="fas fa-hand-sparkles"></i></div>
        <h3>Gel Extensions</h3>
        <p>Beautiful and durable gel nail extensions for long-lasting elegance.</p>
      </div>
      <div class="service-box" tabindex="0">
        <div class="icon-circle" aria-hidden="true"><i class="fas fa-gem"></i></div>
        <h3>Gel Polish</h3>
        <p>Glossy, chip-free gel polish in a variety of stunning shades.</p>
      </div>
      <div class="service-box" tabindex="0">
        <div class="icon-circle" aria-hidden="true"><i class="fas fa-eye"></i></div>
        <h3>Lash Extensions</h3>
        <p>Enhance your natural beauty with full, lightweight lash extensions.</p>
      </div>
    </div>
  </section>

  <!-- About -->
  <section id="about">
    <h2>About Us</h2>
    <p>At <strong>NADA NAILS</strong>, beauty meets care. We offer elegant nail art,
      lash extensions, and a relaxing space where every detail makes you feel your best.</p>
  </section>

  <!-- Contact -->
  <section id="contact">
    <h2>Contact Us</h2>
    <div class="contact-grid">
      <a class="contact-box" href="tel:+9647509332141" aria-label="Call Nada Nails">
        <i class="fas fa-phone" aria-hidden="true"></i>
        <h3>Call</h3>
        <p>0750 933 2141</p>
      </a>

      <a class="contact-box" href="https://wa.me/9647509332141?text=Hi!%20I%20want%20to%20book%20an%20appointment%20%F0%9F%92%95"
         target="_blank" rel="noopener" aria-label="Message on WhatsApp">
        <i class="fab fa-whatsapp" aria-hidden="true"></i>
        <h3>Message</h3>
        <p>Chat on WhatsApp</p>
      </a>

      <a class="contact-box" href="https://maps.app.goo.gl/cdfUuaAgbMQUnDeJ6"
         target="_blank" rel="noopener" aria-label="Open location in Google Maps">
        <i class="fas fa-map-marker-alt" aria-hidden="true"></i>
        <h3>Location</h3>
        <p>Iraq, Duhok, Near Zari Park</p>
      </a>

      <div class="contact-box" id="hoursBox" role="button" tabindex="0" aria-label="Check if open now">
        <div class="content-wrapper" id="hoursContent">
          <i class="fas fa-clock" aria-hidden="true"></i>
          <h3>Opening Hours</h3>
          <p id="hoursText">Sat â€“ Thu<br>10:00AM â€“ 8:00PM<br><strong>Friday Closed</strong></p>
        </div>
        <div class="status-msg" id="statusMsg" aria-live="polite">OPEN NOW</div>
      </div>
    </div>
  </section>

  <!-- Socials -->
  <div class="socials" aria-label="Social media">
    <h3>Follow us on social media</h3>
    <a href="https://wa.me/9647509332141" target="_blank" rel="noopener" aria-label="WhatsApp"><i class="fab fa-whatsapp" aria-hidden="true"></i></a>
    <a href="https://www.snapchat.com/@nadanailss" target="_blank" rel="noopener" aria-label="Snapchat"><i class="fab fa-snapchat-ghost" aria-hidden="true"></i></a>
    <a href="https://www.instagram.com/lady_nadanails/" target="_blank" rel="noopener" aria-label="Instagram"><i class="fab fa-instagram" aria-hidden="true"></i></a>
    <a href="https://www.tiktok.com/@lady_nadanails" target="_blank" rel="noopener" aria-label="TikTok"><i class="fab fa-tiktok" aria-hidden="true"></i></a>
    <a href="https://www.facebook.com/people/Nada-Nails/61570571712591/" target="_blank" rel="noopener" aria-label="Facebook"><i class="fab fa-facebook" aria-hidden="true"></i></a>
  </div>

  <!-- Footer -->
  <div class="footer-section">
    <div>
      <h4>NADA NAILS</h4>
      <p>Your trusted destination for nail and lash services.</p>
    </div>
    <div>
      <h4>Quick Links</h4>
      <ul>
        <li><a href="#services">Services</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </div>
    <div>
      <h4>Contact Info</h4>
      <p><i class="fas fa-phone" aria-hidden="true"></i> <a href="tel:+9647509332141">0750 933 2141</a></p>
      <p><i class="fas fa-envelope" aria-hidden="true"></i> <a href="mailto:nadanails2004@gmail.com">nadanails2004@gmail.com</a></p>
      <p><i class="fas fa-map-marker-alt" aria-hidden="true"></i> Iraq, Duhok, Masika 1<br/> Opposite Zari Park</p>
    </div>
  </div>
  <footer><p>&copy; 2024 NADA NAILS âœ¦ All Rights Reserved</p></footer>

  <noscript>
    <p style="text-align:center; padding: 10px; background:#ffe6f0; color:#d93670;">
      JavaScript is disabled. Tap on "Opening Hours" wonâ€™t show live status.
    </p>
  </noscript>

  <script>
    // Safe hours checker with fallback if Intl timezone isnâ€™t supported
    function isOpenInBaghdad(date = new Date()) {
      try {
        const parts = new Intl.DateTimeFormat("en-US", {
          timeZone: "Asia/Baghdad",
          weekday: "short",
          hour: "2-digit",
          hour12: false
        }).formatToParts(date);
        const day = parts.find(p => p.type === "weekday")?.value;
        const hour = parseInt(parts.find(p => p.type === "hour")?.value || "0", 10);
        return day !== "Fri" && hour >= 10 && hour < 20;
      } catch (e) {
        // Fallback: assume Baghdad = UTC+3 (may differ during DST)
        const utc = date.getTime() + date.getTimezoneOffset() * 60000;
        const baghdad = new Date(utc + 3 * 3600000);
        const day = baghdad.getUTCDay(); // Sun=0 ... Sat=6 (Fri=5)
        const hour = baghdad.getUTCHours();
        return day !== 5 && hour >= 10 && hour < 20;
      }
    }

    (function initHours() {
      const hoursBox = document.getElementById("hoursBox");
      const hoursContent = document.getElementById("hoursContent");
      const statusMsg = document.getElementById("statusMsg");
      if (!hoursBox || !hoursContent || !statusMsg) return;

      function showStatus() {
        const open = isOpenInBaghdad();
        statusMsg.textContent = open ? "OPEN NOW" : "CLOSED";
        statusMsg.classList.toggle("status-open", open);
        statusMsg.classList.toggle("status-closed", !open);
        hoursContent.classList.add("fade-out");
        setTimeout(() => { statusMsg.classList.add("show"); }, 200);
        setTimeout(() => { statusMsg.classList.remove("show"); hoursContent.classList.remove("fade-out"); }, 1200);
      }

      hoursBox.addEventListener("click", showStatus);
      hoursBox.addEventListener("keydown", (e) => {
        if (e.key === "Enter" || e.key === " ") { e.preventDefault(); showStatus(); }
      });
    })();
  </script>
</body>
</html>
