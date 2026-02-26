# SFS-Webpage-prompt-for-Base-44-2026.02.26A
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Site &amp; Flight Services | Drone Mapping &amp; GPS Machine Control Alberta</title>
  <meta name="description" content="Drone mapping and GPS machine control for Alberta earthworks contractors, oil and gas crews, and land developers." />
  <style>
    :root{
      --ink:#111;
      --text:#333;
      --muted:#666;
      --line:#efefef;
      --bg:#fff;
      --soft:#f7f7f7;
      --btn:#111;
      --btnHover:#222;
      --radius:14px;
      --radiusBtn:4px;
      --max:1100px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji","Segoe UI Emoji";
      color:var(--text);
      background:var(--bg);
      line-height:1.65;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
    }
    a{color:inherit}

    /* Header */
    header{
      position:sticky;
      top:0;
      z-index:10;
      background:rgba(255,255,255,.92);
      backdrop-filter:saturate(180%) blur(10px);
      border-bottom:1px solid rgba(0,0,0,.04);
      transition:padding .2s ease;
    }
    .nav{
      max-width:var(--max);
      margin:0 auto;
      padding:18px 20px;
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:16px;
    }
    .brand{
      font-weight:700;
      letter-spacing:-0.2px;
      color:var(--ink);
      white-space:nowrap;
    }
    .nav a.btn{
      text-decoration:none;
      display:inline-flex;
      align-items:center;
      justify-content:center;
      padding:12px 18px;
      border-radius:var(--radiusBtn);
      background:var(--btn);
      color:#fff;
      font-weight:600;
      border:1px solid rgba(0,0,0,.08);
      transition:background .15s ease, transform .15s ease;
    }
    .nav a.btn:hover{background:var(--btnHover)}

    /* Layout */
    .wrap{max-width:var(--max); margin:0 auto; padding:0 20px}
    section{padding:110px 0; border-top:1px solid var(--line)}
    section:first-of-type{border-top:none}

    /* Hero */
    .hero{
      padding:140px 0 160px;
      position:relative;
      overflow:hidden;
      border-top:none;
    }
    .hero::before{
      content:"";
      position:absolute;
      inset:-120px -120px auto -120px;
      height:520px;
      background-image:url('data:image/svg+xml;utf8,\
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="520" viewBox="0 0 1200 520">\
  <g fill="none" stroke="%23e9e9e9" stroke-width="1">\
    <path d="M-50 120 C 120 40, 240 70, 390 40 S 690 20, 820 70, 1020 40, 1250 80"/>\
    <path d="M-50 170 C 150 120, 260 130, 420 110 S 700 80, 860 130, 1040 110, 1250 150"/>\
    <path d="M-50 220 C 120 200, 250 170, 420 200 S 700 230, 850 170, 1030 220, 1250 210"/>\
    <path d="M-50 270 C 140 320, 260 280, 430 310 S 710 350, 870 290, 1040 330, 1250 300"/>\
    <path d="M-50 320 C 170 360, 280 350, 450 360 S 720 390, 900 360, 1060 380, 1250 360"/>\
    <path d="M-50 370 C 140 410, 280 410, 470 420 S 750 450, 920 420, 1080 440, 1250 420"/>\
  </g>\
</svg>');
      background-repeat:no-repeat;
      background-size:cover;
      opacity:.08; /* 5–8% target */
      pointer-events:none;
    }
    .heroInner{
      position:relative;
      display:flex;
      flex-direction:column;
      align-items:center;
      text-align:center;
      gap:0;
      max-width:720px;
      margin:0 auto;
    }
    h1{
      margin:0;
      font-size:clamp(40px, 5vw, 64px);
      line-height:1.1;
      letter-spacing:-0.5px;
      color:var(--ink);
      font-weight:800;
    }
    .sub{
      margin-top:28px;
      font-size:clamp(18px, 2.2vw, 22px);
      color:var(--muted);
      max-width:720px;
    }
    .micro{
      margin-top:24px;
      font-size:16px;
      color:var(--muted);
      font-weight:500;
    }
    .ctaRow{margin-top:40px; display:flex; flex-direction:column; align-items:center; gap:14px;}
    .cta{
      text-decoration:none;
      display:inline-flex;
      align-items:center;
      justify-content:center;
      padding:14px 28px;
      border-radius:var(--radiusBtn);
      background:var(--btn);
      color:#fff;
      font-weight:600;
      letter-spacing:.1px;
      border:1px solid rgba(0,0,0,.08);
      transition:background .15s ease, transform .15s ease;
      width:max-content;
      min-width:220px;
    }
    .cta:hover{background:var(--btnHover)}
    .compat{
      margin-top:10px;
      font-size:13px;
      color:#7a7a7a;
    }

    /* Headings */
    h2{
      margin:0 0 36px;
      font-size:clamp(28px, 3vw, 42px);
      line-height:1.2;
      font-weight:800;
      color:var(--ink);
      letter-spacing:-0.3px;
    }
    p{margin:0 0 14px}

    /* Punch section */
    .punch p{font-size:19px}

    /* Modern survey */
    .bullets{
      margin-top:18px;
      display:flex;
      flex-direction:column;
      gap:10px;
      color:var(--text);
      font-size:18px;
    }
    .bullets span{display:block}

    /* How it works */
    .steps{
      display:grid;
      grid-template-columns:repeat(3, 1fr);
      gap:28px;
      align-items:start;
      margin-top:10px;
    }
    .step{
      border:1px solid var(--line);
      border-radius:16px;
      padding:22px 20px;
      background:#fff;
    }
    .step h3{
      margin:0 0 10px;
      font-size:18px;
      color:var(--ink);
      letter-spacing:-0.2px;
    }
    .step p{margin:0; color:var(--text)}

    /* What you receive */
    .receive{
      display:grid;
      grid-template-columns: 1.2fr .8fr;
      gap:34px;
      align-items:start;
    }
    ul{
      margin:0;
      padding-left:18px;
      font-size:18px;
    }
    li{margin:10px 0}
    .receiveAside{
      border:1px solid var(--line);
      border-radius:16px;
      padding:18px 18px;
      background:#fff;
      color:var(--text);
    }
    .receiveAside strong{color:var(--ink)}

    /* Quote form */
    .quote{
      display:grid;
      grid-template-columns: 1fr 1.1fr;
      gap:34px;
      align-items:start;
    }
    .quote .hint{
      border:1px solid var(--line);
      border-radius:16px;
      padding:18px;
      background:#fff;
    }
    .hint ul{font-size:16px; margin-top:10px}
    form{
      border:1px solid var(--line);
      border-radius:16px;
      padding:22px;
      background:#fff;
    }
    label{display:block; font-size:13px; color:#555; margin:14px 0 6px}
    input, select, textarea{
      width:100%;
      padding:12px 12px;
      border-radius:10px;
      border:1px solid #ddd;
      font:inherit;
      background:#fff;
      outline:none;
    }
    textarea{min-height:120px; resize:vertical}
    .submit{
      margin-top:16px;
      width:100%;
      padding:14px 18px;
      border-radius:var(--radiusBtn);
      border:1px solid rgba(0,0,0,.08);
      background:var(--btn);
      color:#fff;
      font-weight:700;
      cursor:pointer;
      transition:background .15s ease;
    }
    .submit:hover{background:var(--btnHover)}
    .confirm{
      margin-top:12px;
      font-size:13px;
      color:#666;
    }

    /* Footer */
    footer{
      border-top:1px solid var(--line);
      padding:40px 0;
      color:#666;
      font-size:13px;
    }

    /* Subtle entrance motion */
    .reveal{opacity:0; transform:translateY(10px); transition:opacity .3s ease, transform .3s ease;}
    .reveal.on{opacity:1; transform:none;}

    /* Responsive */
    @media (max-width: 920px){
      .steps{grid-template-columns:1fr;}
      .receive{grid-template-columns:1fr;}
      .quote{grid-template-columns:1fr;}
      section{padding:80px 0;}
      .hero{padding:110px 0 120px;}
      .cta{min-width:100%;}
      .nav a.btn{padding:11px 14px;}
    }
  </style>
</head>
<body>
  <header id="header">
    <div class="nav">
      <div class="brand">Site &amp; Flight Services</div>
      <a class="btn" href="#quote">Request a Quote</a>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="wrap">
        <div class="heroInner">
          <h1 class="reveal">Precision on the Ground. Insight from Above.</h1>
          <div class="sub reveal">Drone mapping and GPS machine control for Alberta earthworks contractors, oil and gas crews, and land developers.</div>
          <div class="micro reveal">Digital from field to office. Direct from design to dirt.</div>
          <div class="ctaRow reveal">
            <a class="cta" href="#quote">Request a Quote →</a>
            <div class="compat">Fully compatible with Trimble and Topcon systems.</div>
          </div>
        </div>
      </div>
    </section>

    <section class="punch">
      <div class="wrap">
        <h2 class="reveal">Survey Has Evolved.</h2>
        <p class="reveal">Stakes and manual topo drawings built the past.</p>
        <p class="reveal">Digital capture and GPS machines build what’s next.</p>
      </div>
    </section>

    <section>
      <div class="wrap">
        <h2 class="reveal">Modern Survey. No Stakes Required.</h2>
        <p class="reveal">Site &amp; Flight Services replaces traditional survey workflows with drone mapping and digital machine control.</p>
        <p class="reveal">Drones capture accurate existing conditions and deliver clean surface models directly to the office.</p>
        <p class="reveal">Designs move digitally into GPS-enabled machines — eliminating repeated staking and manual layout.</p>
        <div class="bullets reveal">
          <span>No field clutter.</span>
          <span>No repeated staking.</span>
          <span>No manual topo transfers.</span>
          <span><strong>Just accurate, continuous production.</strong></span>
        </div>
      </div>
    </section>

    <section>
      <div class="wrap">
        <h2 class="reveal">How It Works</h2>
        <div class="steps">
          <div class="step reveal">
            <h3>1. Capture Existing Conditions</h3>
            <p>High-accuracy drone surveys produce clean surface models and measurable data that move instantly from site to office.</p>
          </div>
          <div class="step reveal">
            <h3>2. Translate Design Into Machines</h3>
            <p>Office designs are converted into machine-control-ready files and loaded directly into GPS-enabled equipment.</p>
          </div>
          <div class="step reveal">
            <h3>3. Support Throughout the Project</h3>
            <p>On-site coordination keeps machines calibrated, aligned, and building to design as work progresses.</p>
          </div>
        </div>
      </div>
    </section>

    <section>
      <div class="wrap">
        <h2 class="reveal">What You Receive</h2>
        <div class="receive">
          <div class="reveal">
            <ul>
              <li>Machine-control-ready LandXML surfaces</li>
              <li>Clean CAD files</li>
              <li>On-site coordination to keep machines calibrated and aligned</li>
              <li>Accurate volume reporting</li>
              <li>PDF as-builts documenting completed work with verified grade accuracy</li>
              <li>Secure online access to project data</li>
            </ul>
            <p style="margin-top:16px" class="reveal"><strong>Fully compatible with Trimble and Topcon systems.</strong></p>
            <p class="reveal">No formatting headaches. No guesswork in the cab. No back-and-forth revisions.</p>
          </div>
          <div class="receiveAside reveal">
            <p style="margin:0 0 10px"><strong>Built for production.</strong></p>
            <p style="margin:0">Calm, modern delivery — focused on usable outputs and on-site execution.</p>
          </div>
        </div>
      </div>
    </section>

    <section>
      <div class="wrap">
        <h2 class="reveal">The Shift Is Already Happening.</h2>
        <p class="reveal">The highest-performing sites are no longer relying on physical layout and delayed reporting.</p>
        <p class="reveal">They’re operating digitally — from drone capture to machine execution.</p>
        <p class="reveal">Site &amp; Flight Services helps crews operate at that level.</p>
      </div>
    </section>

    <section id="quote">
      <div class="wrap">
        <h2 class="reveal">Request a Quote</h2>
        <p class="reveal">Tell us about your project and anticipated start date.</p>
        <p class="reveal">We’ll provide a clear, straightforward quote and outline how Site &amp; Flight Services can support your build.</p>

        <div class="quote" style="margin-top:22px">
          <div class="hint reveal">
            <div style="font-weight:800; color:var(--ink); letter-spacing:-0.2px;">What we need</div>
            <ul>
              <li>Project type + location</li>
              <li>Approximate start date</li>
              <li>Scope in a few sentences</li>
            </ul>
          </div>

          <form class="reveal" onsubmit="event.preventDefault(); document.getElementById('confirm').style.display='block';">
            <label>Name</label>
            <input placeholder="Your name" required />

            <label>Company</label>
            <input placeholder="Company" />

            <label>Email</label>
            <input type="email" placeholder="you@company.com" required />

            <label>Phone</label>
            <input type="tel" placeholder="(###) ###-####" />

            <label>Project Type</label>
            <select required>
              <option value="" selected disabled>Select one</option>
              <option>Pipeline Inspection / Compliance</option>
              <option>Earthwork / Mass Grading</option>
              <option>Subdivision Development</option>
              <option>Machine Control Setup</option>
              <option>Volume Reporting</option>
              <option>As-Built Survey</option>
              <option>Other</option>
            </select>

            <label>Project Location</label>
            <input placeholder="City / area / legal description" />

            <label>Project Start Date</label>
            <input type="date" />

            <label>Brief Project Description</label>
            <textarea placeholder="Tell us what you’re building and what you need…"></textarea>

            <button class="submit" type="submit">Request My Quote →</button>
            <div id="confirm" class="confirm" style="display:none">
              <strong>Quote Request Received.</strong> We’ll review your project details and follow up shortly.
            </div>
          </form>
        </div>
      </div>
    </section>

    <footer>
      <div class="wrap">
        <div style="display:flex; flex-wrap:wrap; gap:10px; justify-content:space-between; align-items:center">
          <div>
            <div style="font-weight:700; color:#222">Site &amp; Flight Services</div>
            <div>Alberta, Canada</div>
            <div>Drone Mapping &amp; GPS Machine Control</div>
          </div>
          <div>© 2026 Site &amp; Flight Services</div>
        </div>
      </div>
    </footer>
  </main>

  <script>
    // Subtle reveal on scroll
    const els = Array.from(document.querySelectorAll('.reveal'));
    const io = new IntersectionObserver((entries)=>{
      entries.forEach(e=>{
        if(e.isIntersecting) e.target.classList.add('on');
      })
    },{threshold:0.12});
    els.forEach(el=>io.observe(el));

    // Header shrink (very subtle)
    const header = document.getElementById('header');
    let last = 0;
    window.addEventListener('scroll', ()=>{
      const y = window.scrollY || 0;
      if(y > 12 && last <= 12){
        header.style.padding = '0';
      }
      last = y;
    });
  </script>
</body>
</html>
