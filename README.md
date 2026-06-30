# Resume
This basic source code for you to create the digital CV
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Your Name | CV Website</title>
    <meta
      name="description"
      content="A modern personal CV website built as a single-page portfolio."
    />
    <style>
      :root {
        --bg: #0f172a;
        --surface: #111827;
        --text: #f8fafc;
        --muted: #cbd5e1;
        --accent: #38bdf8;
        --accent-2: #818cf8;
      }

      * {
        box-sizing: border-box;
      }

      body {
        margin: 0;
        font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
        background: linear-gradient(135deg, var(--bg), #020617);
        color: var(--text);
        line-height: 1.6;
      }

      html {
        scroll-behavior: smooth;
      }

      .hero {
        min-height: 100vh;
        padding: 24px 24px 80px;
        background: radial-gradient(circle at top left, rgba(56, 189, 248, 0.2), transparent 25%),
          linear-gradient(135deg, rgba(129, 140, 248, 0.15), transparent 40%);
      }

      .nav {
        display: flex;
        justify-content: center;
        gap: 20px;
        flex-wrap: wrap;
        margin-bottom: 60px;
      }

      .nav a {
        color: var(--text);
        text-decoration: none;
        font-weight: 600;
      }

      .hero-content {
        max-width: 760px;
        margin: 0 auto;
        text-align: center;
        padding: 40px 0;
      }

      .eyebrow {
        text-transform: uppercase;
        letter-spacing: 0.28em;
        color: var(--accent);
        font-size: 0.8rem;
        font-weight: 700;
      }

      h1 {
        font-size: clamp(2.4rem, 5vw, 4.2rem);
        margin: 0.2rem 0;
      }

      h2 {
        font-size: clamp(1.15rem, 2.5vw, 1.7rem);
        color: var(--muted);
        font-weight: 500;
        margin-top: 0;
      }

      .hero-actions {
        display: flex;
        justify-content: center;
        gap: 16px;
        flex-wrap: wrap;
        margin-top: 28px;
      }

      .btn {
        display: inline-block;
        padding: 12px 20px;
        border-radius: 999px;
        text-decoration: none;
        font-weight: 700;
      }

      .btn.primary {
        background: linear-gradient(90deg, var(--accent), var(--accent-2));
        color: white;
      }

      .btn.secondary {
        border: 1px solid rgba(255, 255, 255, 0.2);
        color: var(--text);
      }

      .section {
        padding: 80px 24px;
        max-width: 1100px;
        margin: 0 auto;
      }

      .section.alt {
        background: rgba(255, 255, 255, 0.03);
        border-radius: 24px;
      }

      .section-heading {
        margin-bottom: 28px;
      }

      .section-heading h3 {
        margin: 6px 0 0;
        font-size: 1.8rem;
      }

      .about-grid {
        display: grid;
        grid-template-columns: 2fr 1fr;
        gap: 24px;
        align-items: start;
      }

      .about-grid p,
      .about-grid li,
      .card p,
      .contact-box p,
      .skills-grid p {
        color: var(--muted);
      }

      .card-list {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 20px;
      }

      .card-list.single {
        grid-template-columns: 1fr;
      }

      .card,
      .contact-box,
      .skills-grid > div {
        background: var(--surface);
        border: 1px solid rgba(255, 255, 255, 0.08);
        padding: 22px;
        border-radius: 18px;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
      }

      .meta {
        color: var(--accent);
        font-weight: 600;
      }

      .skills-grid {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 20px;
      }

      .contact-box {
        max-width: 500px;
      }

      @media (max-width: 800px) {
        .about-grid,
        .card-list,
        .skills-grid {
          grid-template-columns: 1fr;
        }

        .hero {
          padding-bottom: 56px;
        }
      }
    </style>
  </head>
  <body>
    <header class="hero">
      <nav class="nav">
        <a href="#about">About</a>
        <a href="#experience">Experience</a>
        <a href="#education">Education</a>
        <a href="#skills">Skills</a>
        <a href="#contact">Contact</a>
      </nav>

      <div class="hero-content">
        <p class="eyebrow">Professional CV Website</p>
        <h1>Your Name</h1>
        <h2>Product Designer & Frontend Developer</h2>
        <p>I create thoughtful digital experiences that blend strategy, design, and clean development.</p>
        <div class="hero-actions">
          <a class="btn primary" href="#contact">Get in touch</a>
          <a class="btn secondary" href="#experience">View experience</a>
        </div>
      </div>
    </header>

    <main>
      <section id="about" class="section">
        <div class="section-heading">
          <p class="eyebrow">About me</p>
          <h3>Designing simple, impactful solutions.</h3>
        </div>
        <div class="about-grid">
          <p>
            I am a multidisciplinary professional with experience delivering user-centered products across web, mobile, and brand experiences.
            My work focuses on turning complex ideas into intuitive interfaces and scalable digital products.
          </p>
          <ul>
            <li>8+ years of professional experience</li>
            <li>Strong background in UI/UX and frontend development</li>
            <li>Collaborative and detail-oriented approach</li>
          </ul>
        </div>
      </section>

      <section id="experience" class="section alt">
        <div class="section-heading">
          <p class="eyebrow">Experience</p>
          <h3>Where I have worked</h3>
        </div>

        <div class="card-list">
          <article class="card">
            <h4>Senior Product Designer</h4>
            <p class="meta">Acme Studio • 2022 - Present</p>
            <p>Lead end-to-end design for B2B SaaS products, from discovery and wireframes to polished UI and implementation handoff.</p>
          </article>

          <article class="card">
            <h4>Frontend Developer</h4>
            <p class="meta">Northwind Labs • 2019 - 2022</p>
            <p>Built responsive interfaces and component systems using modern JavaScript frameworks and design systems.</p>
          </article>

          <article class="card">
            <h4>UX Designer</h4>
            <p class="meta">Bright Pixel • 2016 - 2019</p>
            <p>Designed user journeys and interactive prototypes for digital products across e-commerce and education sectors.</p>
          </article>
        </div>
      </section>

      <section id="education" class="section">
        <div class="section-heading">
          <p class="eyebrow">Education</p>
          <h3>Academic background</h3>
        </div>
        <div class="card-list single">
          <article class="card">
            <h4>B.Sc. in Computer Science</h4>
            <p class="meta">University of Example • 2012 - 2016</p>
            <p>Focused on human-computer interaction, software engineering, and visual computing.</p>
          </article>
        </div>
      </section>

      <section id="skills" class="section alt">
        <div class="section-heading">
          <p class="eyebrow">Skills</p>
          <h3>Tools and strengths</h3>
        </div>
        <div class="skills-grid">
          <div>
            <h4>Design</h4>
            <p>UX strategy, wireframing, prototyping, visual design</p>
          </div>
          <div>
            <h4>Frontend</h4>
            <p>HTML, CSS, JavaScript, React, accessibility</p>
          </div>
          <div>
            <h4>Collaboration</h4>
            <p>Stakeholder workshops, agile delivery, product thinking</p>
          </div>
        </div>
      </section>

      <section id="contact" class="section">
        <div class="section-heading">
          <p class="eyebrow">Contact</p>
          <h3>Let’s connect</h3>
        </div>
        <div class="contact-box">
          <p>Email: yourname@email.com</p>
          <p>Location: London, UK</p>
          <p>LinkedIn: linkedin.com/in/yourname</p>
        </div>
      </section>
    </main>
  </body>
</html>
:root {
  --bg: #0f172a;
  --surface: #111827;
  --text: #f8fafc;
  --muted: #cbd5e1;
  --accent: #38bdf8;
  --accent-2: #818cf8;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, var(--bg), #020617);
  color: var(--text);
  line-height: 1.6;
}

html {
  scroll-behavior: smooth;
}

.hero {
  min-height: 100vh;
  padding: 24px 24px 80px;
  background: radial-gradient(circle at top left, rgba(56, 189, 248, 0.2), transparent 25%),
    linear-gradient(135deg, rgba(129, 140, 248, 0.15), transparent 40%);
}

.nav {
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
  margin-bottom: 60px;
}

.nav a {
  color: var(--text);
  text-decoration: none;
  font-weight: 600;
}

.hero-content {
  max-width: 760px;
  margin: 0 auto;
  text-align: center;
  padding: 40px 0;
}

.eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.28em;
  color: var(--accent);
  font-size: 0.8rem;
  font-weight: 700;
}

