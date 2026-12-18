# AI_ServiceCenter
AI_ServiceCenter
from pathlib import Path
import zipfile, textwrap, os

base = Path("/mnt/data/pitstoppulse-ai")
(base / "service-center").mkdir(parents=True, exist_ok=True)
(base / "css").mkdir(exist_ok=True)
(base / "js").mkdir(exist_ok=True)
(base / "assets").mkdir(exist_ok=True)
(base / ".github" / "workflows").mkdir(parents=True, exist_ok=True)

files = {}

files["index.html"] = r'''<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>PitStopPulse AI | Smarter Customer Follow-Ups for Auto Workshops</title>
  <meta name="description" content="Keep customers coming back with automated vehicle service reminders, WhatsApp follow-ups and booking workflows for garages and service centres.">
  <meta name="theme-color" content="#0B1728">
  <meta property="og:title" content="PitStopPulse AI | Every Customer. Every Service. Right on Time.">
  <meta property="og:description" content="AI-powered customer follow-up automation for automobile service centres and garages.">
  <meta property="og:type" content="website">
  <link rel="icon" href="assets/logo.svg" type="image/svg+xml">
  <link rel="stylesheet" href="css/style.css">
  <script defer src="js/script.js"></script>
</head>
<body>
  <div class="announcement">Built for independent garages, workshops and service centres <span>✦</span> Designed to bring customers back</div>
  <header class="site-header">
    <a class="brand" href="./" aria-label="PitStopPulse AI home">
      <img src="assets/logo.svg" alt="" width="42" height="42">
      <span>PitStopPulse <b>AI</b><small>EVERY CUSTOMER. EVERY SERVICE.</small></span>
    </a>
    <button class="menu-toggle" aria-expanded="false" aria-controls="main-nav" aria-label="Toggle navigation"><span></span><span></span><span></span></button>
    <nav id="main-nav" class="main-nav">
      <a href="#how-it-works">How it works</a><a href="#solutions">Solutions</a><a href="#guide">Free guide</a><a href="#faq">FAQs</a>
      <a class="button button-small" href="#contact">Book a free demo <span>↗</span></a>
    </nav>
  </header>

  <main>
    <section class="hero section-wrap">
      <div class="hero-copy">
        <div class="eyebrow"><i></i> CUSTOMER RETENTION, RE-ENGINEERED</div>
        <h1>Never lose a customer because you <em>forgot to follow up.</em></h1>
        <p class="hero-lede">PitStopPulse AI helps automobile workshops stay connected with customers through timely service reminders, smarter follow-ups and streamlined booking workflows.</p>
        <div class="hero-actions"><a class="button" href="#guide">Get the free guide <span>↓</span></a><a class="button button-ghost" href="#contact">Book a free demo <span>↗</span></a></div>
        <div class="hero-proof"><span class="proof-icon">✓</span><span>Practical workflows for busy workshop teams</span><span class="proof-dot">•</span><span>Built around your customer journey</span></div>
      </div>
      <div class="hero-visual" aria-label="Illustration of a vehicle service follow-up dashboard">
        <div class="orbit orbit-one"></div><div class="orbit orbit-two"></div>
        <div class="dashboard-card">
          <div class="dash-top"><span class="live-dot"></span> WORKSHOP PULSE <span class="dash-menu">•••</span></div>
          <div class="dash-title">Customer follow-ups <span class="status-pill">● LIVE CONCEPT</span></div>
          <div class="dash-stats"><div><small>Reminders queued</small><strong>128</strong><span class="up">↗ Planned follow-ups</span></div><div><small>Bookings to confirm</small><strong>24</strong><span class="teal-text">Next action</span></div></div>
          <div class="dash-divider"></div>
          <div class="activity-head">UPCOMING CUSTOMER TOUCHPOINTS <span>VIEW ALL</span></div>
          <div class="activity"><span class="avatar av1">RK</span><div><b>Rahul K.</b><small>Hatchback · Service reminder</small></div><time>Today</time></div>
          <div class="activity"><span class="avatar av2">SP</span><div><b>Shweta P.</b><small>Sedan · Follow-up due</small></div><time>Tomorrow</time></div>
          <div class="activity"><span class="avatar av3">AM</span><div><b>Arjun M.</b><small>SUV · Feedback request</small></div><time>Fri</time></div>
          <div class="dash-footer"><span>✦</span> Your customer journey, organised.</div>
        </div>
        <div class="floating-chip chip-top"><span>↗</span> Timely reminders</div><div class="floating-chip chip-bottom"><span>✓</span> Better follow-through</div>
      </div>
    </section>

    <section class="trust-strip"><div class="section-wrap trust-inner"><span>MADE FOR THE PEOPLE WHO KEEP INDIA MOVING</span><b>Independent garages</b><b>Multi-brand workshops</b><b>Service centres</b><b>Dealership teams</b></div></section>

    <section class="section-wrap problem-section">
      <div class="section-heading"><div class="eyebrow">THE EVERYDAY CHALLENGE</div><h2>Great service deserves a <em>great follow-up.</em></h2><p>When the workshop gets busy, customer communication can slip through the cracks.</p></div>
      <div class="problem-grid">
        <article class="problem-card"><span class="line-icon">◷</span><h3>Missed reminders</h3><p>Customers forget their next recommended service when there is no consistent follow-up.</p></article>
        <article class="problem-card"><span class="line-icon">↗</span><h3>Scattered conversations</h3><p>Important customer details get buried across notebooks, calls and chat threads.</p></article>
        <article class="problem-card"><span class="line-icon">◎</span><h3>Lost repeat business</h3><p>Without a simple process, opportunities to reconnect and earn trust can be missed.</p></article>
      </div>
    </section>

    <section id="how-it-works" class="dark-section">
      <div class="section-wrap">
        <div class="section-heading light-heading"><div class="eyebrow">SIMPLE BY DESIGN</div><h2>A smoother customer journey in <em>three steps.</em></h2><p>Start with a clear process. Add automation as your workshop grows.</p></div>
        <div class="steps-grid">
          <article class="step-card"><div class="step-number">01</div><div class="step-symbol">▤</div><h3>Organise customer details</h3><p>Keep customer, vehicle and service recommendation details together in a structured record.</p></article>
          <article class="step-card"><div class="step-number">02</div><div class="step-symbol">◉</div><h3>Plan timely follow-ups</h3><p>Prepare reminders based on manufacturer guidance, mileage, usage and advisor recommendations.</p></article>
          <article class="step-card"><div class="step-number">03</div><div class="step-symbol">↗</div><h3>Reconnect and book</h3><p>Send permission-based messages, respond to enquiries and guide customers towards a booking.</p></article>
        </div>
        <p class="disclaimer">Reminder timing is a planning aid, not a universal maintenance schedule. Always follow the vehicle manufacturer's guidance and a qualified service advisor's recommendation.</p>
      </div>
    </section>

    <section id="solutions" class="section-wrap solutions-section">
      <div class="section-heading"><div class="eyebrow">WORKSHOP AUTOMATION</div><h2>More time for the work. <em>Less chasing.</em></h2><p>Practical automation ideas designed around the way service businesses operate.</p></div>
      <div class="solutions-grid">
        <article class="solution-card featured"><span class="solution-icon">✦</span><div class="card-kicker">CUSTOMER COMMUNICATION</div><h3>WhatsApp service reminders</h3><p>Plan and send timely reminders for upcoming, recommended maintenance with customer permission.</p><a href="#contact">Explore this solution ↗</a></article>
        <article class="solution-card"><span class="solution-icon">↻</span><div class="card-kicker">FOLLOW-THROUGH</div><h3>Automated follow-ups</h3><p>Build a consistent process for post-service check-ins and future service opportunities.</p><a href="#contact">Explore this solution ↗</a></article>
        <article class="solution-card"><span class="solution-icon">▦</span><div class="card-kicker">SCHEDULING</div><h3>Appointment workflows</h3><p>Collect booking requests and help your team coordinate the next available appointment.</p><a href="#contact">Explore this solution ↗</a></article>
        <article class="solution-card"><span class="solution-icon">✧</span><div class="card-kicker">AI ASSISTANCE</div><h3>AI WhatsApp receptionist</h3><p>Handle common enquiries and collect details before handing complex requests to staff.</p><a href="#contact">Explore this solution ↗</a></article>
        <article class="solution-card"><span class="solution-icon">☆</span><div class="card-kicker">CUSTOMER EXPERIENCE</div><h3>Feedback and review requests</h3><p>Ask customers for feedback after service and route concerns to your team.</p><a href="#contact">Explore this solution ↗</a></article>
        <article class="solution-card"><span class="solution-icon">♧</span><div class="card-kicker">RETENTION</div><h3>Customer retention journeys</h3><p>Bring customer records, reminders and follow-up tasks into one repeatable process.</p><a href="#contact">Explore this solution ↗</a></article>
      </div>
    </section>

    <section id="guide" class="guide-section">
      <div class="section-wrap guide-layout">
        <div class="guide-copy"><div class="eyebrow">FREE WORKSHOP RESOURCE</div><h2>Turn service history into your <em>next customer conversation.</em></h2><p>Download the practical 90-Day Vehicle Service Reminder System and give your team a simple framework for organising follow-ups.</p>
          <ul class="check-list"><li>Customer and vehicle register template</li><li>90-day follow-up planning framework</li><li>Ready-to-adapt WhatsApp message templates</li><li>Weekly workshop checklist</li><li>Monthly performance scorecard</li></ul>
          <a class="button" href="assets/PitStopPulse_90_Day_Vehicle_Service_Reminder_System.pdf" download>Download the free guide <span>↓</span></a>
          <p class="asset-note">If the guide file is not included in this repository yet, add it to the <code>assets</code> folder using the filename shown above.</p>
        </div>
        <div class="guide-art"><div class="guide-glow"></div><div class="book-cover"><div class="book-brand">PITSTOPPULSE <b>AI</b></div><div class="book-line"></div><div class="book-title">THE 90-DAY<br><strong>VEHICLE SERVICE</strong><br>REMINDER SYSTEM</div><div class="book-car">▱</div><div class="book-bottom">A PRACTICAL WORKSHOP PLAYBOOK</div></div><div class="guide-stamp">FREE<br>GUIDE</div></div>
      </div>
    </section>

    <section class="section-wrap benefits-section">
      <div class="benefit-visual"><div class="benefit-ring">P<span>AI</span></div><div class="benefit-note"><b>Make follow-through a habit.</b><small>One clear process at a time.</small></div></div>
      <div class="benefit-copy"><div class="eyebrow">BUILT AROUND YOUR WORKSHOP</div><h2>Make every customer interaction <em>count.</em></h2><p>Automation should support your team, not add another complicated system to manage.</p>
        <div class="benefit-list"><div><span>01</span><p><b>Stay organised</b><small>Keep follow-up tasks visible and consistent.</small></p></div><div><span>02</span><p><b>Respond with confidence</b><small>Use clear, approved communication templates.</small></p></div><div><span>03</span><p><b>Build customer trust</b><small>Make it easier to keep customers informed.</small></p></div></div>
      </div>
    </section>

    <section class="audience-section"><div class="section-wrap audience-inner"><div><div class="eyebrow">WHO WE HELP</div><h2>Made for the <em>automotive ecosystem.</em></h2></div><div class="audience-tags"><span>Independent garages</span><span>Multi-brand workshops</span><span>Car service centres</span><span>Two-wheeler workshops</span><span>Tyre & battery shops</span><span>Detailing studios</span><span>Fleet maintenance teams</span><span>Dealership service teams</span></div></div></section>

    <section id="contact" class="section-wrap contact-section">
      <div class="contact-copy"><div class="eyebrow">LET'S TALK WORKSHOP GROWTH</div><h2>Ready to make follow-ups <em>easier?</em></h2><p>Tell us a little about your business. We'll use your enquiry to understand your workflow and discuss what could be automated.</p><div class="contact-points"><span>✓ No-obligation discovery conversation</span><span>✓ Practical ideas for your workshop</span><span>✓ Start small and scale when ready</span></div></div>
      <form id="lead-form" class="lead-form" novalidate>
        <h3>Request a free consultation</h3><p class="form-intro">Share your details and preferred contact information.</p>
        <div class="form-row"><label>Full name<input name="name" autocomplete="name" required placeholder="Your name"></label><label>Garage / business name<input name="business_name" required placeholder="Business name"></label></div>
        <div class="form-row"><label>WhatsApp number<input name="whatsapp" type="tel" autocomplete="tel" required placeholder="+91 98765 43210"></label><label>City<input name="city" autocomplete="address-level2" required placeholder="Your city"></label></div>
        <label>Business type<select name="business_type" required><option value="">Select your business</option><option>Independent garage</option><option>Multi-brand workshop</option><option>Car service centre</option><option>Two-wheeler workshop</option><option>Dealership</option><option>Tyre / battery shop</option><option>Fleet maintenance</option><option>Other</option></select></label>
        <label class="consent"><input type="checkbox" name="consent" required><span>I agree to be contacted about this enquiry and understand my details will be used to respond to my request.</span></label>
        <label class="consent optional"><input type="checkbox" name="marketing_consent"><span>I would also like to receive occasional product updates and offers. (Optional)</span></label>
        <button class="button form-submit" type="submit">Send my enquiry <span>→</span></button>
        <p id="form-status" class="form-status" role="status" aria-live="polite">Demo form: submissions are not stored until a backend endpoint is configured.</p>
      </form>
    </section>

    <section id="faq" class="faq-section"><div class="section-wrap faq-layout"><div><div class="eyebrow">GOOD QUESTIONS</div><h2>Clear answers. <em>Before you begin.</em></h2></div><div class="faq-list">
      <details><summary>Is the 90-day reminder schedule suitable for every vehicle?</summary><p>No. The 90-day framework is for planning customer follow-ups. Actual maintenance timing depends on manufacturer guidance, mileage, usage and service-advisor recommendations.</p></details>
      <details><summary>Do I need a large workshop to use automation?</summary><p>No. A small garage can begin with a simple customer register and a consistent follow-up routine, then add automation as needs grow.</p></details>
      <details><summary>Can reminders be sent through WhatsApp?</summary><p>Yes, using an appropriately configured WhatsApp Business Platform integration. Customers should have given the required permission, opt-outs must be respected and approved templates may be required.</p></details>
      <details><summary>Will the enquiry form contact you automatically?</summary><p>Not yet. The form is ready to connect to a backend endpoint. Until that endpoint is configured, the website will clearly tell visitors that their submission has not been sent.</p></details>
    </div></div></section>
  </main>

  <footer class="site-footer"><div class="section-wrap footer-main"><a class="brand footer-brand" href="./"><img src="assets/logo.svg" alt="" width="42" height="42"><span>PitStopPulse <b>AI</b><small>EVERY CUSTOMER. EVERY SERVICE.</small></span></a><p>Smarter customer communication for the people who keep vehicles moving.</p><a class="footer-cta" href="#contact">Let's improve your follow-up process ↗</a></div><div class="section-wrap footer-bottom"><span>© <span id="year"></span> PitStopPulse AI. All rights reserved.</span><span>Built for better customer connections.</span></div></footer>
</body>
</html>'''

