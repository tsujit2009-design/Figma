# Ex08 Event Registration Web Application
## Date:

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```css
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ex 09 - Event Registration</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Arial, sans-serif;
    }

    body {
      background: #f4f5f7;
      padding: 24px 16px;
      display: flex;
      justify-content: center;
      align-items: flex-start;
      min-height: 100vh;
    }

    .screens-wrapper {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 24px;
      max-width: 1360px;
    }

    .phone-col {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
    }

    .screen-label {
      font-size: 13px;
      color: #888;
      margin-bottom: 6px;
      padding-left: 4px;
    }

    /* Mobile Frame */
    .phone {
      width: 280px;
      height: 570px;
      background: #ffffff;
      border: 8px solid #111;
      border-radius: 34px;
      box-shadow: 0 14px 30px rgba(0, 0, 0, 0.18);
      overflow: hidden;
      position: relative;
      display: flex;
      flex-direction: column;
    }

    /* Header Image */
    .header-img {
      width: 100%;
      max-height: 58px;
      object-fit: contain;
      background: rgba(233, 244, 251, 0.9);
      padding: 6px 8px;
      display: block;
      position: relative;
      z-index: 3;
    }

    /* Decorative SVG Background Layer */
    .bg-svg {
      position: absolute;
      bottom: 0;
      left: 0;
      width: 100%;
      pointer-events: none;
      z-index: 1;
    }

    /* ================= SCREEN 1: HOME PAGE ================= */
    .home-screen {
      background:
        radial-gradient(circle at 85% 18%, rgba(0, 174, 239, 0.22), transparent 35%),
        radial-gradient(circle at 15% 32%, rgba(0, 174, 239, 0.14), transparent 30%),
        linear-gradient(180deg, #dff4ff 0%, #ffffff 58%, #f4dcc8 80%, #5c1c0b 100%);
      justify-content: space-between;
      text-align: center;
    }

    .home-content {
      padding: 10px 18px 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 13px;
      position: relative;
      z-index: 2;
    }

    .emblem-img {
      width: 118px;
      height: 118px;
      object-fit: contain;
      background: #ffffff;
      border-radius: 10px;
      padding: 4px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
    }

    .home-title {
      color: #1b2cc1;
      font-size: 16px;
      font-weight: 800;
      letter-spacing: 0.4px;
    }

    .btn-red {
      width: 132px;
      padding: 10px 0;
      background: #f01414;
      color: #111;
      font-weight: 800;
      font-size: 13px;
      border: 1.5px solid #9e0b0b;
      border-radius: 3px;
      cursor: pointer;
      box-shadow: 0 3px 6px rgba(0, 0, 0, 0.25);
    }

    .btn-red:hover {
      background: #cc0e0e;
      color: #fff;
    }

    .home-footer {
      height: 120px;
      display: flex;
      align-items: flex-end;
      justify-content: center;
      padding-bottom: 10px;
      position: relative;
      z-index: 2;
      color: #ffcf70;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 1px;
      text-shadow: 0 1px 3px rgba(0, 0, 0, 0.8);
    }

    /* ================= SCREEN 2: EVENTS PAGE ================= */
    .events-screen {
      background:
        linear-gradient(135deg, #a8e8f5 0%, #d4bef2 32%, #ffffff 68%, #f3e8ff 100%);
      padding: 32px 22px 0;
      justify-content: space-between;
    }

    .events-content {
      position: relative;
      z-index: 2;
    }

    .events-heading {
      text-align: center;
      color: #e01e4a;
      font-size: 15px;
      font-weight: 800;
      margin-bottom: 24px;
    }

    .event-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 17px;
      padding-left: 6px;
    }

    .event-list li {
      font-size: 12px;
      font-weight: 700;
      color: #2c4a9e;
      display: flex;
      align-items: center;
      gap: 10px;
      cursor: pointer;
    }

    .event-list li:hover {
      color: #e01e4a;
    }

    .event-list li span {
      color: #111;
      font-size: 13px;
    }

    /* ================= SCREEN 3: EVENT REGISTRATION ================= */
    .register-screen {
      background: linear-gradient(155deg, #f7d6e6 0%, #fff4e3 50%, #d9f3ff 100%);
      padding: 24px 18px 14px;
      justify-content: space-between;
    }

    .register-content {
      position: relative;
      z-index: 2;
    }

    .form-heading {
      color: #6a1b9a;
      font-size: 13.5px;
      font-weight: 800;
    }

    .form-sub {
      font-size: 10px;
      color: #555;
      margin-bottom: 12px;
    }

    .reg-form {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .reg-form input {
      width: 74%;
      padding: 7px 10px;
      border: none;
      border-radius: 3px;
      background: rgba(255, 255, 255, 0.94);
      font-size: 10.5px;
      color: #222;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
      outline: none;
    }

    .reg-form .spacer {
      height: 12px;
    }

    .form-btn-wrap {
      margin-top: 10px;
      display: flex;
      justify-content: center;
    }

    .form-btn-wrap .btn-red {
      width: 96px;
      padding: 7px 0;
      font-size: 10.5px;
    }

    /* ================= SCREEN 4: CONTACT / THANK YOU ================= */
    .contact-screen {
      background: linear-gradient(180deg, #d7effa 0%, #eaf7fd 58%, #f5a045 84%, #c93b52 100%);
      justify-content: space-between;
      text-align: center;
    }

    .thankyou-content {
      padding: 28px 20px 10px;
      position: relative;
      z-index: 2;
    }

    .thankyou-content h2 {
      font-size: 20px;
      font-weight: 800;
      color: #111;
      margin-bottom: 14px;
    }

    .thankyou-content p {
      font-size: 13px;
      font-weight: 600;
      color: #222;
      line-height: 1.45;
    }

    .contact-box {
      padding: 14px 10px 14px;
      position: relative;
      z-index: 2;
      background: linear-gradient(180deg, rgba(190, 52, 72, 0.25) 0%, rgba(160, 35, 55, 0.85) 100%);
      color: #ffe899;
      font-size: 10.5px;
      line-height: 1.45;
    }

    .contact-box h3 {
      color: #3be858;
      font-size: 14px;
      font-weight: 800;
      margin-bottom: 4px;
      text-shadow: 0 1px 2px rgba(0, 0, 0, 0.6);
    }
  </style>
</head>
<body>
  <div class="screens-wrapper">

    <!-- SCREEN 1: HOME PAGE -->
    <div class="phone-col">
      <div class="screen-label">Home page</div>
      <div class="phone home-screen">
        <img src="logo.png" alt="Saveetha Header" class="header-img" />

        <div class="home-content">
          <img src="emblem.jpeg" alt="Saveetha Logo" class="emblem-img" />
          <div class="home-title">SPORTS DAY EVENTS</div>
          <button class="btn-red" onclick="alert('Viewing Events Page')">LOGIN</button>
          <button class="btn-red" onclick="document.getElementById('fullName').focus()">REGISTER</button>
        </div>

        <div class="home-footer">"BORN TO WIN"</div>

        <!-- Built-in Brown Sports Silhouettes -->
        <svg class="bg-svg" viewBox="0 0 280 155" xmlns="http://www.w3.org/2000/svg">
          <path d="M0,120 Q140,95 280,118 L280,155 L0,155 Z" fill="#4a1608"/>
          <g fill="#6b230f">
            <circle cx="48" cy="52" r="9"/>
            <path d="M46,62 L32,88 L15,82 L12,89 L34,98 L45,78 L58,95 L42,126 L51,129 L68,94 L57,72 L72,62 L67,56 Z"/>
            <circle cx="118" cy="86" r="8"/>
            <path d="M114,95 L92,108 L76,125 L85,130 L102,115 L125,112 L148,128 L154,121 L130,101 L138,88 L131,84 Z"/>
            <circle cx="206" cy="40" r="10"/>
            <path d="M202,52 L182,76 L160,72 L158,80 L185,86 L198,69 L212,90 L188,125 L198,129 L224,90 L216,66 L236,56 L232,48 Z"/>
            <circle cx="238" cy="118" r="8" fill="#521809"/>
          </g>
          <rect x="0" y="126" width="280" height="29" fill="#3a1005"/>
        </svg>
      </div>
    </div>

    <!-- SCREEN 2: EVENTS PAGE -->
    <div class="phone-col">
      <div class="screen-label">Events page</div>
      <div class="phone events-screen">
        <div class="events-content">
          <div class="events-heading">SPORTS DAY EVENTS</div>
          <ul class="event-list">
            <li onclick="pickEvent('CRICKET')"><span>★</span> CRICKET</li>
            <li onclick="pickEvent('BADMINTON')"><span>★</span> BADMINTON</li>
            <li onclick="pickEvent('VOLLEY BALL')"><span>★</span> VOLLEY BALL</li>
            <li onclick="pickEvent('100 MTS')"><span>★</span> 100 MTS</li>
            <li onclick="pickEvent('200MTS')"><span>★</span> 200MTS</li>
            <li onclick="pickEvent('400MTS')"><span>★</span> 400MTS</li>
            <li onclick="pickEvent('4*100 RELAY')"><span>★</span> 4*100 RELAY</li>
          </ul>
        </div>

        <!-- Built-in Colorful Victory Runners Silhouette -->
        <svg class="bg-svg" viewBox="0 0 280 175" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="runnerGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#ffb347"/>
              <stop offset="55%" stop-color="#ff5e3a"/>
              <stop offset="100%" stop-color="#7b2cbf"/>
            </linearGradient>
          </defs>
          <g fill="url(#runnerGrad)">
            <circle cx="140" cy="48" r="11"/>
            <path d="M140,62 L125,84 L82,36 L76,42 L118,96 L124,122 L106,162 L117,165 L136,126 L146,126 L164,165 L175,162 L156,120 L162,96 L204,42 L198,36 L155,84 Z"/>
            <path d="M68,98 Q140,80 212,98 L210,104 Q140,87 70,104 Z" opacity="0.85"/>
            <circle cx="48" cy="86" r="9"/>
            <path d="M46,96 L30,118 L24,158 L34,160 L44,126 L56,128 L66,162 L76,158 L64,116 L58,96 Z"/>
            <circle cx="234" cy="82" r="9"/>
            <path d="M232,92 L216,116 L210,158 L220,160 L230,124 L242,126 L252,160 L262,156 L250,114 L244,92 Z"/>
          </g>
          <path d="M0,155 L70,142 L140,152 L210,140 L280,154 L280,175 L0,175 Z" fill="#4c1d95" opacity="0.85"/>
        </svg>
      </div>
    </div>

    <!-- SCREEN 3: EVENT REGISTRATION -->
    <div class="phone-col">
      <div class="screen-label">Event Registration</div>
      <div class="phone register-screen">
        <div class="register-content">
          <div class="form-heading">EVENT REGISTRATION FORM</div>
          <div class="form-sub">Fill the details</div>

          <form class="reg-form" onsubmit="submitForm(event)">
            <input type="text" id="fullName" placeholder="Full Name" required />
            <input type="text" placeholder="Gender" required />
            <input type="number" placeholder="Age" required />
            <input type="text" placeholder="Register Number" required />
            <input type="text" placeholder="Department" required />

            <div class="spacer"></div>

            <input type="tel" placeholder="Mobile Number" required />
            <input type="email" placeholder="Email ID" required />
            <input type="text" id="eventInput" placeholder="Events To Register" required />

            <div class="form-btn-wrap">
              <button type="submit" class="btn-red">REGISTER</button>
            </div>
          </form>
        </div>

        <!-- Built-in Badminton & Athlete Silhouette -->
        <svg class="bg-svg" viewBox="0 0 280 340" xmlns="http://www.w3.org/2000/svg">
          <g fill="#111" opacity="0.88">
            <ellipse cx="236" cy="96" rx="18" ry="24" fill="none" stroke="#111" stroke-width="3" transform="rotate(-25 236 96)"/>
            <line x1="246" y1="118" x2="266" y2="164" stroke="#111" stroke-width="4"/>
            <polygon points="185,54 202,42 208,64" fill="#222"/>
            <circle cx="206" cy="64" r="5" fill="#111"/>
            <circle cx="222" cy="148" r="14"/>
            <path d="M214,164 L160,152 L132,126 L124,134 L154,164 L198,178 L204,232 L222,315 L238,312 L226,236 L252,292 L268,285 L246,210 L264,172 L248,164 Z"/>
            <circle cx="88" cy="252" r="12"/>
            <path d="M84,266 L56,288 L30,322 L44,328 L72,298 L98,298 L128,325 L140,316 L108,282 L138,278 L138,268 L98,266 Z"/>
          </g>
          <path d="M0,316 L280,316 L280,340 L0,340 Z" fill="#111"/>
          <polygon points="0,322 110,322 85,340 0,340" fill="#2eb85c"/>
          <polygon points="110,322 220,322 195,340 85,340" fill="#2447b3"/>
        </svg>
      </div>
    </div>

    <!-- SCREEN 4: CONTACT PAGE -->
    <div class="phone-col">
      <div class="screen-label">Contact page</div>
      <div class="phone contact-screen">
        <img src="logo.png" alt="Saveetha Header" class="header-img" />

        <!-- Decorative Triangles -->
        <svg style="position:absolute; top:60px; left:0; width:100%; pointer-events:none; z-index:1;" viewBox="0 0 280 140" xmlns="http://www.w3.org/2000/svg">
          <polygon points="0,35 34,15 44,68" fill="none" stroke="#8b1e3f" stroke-width="7"/>
          <polygon points="255,18 280,28 268,54" fill="none" stroke="#1e88e5" stroke-width="5"/>
          <polygon points="224,74 242,60 246,82" fill="none" stroke="#e67e22" stroke-width="4"/>
          <polygon points="252,102 280,96 280,126" fill="#2ecc71"/>
        </svg>

        <div class="thankyou-content">
          <h2>THANK YOU</h2>
          <p id="thankMsg">We are all eagerly waiting for your participation in the sports events</p>
        </div>

        <div class="contact-box">
          <h3>Contact us</h3>
          <div>E-mail</div>
          <div>saveethaengineeringcollege@gmail.com</div>
          <div>phone</div>
          <div>6000000789</div>
          
        </div>

        <!-- Built-in Colorful Track & Athletes Graphic -->
        <svg class="bg-svg" viewBox="0 0 280 190" xmlns="http://www.w3.org/2000/svg">
          <path d="M0,120 Q140,75 280,125 L280,190 L0,190 Z" fill="#f39c12" opacity="0.65"/>
          <path d="M0,140 Q140,98 280,142 L280,190 L0,190 Z" fill="#e74c3c" opacity="0.6"/>
          <circle cx="84" cy="48" r="9" fill="#e67e22"/>
          <path d="M84,58 L70,84 L62,126 L74,128 L82,92 L94,126 L104,122 L92,78 L86,32 L78,34 Z" fill="#27ae60" opacity="0.85"/>
          <circle cx="80" cy="24" r="7" fill="#e67e22"/>
          <circle cx="204" cy="70" r="9" fill="#d35400"/>
          <path d="M200,80 L180,104 L164,132 L176,136 L192,110 L206,112 L220,138 L230,132 L214,98 L228,88 L222,80 Z" fill="#111" opacity="0.8"/>
        </svg>
      </div>
    </div>

  </div>

  <script>
    function pickEvent(name) {
      document.getElementById('eventInput').value = name;
      document.getElementById('eventInput').focus();
    }

    function submitForm(e) {
      e.preventDefault();
      const name = document.getElementById('fullName').value.trim();
      const ev = document.getElementById('eventInput').value.trim();
      document.getElementById('thankMsg').textContent =
        `Thank you, ${name}! We are eagerly waiting for your participation in ${ev}.`;
      e.target.reset();
    }
  </script>
</body>
</html>

```

## OUTPUT:
![alt text](<image (1).png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
