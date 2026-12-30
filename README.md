<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>S.N. EDUCATION CLASSES — Student App</title>
  <style>
    :root {
      --bg: #f1f5f9;
      --surface: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --primary: #2563eb;
      --primary-dark: #3730a3;
      --whatsapp: #16a34a;
      --notice-bg: #fef9c3;
      --notice-border: #fde047;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); }
    .app { max-width: 480px; margin: 0 auto; min-height: 100vh; background: var(--bg); padding-bottom: 32px; }

    /* Hero Card */
    .hero {
      background: linear-gradient(135deg, #2563eb 0%, #4338ca 100%);
      color: #fff;
      border-radius: 0 0 24px 24px;
      padding: 22px 18px 0;
      box-shadow: 0 10px 25px rgba(37, 99, 235, 0.22);
      overflow: hidden;
    }
    .hero h1 { margin: 0; font-size: 1.65rem; line-height: 1.15; letter-spacing: 0.3px; }
    .meta { margin-top: 10px; font-size: 0.88rem; line-height: 1.45; color: #e0e7ff; }
    .actions { display: flex; align-items: center; gap: 10px; margin-top: 16px; }
    .call-btn {
      background: #fff; color: #0f172a; text-decoration: none;
      padding: 10px 18px; border-radius: 999px; font-weight: 700; font-size: 0.95rem;
      display: inline-flex; align-items: center; gap: 8px;
    }
    .wa-btn {
      width: 44px; height: 44px; border-radius: 12px; background: var(--whatsapp);
      color: #fff; text-decoration: none; display: inline-flex; align-items: center; justify-content: center;
      font-weight: 800; font-size: 1.1rem;
    }

    /* Segmented Tabs inside Hero bottom */
    .nav-bar {
      margin-top: 18px;
      background: var(--primary-dark);
      padding: 8px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }
    .nav-btn {
      border: 0; border-radius: 10px; padding: 11px 10px;
      font-weight: 700; font-size: 0.9rem; cursor: pointer;
      background: transparent; color: #e0e7ff;
    }
    .nav-btn.active { background: #fff; color: #0f172a; }

    .content { padding: 14px; }

    /* Notice Card */
    .notice {
      background: var(--notice-bg);
      border: 1px solid var(--notice-border);
      border-radius: 16px;
      padding: 16px;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.05);
    }
    .notice-top { display: flex; gap: 12px; align-items: flex-start; }
    .megaphone {
      width: 38px; height: 38px; border-radius: 10px; background: #fef08a;
      display: flex; align-items: center; justify-content: center; font-size: 1.2rem; flex-shrink: 0;
    }
    .notice h2 { margin: 0; font-size: 1.05rem; line-height: 1.3; }
    .notice p { margin: 6px 0 0; font-size: 0.9rem; line-height: 1.45; color: #334155; }
    .enquiry-btn {
      margin-top: 14px; width: 100%; border: 0; border-radius: 12px;
      padding: 13px; background: #4338ca; color: #fff;
      font-weight: 700; font-size: 0.98rem; cursor: pointer;
    }

    /* Feature Grid */
    .grid { margin-top: 14px; display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .tile {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: 16px; padding: 18px 14px; text-align: center;
      cursor: pointer; box-shadow: 0 2px 6px rgba(15, 23, 42, 0.04);
    }
    .tile-icon {
      width: 44px; height: 44px; margin: 0 auto 10px; border-radius: 12px;
      background: #eff6ff; color: var(--primary);
      display: flex; align-items: center; justify-content: center; font-size: 1.25rem; font-weight: 800;
    }
    .tile-title { font-weight: 800; font-size: 0.98rem; }
    .tile-sub { margin-top: 4px; font-size: 0.82rem; color: var(--muted); }

    /* Sub-panels */
    .panel {
      display: none; margin-top: 14px; background: var(--surface);
      border: 1px solid var(--border); border-radius: 16px; padding: 16px;
    }
    .panel.show { display: block; }
    .panel h3 { margin: 0 0 10px; font-size: 1.05rem; }
    .item { padding: 10px 0; border-top: 1px solid var(--border); font-size: 0.9rem; }
    .item:first-of-type { border-top: 0; }
    .row { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 8px; }
    .pill {
      border: 1px solid var(--border); background: #f8fafc; color: var(--text);
      padding: 7px 12px; border-radius: 999px; font-size: 0.85rem; cursor: pointer; font-weight: 600;
    }
    .pill.selected { background: var(--primary); color: #fff; border-color: var(--primary); }
    input, select {
      width: 100%; padding: 10px 12px; border-radius: 10px;
      border: 1px solid #cbd5e1; margin-top: 8px; font-size: 0.92rem;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="hero">
      <h1>S.N. EDUCATION<br/>CLASSES</h1>
      <div class="meta">
        <strong>Director: Abunasar</strong> &nbsp;|&nbsp; 📍 Chhedi Chowk, Kusha (छेदी चौक कुसहा), Post Majgama, PS Kasba, Purnia, Bihar 854330
      </div>
      <div class="actions">
        <a class="call-btn" href="tel:7320098010">📞 7320098010</a>
        <a class="wa-btn" href="https://wa.me/917320098010?text=Namaste%20S.N.%20Education%20Classes%2C%20admission%20enquiry." target="_blank" rel="noopener" aria-label="WhatsApp">WA</a>
      </div>

      <div class="nav-bar">
        <button class="nav-btn active" id="tab-home" onclick="switchMain('home')">🏠 Home / Batches (बैच)</button>
        <button class="nav-btn" id="tab-notes" onclick="switchMain('notes')">📄 Notes &amp; PDFs (नोट्स)</button>
      </div>
    </div>

    <div class="content">
      <div id="home-view">
        <div class="notice">
          <div class="notice-top">
            <div class="megaphone">📢</div>
            <div>
              <h2>नया सत्र नामांकन जारी (Admissions Open — BSEB 2027 Board)</h2>
              <p>बिहार बोर्ड कक्षा 10वीं (Matric) एवं कक्षा 12वीं कला संकाय (Intermediate Arts) की नियमित ऑफलाइन कक्षाएँ, साप्ताहिक OMR टेस्ट व डाउट क्लास।</p>
            </div>
          </div>
          <button class="enquiry-btn" onclick="openPanel('enquiry')">Enquiry करें →</button>
        </div>

        <div class="grid">
          <div class="tile" onclick="openPanel('bilingual')">
            <div class="tile-icon">📖</div>
            <div class="tile-title">Hindi &amp; English</div>
            <div class="tile-sub">द्विभाषी नोट्स व पढ़ाई</div>
          </div>
          <div class="tile" onclick="openPanel('omr')">
            <div class="tile-icon">◉</div>
            <div class="tile-title">OMR Practice</div>
            <div class="tile-sub">साप्ताहिक ऑब्जेक्टिव टेस्ट</div>
          </div>
          <div class="tile" onclick="openPanel('sets')">
            <div class="tile-icon">☰</div>
            <div class="tile-title">2-Column Sets</div>
            <div class="tile-sub">बोर्ड मॉडल पेपर सेट</div>
          </div>
          <div class="tile" onclick="openPanel('focus')">
            <div class="tile-icon">👤</div>
            <div class="tile-title">Personal Focus</div>
            <div class="tile-sub">डाउट समाधान व मार्गदर्शन</div>
          </div>
        </div>

        <div class="panel" id="panel-bilingual">
          <h3>Hindi &amp; English — द्विभाषी नोट्स</h3>
          <div class="item">Class 12th Arts: History, Geography, Political Science, Economics, Hindi &amp; English.</div>
          <div class="item">Class 10th Matric: Social Science, Science, Mathematics, Hindi &amp; English.</div>
        </div>

        <div class="panel" id="panel-omr">
          <h3>OMR Practice — Quick Objective</h3>
          <div class="item">प्रश्न: बिहार में कुल कितने प्रमंडल हैं?</div>
          <div class="row">
            <button class="pill" onclick="answerOMR(this, false)">7</button>
            <button class="pill" onclick="answerOMR(this, true)">9</button>
            <button class="pill" onclick="answerOMR(this, false)">11</button>
          </div>
          <div class="item" id="omr-feedback">विकल्प चुनें।</div>
        </div>

        <div class="panel" id="panel-sets">
          <h3>2-Column Sets — बोर्ड मॉडल पेपर</h3>
          <div class="item">70 और 100 प्रश्न वाले Objective sets + 2-mark व 5-mark उत्तर कुंजी।</div>
        </div>

        <div class="panel" id="panel-focus">
          <h3>Personal Focus — डाउट समाधान</h3>
          <div class="item">कमज़ोर विषयों पर अलग से रिवीजन और Director Abunasar के मार्गदर्शन में टेस्ट विश्लेषण।</div>
        </div>

        <div class="panel" id="panel-enquiry">
          <h3>Admission Enquiry</h3>
          <input id="st-name" type="text" placeholder="छात्र का नाम (Student Name)" />
          <select id="st-class">
            <option value="BSEB Class 10th (Matric)">BSEB Class 10th (Matric)</option>
            <option value="BSEB Class 12th (Arts)">BSEB Class 12th (Arts)</option>
          </select>
          <button class="enquiry-btn" onclick="sendWhatsAppEnquiry()">WhatsApp पर Enquiry भेजें</button>
        </div>
      </div>

      <div class="panel" id="notes-view">
        <h3>Notes &amp; PDFs (नोट्स)</h3>
        <div class="item"><strong>History Chapter Notes:</strong> Modern India, comparative tables &amp; mnemonics.</div>
        <div class="item"><strong>Geography &amp; Polity:</strong> Map work, definitions &amp; 2-column question banks.</div>
        <div class="item"><strong>OMR Sheets:</strong> 70 &amp; 100 question printable practice formats.</div>
      </div>
    </div>
  </div>

  <script>
    function switchMain(mode) {
      const isHome = mode === 'home';
      document.getElementById('tab-home').classList.toggle('active', isHome);
      document.getElementById('tab-notes').classList.toggle('active', !isHome);
      document.getElementById('home-view').style.display = isHome ? 'block' : 'none';
      document.getElementById('notes-view').classList.toggle('show', !isHome);
    }
    function openPanel(name) {
      document.querySelectorAll('#home-view .panel').forEach(p => p.classList.remove('show'));
      const target = document.getElementById('panel-' + name);
      if (target) {
        target.classList.add('show');
        target.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      }
    }
    function answerOMR(
