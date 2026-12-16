<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="The personal portfolio of Jariel Palen, a student learning web development.">
  <title>Jariel Palen | Personal Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <nav class="nav container" aria-label="Main navigation">
      <a class="logo" href="#home">JP<span>.</span></a>
      <button class="menu-toggle" aria-label="Toggle navigation" aria-expanded="false">☰</button>
      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a class="nav-contact" href="#contact">Contact me <span>↗</span></a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section class="hero section container" id="home">
      <div class="hero-copy">
        <p class="eyebrow"><span class="status-dot"></span> STUDENT • ASPIRING WEB DEVELOPER</p>
        <h1>Hi, I'm <span>Jariel Palen.</span><br>Building my skills<br>one line at a time.</h1>
        <p class="hero-text">I'm a student exploring the world of web development. I enjoy learning how ideas become useful, creative websites and digital projects.</p>
        <div class="hero-actions">
          <a class="button button-primary" href="#projects">Explore my work <span>↘</span></a>
          <a class="text-link" href="#about">More about me <span>→</span></a>
        </div>
      </div>
      <div class="hero-art" aria-label="Decorative code illustration">
        <div class="orbit orbit-one"></div>
        <div class="orbit orbit-two"></div>
        <div class="code-card">
          <div class="window-dots"><i></i><i></i><i></i><span>hello-world.html</span></div>
          <div class="code-lines">
            <p><b>01</b> <span class="pink">&lt;main&gt;</span></p>
            <p><b>02</b> &nbsp;&nbsp;<span class="blue">&lt;h1&gt;</span>Hello, world!<span class="blue">&lt;/h1&gt;</span></p>
            <p><b>03</b> &nbsp;&nbsp;<span class="purple">&lt;p&gt;</span>Keep learning.<span class="purple">&lt;/p&gt;</span></p>
            <p><b>04</b> <span class="pink">&lt;/main&gt;</span></p>
          </div>
          <div class="code-footer"><span class="status-dot"></span> Always learning <span>HTML / CSS</span></div>
        </div>
        <div class="floating-tag tag-top">{" "}&lt; / &gt;</div>
        <div class="floating-tag tag-bottom">CREATIVE THINKING ✦</div>
      </div>
      <a class="scroll-cue" href="#about">SCROLL TO EXPLORE <span>↓</span></a>
    </section>

    <section class="section container" id="about">
      <div class="section-heading">
        <p class="eyebrow">01 / GET TO KNOW ME</p>
        <h2>A little <span>about me.</span></h2>
      </div>
      <div class="about-grid">
        <div class="about-mark">JP<span>.</span></div>
        <div class="about-copy">
          <p class="lead">I'm Jariel Palen, a student with a growing interest in technology and creative problem-solving.</p>
          <p>I'm currently learning the fundamentals of web development, especially HTML and CSS. I like discovering how websites are structured, experimenting with layouts, and improving my work through practice. My goal is to keep building my knowledge and create websites that are clear, useful, and enjoyable to use.</p>
          <div class="about-facts">
            <div><strong>01</strong><span>Curious learner</span></div>
            <div><strong>02</strong><span>Creative mindset</span></div>
            <div><strong>03</strong><span>Always improving</span></div>
          </div>
        </div>
      </div>
    </section>

    <section class="section container" id="skills">
      <div class="section-heading">
        <p class="eyebrow">02 / WHAT I'M LEARNING</p>
        <h2>My <span>skills.</span></h2>
        <p class="section-intro">Tools and topics I'm learning and practicing as I grow as a developer.</p>
      </div>
      <div class="skills-grid">
        <article class="skill-card"><span class="skill-number">01</span><div class="skill-icon html-icon">5</div><h3>HTML5</h3><p>Building the structure and content of web pages.</p><span class="skill-level">LEARNING</span></article>
        <article class="skill-card"><span class="skill-number">02</span><div class="skill-icon css-icon">✳</div><h3>CSS3</h3><p>Styling pages with color, spacing, and layouts.</p><span class="skill-level">LEARNING</span></article>
        <article class="skill-card"><span class="skill-number">03</span><div class="skill-icon responsive-icon">▣</div><h3>Responsive Design</h3><p>Making websites adapt to phones and computers.</p><span class="skill-level">PRACTICING</span></article>
        <article class="skill-card"><span class="skill-number">04</span><div class="skill-icon git-icon">⌘</div><h3>Git & GitHub</h3><p>Learning how to save, manage, and publish projects.</p><span class="skill-level">EXPLORING</span></article>
      </div>
    </section>

    <section class="section container" id="projects">
      <div class="section-heading projects-heading">
        <div><p class="eyebrow">03 / SELECTED WORK</p><h2>Practice makes <span>progress.</span></h2></div>
        <p class="section-intro">A few sample projects and practice activities. Replace these with your actual class work as you complete it.</p>
      </div>
      <div class="projects-grid">
        <article class="project-card">
          <div class="project-preview preview-one"><div class="mini-browser"><div class="mini-top"><i></i><i></i><i></i></div><div class="mini-content"><div class="mini-title"></div><div class="mini-line"></div><div class="mini-line short"></div><div class="mini-button"></div></div></div><span class="preview-label">01 / WEB DESIGN</span></div>
          <div class="project-info"><div class="project-meta"><span>HTML • CSS</span><span>01</span></div><h3>Personal Profile Page</h3><p>A simple webpage introducing a student, including a short bio, interests, and basic page styling.</p><span class="project-note">My contribution: Practiced page structure and visual styling.</span></div>
        </article>
        <article class="project-card">
          <div class="project-preview preview-two"><div class="calculator"><div class="calc-screen">123 + 45</div><div class="calc-keys"><i></i><i></i><i></i><i class="accent"></i><i></i><i></i><i></i><i class="accent"></i><i></i><i></i><i></i><i class="accent"></i></div></div><span class="preview-label">02 / PROGRAMMING</span></div>
          <div class="project-info"><div class="project-meta"><span>HTML • CSS • LOGIC</span><span>02</span></div><h3>Calculator Concept</h3><p>A calculator interface concept created to practice arranging buttons, spacing, and a clean user interface.</p><span class="project-note">My contribution: Planned the layout and practiced interface design.</span></div>
        </article>
        <article class="project-card">
          <div class="project-preview preview-three"><div class="form-preview"><span>STUDENT FORM</span><i></i><i></i><i></i><b>SUBMIT</b></div><span class="preview-label">03 / FORM DESIGN</span></div>
          <div class="project-info"><div class="project-meta"><span>HTML • CSS</span><span>03</span></div><h3>Student Registration Form</h3><p>A sample form layout with fields for basic student information, designed for easy reading and use.</p><span class="project-note">My contribution: Practiced form elements and page organization.</span></div>
        </article>
      </div>
      <p class="project-disclaimer">Note: These are sample project descriptions and illustrations. Update them to match projects you have actually completed before submitting your portfolio.</p>
    </section>

    <section class="contact-section" id="contact">
      <div class="container contact-inner">
        <p class="eyebrow">04 / LET'S CONNECT</p>
        <h2>Have a project<br>in <span>mind?</span></h2>
        <p>I'd be happy to connect, learn, and share ideas. Send me an email.</p>
        <!-- Replace the example address below with an email address you are comfortable sharing publicly. -->
        <a class="button button-primary" href="mailto:your.email@example.com">Jarielpalen.email@example.com <span>↗</span></a>
        <p class="contact-hint">Remember to replace the example email address with your own before publishing.</p>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer-inner"><a class="logo" href="#home">JP<span>.</span></a><p>Designed & built by Jariel Palen</p><a href="#home" class="back-top">BACK TO TOP ↑</a><p class="copyright">© <span id="year">2026</span> Jariel Palen. All rights reserved.</p></div>
  </footer>
  <script>
    const menuButton = document.querySelector('.menu-toggle');
    const navLinks = document.querySelector('.nav-links');
    menuButton.addEventListener('click', () => {
      const isOpen = navLinks.classList.toggle('open');
      menuButton.setAttribute('aria-expanded', isOpen);
    });
    navLinks.querySelectorAll('a').forEach(link => link.addEventListener('click', () => {
      navLinks.classList.remove('open');
      menuButton.setAttribute('aria-expanded', 'false');
    }));
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>

