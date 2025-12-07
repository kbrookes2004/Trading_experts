<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>AlphaTrade Academy — Trading Course</title>
  <meta name="description" content="AlphaTrade Academy — Professional trading course. Learn price action, risk management, and practical strategies with mentorship." />
  <meta name="theme-color" content="#0f1724" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg:#ffffff;
      --accent:#0f1724;
      --muted:#6b7280;
      --brand:#111827;
      --card:#fbfdff;
      --radius:12px;
      --max-width:1100px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      margin:0; background:var(--bg); color:var(--brand); -webkit-font-smoothing:antialiased;
      line-height:1.45;
      padding:32px 16px;
      display:flex;
      justify-content:center;
    }
    .wrap{width:100%; max-width:var(--max-width);}
    header{
      display:flex;
      justify-content:space-between;
      align-items:center;
      margin-bottom:28px;
    }
    .brand{display:flex; align-items:center; gap:12px}
    .logo{
      width:52px; height:52px; background:var(--accent); color:white; border-radius:10px;
      display:flex; align-items:center; justify-content:center; font-weight:800; font-size:18px;
    }
    .nav{display:flex; gap:16px; align-items:center}
    .btn{
      background:var(--accent); color:#fff; border:0; padding:10px 16px; border-radius:10px;
      font-weight:600; cursor:pointer;
    }
    main{display:grid; grid-template-columns:1fr 420px; gap:28px; align-items:start}
    @media (max-width:980px){ main{grid-template-columns:1fr;}}
    .hero{
      background: linear-gradient(180deg,#fff 0,#fbfdff 100%);
      border-radius:var(--radius); padding:28px; box-shadow:0 6px 24px rgba(16,24,40,0.06);
    }
    .kicker{color:var(--muted); font-weight:600; font-size:13px; text-transform:uppercase; letter-spacing:1px}
    .h1{font-size:30px; margin:10px 0 6px; line-height:1.05}
    .lead{color:var(--muted); margin-bottom:18px}
    .features{display:flex; gap:10px; flex-wrap:wrap; margin-bottom:18px}
    .chip{background:#f3f4f6; padding:8px 10px; border-radius:999px; font-weight:600; color:#111827; font-size:13px}
    .cta-row{display:flex; gap:12px; margin-top:8px}
    .price-tag{background:#111827;color:#fff;padding:12px 14px;border-radius:10px;font-weight:700}
    .bullet-list{display:grid; grid-template-columns:repeat(2, minmax(0,1fr)); gap:8px; margin-top:18px}
    @media (max-width:680px){ .bullet-list{grid-template-columns:1fr}}
    .bl-item{display:flex; gap:10px; align-items:flex-start}
    .dot{width:8px;height:8px;background:#111827;border-radius:50%;margin-top:6px}
    aside.card{
      background:var(--card); border-radius:var(--radius); padding:20px; box-shadow:0 6px 24px rgba(16,24,40,0.06);
      height:fit-content;
    }
    .module{margin-bottom:16px}
    h3{margin:0 0 8px; font-size:18px}
    .curriculum{display:grid; gap:10px}
    .curr-row{display:flex; justify-content:space-between; align-items:center; padding:10px; border-radius:8px; background:#fff; border:1px solid #f1f5f9}
    .small{font-size:13px; color:var(--muted)}
    .price-block{display:flex; gap:12px; align-items:center; margin-top:12px}
    .old{text-decoration:line-through;color:var(--muted); font-weight:600}
    .accent{color:var(--accent); font-weight:800}
    footer{margin-top:28px; color:var(--muted); font-size:13px; text-align:center}
    .testimonials{display:grid; gap:10px}
    .pill{background:#0f1724;color:white;padding:6px 10px;border-radius:999px;font-weight:700}
    /* modal */
    .modal-back{position:fixed; inset:0; background:rgba(2,6,23,0.45); display:none; align-items:center; justify-content:center; z-index:60}
    .modal{background:white; border-radius:12px; padding:22px; width:420px; max-width:94%; box-shadow:0 20px 50px rgba(2,6,23,0.4)}
    .field{display:flex; flex-direction:column; gap:6px; margin-bottom:10px}
    input[type="text"], input[type="email"]{padding:10px; border-radius:8px; border:1px solid #e6edf3}
    .muted{color:var(--muted)}
    .faq{margin-top:6px}
    .faq-item{padding:10px 0; border-bottom:1px dashed #f3f4f6}
    .legal{font-size:12px; color:var(--muted); margin-top:8px}
    .hero-logos{display:flex; gap:8px; margin-top:12px; flex-wrap:wrap}
    .logo-sm{background:#f3f4f6;padding:6px 10px;border-radius:8px; font-weight:700; font-size:13px}
    .center{text-align:center}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div class="logo">AT</div>
        <div>
          <div style="font-weight:800">AlphaTrade Academy</div>
          <div style="font-size:12px;color:var(--muted)">Practical trading skills & mentorship</div>
        </div>
      </div>
      <nav class="nav">
        <button class="btn" id="enrollBtn">Enroll Now</button>
      </nav>
    </header>

    <main>
      <section class="hero" aria-labelledby="hero-title">
        <div class="kicker">Live trading · proven process</div>
        <h1 class="h1" id="hero-title">Trading course for real markets — price action, risk, mindset</h1>
        <p class="lead">Learn repeatable strategies, professional risk management, and trade execution. Includes 8 modules, weekly group calls, and lifetime updates.</p>

        <div class="features">
          <div class="chip">8 modules</div>
          <div class="chip">Weekly live calls</div>
          <div class="chip">Private Discord</div>
          <div class="chip">30-day refund</div>
        </div>

        <div style="display:flex; align-items:center; gap:16px; flex-wrap:wrap">
          <div class="price-tag">$497</div>
          <div class="cta-row">
            <button class="btn" id="buyNow">Buy Course</button>
            <button class="btn" id="preview" style="background:#fff;border:1px solid #e6edf3;color:var(--brand)">View Curriculum</button>
          </div>
        </div>

        <div class="bullet-list" aria-hidden="false">
          <div class="bl-item"><div class="dot"></div><div><strong>Practical strategies</strong><div class="small">Actionable trade setups you can apply today</div></div></div>
          <div class="bl-item"><div class="dot"></div><div><strong>Risk-first approach</strong><div class="small">Position size, stop placement, and capital preservation</div></div></div>
          <div class="bl-item"><div class="dot"></div><div><strong>Mentorship</strong><div class="small">Weekly live Q&A and trade review sessions</div></div></div>
          <div class="bl-item"><div class="dot"></div><div><strong>Community</strong><div class="small">Private Discord group & trade alerts</div></div></div>
        </div>

        <div style="margin-top:16px">
          <div class="hero-logos">
            <div class="logo-sm">Small class sizes</div>
            <div class="logo-sm">Certificate</div>
            <div class="logo-sm">Lifetime access</div>
          </div>
        </div>

        <div style="margin-top:18px" class="legal">
          <strong>Disclaimer:</strong> Trading involves risk. This course provides educational content only and does not promise profits. See full terms below.
        </div>
      </section>

      <aside class="card" aria-labelledby="course-side-title">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div>
            <div style="font-size:12px;color:var(--muted)">Course</div>
            <div class="accent" id="course-side-title" style="font-size:20px">AlphaTrade — Foundations to Execution</div>
          </div>
          <div class="pill">Open Seats</div>
        </div>

        <div class="module" style="margin-top:12px">
          <h3>Curriculum snapshot</h3>
          <div class="curriculum" id="curriculum">
            <div class="curr-row"><div><strong>Module 1</strong> · Market Structure</div><div class="small">2 lessons</div></div>
            <div class="curr-row"><div><strong>Module 2</strong> · Price Action Setups</div><div class="small">5 lessons</div></div>
            <div class="curr-row"><div><strong>Module 3</strong> · Risk Management</div><div class="small">3 lessons</div></div>
            <div class="curr-row"><div><strong>Module 4</strong> · Execution & Psychology</div><div class="small">4 lessons</div></div>
          </div>

          <div class="price-block">
            <div class="old">$997</div>
            <div class="accent" style="font-size:18px">$497</div>
          </div>
        </div>

        <div class="module">
          <h3>What you get</h3>
          <ul style="margin:8px 0 0 18px; color:var(--muted)">
            <li>On-demand video lessons</li>
            <li>Weekly live group calls</li>
            <li>Private Discord & trade alerts</li>
            <li>Worksheets & templates</li>
          </ul>
        </div>

        <div class="module">
          <h3>Testimonials</h3>
          <div class="testimonials">
            <div style="font-weight:700">Maya R. — “Clear, practical, and the live calls were a game changer.”</div>
            <div style="font-weight:700">Alex T. — “Learned risk sizing — saved my account.”</div>
          </div>
        </div>

        <div class="module center">
          <button class="btn" id="enrollSide">Enroll — $497</button>
          <div style="margin-top:10px" class="small muted">Secure checkout · 30-day refund</div>
        </div>
      </aside>

      <!-- The rest of the page (below) will span full width -->
    </main>

    <!-- Full width sections -->
    <section style="margin-top:28px; background:transparent; padding:0">
      <div class="wrap" style="max-width:var(--max-width);">
        <div style="display:grid; grid-template-columns:1fr 1fr; gap:24px; align-items:start">
          <div>
            <h2 style="margin-top:0">Full curriculum</h2>
            <p class="muted">8 modules designed to take you from market structure basics to live trade execution.</p>

            <ol style="margin-top:12px; color:var(--muted)">
              <li><strong>Market structure & timeframes</strong> — identifying who is in control</li>
              <li><strong>Price action setups</strong> — entries, candlestick context, confirmation</li>
              <li><strong>Using indicators the right way</strong> — filters, not signals</li>
              <li><strong>Risk & trade management</strong> — position sizing, trailing stops, R:R</li>
              <li><strong>Execution & platform tactics</strong> — order types, execution psychology</li>
              <li><strong>Backtesting & edge validation</strong> — how to validate a strategy</li>
              <li><strong>Live trading sessions</strong> — watch and review real trades</li>
              <li><strong>Scaling & long-term plan</strong> — portfolio considerations</li>
            </ol>
          </div>

          <div>
            <h2>FAQ</h2>
            <div class="faq">
              <div class="faq-item"><strong>Who is this for?</strong><div class="muted">Traders who want a systematic, risk-first approach. Both beginners and intermediate traders.</div></div>
              <div class="faq-item"><strong>Do you promise profits?</strong><div class="muted">No. We provide education and frameworks. Trading involves risk and no outcome is guaranteed.</div></div>
              <div class="faq-item"><strong>Refunds?</strong><div class="muted">30-day full refund if you’ve completed less than 20% of course material. See our refund policy.</div></div>
              <div class="faq-item"><strong>Payment options?</strong><div class="muted">Card & Apple/Google Pay via Stripe (configure in dashboard).</div></div>
            </div>
          </div>
        </div>

        <div style="margin-top:26px; display:grid; gap:18px">
          <h2>Instructor</h2>
          <div style="display:flex; gap:12px; align-items:center">
            <div style="width:72px;height:72px;border-radius:12px;background:#f3f4f6;display:flex;align-items:center;justify-content:center;font-weight:800">JG</div>
            <div>
              <div style="font-weight:800">Jordan Grey — Lead instructor</div>
              <div class="muted">10+ years trading equities & FX. Focus: price action and risk management. No hype or get-rich promises.</div>
            </div>
          </div>
        </div>

        <div style="margin-top:22px; display:grid; gap:12px">
          <h2>Legal & Refunds</h2>
          <div class="muted">
            <p><strong>Disclaimer:</strong> Trading involves substantial risk and is not suitable for all investors. This course is for educational purposes only. AlphaTrade Academy and its affiliates do not guarantee profits or income. Past performance is not indicative of future results.</p>
            <p><strong>Refund policy:</strong> 30-day full refund available if less than 20% of the course content has been consumed. To request a refund, email <a href="mailto:support@alphatrade.example">support@alphatrade.example</a> within 30 days of purchase. Fraudulent requests will be denied.</p>
          </div>
        </div>

      </div>
    </section>

    <footer>
      © <span id="year"></span> AlphaTrade Academy · <span class="muted">All rights reserved · <a href="#" style="color:inherit">Terms</a> · <a href="#" style="color:inherit">Privacy</a></span>
    </footer>
  </div>

  <!-- Modal / Checkout (mock) -->
  <div class="modal-back" id="modal">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="checkout-title">
      <h3 id="checkout-title">Secure Checkout</h3>
      <p class="muted">Complete your order for <strong>AlphaTrade — Foundations</strong>. Price: <strong>$497</strong></p>

      <div id="errors" style="color:#b91c1c;margin-bottom:6px"></div>

      <div class="field">
        <label class="small">Full name</label>
        <input id="name" type="text" placeholder="Your full name" />
      </div>

      <div class="field">
        <label class="small">Email</label>
        <input id="email" type="email" placeholder="you@example.com" />
      </div>

      <!-- NOTE: Real card entry must use Stripe Elements or Checkout -->
      <div class="field">
        <label class="small">Card (mock)</label>
        <input id="card" type="text" placeholder="Card number (mock) 4242 4242 4242 4242" />
      </div>

      <div style="display:flex; gap:8px; justify-content:flex-end; margin-top:6px">
        <button class="btn" id="payBtn">Pay $497</button>
        <button class="btn" id="closeModal" style="background:#fff;border:1px solid #e6edf3;color:var(--brand)">Cancel</button>
      </div>

      <div class="legal" style="margin-top:8px">By purchasing you agree to the <a href="#" style="color:inherit">Terms</a>. No trading returns guaranteed.</div>
    </div>
  </div>

  <script>
    // small UI behavior + mock checkout
    document.getElementById('year').textContent = new Date().getFullYear();
    const modal = document.getElementById('modal');
    function openModal(){ modal.style.display = 'flex'; document.getElementById('name').focus(); }
    function closeModal(){ modal.style.display = 'none'; document.getElementById('errors').textContent = ''; }

    document.getElementById('buyNow').addEventListener('click', openModal);
    document.getElementById('enrollBtn').addEventListener('click', openModal);
    document.getElementById('preview').addEventListener('click', ()=>{ window.scrollTo({ top:400, behavior:'smooth' }); });
    document.getElementById('enrollSide').addEventListener('click', openModal);
    document.getElementById('closeModal').addEventListener('click', closeModal);

    document.getElementById('payBtn').addEventListener('click', async ()=>{
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const card = document.getElementById('card').value.trim();
      const err = document.getElementById('errors');

      if(!name || !email || !card){
        err.textContent = 'Please complete all fields.';
        return;
      }
      err.textContent = '';
      // MOCK: In production, call your backend to create a Payment Intent or use Stripe Checkout
      // Example: POST /create-payment-intent {amount:49700, currency:'usd', receipt_email: email}
      // then use stripe.confirmCardPayment(...)

      // Simulate success:
      err.style.color = 'green';
      err.textContent = 'Payment simulated successful. You will receive a confirmation email (mock).';
      setTimeout(()=> {
        closeModal();
        alert('Mock purchase complete — swap this to a real Stripe flow before going live.');
      }, 900);
    });

    // Accessibility: close modal on ESC
    window.addEventListener('keydown', (e)=>{
      if(e.key === 'Escape' && modal.style.display === 'flex') closeModal();
    });
  </script>
