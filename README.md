<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Portfolio</title>

  <!-- CSS -->
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      line-height: 1.6;
      background: #f5f5f5;
      color: #333;
    }

    header {
      background: #222;
      color: #fff;
      padding: 20px;
      text-align: center;
    }

    header h1 {
      font-size: 2rem;
    }

    header p {
      font-size: 1rem;
      margin-top: 5px;
    }

    nav {
      background: #444;
      padding: 10px;
      text-align: center;
    }

    nav a {
      color: #fff;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }

    nav a:hover {
      text-decoration: underline;
    }

    section {
      padding: 40px 20px;
      max-width: 900px;
      margin: auto;
    }

    h2 {
      margin-bottom: 20px;
      color: #222;
    }

    .about, .skills, .projects, .contact {
      background: #fff;
      margin-bottom: 20px;
      padding: 20px;
      border-radius: 8px;
    }

    .skills ul {
      list-style: none;
      display: flex;
      flex-wrap: wrap;
    }

    .skills li {
      background: #eee;
      padding: 8px 15px;
      margin: 5px;
      border-radius: 20px;
    }

    .projects .project {
      margin-bottom: 15px;
    }

    .projects h3 {
      margin-bottom: 5px;
    }

    button {
      padding: 10px 20px;
      border: none;
      background: #222;
      color: #fff;
      cursor: pointer;
      border-radius: 5px;
    }

    button:hover {
      background: #555;
    }

    footer {
      text-align: center;
      padding: 15px;
      background: #222;
      color: #fff;
    }

    /* Responsive */
    @media (max-width: 600px) {
      header h1 {
        font-size: 1.5rem;
      }

      nav a {
        display: block;
        margin: 8px 0;
      }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>Your Name</h1>
    <p>Frontend Developer</p>
  </header>

  <!-- Navigation -->
  <nav>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </nav>

  <!-- About Section -->
  <section id="about" class="about">
    <h2>About Me</h2>
    <p>
      I am a passionate web developer who loves building clean and responsive websites using modern web technologies.
    </p>
  </section>

  <!-- Skills Section -->
  <section id="skills" class="skills">
    <h2>Skills</h2>
    <ul>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
      <li>React</li>
      <li>Git</li>
    </ul>
  </section>

  <!-- Projects Section -->
  <section id="projects" class="projects">
    <h2>Projects</h2>

    <div class="project">
      <h3>Portfolio Website</h3>
      <p>A simple personal portfolio website.</p>
    </div>

    <div class="project">
      <h3>To-Do App</h3>
      <p>A JavaScript-based to-do list application.</p>
    </div>

    <button onclick="showMessage()">Click Me</button>
  </section>

  <!-- Contact Section -->
  <section id="contact" class="contact">
    <h2>Contact</h2>
    <p>Email: yourname@email.com</p>
    <p>Phone: +91 XXXXXXXXXX</p>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2025 Your Name</p>
  </footer>

  <!-- JavaScript -->
  <script>
    function showMessage() {
      alert("Thanks for checking out my portfolio!");
    }
  </script>

</body>
</html>
