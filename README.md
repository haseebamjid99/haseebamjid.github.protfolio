<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Haseeb Amjid | Senior Unity Game Developer</title>

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

html{
    scroll-behavior:smooth;
}

body{
    background:#0f172a;
    color:white;
    line-height:1.6;
}

header{
    min-height:100vh;
    background:linear-gradient(135deg,#0f172a,#1e293b);
}

nav{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:25px 8%;
    position:sticky;
    top:0;
    background:rgba(15,23,42,0.95);
}

.logo{
    font-size:24px;
    font-weight:bold;
    color:#38bdf8;
}

nav ul{
    display:flex;
    list-style:none;
    gap:25px;
}

nav a{
    color:white;
    text-decoration:none;
    transition:.3s;
}

nav a:hover{
    color:#38bdf8;
}

.hero{
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    text-align:center;
    height:80vh;
    padding:20px;
}

.hero h1{
    font-size:4rem;
    margin-bottom:10px;
}

.hero h2{
    color:#38bdf8;
    margin-bottom:20px;
}

.hero p{
    max-width:800px;
    font-size:1.1rem;
}

.btn{
    display:inline-block;
    margin-top:25px;
    background:#38bdf8;
    color:white;
    text-decoration:none;
    padding:12px 25px;
    border-radius:8px;
    font-weight:bold;
}

section{
    padding:80px 8%;
}

section h2{
    text-align:center;
    margin-bottom:40px;
    color:#38bdf8;
    font-size:2.5rem;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:25px;
}

.card{
    background:#1e293b;
    padding:25px;
    border-radius:15px;
    transition:.3s;
}

.card:hover{
    transform:translateY(-5px);
}

.card h3{
    margin-bottom:10px;
}

.timeline-item{
    background:#1e293b;
    margin-bottom:20px;
    padding:25px;
    border-radius:15px;
}

.timeline-item ul{
    margin-top:10px;
    padding-left:20px;
}

.highlight-list{
    max-width:800px;
    margin:auto;
}

.highlight-list li{
    margin-bottom:10px;
}

.contact{
    text-align:center;
}

.contact p{
    margin:10px 0;
}

footer{
    background:#020617;
    text-align:center;
    padding:30px;
    margin-top:40px;
}

@media(max-width:768px){

.hero h1{
    font-size:2.5rem;
}

nav{
    flex-direction:column;
    gap:15px;
}

nav ul{
    flex-wrap:wrap;
    justify-content:center;
}

}

</style>
</head>

<body>

<header>

<nav>
<div class="logo">Haseeb Amjid</div>

<ul>
<li><a href="#about">About</a></li>
<li><a href="#skills">Skills</a></li>
<li><a href="#projects">Projects</a></li>
<li><a href="#experience">Experience</a></li>
<li><a href="#highlights">Highlights</a></li>
<li><a href="#resume">Resume</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav>

<div class="hero">

<h1>Haseeb Amjid</h1>

<h2>Senior Unity Game Developer</h2>

<p>
5+ years of professional experience developing Android and iOS games using Unity and C#.
Specialized in gameplay programming, UI systems, Firebase integration, monetization,
performance optimization, and cross-platform deployment.
</p>

<a href="#projects" class="btn">View My Projects</a>

</div>

</header>

<section id="about">

<h2>About Me</h2>

<p>
Senior Unity Game Developer with extensive experience creating mobile games,
gameplay systems, UI implementations, and performance-optimized applications.

Worked professionally at Funsol Technologies and eConceptions, developing
commercial games for Android and iOS platforms.

Experienced in Firebase, App Store deployment, monetization SDKs,
cross-platform development, and delivering client-focused game solutions.
</p>

</section>

<section id="skills">

<h2>Technical Skills</h2>

<div class="cards">

<div class="card">
<h3>Unity Development</h3>
<p>
Unity 3D, Gameplay Programming,
Animation, Timeline,
Cinemachine, Physics,
UI Systems
</p>
</div>

<div class="card">
<h3>Programming</h3>
<p>
C#, OOP,
SOLID Principles,
Design Patterns,
Debugging
</p>
</div>

<div class="card">
<h3>Services & SDKs</h3>
<p>
Firebase,
AdMob,
MAX,
LevelPlay,
Yandex Ads,
CAS AI
</p>
</div>

<div class="card">
<h3>Platforms</h3>
<p>
Android,
iOS,
Xcode,
CocoaPods,
App Store Connect,
Google Play Console
</p>
</div>

</div>

</section>

<section id="projects">

<h2>Featured Projects</h2>

<div class="cards">

<div class="card">
<h3>🏏 Cricket Legends</h3>
<p>
Developed batting and bowling systems,
match flow, player statistics,
UI systems and gameplay optimization.
</p>
</div>

<div class="card">
<h3>🎯 Shooting Games</h3>
<p>
Implemented shooting mechanics,
weapon systems,
score management,
effects and gameplay systems.
</p>
</div>

<div class="card">
<h3>🧩 3 Tile Match</h3>
<p>
Puzzle game featuring tile matching,
animations,
level progression and game logic.
</p>
</div>

<div class="card">
<h3>🔤 Word Search</h3>
<p>
Grid-based puzzle game with
dynamic word generation and
multiple gameplay modes.
</p>
</div>

<div class="card">
<h3>🎲 Carrom Game</h3>
<p>
Physics-based board game with
turn-based gameplay and
multiplayer-style mechanics.
</p>
</div>

</div>

</section>

<section id="experience">

<h2>Professional Experience</h2>

<div class="timeline-item">

<h3>Senior Unity Developer</h3>

<p><strong>eConceptions Pvt Ltd</strong> | Feb 2025 – Present</p>

<ul>
<li>Developed client-based Unity projects.</li>
<li>Designed gameplay systems and UI.</li>
<li>Implemented game features and mechanics.</li>
<li>Maintained multiple production projects.</li>
</ul>

</div>

<div class="timeline-item">

<h3>Senior Unity Developer (iOS)</h3>

<p><strong>Funsol Technologies</strong> | Aug 2023 – Jan 2025</p>

<ul>
<li>Developed and deployed iOS games.</li>
<li>Worked with Xcode and CocoaPods.</li>
<li>Managed App Store deployments.</li>
<li>Integrated monetization SDKs.</li>
</ul>

</div>

<div class="timeline-item">

<h3>Unity Developer (Android)</h3>

<p><strong>Funsol Technologies</strong> | Dec 2020 – Aug 2023</p>

<ul>
<li>Developed Android mobile games.</li>
<li>Implemented Firebase integrations.</li>
<li>Integrated third-party SDKs.</li>
<li>Worked on multiple commercial projects.</li>
</ul>

</div>

</section>

<section id="highlights">

<h2>Technical Highlights</h2>

<div class="highlight-list">

<ul>

<li>✔ 5+ Years Professional Unity Experience</li>

<li>✔ Android & iOS Game Development</li>

<li>✔ Firebase Integration</li>

<li>✔ App Store & Google Play Deployment</li>

<li>✔ AdMob, MAX, LevelPlay Integration</li>

<li>✔ Gameplay Systems Development</li>

<li>✔ Object Pooling & Optimization</li>

<li>✔ Multiplayer & Turn-Based Systems</li>

<li>✔ Cross-Platform Development</li>

<li>✔ Performance Profiling & Debugging</li>

</ul>

</div>

</section>

<section id="resume">

<h2>Resume</h2>

<div class="contact">

<p>Download my latest resume.</p>

<a href="resume.pdf" class="btn" target="_blank">
Download Resume
</a>

</div>

</section>

<section id="contact">

<h2>Contact</h2>

<div class="contact">

<p>📍 Islamabad, Pakistan</p>

<p>📧 haseebamjid99@gmail.com</p>

<p>📱 +92 311 5809080</p>

<p>
GitHub:
github.com/haseebamjid99
</p>

</div>

</section>

<footer>

<p>
© 2026 Haseeb Amjid | Senior Unity Game Developer
</p>

</footer>

</body>
</html>
