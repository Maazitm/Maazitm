<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Siddi Furqan Maz — Flutter & Full-Stack Mobile Engineer</title>
  <style>
    :root {
      --bg: #0d1117;
      --surface: #161b22;
      --border: #30363d;
      --text: #e6edf3;
      --muted: #8b949e;
      --accent: #54c5f8;
      --link: #58a6ff;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 32px 20px 64px;
      background-color: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans", Helvetica, Arial, sans-serif;
      line-height: 1.6;
    }

    .container {
      max-width: 960px;
      margin: 0 auto;
    }

    .center {
      text-align: center;
    }

    h2 {
      font-size: 1.45rem;
      font-weight: 600;
      padding-bottom: 0.35em;
      border-bottom: 1px solid var(--border);
      margin-top: 2.2rem;
      margin-bottom: 1rem;
    }

    a {
      color: var(--link);
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    img {
      max-width: 100%;
      height: auto;
    }

    ul {
      padding-left: 1.5rem;
    }

    li {
      margin-bottom: 0.45rem;
    }

    .badges img {
      margin: 4px;
    }

    .metrics-grid {
      width: 100%;
      border-collapse: collapse;
      margin-top: 12px;
    }

    .metrics-grid td {
      width: 50%;
      text-align: center;
      border: 1px solid var(--border);
      padding: 12px;
    }

    .projects-table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 12px;
      overflow: hidden;
    }

    .projects-table th,
    .projects-table td {
      border: 1px solid var(--border);
      padding: 10px 14px;
      vertical-align: middle;
    }

    .projects-table thead th {
      background-color: var(--surface);
      font-weight: 600;
    }

    .projects-table tbody tr:nth-child(even) {
      background-color: rgba(22, 27, 34, 0.55);
    }

    .projects-table tbody tr:hover {
      background-color: rgba(84, 197, 248, 0.06);
    }

    /* Rounded corners + idle animation + hover zoom for app logos */
    .app-logo {
      width: 44px;
      height: 44px;
      border-radius: 10px;
      object-fit: cover;
      display: inline-block;
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.25s ease;
      animation: logoFloat 3.2s ease-in-out infinite;
    }

    .app-logo:hover {
      animation-play-state: paused;
      transform: scale(1.35) rotate(-2deg);
      box-shadow: 0 8px 20px rgba(84, 197, 248, 0.4);
      cursor: pointer;
    }

    @keyframes logoFloat {
      0%, 100% {
        transform: translateY(0) scale(1);
      }
      50% {
        transform: translateY(-2px) scale(1.03);
      }
    }
  </style>
