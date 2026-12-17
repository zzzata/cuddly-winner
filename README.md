<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tanya</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: #ffffff;
      color: #1a1a1a;
    }

    /* Full-Screen Opening: Only Background Photo + Your Name in the Middle */
    .hero {
      height: 100vh;
      width: 100%;
      background: linear-gradient(rgba(0, 0, 0, 0.25), rgba(0, 0, 0, 0.25)),
                  url('https://github.com') center/cover no-repeat;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
    }
    .hero h1 {
      color: #ffffff;
      font-size: clamp(2.5rem, 6vw, 4.5rem);
      font-weight: 300;
      letter-spacing: 6px;
      text-transform: uppercase;
    }

    /* Scroll Down Gallery */
    .gallery {
      max-width: 1100px;
      margin: 80px auto;
      padding: 0 20px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
    }
    .gallery img {
      width: 100%;
      height: 380px;
      object-fit: cover;
      display: block;
    }

    /* Minimal Contact Footer */
    footer {
      text-align: center;
      padding: 60px 20px;
      font-size: 0.9rem;
      color: #666666;
    }
    footer a {
      color: #1a1a1a;
      text-decoration: none;
      margin: 0 12px;
      border-bottom: 1px solid #1a1a1a;
      padding-bottom: 2px;
    }
  </style>
</head>
<body>

  <!-- Opening Screen -->
  <header class="hero">
    <h1>Tanya</h1>
  </header>

  <!-- Scroll Down Gallery -->
  <main class="gallery">
    <!-- Replace these 6 links with your own GitHub image URLs -->
    <img src="https://unsplash.com" alt="Photo 1" />
    <img src="https://unsplash.com" alt="Photo 2" />
    <img src="https://unsplash.com" alt="Photo 3" />
    <img src="https://unsplash.com" alt="Photo 4" />
    <img src="https://unsplash.com" alt="Photo 5" />
    <img src="https://unsplash.com" alt="Photo 6" />
  </main>

  <!-- Contact Links -->
  <footer>
    <a href="mailto:your@email.com">Email</a>
    <a href="https://instagram.com" target="_blank">Instagram</a>
  </footer>

</body>
</html>

