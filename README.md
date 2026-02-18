# portfolio-Abhishek
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Abhishek S | Portfolio</title>

<!-- Google Font -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">

<!-- Font Awesome -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>

/* =========================
   GLOBAL STYLES
========================= */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: 'Inter', sans-serif;
    background-color: #0b1c2d;
    color: white;
    line-height: 1.6;
}

section {
    padding: 80px 10%;
}

h2 {
    font-size: 32px;
    margin-bottom: 30px;
    color: #4da6ff;
}

a {
    text-decoration: none;
    color: inherit;
}

/* =========================
   NAVBAR
========================= */

nav {
    position: fixed;
    width: 100%;
    background: #081521;
    padding: 15px 10%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    z-index: 1000;
}

nav ul {
    list-style: none;
    display: flex;
    gap: 25px;
}

nav ul li a {
    color: white;
    font-weight: 500;
    transition: 0.3s;
}

nav ul li a:hover,
nav ul li a.active {
    color: #4da6ff;
}

.logo {
    font-weight: 700;
    font-size: 20px;
}

/* Hamburger */

.menu-toggle {
    display: none;
    font-size: 22px;
    cursor: pointer;
}

/* =========================
   HERO
========================= */

.hero {
    height: 100vh;
    display: flex;
    justify-content: center;
    flex-direction: column;
}

.hero h1 {
    font-size: 48px;
}

.hero p {
    font-size: 20px;
    margin: 15px 0 25px;
}

.btn {
    display: inline-block;
    padding: 12px 25px;
    background: #4da6ff;
    color: white;
    border-radius: 6px;
    font-weight: 600;
    transition: 0.3s;
}

.btn:hover {
    background: #2e8fff;
    transform: translateY(-3px);
}

/* =========================
   ABOUT
========================= */

.about p {
    max-width: 700px;
    font-size: 18px;
}

/* =========================
   SKILLS
========================= */

.skill {
    margin-bottom: 20px;
}

.skill-name {
    margin-bottom: 5px;
}

.skill-bar {
    background: #1c2f45;
    border-radius: 20px;
    overflow: hidden;
}

.skill-fill {
    height: 10px;
    background: #4da6ff;
    width: 0;
    transition: width 2s ease;
}

/* =========================
   PROJECTS & CARDS
========================= */

.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 25px;
}

.card {
    background: #13283d;
    padding: 20px;
    border-radius: 10px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-5px);
}

.tags span {
    background: #1f3b5c;
    padding: 5px 10px;
    margin: 5px 5px 0 0;
    display: inline-block;
    border-radius: 20px;
    font-size: 12px;
}

/* =========================
   TIMELINE
========================= */

.timeline {
    border-left: 2px solid #4da6ff;
    padding-left: 20px;
}

.timeline-item {
    margin-bottom: 20px;
}

/* =========================
   CONTACT
========================= */

.contact-icons a {
    font-size: 28px;
    margin-right: 20px;
    transition: 0.3s;
}

.contact-icons a:hover {
    color: #4da6ff;
}

/* =========================
   FOOTER
========================= */

footer {
    text-align: center;
    padding: 20px;
    background: #081521;
    margin-top: 50px;
}

/* =========================
   RESPONSIVE
========================= */

@media(max-width: 768px) {

    nav ul {
        position: absolute;
        top: 60px;
        right: 0;
        background: #081521;
        flex-direction: column;
        width: 200px;
        display: none;
        padding: 20px;
    }

    nav ul.active {
        display: flex;
    }

    .menu-toggle {
        display: block;
    }

    section {
        padding: 80px 5%;
    }

    .hero h1 {
        font-size: 34px;
    }

}

</style>
</head>
<body>

<!-- NAVBAR -->
<nav>
    <div class="logo">Abhishek S</div> <!-- EDIT: Your Name -->
    <div class="menu-toggle"><i class="fas fa-bars"></i></div>
    <ul>
        <li><a href="#home" class="nav-link">Home</a></li>
        <li><a href="#about" class="nav-link">About</a></li>
        <li><a href="#skills" class="nav-link">Skills</a></li>
        <li><a href="#projects" class="nav-link">Projects</a></li>
        <li><a href="#creative" class="nav-link">Creative</a></li>
        <li><a href="#contact" class="nav-link">Contact</a></li>
    </ul>
</nav>

<!-- HERO -->
<section class="hero" id="home">
    <h1>Abhishek S</h1> <!-- EDIT: Your Name -->
    <p>Business Analytics Student | Data Enthusiast | Future Entrepreneur</p> <!-- EDIT -->
    <a href="Abhishek portfolio.pdf" class="btn" download>Download Resume</a> <!-- EDIT: Resume File -->
