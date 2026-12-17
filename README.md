<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Your Name — Photographer</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: #ffffff;
      color: #1a1a1a;
      line-height: 1.6;
    }

    /* Full-Screen Hero Section */
    .hero {
      position: relative;
      height: 100vh;
      width: 100%;
      /* Replace URL below with your best hero photo filename, e.g. url('hero.jpg') */
      background: linear-gradient(rgba(0, 0, 0, 0.32), rgba(0, 0, 0, 0.45)),
                  url('https://unsplash.com') center/cover no-repeat;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      color: #ffffff;
      padding: 30px 40px;
    }

    /* Top Navigation */
    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      max-width: 1200px;
      width: 100%;
      margin: 0 auto;
    }
    .logo {
      font-size: 1.2rem;
      letter-spacing: 3px;
      text-transform: uppercase;
      font-weight: 500;
      color: #ffffff;
      text-decoration: none;
    }
    .nav-links a {
      color: #ffffff;
      text-decoration: none;
      margin-left: 28px;
      font-size: 0.9rem;
      letter-spacing: 1px;
      text-transform: uppercase;
      opacity: 0.9;
    }
    .nav-links a:hover { opacity: 1; text-decoration: underline; }

    /* Center Hero Text & Button */
    .hero-content {
      text-align: center;
      max-width: 700px;
      margin: 0 auto;
    }
    .hero-content h1 {
      font-size: clamp(2.2rem, 5vw, 3.8rem);
      font-weight: 300;
      letter-spacing: 2px;
      margin-bottom: 14px;
    }
    .hero-content p {
      font-size: 1.1rem;
      font-weight: 300;
      opacity: 0.92;
      margin-bottom: 32px;
    }
    .btn {
      display: inline-block;
      padding: 14px 32px;
      border: 1px solid #ffffff;
      color: #ffffff;
      text-decoration: none;
      font-size: 0.85rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      transition: all 0.25s ease;
    }
    .btn:hover {
      background-color: #ffffff;
      color: #111111;
    }

    .scroll-hint {
      text-align: center;
      font-size: 0.75rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      opacity: 0.75;
    }

    /* Curated Preview Section Below Hero */
    .preview-section {
      max-width: 1100px;
      margin: 90px auto;
      padding: 0 24px;
      text-align: center;
    }
    .preview-section h2 {
      font-weight: 400;
      letter-spacing: 2px;
      text-transform: uppercase;
      font-size: 1.3rem;
      margin-bottom: 40px;
    }
    .preview-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
      margin-bottom: 45px;
    }
    .preview-grid img {
      width: 100%;
      height: 360px;
      object-fit: cover;
      display: block;
    }
    .btn-dark {
      display: inline-block;
      padding: 14px 32px;
      border: 1px solid #1a1a1a;
      color: #1a1a1a;
      text-decoration: none;
      font-size: 0.85rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      transition: all 0.25s ease;
    }
    .btn-dark:hover {
      background-color: #1a1a1a;
      color: #ffffff;
    }

    footer {
      text-align: center;
      padding: 40px 20px;
      border-top: 1px solid #eeeeee;
      color: #777777;
      font-size: 0.85rem;
    }
  </style>
</head>
<body>

  <header class="hero">
    <nav>
      <a href="index.html" class="logo">Your Name</a>
      <div class="nav-links">
        <a href="index.html">Home</a>
        <a href="gallery.html">Gallery</a>
        <a href="contact.html">Contact</a>
      </div>
    </nav>

    <div class="hero-content">
      <h1>Capturing Quiet Moments</h1>
      <p>Natural light portrait &amp; lifestyle photographer based in Stockholm</p>
      <a href="gallery.html" class="btn">Explore Gallery</a>
    </div>

    <div class="scroll-hint">Scroll ↓</div>
  </header>

  <section class="preview-section">
    <h2>Selected Works</h2>
    <div class="preview-grid">
      <!-- Swap these 3 URLs with your own photo filenames -->
      <img src="https://unsplash.com" alt="Selected photo 1" />
      <img src="https://unsplash.com" alt="Selected photo 2" />
      <img src="https://unsplash.com" alt="Selected photo 3" />
    </div>
    <a href="gallery.html" class="btn-dark">View Full Gallery</a>
  </section>

  <footer>
    <p>&copy; 2026 Your Name Photography</p>
  </footer>

</body>
</html>

