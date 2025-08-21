<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Murali.clicks | Photography</title>
  <style>
    /* Reset */
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: Arial, sans-serif; line-height: 1.6; background: #111; color: #eee; }

    header {
      background: url('https://source.unsplash.com/1600x900/?camera,photography') no-repeat center center/cover;
      height: 100vh;
      display: flex; flex-direction: column; justify-content: center; align-items: center;
      text-align: center; color: white;
    }
    header h1 { font-size: 3rem; margin-bottom: 10px; }
    header p { font-size: 1.2rem; }

    nav { position: fixed; top: 0; left: 0; width: 100%; background: rgba(0,0,0,0.7); padding: 15px; text-align: center; z-index: 1000; }
    nav a { color: #fff; margin: 0 15px; text-decoration: none; font-weight: bold; transition: color 0.3s; }
    nav a:hover { color: #f39c12; }

    section { padding: 60px 20px; max-width: 1100px; margin: auto; }
    h2 { text-align: center; margin-bottom: 30px; font-size: 2rem; }

    .gallery { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 15px; }
    .gallery img { width: 100%; border-radius: 8px; transition: transform 0.3s; }
    .gallery img:hover { transform: scale(1.05); }

    .services { display: flex; flex-wrap: wrap; gap: 20px; justify-content: center; }
    .service { background: #222; padding: 20px; border-radius: 8px; flex: 1 1 300px; text-align: center; }

    form { display: flex; flex-direction: column; max-width: 500px; margin: auto; }
    form input, form textarea { margin: 10px 0; padding: 10px; border: none; border-radius: 5px; }
    form button { background: #f39c12; border: none; padding: 12px; border-radius: 5px; cursor: pointer; font-weight: bold; }
    form button:hover { background: #e67e22; }

    footer { background: #000; padding: 20px; text-align: center; margin-top: 40px; }
  </style>
</head>
<body>
  <nav>
    <a href="#home">Home</a>
    <a href="#portfolio">Portfolio</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
  </nav>

  <header id="home">
    <h1>Murali.clicks</h1>
    <p>Capturing Moments Beautifully</p>
  </header>

  <section id="portfolio">
    <h2>Portfolio</h2>
    <div class="gallery">
      <img src="https://source.unsplash.com/600x400/?portrait" alt="Portrait">
      <img src="https://source.unsplash.com/600x400/?wedding" alt="Wedding">
      <img src="https://source.unsplash.com/600x400/?landscape" alt="Landscape">
      <img src="https://source.unsplash.com/600x400/?event" alt="Event">
      <img src="https://source.unsplash.com/600x400/?fashion" alt="Fashion">
    </div>
  </section>

  <section id="about">
    <h2>About Me</h2>
    <p style="text-align:center; max-width:800px; margin:auto;">
      Hi, I'm Murali — a passionate photographer dedicated to capturing life’s most beautiful moments. 
      From intimate portraits to grand celebrations, my goal is to turn fleeting experiences into timeless memories.
    </p>
  </section>

  <section id="services">
    <h2>Services & Pricing</h2>
    <div class="services">
      <div class="service">
        <h3>Portraits</h3>
        <p>Professional portraits with natural lighting and creative compositions.</p>
        <p><strong>$150 / session</strong></p>
      </div>
      <div class="service">
        <h3>Events</h3>
        <p>Coverage for weddings, parties, and corporate events.</p>
        <p><strong>$500 / event</strong></p>
      </div>
      <div class="service">
        <h3>Custom Shoots</h3>
        <p>Tailored photography sessions to match your vision.</p>
        <p><strong>Starting at $200</strong></p>
      </div>
    </div>
  </section>

  <section id="contact">
    <h2>Contact Me</h2>
    <form>
      <input type="text" placeholder="Your Name" required>
      <input type="email" placeholder="Your Email" required>
      <textarea rows="5" placeholder="Your Message"></textarea>
      <button type="submit">Send Message</button>
    </form>
  </section>

  <footer>
    <p>© 2025 Murali.clicks | All Rights Reserved</p>
    <p>Follow me on <a href="#" style="color:#f39c12;">Instagram</a></p>
  </footer>
</body>
</html># Murali
