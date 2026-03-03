# Portfolio-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Muhammad Mohsin Hassan | Portfolio</title>
    <style>
        :root { --primary: #2563eb; --dark: #1e293b; --light: #f8fafc; }
        body { font-family: 'Inter', sans-serif; background: var(--light); color: var(--dark); margin: 0; line-height: 1.6; }
        .container { max-width: 850px; margin: 40px auto; background: white; padding: 40px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1); border-radius: 8px; }
        header { border-bottom: 2px solid var(--primary); padding-bottom: 20px; margin-bottom: 30px; }
        h1 { margin: 0; color: var(--primary); font-size: 2.5rem; }
        .contact { display: flex; gap: 15px; flex-wrap: wrap; margin-top: 10px; color: #64748b; font-size: 0.9rem; }
        h2 { border-left: 4px solid var(--primary); padding-left: 15px; text-transform: uppercase; font-size: 1.2rem; margin-top: 30px; }
        .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        .skill-tag { background: #e2e8f0; padding: 4px 12px; border-radius: 15px; font-size: 0.85rem; display: inline-block; margin: 3px; }
        .exp-item { margin-bottom: 20px; }
        .exp-title { font-weight: bold; display: flex; justify-content: space-between; }
        .date { color: var(--primary); font-size: 0.9rem; }
        @media (max-width: 600px) { .grid { grid-template-columns: 1fr; } .container { margin: 10px; padding: 20px; } }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Muhammad Mohsin Hassan</h1>
            <p><strong>BSIT Student & Python Developer</strong></p>
            <div class="contact">
                <span>📍 Tharushah, Sindh</span>
                <span>📧 mmohsinhassan892@gmail.com</span>
                <span>📞 0329-6748180</span>
            </div>
        </header>

        <section>
            <h2>Professional Summary</h2>
            <p>Motivated IT Student (BSIT 1st Year) with a focus on software development and computer operations. Experienced in Python programming and digital systems through internships at Sukkur IBA and volunteer leadership.</p>
        </section>

        <div class="grid">
            <section>
                <h2>Technical Skills</h2>
                <div class="skill-tag">Python (Basic-Intermediate)</div>
                <div class="skill-tag">MS Office</div>
                <div class="skill-tag">Data Entry</div>
                <div class="skill-tag">IT Support</div>
                <div class="skill-tag">Software Logic</div>
            </section>
            <section>
                <h2>Education</h2>
                <p><strong>BS in Information Technology</strong><br>
                University of Sindh - K.A.B.S.A.S<br>
                <span class="date">Starting January 2025</span></p>
            </section>
        </div>

        <section>
            <h2>Experience</h2>
            <div class="exp-item">
                <div class="exp-title"><span>Python Development Intern</span> <span class="date">2025 - 2026</span></div>
                <p><em>PITP - Sukkur IBA University</em></p>
                <ul>
                    <li>Completed hands-on training in programming logic and data handling.</li>
                    <li>Developed practical lab assignments using Python.</li>
                </ul>
            </div>
            <div class="exp-item">
                <div class="exp-title"><span>IT & Administrative Assistant</span> <span class="date">SEF</span></div>
                <ul>
                    <li>Maintained digital documentation and student records.</li>
                    <li>Provided hardware/software support to staff.</li>
                </ul>
            </div>
        </section>

        <section>
            <h2>Certifications</h2>
            <ul>
                <li><strong>Python Development Training</strong> - Sukkur IBA University</li>
                <li><strong>Pakistan Youth Leadership Initiative</strong> - British Council</li>
            </ul>
        </section>
    </div>
</body>
</html>
