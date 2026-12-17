<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Your Name — Photography</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: #111111;
      color: #f5f5f5;
      line-height: 1.6;
      padding: 40px 20px;
    }
    .container { max-width: 1000px; margin: 0 auto; }
    header { text-align: center; margin-bottom: 50px; }
    header h1 { font-size: 2.2rem; letter-spacing: 2px; font-weight: 400; text-transform: uppercase; }
    header p { color: #a0a0a0; margin-top: 8px; font-size: 1rem; }
    nav { margin-top: 20px; }
    nav a {
      color: #f5f5f5;
      text-decoration: none;
      margin: 0 12px;
      font-size: 0.9rem;
      border-bottom: 1px solid transparent;
      padding-bottom: 3px;
    }
    nav a:hover { border-bottom-color: #f5f5f5; }
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 18px;
    }
    .gallery img {
      width: 100%;
      height: 320px;
      object-fit: cover;
      border-radius: 4px;
      display: block;
      transition: transform 0.25s ease;
    }
    .gallery img:hover { transform: scale(1.02); }
    footer {
      text-align: center;
      margin-top: 60px;
      padding-top: 30px;
      border-top: 1px solid #262626;
      color: #888;
      font-size: 0.9rem;
    }
    footer a { color: #f5f5f5; text-decoration: none; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Your Name</h1>
      <p>Photographer based in Stockholm</p>
      <nav>
        <a href="#work">Work</a>
        <a href="mailto:you@example.com">Contact</a>
        <a href="https://instagram.com" target="_blank">Instagram</a>
      </nav>
    </header>

    <main id="work" class="gallery">
      <!-- Replace src="..." with your uploaded photo filenames (e.g., src="photo1.jpg") -->
      <img src="https://unsplash.com" alt="Landscape photo 1" />
      <img src="https://unsplash.com" alt="Architecture photo 2" />
      <img src="https://unsplash.com" alt="Nature photo 3" />
      <img src="https://unsplash.com" alt="Travel photo 4" />
      <img src="https://unsplash.com" alt="Mist photo 5" />
      <img src="https://unsplash.com" alt="Forest photo 6" />
    </main>

    <footer>
      <p>Available for bookings &amp; prints — <a href="mailto:you@example.com">you@example.com</a></p>
    </footer>
  </div>
</body>
</html>
