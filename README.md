<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Nazeelatu's personal portfolio web">
<title>Nazeelatu | My Portfolio</title>
<style>
:root{
--primary:#7257e8; --primary-dark:#5940c9; --background:#f8f7ff;
--text:#24213a; --muted:#68677b; --white:#ffffff;
}
*{margin:0; padding:0; box-sizing:border-box;}
html{scroll-behavior:smooth; scroll-padding-top:85px;}
body{font-family:Arial, Helvetica, sans-serif; background:var(--background); color:var(--text); line-height:1.7;}
a{color:inherit; text-decoration:none;}
.container{width:min(1100px,90%); margin:0 auto;}
.section{padding:85px 0;}
.section-title{text-align:center; font-size:clamp(1.8rem,4vw,2.5rem); margin-bottom:12px;}
.section-subtitle{text-align:center; color:var(--muted); margin-bottom:45px;}
header{position:sticky; top:0; z-index:100; background:rgba(255,255,255,0.96); border-bottom:1px solid #ece9f8;}
nav{min-height:76px; display:flex; align-items:center; justify-content:space-between; gap:20px;}
.logo{font-size:1.4rem; font-weight:800; color:var(--primary);}
.nav-links{display:flex; list-style:none; align-items:center; gap:28px;}
.nav-links a{font-size:0.95rem; font-weight:600; transition:color 0.2s;}
.nav-links a:hover{color:var(--primary);}
.menu-toggle{display:none; border:0; background:transparent; font-size:1.8rem; color:var(--text); cursor:pointer; padding:5px 10px;}
.hero{min-height:590px; display:flex; align-items:center; background:radial-gradient(circle at 85% 20%, #e3ddff 0, transparent 30%), linear-gradient(135deg,#f8f7ff,#eeebff);}
.hero-content{max-width:760px; padding:80px 0;}
.welcome{display:inline-block; background:#e5dfff; color:var(--primary-dark); padding:7px 16px; border-radius:30px; font-size:0.9rem; font-weight:bold; margin-bottom:22px;}
.hero h1{font-size:clamp(2.7rem,7vw,4.8rem); line-height:1.12; letter-spacing:-2px; margin-bottom:20px;}
.hero h1 span{color:var(--primary);}
.hero p{max-width:610px; color:var(--muted); font-size:1.1rem; margin-bottom:30px;}
.button{display:inline-block; padding:13px 24px; background:var(--primary); color:var(--white); border-radius:9px; font-weight:bold; border:2px solid var(--primary); transition:0.2s; cursor:pointer; font-size:1rem;}
.button:hover{background:var(--primary-dark); border-color:var(--primary-dark); transform:translateY(-2px);}
.button-outline{background:transparent; color:var(--primary); margin-left:10px;}
.button-outline:hover{color:var(--white);}
.about-content{max-width:780px; margin:0 auto; text-align:center;}
.about-content p{color:var(--muted); font-size:1.05rem; margin-bottom:18px;}
.about-highlight{display:inline-block; margin-top:10px; padding:14px 22px; background:var(--white); border-radius:12px; border:1px solid #e9e4ff; color:var(--primary-dark); font-weight:bold;}
.skills-section{background:var(--white);}
.skills-grid{display:grid; grid-template-columns:repeat(3,1fr); gap:22px;}
.skill-card{padding:28px 22px; background:var(--background); border:1px solid #ebe7fa; border-radius:16px; transition:transform 0.25s, box-shadow 0.25s;}
.skill-card:hover{transform:translateY(-6px); box-shadow:0 12px 30px rgba(60,40,130,0.09);}
.skill-icon{font-size:2rem; margin-bottom:12px;}
.skill-card h3{margin-bottom:8px;}
.skill-card p{color:var(--muted);}
.contact-box{max-width:650px; margin:0 auto; background:var(--white); padding:30px; border-radius:16px; border:1px solid #ebe7fa;}
.contact-box p{color:var(--muted); margin-bottom:20px;}
.form-group{margin-bottom:16px;}
.form-group label{display:block; font-weight:bold; margin-bottom:6px;}
.form-group input,.form-group textarea{width:100%; padding:12px; border:1px solid #ddd; border-radius:8px; font-size:1rem; font-family:inherit;}
.form-group textarea{min-height:120px;}
.form-note{margin-top:14px; color:var(--muted); font-size:0.9rem;}
footer{background:var(--text); color:white; text-align:center; padding:30px 0;}
footer p{margin-bottom:8px;}
@media(max-width:768px){
.nav-links{display:none; position:absolute; top:76px; left:0; right:0; background:white; flex-direction:column; padding:20px; border-bottom:1px solid #eee;}
.nav-links.open{display:flex;}
.menu-toggle{display:block;}
.skills-grid{grid-template-columns:1fr;}
.button-outline{margin-left:0; margin-top:10px;}
}
</style>
</head>
<body>

<header>
<div class="container">
<nav>
<a href="#" class="logo">Nazeelatu.</a>
<button class="menu-toggle" id="menuToggle" aria-expanded="false" aria-label="Open navigation menu">☰</button>
<ul class="nav-links" id="navLinks">
<li><a href="#home">Home</a></li>
<li><a href="#about">About</a></li>
<li><a href="#skills">Skills</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav>
</div>
</header>

<main>
<section class="hero" id="home">
<div class="container">
<div class="hero-content">
<span class="welcome">👋 Welcome to my portfolio</span>
<h1>Hi, I'm <span>Nazeela</span><br>Web Developer in Training</h1>
<p>I am learning how to build beautiful, simple and responsive websites with HTML, CSS and JavaScript.</p>
<div>
<a href="#skills" class="button">View My Skills</a>
<a href="#contact" class="button button-outline">Contact Me</a>
</div>
</div>
</div>
</section>

<section class="section" id="about">
<div class="container">
<h2 class="section-title">About Me</h2>
<p class="section-subtitle">A little introduction about myself</p>
<div class="about-content">
<p>My name is Nazeela, and I'm beginning my journey into web development. I enjoy learning new things, solving problems, and discovering how websites work.</p>
<p>I'm currently developing my skills in HTML, CSS, and JavaScript. My goal is to create websites that are attractive, easy to use, and accessible on different devices.</p>
<p>Every project is an opportunity to learn something new. I'm looking forward to growing as a developer and working on exciting projects in the future.</p>
<div class="about-highlight">Learn • Build • Improve • Repeat</div>
</div>
</div>
</section>

<section class="section skills-section" id="skills">
<div class="container">
<h2 class="section-title">My Skills</h2>
<p class="section-subtitle">The technologies I'm learning and practising</p>
<div class="skills-grid">
<article class="skill-card"><div class="skill-icon">💻</div><h3>HTML</h3><p>Building the structure of web pages using headings, paragraphs, links, forms, and semantic elements.</p></article>
<article class="skill-card"><div class="skill-icon">🎨</div><h3>CSS</h3><p>Styling websites with colours, layouts, spacing, animations, and responsive designs.</p></article>
<article class="skill-card"><div class="skill-icon">⚡</div><h3>JavaScript</h3><p>Learning to make websites interactive with buttons, events, menus, and simple dynamic features.</p></article>
</div>
</div>
</section>

<section class="section" id="contact">
<div class="container">
<h2 class="section-title">Get In Touch</h2>
<p class="section-subtitle">Have a question or want to work together? Send me a message.</p>
<div class="contact-box">
<p>I'd love to hear from you! Fill out the form below to prepare a message using your email application.</p>
<form id="contactForm">
<div class="form-group"><label for="name">Your Name</label><input type="text" id="name" name="name" placeholder="Enter your name" required></div>
<div class="form-group"><label for="email">Your Email</label><input type="email" id="email" name="email" placeholder="you@example.com" required></div>
<div class="form-group"><label for="message">Your Message</label><textarea id="message" name="message" placeholder="Write your message here..." required></textarea></div>
<button type="submit" class="button">Prepare Email →</button>
<p class="form-note">This form uses your device's configured email application. It does not send or store messages by itself.</p>
</form>
</div>
</div>
</section>
</main>

<footer>
<div class="container">
<p>© <span id="year"></span> Nazeela. Made with 💜 and a little code.</p>
<p>Keep learning. Keep creating. Keep growing.</p>
</div>
</footer>

<script>
const menuToggle = document.getElementById("menuToggle");
const navLinks = document.getElementById("navLinks");
menuToggle.addEventListener("click", function () {
const isOpen = navLinks.classList.toggle("open");
menuToggle.setAttribute("aria-expanded", isOpen);
menuToggle.setAttribute("aria-label", isOpen ? "Close navigation menu" : "Open navigation menu");
menuToggle.textContent = isOpen ? "✕" : "☰";
});
navLinks.querySelectorAll("a").forEach(function (link) {
link.addEventListener("click", function () {
navLinks.classList.remove("open");
menuToggle.setAttribute("aria-expanded", "false");
menuToggle.setAttribute("aria-label", "Open navigation menu");
menuToggle.textContent = "☰";
});
});
document.getElementById("year").textContent = new Date().getFullYear();
document.getElementById("contactForm").addEventListener("submit", function (event) {
event.preventDefault();
const name = document.getElementById("name").value.trim();
const email = document.getElementById("email").value.trim();
const message = document.getElementById("message").value.trim();
if (!name || !email || !message) { alert("Please complete all the fields."); return; }
const recipient = "your-email@example.com";
const subject = encodeURIComponent("Portfolio message from " + name);
const body = encodeURIComponent("Name: " + name + "\nEmail: " + email + "\n\nMessage:\n" + message);
window.location.href = "mailto:" + recipient + "?subject=" + subject + "&body=" + body;
});
</script>
</body>
</html> 
