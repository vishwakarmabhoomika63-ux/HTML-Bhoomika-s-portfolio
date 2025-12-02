# HTML-Bhoomika-s-portfolio
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Bhoomika's Portfolio</title>
  <meta name="description" content="Portfolio website showcasing skills, projects, and resume." />

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">

  <style>
    
    :root{
      --bg:#0f1724; --card:#0b1220; --muted:#94a3b8; --accent:#7c3aed; --glass: rgba(255,255,255,0.03);
      --max-w:1100px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,'Helvetica Neue',Arial;
      background: linear-gradient(180deg,#071028 0%, #071428 60%); color:#e6eef8; -webkit-font-smoothing:antialiased;
      padding:32px; display:flex; align-items:flex-start; justify-content:center;
    }

    .container{width:100%; max-width:var(--max-w);}

    header{display:flex; align-items:center; justify-content:space-between; gap:20px; margin-bottom:28px}
    .brand{display:flex; align-items:center; gap:14px}
    .logo{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#06b6d4);display:flex;align-items:center;justify-content:center;font-weight:700}
    h1{margin:0;font-size:20px}
    nav a{color:var(--muted);text-decoration:none;margin-left:16px}
    nav a.cta{background:var(--accent);padding:8px 12px;border-radius:8px;color:white}

    .hero{display:grid;grid-template-columns:1fr 360px;gap:28px;margin-bottom:28px}
    .card{background:var(--card);border-radius:14px;padding:20px;box-shadow:0 6px 20px rgba(2,6,23,0.6);backdrop-filter: blur(6px)}

    .intro h2{margin:0 0 8px 0;font-size:28px}
    .intro p{margin:0;color:var(--muted)}
    .skills{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
    .skill{background:var(--glass);padding:8px 10px;border-radius:999px;font-size:13px;color:var(--muted)}

    .contact-box{display:flex;flex-direction:column;gap:10px}
    .resume-btn, .contact-btn{display:inline-block;padding:10px 12px;border-radius:10px;text-decoration:none;text-align:center}
    .resume-btn{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}
    .contact-btn{background:var(--accent);color:white}

    .projects-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:18px;margin-top:18px}
    .project-card{padding:14px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);cursor:pointer}
    .project-card h3{margin:0 0 6px 0}
    .project-card p{margin:0;color:var(--muted);font-size:14px}

    footer{margin-top:28px;text-align:center;color:var(--muted);font-size:14px}

    /* modal */
    .modal{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;visibility:hidden;opacity:0;transition:all .18s}
    .modal.open{visibility:visible;opacity:1;background:rgba(3,7,18,0.6)}
    .modal-card{width:min(860px,94%);background:linear-gradient(180deg,#061123, #081428);padding:20px;border-radius:12px}

    /* responsive */
    @media (max-width:880px){
      .hero{grid-template-columns:1fr;}
      .projects-grid{grid-template-columns:1fr}
      .brand h1{font-size:18px}
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">Y</div>
        <div>
          <h1>Bhoomika Vishwakarma</h1>
          <div style="color:var(--muted);font-size:13px">Frontend Developer • Problem Solver • Open to Work</div>
        </div>
      </div>
      <nav>
        <a href="#projects">Projects</a>
        <a href="#skills">Skills</a>
        <a href="#contact" class="cta">Contact</a>
      </nav>
    </header>

    <section class="hero">
      <div class="card intro">
        <h2>Hi — I'm Bhoomika Vishwakarma</h2>
        <p>I build accessible, responsive web experiences. I love turning ideas into clean interfaces and performant code.
        </p>

        <div class="skills" id="skills">
          <span class="skill">HTML</span>
          <span class="skill">CSS</span>
          <span class="skill">JavaScript</span>
          <span class="skill">React</span>
          <span class="skill">ServiceNow</span>
          <span class="skill">Node.js</span>
          <span class="skill">Python</span>
        </div>

        <h3 style="margin-top:18px">Featured Projects</h3>
        <div class="projects-grid" id="projects">
          <div class="project-card" data-title="Project One" data-desc="A responsive todo app with offline support and local persistence." data-stack="HTML • CSS • JS">
            <h3>Todo App</h3>
            <p>Offline-first todo app with local storage and smooth UX.</p>
          </div>

          <div class="project-card" data-title="Project Two" data-desc="ServiceNow catalog item with complex visibility logic and dynamic approvals." data-stack="ServiceNow">
            <h3>USB Access Catalog</h3>
            <p>Complex ServiceNow Catalog item for controlled USB access approvals.</p>
          </div>

          <div class="project-card" data-title="Project Three" data-desc="Image captioning + text-to-speech demo using transformers and gTTS
