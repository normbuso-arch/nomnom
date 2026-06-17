<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nombuso Nkosi | Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', sans-serif;
}

body {
    background: #0f172a;
    color: white;
}

/* HEADER */
header {
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #7c3aed, #06b6d4);
    text-align: center;
}

header h1 {
    font-size: 50px;
}

header p {
    font-size: 20px;
    margin: 10px 0;
}

/* BUTTONS */
.btn {
    padding: 12px 25px;
    margin: 10px;
    border: none;
    border-radius: 25px;
    background: black;
    color: white;
    cursor: pointer;
    transition: 0.3s;
}

.btn:hover {
    background: white;
    color: black;
}

/* SECTIONS */
section {
    padding: 60px 10%;
}

h2 {
    margin-bottom: 20px;
}

/* GRID */
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 25px;
}

/* CARD */
.card {
    background: #1e293b;
    padding: 20px;
    border-radius: 15px;
    transition: transform 0.3s;
}

.card:hover {
    transform: translateY(-10px);
}

/* IMAGE STYLE */
.project-img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 10px;
    margin-top: 15px;
    border: 2px solid #7c3aed;
}

/* SKILLS */
.skills span {
    display: inline-block;
    margin: 5px;
    padding: 8px 12px;
    background: #7c3aed;
    border-radius: 20px;
}

/* FOOTER */
footer {
    text-align: center;
    padding: 20px;
    background: #020617;
}
</style>
</head>

<body>

<header>
    <h1>Nombuso Nkosi</h1>
    <p>Virtual Assistant | Operations & Data Specialist</p>

    <!-- WhatsApp -->
    <a href="https://wa.me/27670663275" target="_blank">
        <button class="btn">Hire Me on WhatsApp</button>
    </a>

    <!-- CV -->
    <a href="Nombuso_Nkosi_CV.pdf" download>
        <button class="btn">Download CV</button>
    </a>
</header>

<section>
    <h2>👩🏽‍💼 About Me</h2>
    <p>
        I help businesses stay organised, efficient, and data-driven through
        admin support, operations management, and reporting solutions.
    </p>
</section>

<section>
    <h2>📊 Projects</h2>
    <div class="grid">

        <div class="card">
            <h3>WFM Dashboard</h3>
            <p>Excel dashboard tracking SLA, AHT, and performance trends.</p>
            <img src="images/dashboard.png" class="project-img">
        </div>

        <div class="card">
            <h3>Operations SOP</h3>
            <p>Workflow systems and documentation to improve efficiency.</p>
            <img src="images/sop.png" class="project-img">
        </div>

        <div class="card">
            <h3>Virtual Assistant Work</h3>
            <p>Email management, scheduling, and admin support samples.</p>
            <img src="images/va.png" class="project-img">
        </div>

    </div>
</section>

<section>
    <h2>📞 Contact</h2>
    <p>Email: nombuso@gmail.com</p>
    <p>Phone: 067 066 3275</p>
</section>

<footer>
    <p>© 2026 Nombuso Nkosi | Built with 💜</p>
</footer>

</body>
</html>
