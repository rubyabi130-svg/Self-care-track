# Self-care-track
Self care
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Emobuild X™ - Mental Health Ecosystem</title>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Roboto', sans-serif;
    }
    body {
      line-height: 1.6;
      background-color: #f5f7fa;
      color: #333;
    }
    header {
      background: #4b6cb7;  /* gradient blue */
      color: white;
      padding: 60px 20px;
      text-align: center;
    }
    header h1 {
      font-size: 3em;
      margin-bottom: 20px;
    }
    header p {
      font-size: 1.2em;
    }
    nav {
      background: #3a539b;
      padding: 15px 20px;
      display: flex;
      justify-content: center;
      gap: 30px;
    }
    nav a {
      color: white;
      text-decoration: none;
      font-weight: bold;
    }
    nav a:hover {
      text-decoration: underline;
    }
    section {
      padding: 60px 20px;
      max-width: 1000px;
      margin: 0 auto;
    }
    .section-title {
      text-align: center;
      margin-bottom: 40px;
      font-size: 2em;
      color: #4b6cb7;
    }
    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 30px;
    }
    .feature-card {
      background: white;
      padding: 20px;
      border-radius: 15px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      transition: transform 0.3s;
    }
    .feature-card:hover {
      transform: translateY(-10px);
    }
    .feature-card h3 {
      margin-bottom: 15px;
      color: #3a539b;
    }
    .feature-card p {
      font-size: 0.95em;
      color: #555;
    }
    .how-it-works {
      display: flex;
      flex-wrap: wrap;
      gap: 30px;
      justify-content: center;
    }
    .step {
      flex: 1 1 250px;
      background: white;
      padding: 20px;
      border-radius: 15px;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    .step h4 {
      margin-bottom: 10px;
      color: #3a539b;
    }
    .cta {
      text-align: center;
      background: #4b6cb7;
      color: white;
      padding: 60px 20px;
      border-radius: 15px;
      margin: 40px 0;
    }
    .cta button {
      background: #f5f7fa;
      color: #4b6cb7;
      font-size: 1.2em;
      font-weight: bold;
      padding: 15px 30px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      transition: 0.3s;
    }
    .cta button:hover {
      background: #ddd;
    }
    footer {
      background: #3a539b;
      color: white;
      text-align: center;
      padding: 30px 20px;
      font-size: 0.9em;
    }
  </style>
</head>
<body>

  <!-- NAVIGATION -->
  <nav>
    <a href="#home">Home</a>
    <a href="#features">Features</a>
    <a href="#how">How It Works</a>
    <a href="#cta">Demo</a>
  </nav>

  <!-- HERO SECTION -->
  <header id="home">
    <h1>Emobuild X™</h1>
    <p>Your personal mental health ecosystem for teens — wearable, earpiece, app, and safe Support Circles</p>
  </header>

  <!-- FEATURES SECTION -->
  <section id="features">
    <h2 class="section-title">Features</h2>
    <div class="features">
      <div class="feature-card">
        <h3>Smart Wearable</h3>
        <p>Tracks heart rate, stress, breathing patterns, and movement. Automatically triggers calming modes when needed.</p>
      </div>
      <div class="feature-card">
        <h3>Micro Earpiece</h3>
        <p>Private, directional audio plays calming sounds, music snippets, or focus rhythms only you can hear.</p>
      </div>
      <div class="feature-card">
        <h3>Virtual Buddy</h3>
        <p>Provides guidance, celebrates progress, suggests breathing exercises, and supports emotional growth safely.</p>
      </div>
      <div class="feature-card">
        <h3>Support Circles</h3>
        <p>Safe, anonymous peer encouragement using preset messages. Unlocks after 2 months of progress for security.</p>
      </div>
      <div class="feature-card">
        <h3>Smart SchoolSync</h3>
        <p>Integrates your timetable and tests. Sends quick revision reminders and blocks notifications during class or tests.</p>
      </div>
      <div class="feature-card">
        <h3>Test Mode & Auto Safe</h3>
        <p>Automatically disables audio, notifications, and distractions during exams to prevent cheating.</p>
      </div>
    </div>
  </section>

  <!-- HOW IT WORKS SECTION -->
  <section id="how">
    <h2 class="section-title">How It Works</h2>
    <div class="how-it-works">
      <div class="step">
        <h4>1. Wearable Tracks You</h4>
        <p>Monitors stress, heartbeat, and motion. Sends signals to your earpiece or app when calming is needed.</p>
      </div>
      <div class="step">
        <h4>2. Earpiece Responds</h4>
        <p>Plays calming audio privately and guides you through breathing or focus exercises.</p>
      </div>
      <div class="step">
        <h4>3. App & Virtual Buddy</h4>
        <p>Logs your mood, gives encouragement, tracks trends, and suggests daily exercises for mental health growth.</p>
      </div>
      <div class="step">
        <h4>4. Support Circles</h4>
        <p>Safe, anonymous peer encouragement using preset message cards. Promotes community and emotional connection.</p>
      </div>
      <div class="step">
        <h4>5. Smart SchoolSync</h4>
        <p>Reminds you of classes and tests, provides quick revision tips, and blocks notifications during school hours or exams.</p>
      </div>
    </div>
  </section>

  <!-- CALL TO ACTION -->
  <section id="cta" class="cta">
    <h2>Experience Emobuild X™</h2>
    <p>See a live demo of our mental health ecosystem for teens. Safe, smart, and school-friendly.</p>
    <button onclick="alert('Demo coming soon!')">View Demo</button>
  </section>

  <!-- FOOTER -->
  <footer>
    &copy; 2026 Emobuild X™. All Rights Reserved.
  </footer>

  <script>
    // Smooth scroll for nav links
    const links = document.querySelectorAll('nav a');
    links.forEach(link => {
      link.addEventListener('click', function(e) {
        e.preventDefault();
        document.querySelector(this.getAttribute('href')).scrollIntoView({ behavior: 'smooth' });
      });
    });
  </script>
</body>
</html>