files["service-center/index.html"] = r'''<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>PitStopPulse AI | Service Centre Automation</title>
  <meta name="description" content="Automated service reminders, customer follow-ups and booking workflows for automobile service centres.">
  <meta name="theme-color" content="#0B1728">
  <meta property="og:title" content="PitStopPulse AI | Service Centre Automation">
  <meta property="og:description" content="Every Customer. Every Service. Right on Time.">
  <meta property="og:type" content="website">
  <link rel="icon" href="../assets/logo.svg" type="image/svg+xml">
  <link rel="stylesheet" href="../css/style.css">
  <script defer src="../js/script.js"></script>
</head>
<body>
  <div class="announcement">AUTOMOTIVE CUSTOMER AUTOMATION <span>✦</span> PITSTOPPULSE AI</div>
  <header class="site-header">
    <a class="brand" href="../"><img src="../assets/logo.svg" alt="" width="42" height="42"><span>PitStopPulse <b>AI</b><small>EVERY CUSTOMER. EVERY SERVICE.</small></span></a>
    <button class="menu-toggle" aria-expanded="false" aria-controls="main-nav" aria-label="Toggle navigation"><span></span><span></span><span></span></button>
    <nav id="main-nav" class="main-nav"><a href="../#how-it-works">How it works</a><a href="../#solutions">Solutions</a><a href="../#guide">Free guide</a><a class="button button-small" href="../#contact">Book a free demo <span>↗</span></a></nav>
  </header>
  <main>
    <section class="hero section-wrap">
      <div class="hero-copy"><div class="eyebrow"><i></i> FOR AUTOMOBILE SERVICE CENTRES</div><h1>Every service visit can start your <em>next relationship.</em></h1><p class="hero-lede">Bring service reminders, customer follow-ups and appointment enquiries into a clear, repeatable workflow with PitStopPulse AI.</p><div class="hero-actions"><a class="button" href="../#guide">Get the free guide <span>↓</span></a><a class="button button-ghost" href="../#contact">Talk to us <span>↗</span></a></div><div class="hero-proof"><span class="proof-icon">✓</span><span>Practical automation for service teams</span></div></div>
      <div class="hero-visual"><div class="orbit orbit-one"></div><div class="orbit orbit-two"></div><div class="dashboard-card"><div class="dash-top"><span class="live-dot"></span> SERVICE CENTRE PULSE <span class="dash-menu">•••</span></div><div class="dash-title">Your follow-up workspace <span class="status-pill">WORKFLOW</span></div><div class="dash-stats"><div><small>Customer records</small><strong>—</strong><span class="up">Organised in one place</span></div><div><small>Next actions</small><strong>→</strong><span class="teal-text">Ready to plan</span></div></div><div class="dash-divider"></div><div class="activity-head">A CLEARER CUSTOMER JOURNEY</div><div class="activity"><span class="avatar av1">01</span><div><b>Service completed</b><small>Record vehicle and recommendation</small></div><time>Step 1</time></div><div class="activity"><span class="avatar av2">02</span><div><b>Follow-up planned</b><small>Use approved reminder timing</small></div><time>Step 2</time></div><div class="activity"><span class="avatar av3">03</span><div><b>Customer reconnected</b><small>Respond and coordinate booking</small></div><time>Step 3</time></div><div class="dash-footer"><span>✦</span> Every customer. Every service. Right on time.</div></div></div>
    </section>
    <section class="trust-strip"><div class="section-wrap trust-inner"><span>DESIGNED FOR</span><b>Independent garages</b><b>Multi-brand workshops</b><b>Dealerships</b><b>Fleet service teams</b></div></section>
    <section class="section-wrap problem-section"><div class="section-heading"><div class="eyebrow">YOUR WORKSHOP, MORE CONNECTED</div><h2>Don't let the next follow-up <em>get lost.</em></h2><p>Build a simple process to keep customer communication moving after every visit.</p></div><div class="problem-grid"><article class="problem-card"><span class="line-icon">◷</span><h3>Service reminders</h3><p>Plan customer reminders using service history and advisor recommendations.</p></article><article class="problem-card"><span class="line-icon">↗</span><h3>Booking enquiries</h3><p>Capture appointment requests and pass them to the right team member.</p></article><article class="problem-card"><span class="line-icon">☆</span><h3>Customer feedback</h3><p>Follow up after service and make it easier to hear what customers think.</p></article></div></section>
    <section class="guide-section"><div class="section-wrap guide-layout"><div class="guide-copy"><div class="eyebrow">FREE DOWNLOAD</div><h2>The 90-Day Vehicle Service <em>Reminder System.</em></h2><p>A practical framework to help your team organise customer and vehicle details, plan follow-ups and track activity.</p><ul class="check-list"><li>Customer and vehicle register</li><li>Follow-up planning framework</li><li>WhatsApp message templates</li><li>Weekly checklist and monthly scorecard</li></ul><a class="button" href="../assets/PitStopPulse_90_Day_Vehicle_Service_Reminder_System.pdf" download>Download the free guide <span>↓</span></a><p class="asset-note">Add the PDF to the assets folder to enable this download.</p></div><div class="guide-art"><div class="guide-glow"></div><div class="book-cover"><div class="book-brand">PITSTOPPULSE <b>AI</b></div><div class="book-line"></div><div class="book-title">THE 90-DAY<br><strong>VEHICLE SERVICE</strong><br>REMINDER SYSTEM</div><div class="book-car">▱</div><div class="book-bottom">A PRACTICAL WORKSHOP PLAYBOOK</div></div><div class="guide-stamp">FREE<br>GUIDE</div></div></div></section>
    <section class="section-wrap contact-section"><div class="contact-copy"><div class="eyebrow">START A CONVERSATION</div><h2>Let's make your service centre <em>more connected.</em></h2><p>Tell us about your workshop and the customer follow-up process you want to improve.</p><div class="contact-points"><span>✓ Start with one workflow</span><span>✓ Practical implementation discussion</span><span>✓ Grow at your own pace</span></div></div><form id="lead-form" class="lead-form" novalidate><h3>Request a free consultation</h3><p class="form-intro">We'll use these details to respond to your enquiry.</p><div class="form-row"><label>Full name<input name="name" required autocomplete="name" placeholder="Your name"></label><label>Garage / business name<input name="business_name" required placeholder="Business name"></label></div><div class="form-row"><label>WhatsApp number<input name="whatsapp" type="tel" required autocomplete="tel" placeholder="+91 98765 43210"></label><label>City<input name="city" required placeholder="Your city"></label></div><label>Business type<select name="business_type" required><option value="">Select business type</option><option>Car service centre</option><option>Independent garage</option><option>Multi-brand workshop</option><option>Dealership</option><option>Two-wheeler workshop</option><option>Fleet maintenance</option><option>Other</option></select></label><label class="consent"><input type="checkbox" name="consent" required><span>I agree to be contacted about this enquiry.</span></label><label class="consent optional"><input type="checkbox" name="marketing_consent"><span>Send me occasional product updates and offers (optional).</span></label><button class="button form-submit" type="submit">Send my enquiry <span>→</span></button><p id="form-status" class="form-status" role="status" aria-live="polite">Demo form: submissions are not stored until a backend endpoint is configured.</p></form></section>
    <section class="faq-section"><div class="section-wrap faq-layout"><div><div class="eyebrow">FAQ</div><h2>Good to <em>know.</em></h2></div><div class="faq-list"><details><summary>Is this a workshop management system?</summary><p>PitStopPulse AI focuses on customer communication and follow-up automation. It can complement your existing workshop processes.</p></details><details><summary>Can I start without automation software?</summary><p>Yes. Begin with the free planning guide and a consistent customer register. Integrations can be considered later.</p></details><details><summary>Are reminders sent automatically now?</summary><p>This website is an informational landing page. Live messaging and booking integrations require separate configuration and customer consent.</p></details></div></div></section>
  </main>
  <footer class="site-footer"><div class="section-wrap footer-main"><a class="brand footer-brand" href="../"><img src="../assets/logo.svg" alt="" width="42" height="42"><span>PitStopPulse <b>AI</b><small>EVERY CUSTOMER. EVERY SERVICE.</small></span></a><p>Smarter customer communication for automotive service businesses.</p><a class="footer-cta" href="../#contact">Let's talk ↗</a></div><div class="section-wrap footer-bottom"><span>© <span id="year"></span> PitStopPulse AI. All rights reserved.</span><a href="../">Main website</a></div></footer>
  </body></html>'''

