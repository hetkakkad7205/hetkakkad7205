<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GitHub Profile README Preview — Het Kakkad</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500;600&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --gh-bg: #0d1117;
      --gh-header-bg: #161b22;
      --gh-border: #30363d;
      --gh-text: #e6edf3;
      --gh-muted: #8b949e;
      --gh-code-bg: #161b22;
      --gh-table-alt: #161b22;
      --gh-link: #2f81f7;
    }

    body.light-theme {
      --gh-bg: #ffffff;
      --gh-header-bg: #f6f8fa;
      --gh-border: #d0d7de;
      --gh-text: #1f2328;
      --gh-muted: #656d76;
      --gh-code-bg: #f6f8fa;
      --gh-table-alt: #f6f8fa;
      --gh-link: #0969da;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
      background-color: var(--gh-bg);
      color: var(--gh-text);
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    .font-fira {
      font-family: 'Fira Code', monospace;
    }

    .gh-card {
      background-color: var(--gh-bg);
      border: 1px solid var(--gh-border);
      transition: border-color 0.25s ease, background-color 0.25s ease;
    }

    .gh-header {
      background-color: var(--gh-header-bg);
      border-bottom: 1px solid var(--gh-border);
    }

    .gh-section-title {
      border-bottom: 1px solid var(--gh-border);
      padding-bottom: 0.45rem;
      margin-top: 1.75rem;
      margin-bottom: 1rem;
      font-weight: 600;
      font-size: 1.4rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .gh-table {
      width: 100%;
      border-collapse: collapse;
    }

    .gh-table td, .gh-table th {
      border: 1px solid var(--gh-border);
      padding: 14px 16px;
    }

    .gh-table tr:nth-child(even) {
      background-color: var(--gh-table-alt);
    }

    .inline-code {
      font-family: 'Fira Code', monospace;
      font-size: 0.78rem;
      padding: 0.2em 0.45em;
      border-radius: 6px;
      background-color: rgba(110, 118, 129, 0.25);
      border: 1px solid rgba(110, 118, 129, 0.2);
    }

    /* Animated Neon Divider */
    .neon-divider {
      height: 3px;
      width: 100%;
      border-radius: 999px;
      background: linear-gradient(90deg, #0d1117 0%, #009DFF 25%, #9655F5 50%, #009DFF 75%, #0d1117 100%);
      background-size: 200% 100%;
      animation: shimmerLine 4s linear infinite;
      margin: 1.5rem 0;
    }

    body.light-theme .neon-divider {
      background: linear-gradient(90deg, #ffffff 0%, #009DFF 25%, #9655F5 50%, #009DFF 75%, #ffffff 100%);
      background-size: 200% 100%;
    }

    @keyframes shimmerLine {
      0% { background-position: 200% 0; }
      100% { background-position: -200% 0; }
    }

    /* Blinking cursor for typing SVG simulation */
    .cursor-blink {
      animation: blink 0.9s step-end infinite;
    }

    @keyframes blink {
      50% { opacity: 0; }
    }

    /* Subtle steam animation on banner coffee */
    @keyframes floatSteam {
      0% { transform: translateY(0) scaleX(1); opacity: 0.45; }
      50% { transform: translateY(-6px) scaleX(1.12); opacity: 0.2; }
      100% { transform: translateY(-12px) scaleX(0.95); opacity: 0; }
    }
    .steam-1 { animation: floatSteam 3s ease-in-out infinite; }
    .steam-2 { animation: floatSteam 3s ease-in-out 1.4s infinite; }

    /* Wave animation for footer */
    @keyframes waveMove {
      0% { transform: translateX(0); }
      50% { transform: translateX(-25px); }
      100% { transform: translateX(0); }
    }
    .wave-path {
      animation: waveMove 7s ease-in-out infinite;
    }
  </style>
</head>
<body class="min-h-screen pb-12">

  <!-- Top GitHub Repository Context Bar -->
  <header class="gh-header sticky top-0 z-30 px-4 py-3 shadow-sm">
    <div class="max-w-[960px] mx-auto flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-2.5 text-sm">
        <!-- GitHub Octocat Icon -->
        <svg height="24" viewBox="0 0 16 16" width="24" fill="currentColor" class="opacity-90">
          <path d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"></path>
        </svg>
        <span style="color: var(--gh-link);" class="font-medium hover:underline cursor-pointer">hetkakkad7205</span>
        <span style="color: var(--gh-muted);">/</span>
        <span class="font-semibold">README.md</span>
        <span class="ml-1 text-xs px-2 py-0.5 rounded-full border border-[#009DFF]/40 text-[#009DFF] bg-[#009DFF]/10 font-medium">
          Enhanced Preview
        </span>
      </div>

      <!-- Theme Switcher Button -->
      <div class="flex items-center gap-2">
        <span class="text-xs hidden sm:inline" style="color: var(--gh-muted);">Preview Theme:</span>
        <button id="themeToggle" onclick="toggleTheme()" class="flex items-center gap-2 px-3 py-1.5 rounded-lg text-xs font-medium border transition-all cursor-pointer hover:border-[#009DFF]" style="border-color: var(--gh-border); background-color: var(--gh-bg);">
          <span id="themeIcon">🌙</span>
          <span id="themeLabel">GitHub Dark Mode</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Centered GitHub Profile Container -->
  <main class="max-w-[920px] mx-auto px-3 sm:px-4 mt-6">
    <div class="gh-card rounded-xl overflow-hidden shadow-xl">
      
      <!-- File Sub-header bar -->
      <div class="gh-header px-4 py-2.5 flex items-center justify-between text-xs" style="color: var(--gh-muted);">
        <div class="flex items-center gap-2 font-medium" style="color: var(--gh-text);">
          <svg width="15" height="15" viewBox="0 0 16 16" fill="currentColor">
            <path d="M2 1.75C2 .784 2.784 0 3.75 0h6.586c.464 0 .909.184 1.237.513l2.914 2.914c.329.328.513.773.513 1.237v9.586A1.75 1.75 0 0 1 13.25 16h-9.5A1.75 1.75 0 0 1 2 14.25Zm1.75-.25a.25.25 0 0 0-.25.25v12.5c0 .138.112.25.25.25h9.5a.25.25 0 0 0 .25-.25V6h-2.75A1.75 1.75 0 0 1 9 4.25V1.5Zm6.75.062V4.25c0 .138.112.25.25.25h2.688l-.011-.013-2.914-2.914-.013-.011Z"></path>
          </svg>
          <span>README.md</span>
        </div>
        <span class="font-fira text-[11px]">hetkakkad7205 / hetkakkad7205</span>
      </div>

      <!-- Markdown Rendered Body -->
      <div class="p-5 sm:p-8 md:p-10">

        <!-- 1. HERO BANNER (Faithful Visual Representation of CodeCreateInnovate_GitHub.jpeg) -->
        <div class="w-full rounded-xl overflow-hidden shadow-lg border border-[#30363d]/80 relative select-none">
          <svg viewBox="0 0 1200 480" class="w-full h-auto block" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <linearGradient id="wallGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#0a1220"/>
                <stop offset="60%" stop-color="#0f1b2e"/>
                <stop offset="100%" stop-color="#141e33"/>
              </linearGradient>
              <linearGradient id="deskGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                <stop offset="0%" stop-color="#1e1512"/>
                <stop offset="45%" stop-color="#2e1e18"/>
                <stop offset="65%" stop-color="#3c2242"/>
                <stop offset="100%" stop-color="#4e2e20"/>
              </linearGradient>
              <linearGradient id="accentStripe" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#009DFF"/>
                <stop offset="100%" stop-color="#3b5bdb"/>
              </linearGradient>
              <linearGradient id="codeIconGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                <stop offset="0%" stop-color="#009DFF"/>
                <stop offset="100%" stop-color="#9655F5"/>
              </linearGradient>
              <linearGradient id="sunsetGlow" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#182b49"/>
                <stop offset="55%" stop-color="#6b4b5e"/>
                <stop offset="100%" stop-color="#f59f45"/>
              </linearGradient>
              <radialGradient id="purpleDeskGlow" cx="62%" cy="78%" r="25%">
                <stop offset="0%" stop-color="#9655F5" stop-opacity="0.45"/>
                <stop offset="100%" stop-color="#9655F5" stop-opacity="0"/>
              </radialGradient>
            </defs>

            <!-- Background Wall -->
            <rect width="1200" height="330" fill="url(#wallGrad)"/>

            <!-- Diagonal Electric Blue Accent Stripe -->
            <polygon points="940,0 1015,0 825,330 750,330" fill="url(#accentStripe)" opacity="0.9"/>

            <!-- Sunset Window on Far Right -->
            <rect x="1030" y="0" width="170" height="330" fill="url(#sunsetGlow)"/>
            <!-- City Skyline Silhouettes -->
            <rect x="1045" y="185" width="28" height="145" fill="#172030" opacity="0.8"/>
            <rect x="1082" y="130" width="38" height="200" fill="#141c2b" opacity="0.85"/>
            <rect x="1128" y="170" width="32" height="160" fill="#1b2436" opacity="0.75"/>
            <circle cx="1165" cy="215" r="24" fill="#ffd180" opacity="0.75"/>
            <!-- Window Frame -->
            <rect x="1024" y="0" width="10" height="335" fill="#090d14"/>

            <!-- Desk Surface -->
            <rect x="0" y="330" width="1200" height="150" fill="url(#deskGrad)"/>
            <rect x="0" y="330" width="1200" height="150" fill="url(#purpleDeskGlow)"/>
            <line x1="0" y1="330" x2="1200" y2="330" stroke="#3b4d6b" stroke-width="2" opacity="0.4"/>

            <!-- Left Books Stack ("Clean Code" & "Better Developers") -->
            <rect x="18" y="362" width="132" height="24" rx="3" fill="#1a222d" stroke="#2c3747"/>
            <text x="32" y="378" fill="#8b9bb4" font-family="Inter, sans-serif" font-size="11" font-weight="600">Clean Code</text>
            <rect x="12" y="388" width="144" height="26" rx="3" fill="#141b24" stroke="#2c3747"/>
            <text x="26" y="405" fill="#8b9bb4" font-family="Inter, sans-serif" font-size="11" font-weight="600">Better Developers</text>

            <!-- Small Desk Plant -->
            <rect x="38" y="295" width="36" height="36" rx="4" fill="#232c3b"/>
            <circle cx="48" cy="285" r="14" fill="#2b593f"/>
            <circle cx="64" cy="282" r="15" fill="#366e4e"/>
            <circle cx="55" cy="272" r="13" fill="#42825d"/>

            <!-- MacBook Laptop -->
            <!-- Screen Outer Lid -->
            <polygon points="120,125 425,148 425,332 155,332" fill="#0b101b" stroke="#4c5a70" stroke-width="3"/>
            <!-- Screen Inner Code Area -->
            <polygon points="130,136 415,156 415,322 162,322" fill="#091322"/>
            <!-- Sidebar in IDE -->
            <polygon points="130,136 185,140 185,322 162,322" fill="#0d1a2e"/>
            <!-- Colorful Code Lines on Screen -->
            <line x1="198" y1="162" x2="275" y2="166" stroke="#9655F5" stroke-width="4" stroke-linecap="round"/>
            <line x1="210" y1="178" x2="340" y2="184" stroke="#009DFF" stroke-width="4" stroke-linecap="round"/>
            <line x1="210" y1="194" x2="310" y2="199" stroke="#4ade80" stroke-width="4" stroke-linecap="round"/>
            <line x1="224" y1="210" x2="375" y2="216" stroke="#facc15" stroke-width="4" stroke-linecap="round"/>
            <line x1="224" y1="226" x2="350" y2="231" stroke="#38bdf8" stroke-width="4" stroke-linecap="round"/>
            <line x1="224" y1="242" x2="385" y2="248" stroke="#f472b6" stroke-width="4" stroke-linecap="round"/>
            <line x1="210" y1="258" x2="295" y2="262" stroke="#009DFF" stroke-width="4" stroke-linecap="round"/>
            <line x1="198" y1="274" x2="260" y2="277" stroke="#9655F5" stroke-width="4" stroke-linecap="round"/>
            <!-- Laptop Base -->
            <polygon points="155,332 425,332 495,365 205,365" fill="#9aa5b4"/>
            <polygon points="205,365 495,365 490,372 200,372" fill="#647082"/>

            <!-- Center Hero Typography: Code. Create. Innovate. -->
            <text x="468" y="182" fill="#FFFFFF" font-family="Inter, sans-serif" font-size="48" font-weight="800" letter-spacing="-1">Code.</text>
            <text x="468" y="236" fill="#009DFF" font-family="Inter, sans-serif" font-size="48" font-weight="800" letter-spacing="-1">Create.</text>
            <text x="468" y="290" fill="#9655F5" font-family="Inter, sans-serif" font-size="48" font-weight="800" letter-spacing="-1">Innovate.</text>

            <!-- Gradient </> Icon -->
            <g transform="translate(745, 195)">
              <path d="M35 12 L5 40 L35 68" fill="none" stroke="url(#codeIconGrad)" stroke-width="11" stroke-linecap="round" stroke-linejoin="round"/>
              <path d="M85 12 L115 40 L85 68" fill="none" stroke="url(#codeIconGrad)" stroke-width="11" stroke-linecap="round" stroke-linejoin="round"/>
              <line x1="68" y1="6" x2="52" y2="74" stroke="url(#codeIconGrad)" stroke-width="10" stroke-linecap="round"/>
            </g>

            <!-- Coffee Mug & Coaster on Right -->
            <ellipse cx="975" cy="368" rx="46" ry="9" fill="#7c5338"/>
            <rect x="938" y="282" width="74" height="84" rx="10" fill="#181c24" stroke="#2c3340" stroke-width="2"/>
            <path d="M1012 300 C1034 300, 1034 346, 1012 346" fill="none" stroke="#181c24" stroke-width="10" stroke-linecap="round"/>
            <!-- Animated Steam -->
            <path class="steam-1" d="M962 270 Q954 252 966 236 T962 205" fill="none" stroke="#ffffff" stroke-width="3" stroke-linecap="round" opacity="0.4"/>
            <path class="steam-2" d="M985 272 Q994 254 982 238 T986 208" fill="none" stroke="#ffffff" stroke-width="3" stroke-linecap="round" opacity="0.35"/>

            <!-- Notebook & Pen Far Right -->
            <polygon points="1075,355 1195,355 1195,375 1065,375" fill="#1b2028"/>
            <line x1="1085" y1="350" x2="1180" y2="350" stroke="#9aa5b4" stroke-width="4" stroke-linecap="round"/>
          </svg>
        </div>

        <!-- 2. ANIMATED TYPING SUBTITLE -->
        <div class="mt-6 mb-5 text-center min-h-[34px] flex items-center justify-center">
          <p class="font-fira text-base sm:text-xl font-semibold text-[#009DFF] tracking-tight">
            <span id="typingText"></span><span class="cursor-blink font-normal">|</span>
          </p>
        </div>

        <!-- 3. SOCIAL & PROFILE BADGES -->
        <div class="flex flex-wrap items-center justify-center gap-2.5 my-4">
          <a href="https://hetkakkad7205.github.io/HetKakkad-MyPortfolio/" target="_blank" class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded text-xs font-bold tracking-wider text-white bg-[#009DFF] hover:opacity-90 transition shadow-sm">
            <span>🌐</span> PORTFOLIO
          </a>
          <a href="https://www.linkedin.com/in/het-kakkad-6ab189360" target="_blank" class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded text-xs font-bold tracking-wider text-white bg-[#0A66C2] hover:opacity-90 transition shadow-sm">
            <span>in</span> LINKEDIN
          </a>
          <a href="mailto:het.kakkad7205@gmail.com" class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded text-xs font-bold tracking-wider text-white bg-[#9655F5] hover:opacity-90 transition shadow-sm">
            <span>✉️</span> EMAIL
          </a>
          <div class="inline-flex items-center rounded overflow-hidden text-xs font-bold tracking-wider border border-[#30363d]">
            <span class="px-3 py-1.5 bg-[#21262d] text-gray-200">PROFILE VIEWS</span>
            <span class="px-3 py-1.5 bg-[#0D1117] text-[#009DFF] font-fira">1,428</span>
          </div>
        </div>

        <!-- NEON GRADIENT DIVIDER -->
        <div class="neon-divider"></div>

        <!-- 4. ABOUT ME SECTION -->
        <section>
          <h2 class="gh-section-title">👨‍💻 About Me</h2>
          <p class="text-[15px] leading-relaxed mb-3">
            Hey there! I'm <strong>Het Kakkad</strong> — a <strong>Full-Stack Developer</strong> and <strong>M.Sc. Data Science</strong> student passionate about bridging clean software engineering with intelligent, data-driven systems.
          </p>
          <p class="text-[15px] leading-relaxed mb-4">
            Whether I'm training Convolutional Neural Networks to decode pet behavior or architecting full-stack web platforms from scratch, I love turning complex ideas into intuitive digital products.
          </p>

          <!-- YAML Developer Console Block -->
          <div class="rounded-lg p-4 overflow-x-auto border text-[13px] font-fira leading-relaxed" style="background-color: var(--gh-code-bg); border-color: var(--gh-border);">
<pre class="m-0"><span class="text-[#7ee787]">het_kakkad</span>:
  <span class="text-[#79c0ff]">education</span>:
    <span class="text-[#79c0ff]">current</span>: <span class="text-[#a5d6ff]">"M.Sc. in Data Science"</span>
    <span class="text-[#79c0ff]">background</span>: <span class="text-[#a5d6ff]">"Bachelor of Computer Applications (BCA)"</span>
  <span class="text-[#79c0ff]">focus_areas</span>:
    - <span class="text-[#a5d6ff]">"Full-Stack Web & Application Development"</span>
    - <span class="text-[#a5d6ff]">"Machine Learning, Deep Learning & Computer Vision"</span>
    - <span class="text-[#a5d6ff]">"Data Analytics & Predictive Modeling"</span>
  <span class="text-[#79c0ff]">current_mission</span>: <span class="text-[#a5d6ff]">"Building AI-powered applications & mastering end-to-end model deployment"</span>
  <span class="text-[#79c0ff]">motto</span>: <span class="text-[#d2a8ff]">"Code with purpose. Create with passion. Innovate for the future."</span></pre>
          </div>
        </section>

        <div class="neon-divider"></div>

        <!-- 5. TECH STACK & ARSENAL -->
        <section>
          <h2 class="gh-section-title">⚙️ Tech Stack & Arsenal</h2>

          <div class="overflow-x-auto">
            <table class="gh-table rounded-lg overflow-hidden">
              <tr>
                <td class="w-1/2 align-top text-center">
                  <h3 class="font-semibold text-base mb-3">💻 Languages & Web</h3>
                  <div class="flex flex-wrap justify-center gap-2 mb-5">
                    <span class="px-2.5 py-1.5 rounded-lg bg-[#242938] text-white text-xs font-semibold shadow-sm border border-white/10" title="Python">🐍 Py</span>
                    <span class="px-2.5 py-1.5 rounded-lg bg-[#242938] text-white text-xs font-semibold shadow-sm border border-white/10" title="Java">☕ Java</span>
                    <span class="px-2.5 py-1.5 rounded-lg bg-[#242938] text-white text-xs font-semibold shadow-sm border border-white/10" title="PHP">🐘 PHP</span>
                    <span class="px-2.5 py-1.5 rounded-lg bg-[#f7df1e] text-black text-xs font-bold shadow-sm" title="JavaScript">JS</span>
                    <span class="px-2.5 py-1.5 rounded-lg bg-[#e34f26] text-white text-xs font-bold shadow-sm" title="HTML5">HTML</span>
                    <span class="px-2.5 py-1.5 rounded-lg bg-[#1572b6] text-white text-xs font-bold shadow-sm" title="CSS3">CSS</span>
                  </div>

                  <h3 class="font-semibold text-base mb-3">🚀 Frameworks & Libraries</h3>
                  <div class="flex flex-wrap justify-center gap-2">
                    <span class="px-3 py-1.5 rounded-lg bg-[#242938] text-white text-xs font-semibold shadow-sm border border-white/10">🌶️ Flask</span>
                    <span class="px-3 py-1.5 rounded-lg bg-[#ff2d20] text-white text-xs font-semibold shadow-sm">🔺 Laravel</span>
                    <span class="px-3 py-1.5 rounded-lg bg-[#ff6f00] text-white text-xs font-semibold shadow-sm">🧠 TensorFlow</span>
                  </div>
                </td>

                <td class="w-1/2 align-top text-center">
                  <h3 class="font-semibold text-base mb-3">🗄️ Databases</h3>
                  <div class="flex flex-wrap justify-center gap-2 mb-5">
                    <span class="px-3 py-1.5 rounded-lg bg-[#00758f] text-white text-xs font-semibold shadow-sm">🐬 MySQL</span>
                    <span class="px-3 py-1.5 rounded-lg bg-[#47a248] text-white text-xs font-semibold shadow-sm">🍃 MongoDB</span>
                    <span class="px-3 py-1.5 rounded-lg bg-[#003b57] text-white text-xs font-semibold shadow-sm">🪶 SQLite</span>
                  </div>

                  <h3 class="font-semibold text-base mb-3">🛠️ Tools & IDEs</h3>
                  <div class="flex flex-wrap justify-center gap-2">
                    <span class="px-2.5 py-1.5 rounded-lg bg-[#f05032] text-white text-xs font-semibold shadow-sm">Git</span>
                    <span class="px-2.5 py-1.5 rounded-lg bg-[#24292e] text-white text-xs font-semibold shadow-sm border border-white/10">GitHub</span>
                    <span class="px-2.5 py-1.5 rounded-lg bg-[#007acc] text-white text-xs font-semibold shadow-sm">VS Code</span>
                    <span class="px-2.5 py-1.5 rounded-lg bg-[#3ddc84] text-black text-xs font-bold shadow-sm">Android Studio</span>
                  </div>
                </td>
              </tr>
            </table>
          </div>

          <!-- Data Science & AI Badges -->
          <div class="text-center mt-6">
            <h3 class="font-semibold text-base mb-3">🧠 Data Science, Machine Learning & AI</h3>
            <div class="flex flex-wrap justify-center gap-2">
              <span class="px-3 py-1.5 rounded text-[11px] font-bold tracking-wider bg-[#0D1117] text-[#009DFF] border border-[#30363d]">PYTHON</span>
              <span class="px-3 py-1.5 rounded text-[11px] font-bold tracking-wider bg-[#0D1117] text-[#009DFF] border border-[#30363d]">NUMPY</span>
              <span class="px-3 py-1.5 rounded text-[11px] font-bold tracking-wider bg-[#0D1117] text-[#9655F5] border border-[#30363d]">PANDAS</span>
              <span class="px-3 py-1.5 rounded text-[11px] font-bold tracking-wider bg-[#0D1117] text-[#009DFF] border border-[#30363d]">SCIKIT-LEARN</span>
              <span class="px-3 py-1.5 rounded text-[11px] font-bold tracking-wider bg-[#0D1117] text-[#9655F5] border border-[#30363d]">TENSORFLOW</span>
              <span class="px-3 py-1.5 rounded text-[11px] font-bold tracking-wider bg-[#0D1117] text-[#009DFF] border border-[#30363d]">KERAS</span>
              <span class="px-3 py-1.5 rounded text-[11px] font-bold tracking-wider bg-[#0D1117] text-[#9655F5] border border-[#30363d]">MATPLOTLIB & SEABORN</span>
              <span class="px-3 py-1.5 rounded text-[11px] font-bold tracking-wider bg-[#0D1117] text-[#009DFF] border border-[#30363d]">CNN & COMPUTER VISION</span>
            </div>
          </div>
        </section>

        <div class="neon-divider"></div>

        <!-- 6. FEATURED PROJECTS (2x2 Grid Table) -->
        <section>
          <h2 class="gh-section-title">🚀 Featured Projects</h2>

          <div class="overflow-x-auto">
            <table class="gh-table">
              <tr>
                <td class="w-1/2 align-top">
                  <h3 class="text-lg font-bold mb-1">🐾 FurSense AI</h3>
                  <p class="text-xs font-semibold text-[#009DFF] mb-2">AI-Based Pet Personality & Behaviour Detection</p>
                  <p class="text-sm mb-3 leading-relaxed" style="color: var(--gh-muted);">
                    Deep learning web application that analyzes pet images to classify behavior and personality traits using Convolutional Neural Networks.
                  </p>
                  <div class="flex flex-wrap gap-1.5">
                    <span class="inline-code">Python</span>
                    <span class="inline-code">TensorFlow</span>
                    <span class="inline-code">Keras</span>
                    <span class="inline-code">CNN</span>
                    <span class="inline-code">Flask</span>
                  </div>
                </td>

                <td class="w-1/2 align-top">
                  <h3 class="text-lg font-bold mb-1">🎂 BakeAura</h3>
                  <p class="text-xs font-semibold text-[#9655F5] mb-2">Custom Cake Ordering & Bakery Platform</p>
                  <p class="text-sm mb-3 leading-relaxed" style="color: var(--gh-muted);">
                    Full-stack e-commerce platform enabling customers to browse catalogs, customize cake designs, generate invoices, and track orders.
                  </p>
                  <div class="flex flex-wrap gap-1.5">
                    <span class="inline-code">PHP</span>
                    <span class="inline-code">Laravel</span>
                    <span class="inline-code">MySQL</span>
                    <span class="inline-code">JavaScript</span>
                    <span class="inline-code">CSS</span>
                  </div>
                </td>
              </tr>
              <tr>
                <td class="w-1/2 align-top">
                  <h3 class="text-lg font-bold mb-1">🌸 Floreva</h3>
                  <p class="text-xs font-semibold text-[#009DFF] mb-2">Online Floral E-Commerce Storefront</p>
                  <p class="text-sm mb-3 leading-relaxed" style="color: var(--gh-muted);">
                    Responsive web storefront featuring curated floral collections, interactive wishlist/cart workflows, and an administrative dashboard.
                  </p>
                  <div class="flex flex-wrap gap-1.5">
                    <span class="inline-code">PHP</span>
                    <span class="inline-code">MySQL</span>
                    <span class="inline-code">HTML5</span>
                    <span class="inline-code">CSS3</span>
                    <span class="inline-code">JavaScript</span>
                  </div>
                </td>

                <td class="w-1/2 align-top">
                  <h3 class="text-lg font-bold mb-1">📚 Smart Library System</h3>
                  <p class="text-xs font-semibold text-[#9655F5] mb-2">Data-Driven Library Management & Analytics</p>
                  <p class="text-sm mb-3 leading-relaxed" style="color: var(--gh-muted);">
                    Automated book tracking and inventory analytics system built with object-oriented Python and Pandas reporting.
                  </p>
                  <div class="flex flex-wrap gap-1.5">
                    <span class="inline-code">Python</span>
                    <span class="inline-code">Pandas</span>
                    <span class="inline-code">OOP</span>
                    <span class="inline-code">Data Analytics</span>
                  </div>
                </td>
              </tr>
            </table>
          </div>
        </section>

        <div class="neon-divider"></div>

        <!-- 7. CURRENTLY EXPLORING & BUILDING -->
        <section>
          <h2 class="gh-section-title">🌱 Currently Exploring & Building</h2>
          <ul class="space-y-2.5 text-[15px] pl-1">
            <li>🔬 <strong>Deep Learning & Computer Vision:</strong> Architecting CNN pipelines for real-world image classification.</li>
            <li>🚢 <strong>MLOps & Model Deployment:</strong> Deploying Flask & ML models to cloud environments.</li>
            <li>🧩 <strong>Algorithmic Thinking:</strong> Sharpening Data Structures & Algorithms in Python and Java.</li>
            <li>🌐 <strong>Full-Stack Architecture:</strong> Designing scalable RESTful APIs and responsive user interfaces.</li>
          </ul>
        </section>

        <div class="neon-divider"></div>

        <!-- 8. GITHUB ANALYTICS & ACTIVITY -->
        <section>
          <h2 class="gh-section-title">📊 GitHub Analytics & Activity</h2>

          <!-- Side-by-side Stats & Top Languages -->
          <div class="grid grid-cols-1 md:grid-cols-12 gap-4 mb-4">
            <!-- GitHub Stats Card -->
            <div class="md:col-span-7 rounded-xl bg-[#0D1117] border border-[#30363d] p-5 text-[#C9D1D9] flex flex-col justify-between shadow-md">
              <div class="flex items-center justify-between mb-4">
                <h3 class="text-[#009DFF] font-bold text-base">Het Kakkad's GitHub Stats</h3>
                <span class="text-xs font-fira text-[#9655F5]">@hetkakkad7205</span>
              </div>
              <div class="grid grid-cols-2 gap-y-3 text-xs sm:text-sm">
                <div class="flex items-center gap-2">
                  <span class="text-[#9655F5]">⭐</span> Total Stars Earned: <strong class="text-white ml-auto pr-4">24</strong>
                </div>
                <div class="flex items-center gap-2">
                  <span class="text-[#9655F5]">🔄</span> Total Commits: <strong class="text-white ml-auto">310+</strong>
                </div>
                <div class="flex items-center gap-2">
                  <span class="text-[#9655F5]">🔀</span> Total PRs: <strong class="text-white ml-auto pr-4">18</strong>
                </div>
                <div class="flex items-center gap-2">
                  <span class="text-[#9655F5]">📦</span> Contributed to: <strong class="text-white ml-auto">12</strong>
                </div>
              </div>
              <div class="mt-4 pt-3 border-t border-[#30363d]/70 flex items-center justify-between text-xs text-[#8b949e]">
                <span>Rank: <strong class="text-[#009DFF]">A+</strong></span>
                <span>Streak: <strong class="text-[#9655F5]">19 Days 🔥</strong></span>
              </div>
            </div>

            <!-- Top Languages Card -->
            <div class="md:col-span-5 rounded-xl bg-[#0D1117] border border-[#30363d] p-5 text-[#C9D1D9] shadow-md">
              <h3 class="text-[#009DFF] font-bold text-base mb-3">Most Used Languages</h3>
              <!-- Progress Bar -->
              <div class="w-full h-2.5 rounded-full overflow-hidden flex mb-4 bg-[#161b22]">
                <div style="width: 44%" class="bg-[#009DFF]" title="Python 44%"></div>
                <div style="width: 26%" class="bg-[#9655F5]" title="PHP 26%"></div>
                <div style="width: 18%" class="bg-[#facc15]" title="JavaScript 18%"></div>
                <div style="width: 12%" class="bg-[#38bdf8]" title="HTML/CSS 12%"></div>
              </div>
              <div class="grid grid-cols-2 gap-y-2 text-xs">
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-full bg-[#009DFF]"></span> Python <span class="text-[#8b949e]">44%</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-full bg-[#9655F5]"></span> PHP <span class="text-[#8b949e]">26%</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-full bg-[#facc15]"></span> JavaScript <span class="text-[#8b949e]">18%</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-full bg-[#38bdf8]"></span> HTML/CSS <span class="text-[#8b949e]">12%</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Contribution Activity Line Graph SVG -->
          <div class="rounded-xl bg-[#0D1117] border border-[#30363d] p-4 sm:p-5 shadow-md">
            <div class="flex items-center justify-between mb-2">
              <span class="text-xs sm:text-sm font-semibold text-[#009DFF]">Het Kakkad's Contribution Graph</span>
              <span class="text-[11px] font-fira text-[#8b949e]">Last 30 Days</span>
            </div>
            <svg viewBox="0 0 800 180" class="w-full h-auto block" xmlns="http://www.w3.org/2000/svg">
              <defs>
                <linearGradient id="areaFill" x1="0%" y1="0%" x2="0%" y2="100%">
                  <stop offset="0%" stop-color="#9655F5" stop-opacity="0.45"/>
                  <stop offset="100%" stop-color="#009DFF" stop-opacity="0.0"/>
                </linearGradient>
              </defs>
              <!-- Horizontal Grid Lines -->
              <line x1="40" y1="30" x2="780" y2="30" stroke="#21262d" stroke-width="1"/>
              <line x1="40" y1="70" x2="780" y2="70" stroke="#21262d" stroke-width="1"/>
              <line x1="40" y1="110" x2="780" y2="110" stroke="#21262d" stroke-width="1"/>
              <line x1="40" y1="150" x2="780" y2="150" stroke="#30363d" stroke-width="1"/>

              <!-- Y-Axis Labels -->
              <text x="15" y="34" fill="#8b949e" font-size="10" font-family="Fira Code">12</text>
              <text x="15" y="74" fill="#8b949e" font-size="10" font-family="Fira Code">8</text>
              <text x="15" y="114" fill="#8b949e" font-size="10" font-family="Fira Code">4</text>
              <text x="15" y="154" fill="#8b949e" font-size="10" font-family="Fira Code">0</text>

              <!-- Area Under Curve -->
              <path d="M40,150 L40,125 L100,95 L160,115 L220,65 L280,82 L340,42 L400,75 L460,55 L520,88 L580,36 L640,62 L700,48 L760,28 L780,45 L780,150 Z" fill="url(#areaFill)"/>

              <!-- Line Path -->
              <path d="M40,125 L100,95 L160,115 L220,65 L280,82 L340,42 L400,75 L460,55 L520,88 L580,36 L640,62 L700,48 L760,28 L780,45" fill="none" stroke="#9655F5" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>

              <!-- Data Points -->
              <circle cx="40" cy="125" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
              <circle cx="100" cy="95" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
              <circle cx="160" cy="115" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
              <circle cx="220" cy="65" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
              <circle cx="280" cy="82" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
              <circle cx="340" cy="42" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
              <circle cx="400" cy="75" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
              <circle cx="460" cy="55" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
              <circle cx="520" cy="88" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
              <circle cx="580" cy="36" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
              <circle cx="640" cy="62" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
              <circle cx="700" cy="48" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
              <circle cx="760" cy="28" r="4" fill="#FFFFFF" stroke="#009DFF" stroke-width="2"/>
            </svg>
          </div>
        </section>

        <!-- 9. WAVING FOOTER -->
        <div class="mt-8 rounded-xl overflow-hidden">
          <svg viewBox="0 0 1200 135" class="w-full h-auto block" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <linearGradient id="footerWaveGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                <stop offset="0%" stop-color="#009DFF"/>
                <stop offset="50%" stop-color="#344C9A"/>
                <stop offset="100%" stop-color="#9655F5"/>
              </linearGradient>
            </defs>
            <path class="wave-path" d="M-50,35 C200,90 400,-10 650,40 C900,90 1050,5 1260,40 L1260,135 L-50,135 Z" fill="url(#footerWaveGrad)" opacity="0.5"/>
            <path d="M0,45 C260,5 480,95 760,40 C960,5 1100,65 1200,45 L1200,135 L0,135 Z" fill="url(#footerWaveGrad)"/>
            <text x="600" y="96" text-anchor="middle" fill="#FFFFFF" font-family="Inter, sans-serif" font-size="24" font-weight="700" letter-spacing="0.5">
              Code. Create. Innovate.
            </text>
          </svg>
        </div>

      </div>
    </div>
  </main>

  <script>
    // Animated Typing Simulation matching readme-typing-svg
    const phrases = [
      "Full-Stack Developer | Building Scalable Web Apps",
      "Data Science & AI Enthusiast",
      "Deep Learning & Computer Vision Explorer",
      "Turning Caffeine & Code into Digital Experiences"
    ];

    let phraseIndex = 0;
    let charIndex = 0;
    let isDeleting = false;
    const typingEl = document.getElementById("typingText");

    function typeLoop() {
      const currentPhrase = phrases[phraseIndex];

      if (!isDeleting) {
        typingEl.textContent = currentPhrase.substring(0, charIndex + 1);
        charIndex++;
        if (charIndex === currentPhrase.length) {
          isDeleting = true;
          setTimeout(typeLoop, 1800);
          return;
        }
      } else {
        typingEl.textContent = currentPhrase.substring(0, charIndex - 1);
        charIndex--;
        if (charIndex === 0) {
          isDeleting = false;
          phraseIndex = (phraseIndex + 1) % phrases.length;
        }
      }

      const speed = isDeleting ? 28 : 52;
      setTimeout(typeLoop, speed);
    }

    // Theme Switcher between GitHub Dark Mode & Light Mode
    function toggleTheme() {
      const body = document.body;
      const label = document.getElementById("themeLabel");
      const icon = document.getElementById("themeIcon");

      body.classList.toggle("light-theme");
      if (body.classList.contains("light-theme")) {
        label.textContent = "GitHub Light Mode";
        icon.textContent = "☀️";
      } else {
        label.textContent = "GitHub Dark Mode";
        icon.textContent = "🌙";
      }
    }

    window.addEventListener("DOMContentLoaded", typeLoop);
  </script>
</body>
</html>
