<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simon Wachira — Software Developer</title>
  <meta name="description" content="Portfolio of Simon Wachira — Software Developer" />
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--muted:#94a3b8;--accent:#7c3aed;--glass:rgba(255,255,255,0.04)}
    [data-theme="light"]{--bg:#f8fafc;--card:#ffffff;--muted:#475569;--accent:#5b21b6;--glass:rgba(2,6,23,0.03)}
    *{box-sizing:border-box}
    body{font-family:Inter,system-ui,Segoe UI,Roboto,Arial;min-height:100vh;margin:0;background:linear-gradient(180deg,var(--bg),#071023);color:#e6eef8}
    .container{max-width:980px;margin:32px auto;padding:24px}
    header{display:flex;align-items:center;justify-content:space-between;gap:16px}
    .brand{display:flex;gap:16px;align-items:center}
    .avatar{width:72px;height:72px;border-radius:14px;background:linear-gradient(135deg,var(--accent),#1f6feb);display:flex;align-items:center;justify-content:center;font-weight:700;font-size:20px;color:white}
    h1{margin:0;font-size:22px}
    p.lead{margin:8px 0 0;color:var(--muted)}
    .actions{display:flex;gap:10px}
    .btn{background:var(--accent);border:none;color:white;padding:10px 14px;border-radius:10px;cursor:pointer;font-weight:600}
    .btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06)}
    main{display:grid;grid-template-columns:1fr 340px;gap:20px;margin-top:24px}
    .card{background:var(--card);padding:18px;border-radius:14px;box-shadow:0 6px 24px rgba(2,6,23,0.6)}
    .skills{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px}
    .chip{padding:6px 10px;border-radius:8px;background:var(--glass);font-weight:600;color:var(--muted);font-size:13px}
    .project{margin-top:12px}
    .project h3{margin:0 0 8px}
    footer{margin-top:24px;text-align:center;color:var(--muted);font-size:13px}

    /* Responsive */
    @media (max-width:900px){main{grid-template-columns:1fr} .avatar{width:64px;height:64px}}

    /* Modal */
    .modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(2,6,23,0.5)}
    .modal.open{display:flex}
    .modal-content{width:92%;max-width:480px;background:var(--card);padding:20px;border-radius:12px}
    .field{margin-top:12px}
    .muted{color:var(--muted)}
  </style>
</head>
<body data-theme="dark">
  <div class="container">
    <header>
      <div class="brand">
        <div class="avatar">SW</div>
        <div>
          <h1>Simon Wachira</h1>
          <p class="lead">Software Developer</p>
        </div>
      </div>
      <div class="actions">
        <button id="themeToggle" class="btn ghost">Toggle theme</button>
        <button id="downloadCv" class="btn">Download CV</button>
      </div>
    </header>

    <main>
      <section>
        <div class="card">
          <h2>About Me</h2>
          <p>I am a passionate software developer who loves building solutions that solve real problems. I enjoy learning and improving my skills every day.</p>

          <h3 style="margin-top:16px">Skills</h3>
          <div class="skills">
            <div class="chip">HTML</div>
            <div class="chip">CSS</div>
            <div class="chip">UI/UX (Figma)</div>
          </div>

          <div class="project card" style="margin-top:18px;padding:14px">
            <h3>Daraja API</h3>
            <p class="muted">A smart payment integration system designed to simplify mobile transactions using AI to predict user behavior, increase transaction efficiency, and improve user experience.</p>
            <p style="margin-top:8px;font-size:13px;color:var(--muted)">Role: Backend integration · API design · AI-assisted transaction insights</p>
            <div style="margin-top:12px;display:flex;gap:8px">
              <a class="btn" href="#" onclick="event.preventDefault();openModal()">Contact Me</a>
              <a class="btn ghost" href="#" onclick="event.preventDefault();alert('GitHub repo will be added soon')">View code</a>
            </div>
          </div>

        </div>

        <footer>
          <div class="muted">Built with ❤️ • Simon Wachira</div>
        </footer>
      </section>

      <aside>
        <div class="card">
          <h3>Contact</h3>
          <p class="muted">Email</p>
          <p style="margin:6px 0;font-weight:700">trancitypascal@gmail.com</p>

          <div style="margin-top:12px">
            <p class="muted">Phone</p>
            <p style="margin:6px 0">Hidden (click contact)</p>
          </div>

          <div style="margin-top:12px;display:flex;gap:8px">
            <a class="btn" href="#" onclick="event.preventDefault();openModal()">Contact Me</a>
          </div>
        </div>

        <div class="card" style="margin-top:12px">
          <h3>Download</h3>
          <p class="muted">CV / Resume</p>
          <div style="margin-top:10px">
            <a class="btn" id="dlBtn" href="#" onclick="event.preventDefault();alert('CV download placeholder — I can add a real CV file if you provide it')">Download CV</a>
          </div>
        </div>
      </aside>
    </main>

    <!-- Modal -->
    <div id="contactModal" class="modal" role="dialog" aria-modal="true" aria-hidden="true">
      <div class="modal-content">
        <h3>Contact Simon</h3>
        <p class="muted">Email</p>
        <p style="font-weight:700">trancitypascal@gmail.com</p>

        <div class="field">
          <button id="showPhone" class="btn ghost">Show WhatsApp number</button>
        </div>

        <div id="phoneWrap" class="field" style="display:none">
          <p class="muted">WhatsApp</p>
          <p style="font-weight:700">+254 768 172 910</p>
        </div>

        <div style="margin-top:12px;display:flex;justify-content:flex-end;gap:8px">
          <button class="btn ghost" onclick="closeModal()">Close</button>
        </div>
      </div>
    </div>

  </div>

  <script>
    const modal = document.getElementById('contactModal');
    function openModal(){ modal.classList.add('open'); modal.setAttribute('aria-hidden','false') }
    function closeModal(){ modal.classList.remove('open'); modal.setAttribute('aria-hidden','true') }
    document.getElementById('showPhone').addEventListener('click', ()=>{ document.getElementById('phoneWrap').style.display='block'; document.getElementById('showPhone').style.display='none' })

    document.getElementById('themeToggle').addEventListener('click', ()=>{
      const el = document.documentElement;
      const current = el.getAttribute('data-theme');
      el.setAttribute('data-theme', current==='light' ? 'dark' : 'light');
    })

    document.getElementById('downloadCv').addEventListener('click', ()=>{
      alert('If you provide a CV file I can add a real download link.');
    })

    // close modal on outside click
    modal.addEventListener('click', (e)=>{ if(e.target===modal) closeModal() })
  </script>
</body>
</html>