files["css/style.css"] = r'''@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap');
:root{--navy:#0B1728;--navy2:#10243b;--teal:#16C5AD;--teal-dark:#079b89;--white:#fff;--grey:#F4F7FA;--ink:#14243a;--muted:#66758a;--line:#e5ebf0;--font:'DM Sans',Arial,sans-serif;--display:'Manrope','DM Sans',sans-serif}
*{box-sizing:border-box}html{scroll-behavior:smooth;scroll-padding-top:90px}body{margin:0;color:var(--ink);font-family:var(--font);font-size:15px;line-height:1.65;background:#fff}a{color:inherit;text-decoration:none}button,input,select{font:inherit}.section-wrap{width:min(1160px,calc(100% - 48px));margin-inline:auto}.announcement{height:34px;background:#07111f;color:#b7c4d2;text-align:center;font-size:10px;letter-spacing:1.25px;font-weight:700;padding:7px 12px}.announcement span{color:var(--teal);padding:0 9px}.site-header{height:82px;display:flex;align-items:center;justify-content:space-between;width:min(1160px,calc(100% - 48px));margin:auto;background:#fff;position:relative;z-index:10}.brand{display:flex;align-items:center;gap:10px;color:var(--navy);font-family:var(--display);font-size:17px;font-weight:800;line-height:1.1;letter-spacing:-.6px}.brand img{display:block}.brand b{color:var(--teal-dark)}.brand small{display:block;font:700 8px var(--font);letter-spacing:1.35px;color:#8793a2;margin-top:5px}.main-nav{display:flex;align-items:center;gap:32px;font-size:13px;font-weight:600;color:#536174}.main-nav>a:not(.button):hover{color:var(--teal-dark)}.button{display:inline-flex;align-items:center;justify-content:center;gap:20px;padding:14px 21px;border-radius:7px;background:var(--teal);color:#05221f;font-size:13px;font-weight:800;border:1px solid var(--teal);box-shadow:0 8px 24px #16c5ad24;transition:.2s transform,.2s box-shadow}.button:hover{transform:translateY(-2px);box-shadow:0 12px 28px #16c5ad40}.button span{font-size:17px}.button-small{padding:10px 15px;gap:12px}.button-ghost{background:transparent;color:var(--navy);border-color:#d5dee6;box-shadow:none}.button-ghost:hover{border-color:var(--teal);box-shadow:none}.menu-toggle{display:none;background:none;border:0;padding:8px}.menu-toggle span{width:23px;height:2px;background:var(--navy);display:block;margin:5px}
.hero{display:grid;grid-template-columns:1.05fr .95fr;align-items:center;gap:45px;padding-top:70px;padding-bottom:86px;min-height:610px}.eyebrow{font-size:10px;letter-spacing:1.7px;font-weight:800;color:#0c9d8c;display:flex;align-items:center;gap:9px}.eyebrow i{width:7px;height:7px;background:var(--teal);border-radius:50%;box-shadow:0 0 0 5px #16c5ad20}.hero h1,.section-heading h2,.guide-copy h2,.benefit-copy h2,.audience-inner h2,.contact-copy h2,.faq-layout h2{font:800 clamp(38px,5vw,59px)/1.12 var(--display);letter-spacing:-2.7px;color:var(--navy);margin:21px 0}.hero h1 em,.section-heading h2 em,.guide-copy h2 em,.benefit-copy h2 em,.audience-inner h2 em,.contact-copy h2 em,.faq-layout h2 em{font-style:normal;color:var(--teal-dark)}.hero-lede{max-width:540px;font-size:16px;line-height:1.8;color:#637185}.hero-actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:28px}.hero-proof{display:flex;align-items:center;gap:9px;flex-wrap:wrap;margin-top:30px;color:#778496;font-size:11px;font-weight:600}.proof-icon{width:19px;height:19px;display:grid;place-items:center;background:#e1faf5;color:#078b7c;border-radius:50%;font-weight:900}.proof-dot{color:#c3cbd3}.hero-visual{height:450px;position:relative;display:grid;place-items:center}.hero-visual:before{content:"";position:absolute;width:370px;height:370px;border-radius:50%;background:radial-gradient(circle,#d8f8f2 0,#effbf9 46%,transparent 70%)}.orbit{position:absolute;border:1px solid #b9eee5;border-radius:50%;transform:rotate(-22deg)}.orbit-one{width:440px;height:250px}.orbit-two{width:400px;height:320px;transform:rotate(40deg)}.dashboard-card{z-index:1;width:min(430px,100%);padding:23px;background:#fff;border:1px solid #e6edf0;border-radius:15px;box-shadow:0 24px 65px #12243b20;transform:rotate(-2deg)}.dash-top{font-size:9px;letter-spacing:1.4px;color:#8290a0;font-weight:800}.live-dot{display:inline-block;width:7px;height:7px;background:var(--teal);border-radius:50%;margin-right:7px}.dash-menu{float:right;letter-spacing:2px}.dash-title{font:800 17px var(--display);margin:18px 0 15px;color:var(--navy)}.status-pill{float:right;font:700 8px var(--font);letter-spacing:.7px;color:#079b89;background:#e7faf6;border-radius:20px;padding:5px 7px;margin-top:3px}.dash-stats{display:grid;grid-template-columns:1fr 1fr;gap:12px}.dash-stats>div{background:#f5f8fa;border-radius:8px;padding:13px}.dash-stats small,.dash-stats strong,.dash-stats span{display:block}.dash-stats small{color:#7e8a99;font-size:10px}.dash-stats strong{font:800 28px var(--display);color:var(--navy);margin:3px 0}.dash-stats span{font-size:9px}.up{color:#079b89}.teal-text{color:#079b89}.dash-divider{height:1px;background:#edf1f4;margin:17px 0}.activity-head{font-size:8px;font-weight:800;letter-spacing:1px;color:#8995a3;margin-bottom:8px}.activity-head span{float:right;color:#079b89}.activity{display:flex;align-items:center;gap:10px;padding:9px 0;border-bottom:1px solid #f0f3f5}.avatar{width:30px;height:30px;border-radius:9px;display:grid;place-items:center;font-size:9px;font-weight:800}.av1{background:#e5f8f4;color:#079b89}.av2{background:#fff0df;color:#b87925}.av3{background:#eaf0ff;color:#536cb1}.activity div{flex:1}.activity b,.activity small{display:block}.activity b{font-size:10px;color:#24364a}.activity small{font-size:9px;color:#8793a1}.activity time{font-size:9px;color:#8491a0}.dash-footer{font-size:9px;color:#82909f;padding-top:13px}.dash-footer span{color:var(--teal-dark)}.floating-chip{position:absolute;z-index:2;background:#fff;border:1px solid #e8eef1;border-radius:8px;padding:10px 13px;box-shadow:0 10px 25px #13263c18;font-size:10px;font-weight:800;color:#405065}.floating-chip span{color:#0caa96;margin-right:6px}.chip-top{top:53px;right:-5px}.chip-bottom{bottom:46px;left:-12px}.trust-strip{background:#f6f9fb;border-block:1px solid #edf1f3}.trust-inner{display:flex;align-items:center;justify-content:space-between;gap:20px;min-height:77px;flex-wrap:wrap}.trust-inner span{font-size:9px;letter-spacing:1.2px;color:#8a97a4;font-weight:800}.trust-inner b{font:700 11px var(--display);color:#667487}.problem-section,.solutions-section{padding-top:105px;padding-bottom:105px}.section-heading{text-align:center;max-width:700px;margin:0 auto 45px}.section-heading h2,.guide-copy h2,.benefit-copy h2,.audience-inner h2,.contact-copy h2,.faq-layout h2{font-size:clamp(32px,4vw,44px);letter-spacing:-1.8px;margin:14px 0}.section-heading p,.guide-copy>p,.benefit-copy>p,.contact-copy>p{color:#718094;line-height:1.8}.problem-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}.problem-card{padding:27px 26px;border:1px solid var(--line);border-radius:10px;background:#fff;transition:.2s}.problem-card:hover,.solution-card:hover{transform:translateY(-4px);box-shadow:0 16px 35px #10243b0d}.line-icon,.solution-icon{width:43px;height:43px;border-radius:11px;background:#e7faf6;color:#079b89;display:grid;place-items:center;font-size:22px}.problem-card h3,.solution-card h3,.step-card h3{font:800 17px var(--display);color:var(--navy);margin:19px 0 7px}.problem-card p,.solution-card p,.step-card p{font-size:13px;color:#788596;line-height:1.75;margin:0}.dark-section{background:var(--navy);padding:100px 0;color:white;overflow:hidden;position:relative}.dark-section:before{content:"";position:absolute;width:600px;height:600px;border:1px solid #ffffff0b;border-radius:50%;right:-230px;top:-230px;box-shadow:0 0 0 55px #ffffff05,0 0 0 110px #ffffff03}.light-heading h2{color:white}.light-heading p{color:#a7b4c3}.light-heading{position:relative}.light-heading .eyebrow{justify-content:center}.steps-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;position:relative}.step-card{padding:26px;border:1px solid #ffffff19;border-radius:10px;background:#ffffff08;position:relative}.step-number{font:800 11px var(--display);color:var(--teal);letter-spacing:1px}.step-symbol{font-size:28px;color:var(--teal);margin:22px 0 5px}.step-card h3{color:#fff;margin:8px 0}.step-card p{color:#a8b5c4}.disclaimer{font-size:10px;color:#8292a4;text-align:center;margin:28px 0 0}.solutions-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.solution-card{border:1px solid var(--line);border-radius:10px;padding:25px;transition:.2s;background:white}.solution-card.featured{background:#f0fbf9;border-color:#d0f3eb}.solution-icon{font-size:20px}.card-kicker{font-size:8px;font-weight:800;letter-spacing:1.2px;color:#0c9d8c;margin-top:20px}.solution-card h3{margin:7px 0 9px}.solution-card a{display:inline-block;margin-top:17px;font-size:11px;font-weight:800;color:#079b89}.guide-section{background:#f1f8f7;padding:88px 0;overflow:hidden}.guide-layout{display:grid;grid-template-columns:1.1fr .9fr;align-items:center;gap:65px}.guide-copy h2{max-width:580px}.guide-copy>p{max-width:530px}.check-list{padding:0;list-style:none;margin:23px 0 27px;display:grid;gap:10px;color:#4f6073;font-size:13px}.check-list li:before{content:"✓";color:#079b89;font-weight:900;margin-right:10px}.asset-note{font-size:10px!important;color:#8996a4!important;margin-top:13px}.asset-note code{background:#e1ecea;padding:2px 5px;border-radius:4px}.guide-art{height:370px;display:grid;place-items:center;position:relative}.guide-glow{position:absolute;width:320px;height:320px;background:#d0f4eb;border-radius:50%;filter:blur(1px)}.book-cover{z-index:1;width:230px;height:310px;background:linear-gradient(145deg,#0b1728,#173b50);border-radius:5px 13px 13px 5px;box-shadow:19px 20px 35px #0b17283b;padding:25px 22px;color:white;transform:rotate(5deg);position:relative;overflow:hidden}.book-cover:after{content:"";position:absolute;width:210px;height:210px;border:1px solid #16c5ad55;border-radius:50%;right:-105px;bottom:-85px;box-shadow:0 0 0 20px #16c5ad0c,0 0 0 40px #16c5ad0c}.book-brand{font:800 9px var(--display);letter-spacing:1px}.book-brand b{color:var(--teal)}.book-line{height:2px;background:var(--teal);width:35px;margin:24px 0}.book-title{font:500 16px/1.55 var(--display);letter-spacing:1px}.book-title strong{font-weight:800;color:var(--teal)}.book-car{font-size:56px;color:#a4dcd2;margin-top:15px;transform:scaleX(1.6)}.book-bottom{position:absolute;bottom:23px;font-size:7px;letter-spacing:1.5px;color:#a8bac7}.guide-stamp{position:absolute;z-index:2;right:12%;top:25px;background:var(--teal);color:#06221e;width:67px;height:67px;border-radius:50%;display:grid;place-content:center;text-align:center;font-size:10px;line-height:1.2;font-weight:900;transform:rotate(12deg)}.benefits-section{padding:105px 0;display:grid;grid-template-columns:.9fr 1.1fr;gap:80px;align-items:center}.benefit-visual{height:340px;border-radius:15px;background:linear-gradient(140deg,#0b1728,#163a4a);position:relative;display:grid;place-items:center;overflow:hidden}.benefit-visual:before,.benefit-visual:after{content:"";position:absolute;border:1px solid #16c5ad55;border-radius:50%;width:300px;height:300px}.benefit-visual:after{width:390px;height:390px}.benefit-ring{z-index:1;width:155px;height:155px;border-radius:50%;display:grid;place-items:center;border:2px solid var(--teal);font:800 54px var(--display);color:white;box-shadow:0 0 45px #16c5ad30}.benefit-ring span{font-size:16px;color:var(--teal);margin-top:-52px}.benefit-note{position:absolute;bottom:20px;left:20px;color:white;z-index:2}.benefit-note b,.benefit-note small{display:block}.benefit-note small{color:#9eafbd;font-size:11px}.benefit-copy>p{max-width:500px}.benefit-list{margin-top:25px}.benefit-list>div{display:flex;gap:17px;padding:13px 0;border-bottom:1px solid var(--line)}.benefit-list>div>span{font:800 11px var(--display);color:#0aa28f;padding-top:4px}.benefit-list p{margin:0}.benefit-list b,.benefit-list small{display:block}.benefit-list b{font-size:13px;color:var(--navy)}.benefit-list small{font-size:11px;color:#8290a0;margin-top:3px}.audience-section{background:#f6f9fb;padding:72px 0}.audience-inner{display:grid;grid-template-columns:.8fr 1.2fr;gap:50px;align-items:center}.audience-inner h2{margin-bottom:0}.audience-tags{display:flex;flex-wrap:wrap;gap:10px}.audience-tags span{border:1px solid #e0e8ed;border-radius:30px;background:white;padding:9px 14px;font-size:11px;color:#56667a;font-weight:700}.contact-section{padding:105px 0;display:grid;grid-template-columns:.85fr 1.15fr;gap:70px;align-items:start}.contact-copy h2{max-width:450px}.contact-points{display:grid;gap:12px;margin-top:25px;color:#647489;font-size:12px}.contact-points span: first-letter{color:#079b89}.lead-form{padding:30px;border:1px solid var(--line);border-radius:13px;box-shadow:0 15px 45px #0b17280b}.lead-form h3{font:800 20px var(--display);margin:0;color:var(--navy)}.form-intro{font-size:11px;color:#8793a1;margin:5px 0 22px}.lead-form>label,.form-row label{display:grid;gap:6px;font-size:10px;font-weight:800;color:#45566b;margin-bottom:14px}.form-row{display:grid;grid-template-columns:1fr 1fr;gap:12px}.lead-form input:not([type=checkbox]),.lead-form select{width:100%;border:1px solid #dfe7ec;border-radius:6px;padding:12px;font-size:12px;color:#28394e;background:white;outline:none}.lead-form input:focus,.lead-form select:focus{border-color:var(--teal);box-shadow:0 0 0 3px #16c5ad20}.consent{display:flex!important;grid-template-columns:16px 1fr!important;align-items:start;gap:9px!important;font-size:10px!important;font-weight:500!important;line-height:1.5;color:#6d7b8d!important}.consent input{margin:2px 0 0;accent-color:#079b89}.optional{margin-top:-4px}.form-submit{width:100%;cursor:pointer;margin-top:4px}.form-status{font-size:10px;color:#8592a0;margin:12px 0 0}.form-status.error{color:#b34a42}.form-status.success{color:#078b7c}.faq-section{background:#f7f9fb;padding:90px 0}.faq-layout{display:grid;grid-template-columns:.8fr 1.2fr;gap:70px}.faq-layout h2{max-width:330px}.faq-list details{border-bottom:1px solid #dfe6eb;padding:17px 0}.faq-list summary{cursor:pointer;font-size:13px;font-weight:800;color:#23364b;list-style:none;position:relative;padding-right:28px}.faq-list summary::-webkit-details-marker{display:none}.faq-list summary:after{content:"+";position:absolute;right:2px;top:-3px;font-size:20px;color:#079b89}.faq-list details[open] summary:after{content:"−"}.faq-list p{font-size:12px;color:#758396;line-height:1.8;max-width:650px}.site-footer{background:#091523;color:#fff;padding:42px 0 0}.footer-main{display:flex;align-items:center;gap:35px;padding-bottom:35px}.footer-brand{color:white;min-width:210px}.footer-brand small{color:#7e8c9c}.footer-main>p{font-size:11px;color:#95a4b4;max-width:300px;margin:0}.footer-cta{margin-left:auto;color:var(--teal);font-size:11px;font-weight:800}.footer-bottom{border-top:1px solid #ffffff16;min-height:54px;display:flex;align-items:center;justify-content:space-between;color:#738294;font-size:10px}.footer-bottom a{color:#9eacb9}.reveal{opacity:0;transform:translateY(14px);transition:opacity .6s ease,transform .6s ease}.reveal.visible{opacity:1;transform:none}
@media(max-width:900px){.hero{gap:20px;grid-template-columns:1fr 1fr}.hero h1{font-size:46px}.main-nav{gap:17px}.benefits-section{gap:40px}.contact-section{gap:35px}.trust-inner{justify-content:center;padding:18px 0}.trust-inner span{width:100%;text-align:center}}
@media(max-width:700px){.section-wrap,.site-header{width:min(100% - 36px,560px)}.site-header{height:72px}.menu-toggle{display:block}.main-nav{display:none;position:absolute;top:68px;left:0;right:0;background:white;padding:18px;border:1px solid var(--line);border-radius:10px;box-shadow:0 15px 35px #0b17281c;align-items:stretch;gap:17px}.main-nav.open{display:flex;flex-direction:column}.main-nav .button{align-self:flex-start}.hero{grid-template-columns:1fr;padding-top:55px;padding-bottom:55px;gap:10px}.hero h1{font-size:clamp(39px,11vw,52px);letter-spacing:-2px}.hero-lede{font-size:14px}.hero-visual{height:390px;margin-top:10px}.dashboard-card{width:calc(100% - 12px);padding:17px}.chip-top{right:0;top:17px}.chip-bottom{left:0;bottom:20px}.trust-inner{gap:13px}.trust-inner b{font-size:10px}.problem-section,.solutions-section{padding:70px 0}.section-heading{margin-bottom:30px}.problem-grid,.steps-grid,.solutions-grid{grid-template-columns:1fr}.problem-card{padding:22px}.dark-section{padding:72px 0}.step-card{padding:22px}.guide-section{padding:65px 0}.guide-layout{grid-template-columns:1fr;gap:20px}.guide-copy h2,.benefit-copy h2,.contact-copy h2,.faq-layout h2,.audience-inner h2{font-size:36px}.guide-art{height:330px}.benefits-section{padding:70px 0;grid-template-columns:1fr;gap:35px}.benefit-visual{height:270px}.audience-inner{grid-template-columns:1fr;gap:25px}.audience-section{padding:60px 0}.contact-section{padding:70px 0;grid-template-columns:1fr;gap:30px}.lead-form{padding:22px}.form-row{grid-template-columns:1fr;gap:0}.faq-section{padding:65px 0}.faq-layout{grid-template-columns:1fr;gap:20px}.footer-main{display:grid;grid-template-columns:1fr;gap:15px}.footer-cta{margin-left:0}.footer-bottom{gap:12px;flex-wrap:wrap;padding:15px 0}.announcement{font-size:8px;letter-spacing:.8px}.brand{font-size:15px}.brand img{width:38px;height:38px}}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}*,*:before,*:after{animation-duration:.01ms!important;transition-duration:.01ms!important}.reveal{opacity:1;transform:none}}
'''