</head>
<body>
  <div class="container">

    <div class="center">
      <img src="assets/portrait1.gif" width="220" alt="Siddi Furqan Maz">
      <br><br>

      <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=26&duration=2600&pause=900&color=54C5F8&center=true&vCenter=true&width=640&lines=Siddi+Furqan+Maz;Flutter+%2B+Dart+Engineer;Cross-Platform+Apps+That+Scale" alt="Siddi Furqan Maz - Flutter developer">
      <br>

      <div class="badges">
        <a href="mailto:siddifurqan@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
        <a href="https://www.linkedin.com/in/siddi-furqan-maz-2a57a0279/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
        <img src="https://komarev.com/ghpvc/?username=Maazitm&color=54c5f8&style=for-the-badge&label=profile+views" alt="Profile views">
      </div>
    </div>

    <h2>01 · About</h2>

    <p>Hi, I'm <strong>Furqan</strong> — a <strong>Flutter &amp; Full-Stack Mobile Engineer</strong> building production-grade Android, iOS, and web applications that scale. I've shipped <strong>12+ apps to Google Play</strong> spanning government digital infrastructure, EdTech, healthcare, and ad-monetized consumer utilities.</p>

    <ul>
      <li>Scaling <strong><a href="https://play.google.com/store/apps/details?id=com.siddifurqan.powerflash">Power Flash SOS</a></strong> (5K+ installs) alongside live ad-supported utilities including <strong><a href="https://play.google.com/store/apps/details?id=com.turbocleaner.turbo_speaker_cleaner">Speaker Cleaner: Water Ejector</a></strong> and <strong><a href="https://play.google.com/store/apps/details?id=com.siddi.qrstudio">QR Code Scanner &amp; Generator</a></strong></li>
      <li>Currently rolling out <strong>Lucky Rat Roulette: Mouse Game</strong> on Google Play <em>(in review)</em></li>
      <li>🔭 Deepening expertise in <strong>Clean Architecture, Offline-First Sync &amp; Real-Time SDK Integrations</strong></li>
      <li>⚡ Beyond code: <strong>I produce the UI/UX animations and product walkthrough videos that bring every release to life.</strong></li>
    </ul>

    <h2>02 · Toolbox</h2>

    <div class="center">
      <img src="https://skillicons.dev/icons?i=flutter,dart,firebase,php,laravel,mysql,html,css,js,androidstudio,git,figma&perline=6" alt="My Tech Stack">
      <br><br>

      <div class="badges">
        <img src="https://img.shields.io/badge/State_Management-GetX_%7C_BLoC-54C5F8?style=flat-square&labelColor=1f2328" alt="GetX & BLoC">
        <img src="https://img.shields.io/badge/SDKs-Zoom_%7C_Razorpay_%7C_ML_Kit-00BFA5?style=flat-square&labelColor=1f2328" alt="SDKs">
        <img src="https://img.shields.io/badge/Monetization-Google_AdMob-EA4335?style=flat-square&labelColor=1f2328&logo=googleadmob&logoColor=EA4335" alt="Google AdMob">
        <img src="https://img.shields.io/badge/Platform-Android_%26_Web-3DDC84?style=flat-square&labelColor=1f2328&logo=android&logoColor=3DDC84" alt="Android">
      </div>
    </div>

    <h2>03 · Activity</h2>

    <div class="center">
      <img src="assets/metrics.isometric.svg" alt="Contribution calendar" width="100%">
      <br><br>

      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Maazitm/Maazitm/output/snake-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Maazitm/Maazitm/output/snake.svg">
        <img src="https://raw.githubusercontent.com/Maazitm/Maazitm/output/snake-dark.svg" alt="Contribution snake" width="100%">
      </picture>

      <table class="metrics-grid">
        <tr>
          <td><img src="assets/metrics.languages.svg" alt="Language mix"></td>
          <td><img src="assets/metrics.achievements.svg" alt="Achievements"></td>
        </tr>
      </table>
    </div>

    <h2>04 · Shipped to Google Play &amp; Production</h2>

    <table class="projects-table">
      <thead>
        <tr>
          <th align="center">Logo</th>
          <th align="left">App / Project</th>
          <th align="left">Description</th>
          <th align="center">Status / Link</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td align="center"><img class="app-logo" src="assets/power_flash.png" alt="Power Flash SOS"></td>
          <td><b>Power Flash SOS</b></td>
          <td>High-intensity flashlight &amp; emergency SOS utility (<b>5K+ installs</b>)</td>
          <td align="center"><a href="https://play.google.com/store/apps/details?id=com.siddifurqan.powerflash">View on Play Store</a></td>
        </tr>
        <tr>
          <td align="center"><img class="app-logo" src="assets/speaker_cleaner.png" alt="Speaker Cleaner"></td>
          <td><b>Speaker Cleaner: Water Ejector</b></td>
          <td>Acoustic frequency water ejector &amp; speaker dust cleaner <i>(Ad-supported)</i></td>
          <td align="center"><a href="https://play.google.com/store/apps/details?id=com.turbocleaner.turbo_speaker_cleaner">View on Play Store</a></td>
        </tr>
        <tr>
          <td align="center"><img class="app-logo" src="assets/qr_studio.png" alt="QR Code Scanner"></td>
          <td><b>QR Code Scanner &amp; Generator</b></td>
          <td>High-speed QR/barcode scanner &amp; custom QR studio <i>(Ad-supported)</i></td>
          <td align="center"><a href="https://play.google.com/store/apps/details?id=com.siddi.qrstudio">View on Play Store</a></td>
        </tr>
        <tr>
          <td align="center"><img class="app-logo" src="assets/dwani.png" alt="DWANI"></td>
          <td><b>DWANI</b></td>
          <td>Student-oriented EdTech platform with <b>in-built Zoom live lectures</b> &amp; <b>online payments</b></td>
          <td align="center"><a href="https://play.google.com/store/apps/details?id=com.dwani.learning.app">View on Play Store</a></td>
        </tr>
        <tr>
          <td align="center"><img class="app-logo" src="assets/itdp.png" alt="ITDP Kalamnuri Teacher App"></td>
          <td><b>ITDP Kalamnuri Teacher App</b></td>
          <td>Official faculty workflow, face attendance &amp; school management app for ITDP Kalamnuri</td>
          <td align="center"><a href="https://play.google.com/store/apps/details?id=com.tribal.teacher.edu">View on Play Store</a></td>
        </tr>
        <tr>
          <td align="center"><img class="app-logo" src="assets/gis_zp.png" alt="GIS ZP Akola"></td>
          <td><b>GIS ZP Akola</b></td>
          <td>Government geolocation-based attendance &amp; tracking system for <b>Zilla Parishad Akola</b></td>
          <td align="center"><a href="https://play.google.com/store/apps/details?id=com.dreamwebies.gis.attendance">View on Play Store</a></td>
        </tr>
        <tr>
          <td align="center"><img class="app-logo" src="assets/krushi.png" alt="Krushi Mahotsav"></td>
          <td><b>Krushi Mahotsav</b></td>
          <td>Agricultural expo guide, live schedule &amp; QR visitor pass verification system</td>
          <td align="center"><a href="https://play.google.com/store/apps/details?id=com.webbies.mahotsav.krushi">View on Play Store</a></td>
        </tr>
        <tr>
          <td align="center"><img class="app-logo" src="assets/citizen_gym.png" alt="Citizen Gym Nanded"></td>
          <td><b>Citizen Gym Nanded</b></td>
          <td>End-to-end fitness center &amp; member management app <i>(MCA Project)</i></td>
          <td align="center"><a href="https://play.google.com/store/apps/details?id=com.citizengym.app">View on Play Store</a></td>
        </tr>
        <tr>
          <td align="center"><img class="app-logo" src="assets/lucky_rat_new.png" alt="Lucky Rat Roulette"></td>
          <td><b>Lucky Rat Roulette: Mouse Game</b></td>
          <td>Interactive arcade roulette mobile game built with custom Flutter animations</td>
          <td align="center"><a href="https://play.google.com/store/apps/details?id=com.rat.luckyratroulette">View on Play Store</a></td>
        </tr>
        <tr>
          <td align="center"><img class="app-logo" src="assets/pdf_all_in_one.png" alt="PDF All In One"></td>
          <td><b>PDF All In One</b></td>
          <td>Browser-based PDF utility for merging, converting &amp; viewing documents <i>(BCA Project)</i></td>
          <td align="center"><a href="https://maazitm.github.io/PDF-All-In-One/home.html">Live Demo</a></td>
        </tr>
        <tr>
          <td align="center"><img class="app-logo" src="assets/jht_device.png" alt="JHT Health Device & App"></td>
          <td><b>JHT Health Device &amp; App</b></td>
          <td>Medical monitoring hardware paired with a companion Flutter app for doctors</td>
          <td align="center"><i>Proprietary Enterprise App</i></td>
        </tr>
      </tbody>
    </table>

    <h2>05 · Let's Connect</h2>

    <p>Open to <strong>Flutter / Mobile Engineering roles</strong>, freelance product builds, and technical collaborations. Reach out directly via <a href="mailto:siddifurqan@gmail.com">Email</a> or <a href="https://www.linkedin.com/in/siddi-furqan-maz-2a57a0279/">LinkedIn</a>.</p>

  </div>
</body>
</html>