</section>

<!-- ABOUT -->
<section id="about" class="about">
    <h2>About Me</h2>
    <p>
        <!-- EDIT: Write your real bio here -->
        I am a Semester 4 BBA Business Analytics student at PES University, Bengaluru.
        Passionate about combining data-driven decision making with creative execution.
        I aim to build innovative startups powered by analytics, strategy, and content-driven branding.
    </p>
</section>

<!-- SKILLS -->
<section id="skills">
    <h2>Skills</h2>

    <div class="skill">
        <div class="skill-name">Excel</div>
        <div class="skill-bar"><div class="skill-fill" data-width="85%"></div></div>
    </div>

    <div class="skill">
        <div class="skill-name">Power BI (Beginner)</div>
        <div class="skill-bar"><div class="skill-fill" data-width="60%"></div></div>
    </div>

    <div class="skill">
        <div class="skill-name">Tableau (Moderate)</div>
        <div class="skill-bar"><div class="skill-fill" data-width="75%"></div></div>
    </div>

    <div class="skill">
        <div class="skill-name">SQL (Beginner)</div>
        <div class="skill-bar"><div class="skill-fill" data-width="55%"></div></div>
    </div>

    <div class="skill">
        <div class="skill-name">Python (Pandas, NumPy)</div>
        <div class="skill-bar"><div class="skill-fill" data-width="65%"></div></div>
    </div>

</section>

<!-- PROJECTS -->
<section id="projects">
    <h2>Analytics Projects</h2>

    <div class="card-grid">

        <div class="card">
            <h3>Sales Performance Dashboard</h3>
            <p>Built an interactive dashboard to analyze regional sales trends and KPIs.</p>
            <div class="tags">
                <span>Power BI</span><span>Excel</span>
            </div>
        </div>

        <div class="card">
            <h3>Customer Segmentation Analysis</h3>
            <p>Performed SQL-based customer analysis to identify high-value segments.</p>
            <div class="tags">
                <span>SQL</span><span>Data Analysis</span>
            </div>
        </div>

        <div class="card">
            <h3>Business Insights Dashboard</h3>
            <p>Designed Tableau dashboards to visualize operational performance metrics.</p>
            <div class="tags">
                <span>Tableau</span><span>Data Visualization</span>
            </div>
        </div>

    </div>
</section>

<!-- CREATIVE -->
<section id="creative">
    <h2>Creative Portfolio</h2>

    <div class="card-grid">

        <div class="card">
            <h3>Videography & Short Edits</h3>
            <p>Reels, cinematic edits, storytelling content, and brand-focused visuals.</p>
            <div class="tags">
                <span>Content Ideation</span><span>Video Editing</span>
            </div>
            <br>
            <a href="https://instagram.com/lifeofabhishekkkkk" target="_blank" class="btn">View Work</a>
        </div>

    </div>
</section>

<!-- CONTACT -->
<section id="contact">
    <h2>Contact</h2>
    <p>Email: <a href="mailto:workabhishek0507@gmail.com">workabhishek0507@gmail.com</a></p>

    <div class="contact-icons">
        <a href="https://www.linkedin.com/in/abhishek-s-091986316" target="_blank"><i class="fab fa-linkedin"></i></a>
        <a href="#"><i class="fab fa-github"></i></a> <!-- EDIT: Add GitHub link later -->
        <a href="https://instagram.com/lifeofabhishekkkkk" target="_blank"><i class="fab fa-instagram"></i></a>
    </div>
</section>

<footer>
    © 2026 Abhishek S <!-- EDIT Year if needed -->
</footer>

<script>

/* Skill Animation */
window.addEventListener("scroll", function() {
    document.querySelectorAll(".skill-fill").forEach(function(el) {
        if (el.getBoundingClientRect().top < window.innerHeight) {
            el.style.width = el.getAttribute("data-width");
        }
    });
});

/* Mobile Menu */
document.querySelector(".menu-toggle").addEventListener("click", function() {
    document.querySelector("nav ul").classList.toggle("active");
});

/* Active Nav Highlight */
const sections = document.querySelectorAll("section");
const navLinks = document.querySelectorAll(".nav-link");

window.addEventListener("scroll", () => {
    let current = "";
    sections.forEach(section => {
        const sectionTop = section.offsetTop - 100;
        if (pageYOffset >= sectionTop) {
            current = section.getAttribute("id");
        }
    });

    navLinks.forEach(link => {
        link.classList.remove("active");
        if (link.getAttribute("href") === "#" + current) {
            link.classList.add("active");
        }
    });
});

</script>

</body>
</html>