files["js/script.js"] = r'''/* PitStopPulse AI - static site interactions.
   Configure window.PITSTOPPULSE_CONFIG.formEndpoint to enable real submissions.
   The endpoint must accept JSON POST requests and enforce server-side validation. */
(() => {
  const config = window.PITSTOPPULSE_CONFIG || {};
  const menuButton = document.querySelector('.menu-toggle');
  const nav = document.querySelector('.main-nav');

  if (menuButton && nav) {
    menuButton.addEventListener('click', () => {
      const isOpen = nav.classList.toggle('open');
      menuButton.setAttribute('aria-expanded', String(isOpen));
    });
    nav.querySelectorAll('a').forEach(link => link.addEventListener('click', () => {
      nav.classList.remove('open');
      menuButton.setAttribute('aria-expanded', 'false');
    }));
  }

  const year = document.getElementById('year');
  if (year) year.textContent = new Date().getFullYear();

  const form = document.getElementById('lead-form');
  const status = document.getElementById('form-status');
  if (form && status) {
    form.addEventListener('submit', async event => {
      event.preventDefault();
      status.className = 'form-status';
      if (!form.reportValidity()) {
        status.textContent = 'Please complete the required fields and consent checkbox.';
        status.classList.add('error');
        return;
      }

      const endpoint = typeof config.formEndpoint === 'string' ? config.formEndpoint.trim() : '';
      if (!endpoint) {
        status.textContent = 'Your enquiry has NOT been sent or saved. The website owner must configure a secure form endpoint first.';
        status.classList.add('error');
        return;
      }

      const data = Object.fromEntries(new FormData(form).entries());
      data.consent = form.elements.consent.checked;
      data.marketing_consent = form.elements.marketing_consent.checked;
      data.source = 'PitStopPulse AI website';
      data.page = window.location.pathname;
      data.submitted_at = new Date().toISOString();

      const submitButton = form.querySelector('button[type="submit"]');
      submitButton.disabled = true;
      submitButton.textContent = 'Sending…';
      try {
        const response = await fetch(endpoint, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(data)
        });
        if (!response.ok) throw new Error(`Request failed (${response.status})`);
        status.textContent = 'Thank you. Your enquiry has been submitted successfully.';
        status.classList.add('success');
        form.reset();
      } catch (error) {
        status.textContent = 'We could not submit your enquiry. Please try again later or contact the business directly.';
        status.classList.add('error');
      } finally {
        submitButton.disabled = false;
        submitButton.innerHTML = 'Send my enquiry <span>→</span>';
      }
    });
  }

  if ('IntersectionObserver' in window && !window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    const targets = document.querySelectorAll('.problem-card,.step-card,.solution-card,.guide-copy,.benefit-copy,.lead-form,.faq-list details');
    targets.forEach(el => el.classList.add('reveal'));
    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
          observer.unobserve(entry.target);
        }
      });
    }, { threshold: 0.12 });
    targets.forEach(el => observer.observe(el));
  }
})();
'''