h1 {
  font-size: clamp(2.4rem, 5vw, 4.2rem);
  margin: 0.2rem 0;
}

h2 {
  font-size: clamp(1.15rem, 2.5vw, 1.7rem);
  color: var(--muted);
  font-weight: 500;
  margin-top: 0;
}

.hero-actions {
  display: flex;
  justify-content: center;
  gap: 16px;
  flex-wrap: wrap;
  margin-top: 28px;
}

.btn {
  display: inline-block;
  padding: 12px 20px;
  border-radius: 999px;
  text-decoration: none;
  font-weight: 700;
}

.btn.primary {
  background: linear-gradient(90deg, var(--accent), var(--accent-2));
  color: white;
}

.btn.secondary {
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: var(--text);
}

.section {
  padding: 80px 24px;
  max-width: 1100px;
  margin: 0 auto;
}

.section.alt {
  background: rgba(255, 255, 255, 0.03);
  border-radius: 24px;
}

.section-heading {
  margin-bottom: 28px;
}

.section-heading h3 {
  margin: 6px 0 0;
  font-size: 1.8rem;
}

.about-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 24px;
  align-items: start;
}

.about-grid p,
.about-grid li,
.card p,
.contact-box p,
.skills-grid p {
  color: var(--muted);
}

.card-list {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
}

.card-list.single {
  grid-template-columns: 1fr;
}

.card,
.contact-box,
.skills-grid > div {
  background: var(--surface);
  border: 1px solid rgba(255, 255, 255, 0.08);
  padding: 22px;
  border-radius: 18px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

.meta {
  color: var(--accent);
  font-weight: 600;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
}

.contact-box {
  max-width: 500px;
}

@media (max-width: 800px) {
  .about-grid,
  .card-list,
  .skills-grid {
    grid-template-columns: 1fr;
  }

  .hero {
    padding-bottom: 56px;
  }
}
