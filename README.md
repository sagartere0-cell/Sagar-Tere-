# Sagar-Tere-


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VFX Creator Portfolio</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

html{
    scroll-behavior:smooth;
}

body{
    background:#050816;
    color:white;
    overflow-x:hidden;
}

body::before{
    content:'';
    position:fixed;
    width:500px;
    height:500px;
    background:radial-gradient(circle,#7c3aed33,transparent 70%);
    top:-200px;
    right:-100px;
    z-index:-1;
}

body::after{
    content:'';
    position:fixed;
    width:400px;
    height:400px;
    background:radial-gradient(circle,#06b6d433,transparent 70%);
    bottom:-150px;
    left:-100px;
    z-index:-1;
}

nav{
    width:100%;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px 8%;
    position:fixed;
    top:0;
    backdrop-filter:blur(12px);
    background:rgba(5,8,22,0.65);
    z-index:1000;
    border-bottom:1px solid rgba(255,255,255,0.08);
}

.logo{
    font-size:1.6rem;
    font-weight:700;
    color:#8b5cf6;
}

nav ul{
    display:flex;
    list-style:none;
    gap:25px;
}

nav a{
    text-decoration:none;
    color:white;
    transition:0.3s;
}

nav a:hover{
    color:#06b6d4;
}

.hero{
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    padding:120px 8% 60px;
}

.hero-content h1{
    font-size:4rem;
    line-height:1.1;
    margin-bottom:20px;
}

.hero-content span{
    background:linear-gradient(90deg,#8b5cf6,#06b6d4);
    -webkit-background-clip:text;
    -webkit-text-fill-color:transparent;
}

.hero-content p{
    max-width:700px;
    margin:auto;
    color:#cbd5e1;
    font-size:1.1rem;
    line-height:1.8;
}

.buttons{
    margin-top:35px;
}

.btn{
    display:inline-block;
    padding:14px 28px;
    border-radius:40px;
    text-decoration:none;
    margin:10px;
    transition:0.35s;
    font-weight:600;
}

.primary{
    background:linear-gradient(90deg,#8b5cf6,#06b6d4);
    color:white;
}

.secondary{
    border:1px solid #8b5cf6;
    color:white;
}

.btn:hover{
    transform:translateY(-5px);
    box-shadow:0 10px 25px rgba(139,92,246,0.4);
}

section{
    padding:100px 8%;
}

.section-title{
    text-align:center;
    margin-bottom:60px;
}

.section-title h2{
    font-size:2.5rem;
    margin-bottom:10px;
}

.section-title p{
    color:#94a3b8;
}

.about{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:40px;
    align-items:center;
}

.about-card{
    background:rgba(255,255,255,0.05);
    border:1px solid rgba(255,255,255,0.08);
    padding:35px;
    border-radius:25px;
    backdrop-filter:blur(10px);
}

.about-card h3{
    margin-bottom:15px;
    color:#8b5cf6;
}

.about-card p{
    color:#cbd5e1;
    line-height:1.8;
}

.skills-grid,
.projects-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}

.skill-card,
.project-card{
    background:rgba(255,255,255,0.05);
    border:1px solid rgba(255,255,255,0.08);
    padding:30px;
    border-radius:22px;
    transition:0.4s;
    position:relative;
    overflow:hidden;
}

.skill-card::before,
.project-card::before{
    content:'';
    position:absolute;
    width:150%;
    height:150%;
    background:linear-gradient(120deg,transparent,rgba(255,255,255,0.07),transparent);
    transform:rotate(25deg);
    top:-120%;
    left:-120%;
    transition:0.7s;
}

.skill-card:hover::before,
.project-card:hover::before{
    top:100%;
    left:100%;
}

.skill-card:hover,
.project-card:hover{
    transform:translateY(-10px);
    border-color:#8b5cf6;
}

.skill-card h3,
.project-card h3{
    margin-bottom:15px;
}

.skill-card p,
.project-card p{
    color:#cbd5e1;
}

.tags{
    margin-top:15px;
}

.tag{
    display:inline-block;
    padding:8px 14px;
    background:#111827;
    border:1px solid rgba(255,255,255,0.08);
    border-radius:30px;
    margin:5px;
    font-size:0.85rem;
}

.contact-box{
    max-width:700px;
    margin:auto;
    background:rgba(255,255,255,0.05);
    border:1px solid rgba(255,255,255,0.08);
    border-radius:25px;
    padding:50px;
    text-align:center;
}

.contact-box p{
    color:#cbd5e1;
    margin:20px 0;
    line-height:1.8;
}

footer{
    text-align:center;
    padding:30px;
    color:#94a3b8;
    border-top:1px solid rgba(255,255,255,0.08);
}

@media(max-width:768px){
    nav{
        flex-direction:column;
        gap:15px;
    }

    .hero-content h1{
        font-size:2.6rem;
    }

    section{
        padding:80px 6%;
    }
}
</style>
</head>
<body>

<nav>
    <div class="logo">VFXVERSE</div>

    <ul>
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</nav>

<section class="hero">
    <div class="hero-content">
        <h1>Create <span>Cinematic Worlds</span><br>With Visual Effects</h1>

        <p>
            VFX Creator focused on futuristic visuals, AI-assisted cinematic effects,
            motion graphics, trailer edits, sci‑fi compositions, and immersive storytelling.
        </p>

        <div class="buttons">
            <a href="#projects" class="btn primary">View Projects</a>
            <a href="#contact" class="btn secondary">Hire Me</a>
        </div>
    </div>
</section>

<section id="about">
    <div class="section-title">
        <h2>About Me</h2>
        <p>Digital artist building cinematic energy frame by frame.</p>
    </div>

    <div class="about">
        <div class="about-card">
            <h3>Visual Storytelling</h3>
            <p>
                I design dramatic visual experiences using compositing,
                motion design, color grading, CGI aesthetics, and AI-enhanced workflows.
            </p>
        </div>

        <div class="about-card">
            <h3>Creative Direction</h3>
            <p>
                From concept art to final render, I craft immersive scenes inspired by
                sci‑fi cinema, futuristic advertising, and modern digital culture.
            </p>
        </div>
    </div>
</section>

<section id="skills">
    <div class="section-title">
        <h2>Creative Skills</h2>
        <p>Tools and technologies powering cinematic visuals.</p>
    </div>

    <div class="skills-grid">

        <div class="skill-card">
            <h3>VFX & Editing</h3>
            <p>Professional cinematic editing and visual enhancement workflows.</p>

            <div class="tags">
                <span class="tag">After Effects</span>
                <span class="tag">Premiere Pro</span>
                <span class="tag">DaVinci Resolve</span>
            </div>
        </div>

        <div class="skill-card">
            <h3>3D & CGI</h3>
            <p>Building futuristic scenes and immersive digital environments.</p>

            <div class="tags">
                <span class="tag">Blender</span>
                <span class="tag">Cinema 4D</span>
                <span class="tag">3D Animation</span>
            </div>
        </div>

        <div class="skill-card">
            <h3>AI Creative Tools</h3>
            <p>Combining AI generation with cinematic production pipelines.</p>

            <div class="tags">
                <span class="tag">AI Video</span>
                <span class="tag">Image Generation</span>
                <span class="tag">Prompt Design</span>
            </div>
        </div>

    </div>
</section>

<section id="projects">
    <div class="section-title">
        <h2>Featured Projects</h2>
        <p>Selected cinematic experiments and visual productions.</p>
    </div>

    <div class="projects-grid">

        <div class="project-card">
            <h3>Cyberpunk City Trailer</h3>
            <p>
                Built a neon cinematic trailer featuring holographic transitions,
                atmospheric particles, and futuristic city compositions.
            </p>

            <div class="tags">
                <span class="tag">VFX</span>
                <span class="tag">Sci‑Fi</span>
                <span class="tag">Motion Graphics</span>
            </div>
        </div>

        <div class="project-card">
            <h3>AI Advertisement Film</h3>
            <p>
                Created an AI-powered commercial using cinematic editing,
                dynamic typography, and immersive sound synchronization.
            </p>

            <div class="tags">
                <span class="tag">AI</span>
                <span class="tag">Commercial</span>
                <span class="tag">Cinematic Edit</span>
            </div>
        </div>

        <div class="project-card">
            <h3>3D Space Sequence</h3>
            <p>
                Designed a space environment with glowing planets,
                volumetric lighting, and animated camera movement.
            </p>

            <div class="tags">
                <span class="tag">3D</span>
                <span class="tag">Blender</span>
                <span class="tag">CGI</span>
            </div>
        </div>

    </div>
</section>

<section id="contact">
    <div class="section-title">
        <h2>Let's Build Something Cinematic</h2>
        <p>Open for collaborations, advertisement projects, and VFX production.</p>
    </div>

    <div class="contact-box">
        <h3>Contact</h3>

        <p>
            Available for freelance projects, music videos, cinematic edits,
            futuristic brand visuals, and AI-powered advertisements.
        </p>

        <a href="mailto:yourmail@example.com" class="btn primary">Email Me</a>
    </div>
</section>

<footer>
    <p>© 2026 VFXVERSE • Designed for cinematic impact</p>
</footer>

</body>
</html>