files["assets/logo.svg"] = r'''<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" role="img" aria-labelledby="title"><title id="title">PitStopPulse AI logo</title><defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#16C5AD"/><stop offset="1" stop-color="#078D80"/></linearGradient></defs><rect width="64" height="64" rx="17" fill="#0B1728"/><path d="M13 37h8l5-13h14l5 13h6l-4 10H17z" fill="none" stroke="url(#g)" stroke-width="3.2" stroke-linejoin="round"/><path d="M25 24l-3 9m17-9 3 9M16 37h33" stroke="#16C5AD" stroke-width="2.4" stroke-linecap="round"/><circle cx="22" cy="46" r="3.3" fill="#16C5AD"/><circle cx="43" cy="46" r="3.3" fill="#16C5AD"/><path d="M10 16h12m-6-6v12M44 12h10m-5-5v10" stroke="#16C5AD" stroke-width="2" stroke-linecap="round" opacity=".75"/></svg>'''

files[".github/workflows/deploy.yml"] = r'''name: Deploy PitStopPulse AI to GitHub Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: true

jobs:
  build-and-deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Validate required project files
        shell: bash
        run: |
          set -euo pipefail
          required=(
            "index.html"
            "service-center/index.html"
            "css/style.css"
            "js/script.js"
            "assets/logo.svg"
          )
          for file in "${required[@]}"; do
            if [[ ! -f "$file" ]]; then
              echo "::error::Required file missing: $file"
              exit 1
            fi
          done
          echo "All required website files are present."

      - name: Configure GitHub Pages
        uses: actions/configure-pages@v5

      - name: Upload website artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: "."

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
'''

