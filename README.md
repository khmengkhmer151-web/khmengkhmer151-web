<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Seak Virak Portfolio</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family:Arial, sans-serif;
    }

    body{
      background:#0f172a;
      color:white;
      line-height:1.6;
    }

    header{
      height:100vh;
      display:flex;
      justify-content:center;
      align-items:center;
      text-align:center;
      background:linear-gradient(135deg,#0f172a,#1e293b);
    }

    .hero h1{
      font-size:70px;
      color:#38bdf8;
      text-shadow:0 0 20px #38bdf8;
    }

    .hero p{
      margin-top:15px;
      font-size:22px;
      color:#cbd5e1;
    }

    .btn{
      display:inline-block;
      margin-top:25px;
      padding:12px 30px;
      background:#38bdf8;
      color:black;
      text-decoration:none;
      border-radius:10px;
      font-weight:bold;
      transition:0.3s;
    }

    .btn:hover{
      background:white;
      transform:scale(1.05);
    }

    section{
      padding:80px 10%;
    }

    h2{
      text-align:center;
      margin-bottom:40px;
      font-size:40px;
      color:#38bdf8;
    }

    .about{
      text-align:center;
      max-width:800px;
      margin:auto;
      font-size:20px;
      color:#e2e8f0;
    }

    .skills{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
      gap:20px;
    }

    .skill-box{
      background:#1e293b;
      padding:30px;
      border-radius:15px;
      text-align:center;
      transition:0.3s;
      box-shadow:0 0 10px rgba(56,189,248,0.2);
    }

    .skill-box:hover{
      transform:translateY(-10px);
      box-shadow:0 0 20px #38bdf8;
    }

    .projects{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:25px;
    }

    .project-card{
      background:#1e293b;
      padding:25px;
      border-radius:15px;
      transition:0.3s;
    }

    .project-card:hover{
      transform:scale(1.03);
      box-shadow:0 0 20px #38bdf8;
    }

    footer{
      text-align:center;
      padding:30px;
      background:#020617;
      color:#94a3b8;
    }
  </style>
</head>

<body>

  <!-- HERO SECTION -->
  <header>
    <div class="hero">
      <h1>Seak Virak</h1>
      <p>Frontend Developer • UI Designer • Future Programmer 🚀</p>

      <a href="#about" class="btn">Explore More</a>
    </div>
  </header>

  <!-- ABOUT -->
  <section id="about">
    <h2>About Me</h2>

    <div class="about">
      <p>
        Hello! My name is Seak Virak.
        I am learning programming and web development.
        I enjoy creating beautiful UI designs using HTML, CSS, JavaScript,
        React, and modern technologies.
      </p>
    </div>
  </section>

  <!-- SKILLS -->
  <section>
    <h2>My Skills</h2>

    <div class="skills">

      <div class="skill-box">
        <h3>HTML</h3>
        <p>Create website structure</p>
      </div>

      <div class="skill-box">
        <h3>CSS</h3>
        <p>Design beautiful UI</p>
      </div>

      <div class="skill-box">
        <h3>JavaScript</h3>
        <p>Interactive website features</p>
      </div>

      <div class="skill-box">
        <h3>Python</h3>
        <p>Learning programming logic</p>
      </div>

    </div>
  </section>

  <!-- PROJECTS -->
  <section>
    <h2>Projects</h2>

    <div class="projects">

      <div class="project-card">
        <h3>Portfolio Website</h3>
        <p>Modern responsive personal portfolio UI.</p>
      </div>

      <div class="project-card">
        <h3>Login Form</h3>
        <p>Dark neon login interface using HTML & CSS.</p>
      </div>

      <div class="project-card">
        <h3>Dashboard UI</h3>
        <p>Simple admin dashboard design concept.</p>
      </div>

    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <p>© 2026 Seak Virak | All Rights Reserved</p>
  </footer>

</body>
</html>