files["README.md"] = r'''# PitStopPulse AI — GitHub Pages Website

Premium responsive static landing page for PitStopPulse AI.

## Project structure

```text
pitstoppulse-ai/
├── index.html
├── service-center/
│   └── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   ├── logo.svg
│   └── PitStopPulse_90_Day_Vehicle_Service_Reminder_System.pdf  # add your real PDF
└── .github/
    └── workflows/
        └── deploy.yml
```

## 1. Create the GitHub repository

1. Sign in at https://github.com.
2. Create a repository named `pitstoppulse-ai` (or use your existing repository).
3. For a public GitHub Pages project site, choose **Public**. Private-repository Pages availability depends on your GitHub plan and organization settings.
4. Do not initialize with a README if you plan to push this complete project folder.

## 2. Upload and commit

Extract the ZIP. Upload the *contents* of the `pitstoppulse-ai` folder to the repository root, preserving the `.github/workflows` directory.

Commit to the `main` branch. The workflow runs automatically on every push to `main`.

You can also use Git locally:

```bash
git init
git branch -M main
git add .
git commit -m "Build PitStopPulse AI landing page"
git remote add origin https://github.com/YOUR-USERNAME/pitstoppulse-ai.git
git push -u origin main
```

Replace `YOUR-USERNAME` and the repository name with your actual values. If the repository already has Git history, clone it first and copy these files into the cloned folder instead of running `git init`.

## 3. Enable GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **GitHub Actions**.
4. Open the **Actions** tab.
5. Wait for **Deploy PitStopPulse AI to GitHub Pages** to complete successfully.
6. Open the deployment URL shown in the workflow summary or Settings → Pages.

The workflow uses the official GitHub Pages actions, least-privilege permissions, and the `github-pages` deployment environment.

## 4. Expected public URLs

For a repository named `pitstoppulse-ai`:

- Main page: `https://YOUR-USERNAME.github.io/pitstoppulse-ai/`
- Service centre page: `https://YOUR-USERNAME.github.io/pitstoppulse-ai/service-center/`

If you use a repository named `YOUR-USERNAME.github.io`, the root URL is `https://YOUR-USERNAME.github.io/` and the service-centre page is `https://YOUR-USERNAME.github.io/service-center/`.

Replace `YOUR-USERNAME` with your GitHub username. These are URL formats, not a claim that the site is already published.

## 5. Add the PDF lead magnet

The website links to:

`assets/PitStopPulse_90_Day_Vehicle_Service_Reminder_System.pdf`

Add your actual PDF with that exact filename to the `assets` directory, then commit and push. This package intentionally does **not** create a fake PDF. Until you add the real file, the download link will lead to a missing-file response.

## 6. Configure the enquiry form backend

The form is intentionally honest by default. It does not save or transmit leads until a backend endpoint is configured.

To enable it, add this before `js/script.js` in both HTML files (or set it in a small site configuration script):

```html
<script>
  window.PITSTOPPULSE_CONFIG = {
    formEndpoint: "https://YOUR-SECURE-BACKEND-ENDPOINT"
  };
</script>
<script defer src="js/script.js"></script>
```

For `service-center/index.html`, use `../js/script.js` as already included. The endpoint must accept JSON `POST`, validate all fields and consent server-side, protect against spam, and use HTTPS. Configure CORS to allow your GitHub Pages origin. Do not put API keys or private credentials in this public JavaScript.

Suggested future backend: n8n webhook, serverless function, or a form provider. For n8n, use the Production URL and add server-side validation, rate limiting and consent logging. A public webhook URL is not a substitute for spam protection.

## 7. Deployment behaviour

- Push to `main` → GitHub Actions validates files and deploys to GitHub Pages.
- GitHub Actions → Settings → Pages must be set to **GitHub Actions**.
- `workflow_dispatch` also allows manual deployment from the Actions tab.
- No Vercel, Emergent, n8n or paid hosting is required to publish these static pages.

## 8. Troubleshooting

### Workflow fails with Pages permission error
Check Settings → Actions → General → Workflow permissions and ensure the repository allows GitHub Actions to run. The workflow declares `pages: write` and `id-token: write`.

### 404 at the service-centre page
Use the trailing slash URL `/service-center/`. Confirm `service-center/index.html` is at the repository root's `service-center` directory.

### CSS or JavaScript does not load
Do not move the files out of `css/` or `js/`. The service-centre page uses `../css/style.css` and `../js/script.js` so it works under a project-site subpath.

### PDF download returns 404
Upload the real PDF to `assets/PitStopPulse_90_Day_Vehicle_Service_Reminder_System.pdf` and push again.

### Workflow does not start
Confirm the default branch is `main`, the workflow file is committed at `.github/workflows/deploy.yml`, and Actions are enabled for the repository.

## 9. Privacy and messaging notes

Only contact people who have provided the required permission. Keep marketing consent separate and optional. Respect opt-outs. WhatsApp Business Platform template approval and messaging charges may apply. The 90-day guide is a follow-up planning framework, not a universal vehicle maintenance schedule; use manufacturer guidance, mileage/usage and qualified service-advisor recommendations.
'''

for rel, content in files.items():
    p = base / rel
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(content, encoding="utf-8")

zip_path = Path("/mnt/data/PitStopPulseAI_GitHubPages_Starter.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in base.rglob("*"):
        if p.is_file():
            z.write(p, Path("pitstoppulse-ai") / p.relative_to(base))

print("Created project files:")
for rel in files:
    print(f" - {rel}")
print(f"\nZIP: {zip_path} ({zip_path.stat().st_size:,} bytes)")
print("Note: The PDF lead magnet is intentionally not included because the actual PDF was not supplied in this request.")
