<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>@altumiya // Altaf Hussain — Full-Stack Web Developer</title>

  <!-- Google Fonts: Outfit, Inter, JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&family=Outfit:wght@700;800;900&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['Outfit', 'sans-serif'],
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            obsidian: '#070b14',
            slateCard: '#0e1525',
            emeraldNeon: '#00ffa3',
            cyanElectric: '#38bdf8',
            violetGlow: '#8b5cf6',
            amberWarm: '#f59e0b',
          }
        }
      }
    };
  </script>

  <style>
    :root {
      --bg-start: #070b14;
      --bg-end: #0c1322;
      --card-bg: rgba(14, 21, 37, 0.84);
      --card-border: rgba(148, 163, 184, 0.15);
      --emerald: #00ffa3;
      --cyan: #38bdf8;
      --violet: #8b5cf6;
      --amber: #f59e0b;
    }

    * {
      box-sizing: border-box;
    }

    body {
      background: linear-gradient(180deg, var(--bg-start) 0%, var(--bg-end) 50%, var(--bg-start) 100%);
      color: #e2e8f0;
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
      min-height: 100vh;
    }

    /* Subtle translucent dark grid background overlay */
    .bg-grid-overlay {
      background-image:
        linear-gradient(to right, rgba(148, 163, 184, 0.045) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(148, 163, 184, 0.045) 1px, transparent 1px);
      background-size: 40px 40px;
    }

    /* Ambient radial glows */
    .ambient-hero-glow {
      background:
        radial-gradient(circle at 22% 28%, rgba(0, 255, 163, 0.12), transparent 42%),
        radial-gradient(circle at 78% 30%, rgba(56, 189, 248, 0.14), transparent 45%),
        radial-gradient(circle at 65% 42%, rgba(139, 92, 246, 0.12), transparent 40%);
    }

    .ambient-terrain-glow {
      background:
        radial-gradient(ellipse at 50% 55%, rgba(0, 255, 163, 0.09), transparent 58%),
        radial-gradient(ellipse at 50% 60%, rgba(56, 189, 248, 0.08), transparent 68%);
    }

    /* Massive neon glowing display title */
    .hero-neon-title {
      font-family: 'Outfit', sans-serif;
      color: #ffffff;
      text-shadow:
        0 0 14px rgba(0, 255, 163, 0.72),
        0 0 32px rgba(0, 255, 163, 0.35),
        0 0 60px rgba(56, 189, 248, 0.22);
      letter-spacing: 0.02em;
    }

    /* Bento Card Styling */
    .bento-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 12px;
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      transition: border-color 0.25s ease, box-shadow 0.25s ease, transform 0.25s ease;
    }

    .bento-card:hover {
      border-color: rgba(0, 255, 163, 0.35);
      box-shadow: 0 0 28px rgba(0, 255, 163, 0.07), 0 12px 32px rgba(0, 0, 0, 0.35);
    }

    /* Glass Navbar */
    .glass-nav {
      background: rgba(7, 11, 20, 0.78);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border-bottom: 1px solid rgba(148, 163, 184, 0.12);
    }

    /* Blinking cursor */
    .cursor-blink {
      display: inline-block;
      width: 8px;
      height: 15px;
      background-color: #00ffa3;
      vertical-align: middle;
      margin-left: 4px;
      animation: blink 1s step-end infinite;
    }

    @keyframes blink {
      0%, 100% { opacity: 1; }
      50% { opacity: 0; }
    }

    /* Pulsing dot */
    @keyframes pulseGlow {
      0%, 100% { transform: scale(1); opacity: 1; box-shadow: 0 0 0 0 rgba(0, 255, 163, 0.7); }
      50% { transform: scale(1.15); opacity: 0.85; box-shadow: 0 0 0 6px rgba(0, 255, 163, 0); }
    }

    .live-dot {
      animation: pulseGlow 2s infinite;
    }

    /* Streak bar glow */
    .streak-bar {
      background: linear-gradient(90deg, #ef4444 0%, #f97316 45%, #facc15 100%);
      box-shadow: 0 0 14px rgba(249, 115, 22, 0.65);
    }

    /* Timeline milestone node hover pulse */
    .milestone-node {
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }
    .milestone-group:hover .milestone-node {
      transform: scale(1.22);
    }

    /* Tech icon tile tooltip */
    .tech-tile {
      position: relative;
      transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
    }
    .tech-tile:hover {
      transform: translateY(-3px);
      border-color: rgba(0, 255, 163, 0.45);
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.45);
    }
    .tech-tooltip {
      opacity: 0;
      pointer-events: none;
      transform: translate(-50%, 6px);
      transition: opacity 0.18s ease, transform 0.18s ease;
    }
    .tech-tile:hover .tech-tooltip {
      opacity: 1;
      transform: translate(-50%, 0);
    }

    /* SVG git branch flow animation */
    .git-flow-dot {
      filter: drop-shadow(0 0 4px currentColor);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #070b14;
    }
    ::-webkit-scrollbar-thumb {
      background: #1e293b;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #334155;
    }
  </style>
</head>
<body class="bg-grid-overlay antialiased selection:bg-emeraldNeon/30 selection:text-emeraldNeon">

  <!-- ========================================================= -->
  <!-- 1. STICKY GLASS TOP NAVBAR                                -->
  <!-- ========================================================= -->
  <header id="top" class="glass-nav sticky top-0 z-50 w-full">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
      <!-- Left: Brand -->
      <a href="#overview" class="flex items-center gap-2.5 group shrink-0">
        <span class="w-8 h-8 rounded-full bg-slate-900 border border-slate-700/80 flex items-center justify-center group-hover:border-emeraldNeon/60 transition-colors">
          <svg class="w-4 h-4 text-white" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
            <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
          </svg>
        </span>
        <span class="font-mono text-xs sm:text-sm font-semibold tracking-tight text-white">
          <span class="text-emeraldNeon">@altumiya</span> <span class="text-slate-500">//</span> Altaf Hussain
        </span>
      </a>

      <!-- Center: Smooth Scroll Navigation -->
      <nav class="hidden lg:flex items-center gap-6 text-xs font-medium text-slate-400">
        <a href="#overview" class="hover:text-emeraldNeon transition-colors">Overview</a>
        <a href="#about" class="hover:text-emeraldNeon transition-colors">About</a>
        <a href="#tech-stack" class="hover:text-emeraldNeon transition-colors">Tech Stack</a>
        <a href="#contributions" class="hover:text-emeraldNeon transition-colors">Contributions</a>
        <a href="#projects" class="hover:text-emeraldNeon transition-colors">Projects</a>
        <a href="#connect" class="hover:text-emeraldNeon transition-colors">Connect</a>
      </nav>

      <!-- Right: Live Status & Follow Button -->
      <div class="flex items-center gap-2.5 shrink-0">
        <div class="hidden sm:flex items-center gap-2 px-3 py-1.5 rounded-full bg-emerald-950/60 border border-emeraldNeon/35 text-[11px] font-mono text-emeraldNeon">
          <span class="w-2 h-2 rounded-full bg-emeraldNeon live-dot"></span>
          <span>LIVE: active_session_altaf.ts</span>
        </div>
        <a href="https://github.com/altumiya" target="_blank" rel="noopener noreferrer"
           class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg bg-slate-900/90 hover:bg-slate-800 border border-slate-700/80 hover:border-emeraldNeon/50 text-xs font-medium text-slate-100 transition-all">
          <span>+ Follow on GitHub</span>
        </a>
      </div>
    </div>
  </header>

  <!-- ========================================================= -->
  <!-- 2. HERO SECTION                                           -->
  <!-- ========================================================= -->
  <section id="overview" class="relative ambient-hero-glow pt-10 pb-14 sm:pt-14 sm:pb-20 overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-8 items-center">

        <!-- Left Column: Massive Display Title + Badges + Terminal -->
        <div class="lg:col-span-7 flex flex-col items-start">
          <!-- Name Row 1 + Handle Pill -->
          <div class="flex flex-wrap items-center gap-3 sm:gap-4">
            <h1 class="hero-neon-title text-6xl sm:text-7xl xl:text-[84px] font-black leading-[0.92] tracking-tight uppercase">
              ALTAF
            </h1>
            <span class="inline-flex items-center px-3.5 py-1.5 rounded-lg bg-teal-950/75 border border-emeraldNeon/60 text-emeraldNeon font-mono text-sm sm:text-base font-semibold shadow-[0_0_20px_rgba(0,255,163,0.18)]">
              @altumiya
            </span>
          </div>

          <!-- Name Row 2 -->
          <h2 class="hero-neon-title text-6xl sm:text-7xl xl:text-[84px] font-black leading-[0.95] tracking-tight uppercase mt-1">
            HUSSAIN
          </h2>

          <!-- Subtitle -->
          <p class="mt-5 text-xs sm:text-sm font-medium tracking-[0.14em] text-slate-300 uppercase max-w-xl leading-relaxed">
            FULL-STACK WEB DEVELOPER • BUILDING MODERN, RESPONSIVE &amp; INTERACTIVE APPLICATIONS
          </p>

          <!-- Dark Pill Tags Row -->
          <div class="mt-5 flex flex-wrap gap-2">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md bg-slate-900/90 border border-slate-700/80 text-xs font-medium text-amberWarm">
              <span>★</span> <span class="text-slate-200">Full-Stack Developer</span>
            </span>
            <span class="px-3 py-1 rounded-md bg-slate-900/90 border border-slate-700/80 text-xs font-medium text-slate-300">Frontend &amp; Backend</span>
            <span class="px-3 py-1 rounded-md bg-slate-900/90 border border-slate-700/80 text-xs font-medium text-slate-300">Next.js / React</span>
            <span class="px-3 py-1 rounded-md bg-slate-900/90 border border-slate-700/80 text-xs font-medium text-slate-300">Node.js / Express</span>
            <span class="px-3 py-1 rounded-md bg-slate-900/90 border border-slate-700/80 text-xs font-medium text-slate-300">AWS &amp; Cloud</span>
            <span class="px-3 py-1 rounded-md bg-slate-900/90 border border-slate-700/80 text-xs font-medium text-slate-300">MongoDB</span>
          </div>

          <!-- Terminal Waveform Box -->
          <div class="mt-7 w-full max-w-xl bento-card p-4 bg-[#090f1d]/90 border-slate-700/60">
            <div class="flex items-center justify-between text-xs font-mono mb-2.5">
              <div class="flex items-center gap-2 truncate">
                <span class="text-cyanElectric">npm run dev</span>
                <span class="text-amberWarm">--altaf-portfolio</span>
              </div>
              <span class="text-emeraldNeon font-semibold shrink-0">[60 FPS]</span>
            </div>

            <!-- HTML5 Animated Sine Wave Canvas -->
            <div class="relative w-full h-14 rounded-lg overflow-hidden bg-slate-950/60 border border-slate-800/70">
              <canvas id="waveCanvas" class="w-full h-full block"></canvas>
            </div>

            <div class="mt-2.5 font-mono text-xs sm:text-[13px] text-slate-300 flex items-center">
              <span class="text-emeraldNeon mr-2">&gt;</span>
              <span>building cleaner, smarter, scalable solutions...</span>
              <span class="cursor-blink"></span>
            </div>
          </div>
        </div>

        <!-- Right Column: Interactive 3D Orbiting Tech Sphere -->
        <div class="lg:col-span-5 flex items-center justify-center">
          <div id="sphereContainer" class="relative w-full max-w-[440px] aspect-square flex items-center justify-center">
            <canvas id="sphereCanvas" class="w-full h-full block cursor-grab active:cursor-grabbing"></canvas>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ========================================================= -->
  <!-- 3. SECTION 01 // ABOUT ME & GITHUB STATS                  -->
  <!-- ========================================================= -->
  <section id="about" class="py-10 sm:py-14">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="flex items-center gap-2.5 mb-6">
        <span class="font-mono text-sm font-bold text-emeraldNeon">01 //</span>
        <h3 class="font-display text-lg sm:text-xl font-bold tracking-wide text-white uppercase">
          ABOUT ME &amp; GITHUB STATS
        </h3>
      </div>

      <!-- Top Row: 3 Equal Bento Cards -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-5">

        <!-- Card 1: About Me -->
        <div class="bento-card p-5 flex flex-col justify-between">
          <div>
            <div class="flex items-center gap-2 text-slate-200 font-semibold text-sm mb-3">
              <svg class="w-4 h-4 text-cyanElectric" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
              </svg>
              <span>About Me</span>
            </div>
            <p class="text-sm text-slate-300 leading-relaxed">
              Passionate developer who loves building practical, user-friendly, and visually engaging web applications. Focused on frontend, backend, and cloud architectures.
            </p>
          </div>
          <div class="mt-4 pt-3 border-t border-slate-800/80 flex items-center justify-between text-xs font-mono text-slate-400">
            <span>Location: India</span>
            <span class="text-emeraldNeon">Open to Collaborate</span>
          </div>
        </div>

        <!-- Card 2: GitHub Insights -->
        <div class="bento-card p-5 flex flex-col justify-between">
          <div class="flex items-center justify-between mb-2">
            <div class="flex items-center gap-2 text-slate-200 font-semibold text-sm">
              <svg class="w-4 h-4 text-emeraldNeon" fill="currentColor" viewBox="0 0 24 24">
                <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
              </svg>
              <span>GitHub Insights</span>
            </div>
            <span id="insightsSourceBadge" class="text-[10px] font-mono px-2 py-0.5 rounded bg-slate-800/80 text-slate-400">SYNCING...</span>
          </div>

          <div class="mb-2">
            <div id="totalContributionsVal" class="font-display text-3xl font-extrabold text-white tracking-tight">1,284</div>
            <div class="text-xs text-slate-400">Total Contributions (Last 365 Days)</div>
          </div>

          <!-- Glowing Area Spline SVG -->
          <div class="w-full h-16 mt-1">
            <svg viewBox="0 0 280 72" class="w-full h-full overflow-visible" preserveAspectRatio="none">
              <defs>
                <linearGradient id="splineArea" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stop-color="#00ffa3" stop-opacity="0.35" />
                  <stop offset="100%" stop-color="#38bdf8" stop-opacity="0.0" />
                </linearGradient>
                <linearGradient id="splineStroke" x1="0" y1="0" x2="1" y2="0">
                  <stop offset="0%" stop-color="#38bdf8" />
                  <stop offset="60%" stop-color="#00ffa3" />
                  <stop offset="100%" stop-color="#38bdf8" />
                </linearGradient>
              </defs>
              <path id="splineFillPath" d="M 0 62 C 35 55, 55 48, 85 50 C 115 52, 135 34, 165 36 C 185 38, 198 14, 215 16 C 235 18, 255 32, 280 22 L 280 72 L 0 72 Z" fill="url(#splineArea)" />
              <path id="splineLinePath" d="M 0 62 C 35 55, 55 48, 85 50 C 115 52, 135 34, 165 36 C 185 38, 198 14, 215 16 C 235 18, 255 32, 280 22" fill="none" stroke="url(#splineStroke)" stroke-width="2.5" stroke-linecap="round" />
              <!-- Vertical dashed line at peak -->
              <line x1="215" y1="16" x2="215" y2="70" stroke="#00ffa3" stroke-opacity="0.45" stroke-dasharray="3 3" stroke-width="1" />
              <!-- Pulsing peak node -->
              <circle cx="215" cy="16" r="8" fill="#00ffa3" fill-opacity="0.22">
                <animate attributeName="r" values="6;11;6" dur="2.2s" repeatCount="indefinite" />
                <animate attributeName="fill-opacity" values="0.35;0.05;0.35" dur="2.2s" repeatCount="indefinite" />
              </circle>
              <circle cx="215" cy="16" r="3.5" fill="#ffffff" stroke="#00ffa3" stroke-width="2" />
            </svg>
          </div>
        </div>

        <!-- Card 3: Commit Streak -->
        <div class="bento-card p-5 flex flex-col justify-between">
          <div class="flex items-center justify-between mb-2">
            <div class="flex items-center gap-2 text-slate-200 font-semibold text-sm">
              <svg class="w-4 h-4 text-amberWarm" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
              <span>Commit Streak</span>
            </div>
            <span class="text-lg" aria-label="Fire">🔥</span>
          </div>

          <div class="flex items-end justify-between gap-4 mb-3">
            <div>
              <div id="streakDaysVal" class="font-display text-3xl font-extrabold text-white tracking-tight">42</div>
              <div class="text-xs text-slate-400">Days Active Streak</div>
            </div>
            <div class="flex-1 max-w-[130px] pb-1.5">
              <div class="w-full h-2 rounded-full bg-slate-800 overflow-hidden">
                <div class="streak-bar h-full rounded-full w-[82%]"></div>
              </div>
            </div>
          </div>

          <!-- 12-Month 2-Row Mini Heatmap -->
          <div>
            <div class="grid grid-cols-12 gap-1 text-[9px] font-mono text-slate-500 mb-1 text-center">
              <span>Jan</span><span>Feb</span><span>Mar</span><span>Apr</span><span>May</span><span>Jun</span>
              <span>Jul</span><span>Aug</span><span>Sep</span><span>Oct</span><span>Nov</span><span>Dec</span>
            </div>
            <div id="miniHeatmapGrid" class="grid grid-cols-12 gap-1">
              <!-- Populated by JS -->
            </div>
          </div>
        </div>

      </div>

      <!-- Bottom Row: 2 Bento Cards (~64% / ~36% split) -->
      <div id="tech-stack" class="grid grid-cols-1 lg:grid-cols-12 gap-5 mt-5">

        <!-- Card 4: Tech Stack & Languages -->
        <div class="bento-card p-5 lg:col-span-8">
          <div class="flex items-center justify-between mb-4">
            <div class="flex items-center gap-2 text-slate-200 font-semibold text-sm">
              <svg class="w-4 h-4 text-cyanElectric" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
              <span>Tech Stack &amp; Languages</span>
            </div>
            <span class="text-[11px] font-mono text-slate-500">16 CORE TECHNOLOGIES</span>
          </div>

          <div id="techStackGrid" class="grid grid-cols-4 sm:grid-cols-8 gap-2.5">
            <!-- Populated by JS with crisp brand tiles & hover tooltips -->
          </div>
        </div>

        <!-- Card 5: Open Source Pull Requests -->
        <div class="bento-card p-5 lg:col-span-4 flex flex-col justify-between">
          <div class="flex items-center gap-2 text-slate-200 font-semibold text-sm mb-3">
            <svg class="w-4 h-4 text-emeraldNeon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M8 7a2 2 0 100-4 2 2 0 000 4zm0 14a2 2 0 100-4 2 2 0 000 4zm8-10a2 2 0 100-4 2 2 0 000 4zM8 7v10m8-6v2a4 4 0 01-4 4H8" />
            </svg>
            <span>Open Source Pull Requests</span>
          </div>

          <div class="flex items-center justify-between gap-3 my-auto">
            <!-- Animated Glowing Git Branch Merge SVG -->
            <div class="flex-1">
              <svg viewBox="0 0 210 105" class="w-full h-24 overflow-visible">
                <defs>
                  <linearGradient id="branchCyan" x1="0" y1="0" x2="1" y2="0">
                    <stop offset="0%" stop-color="#38bdf8" />
                    <stop offset="100%" stop-color="#00ffa3" />
                  </linearGradient>
                  <linearGradient id="branchViolet" x1="0" y1="0" x2="1" y2="0">
                    <stop offset="0%" stop-color="#8b5cf6" />
                    <stop offset="100%" stop-color="#38bdf8" />
                  </linearGradient>
                </defs>

                <!-- Main Horizontal Line -->
                <path id="gitMain" d="M 14 52 L 182 52" stroke="url(#branchCyan)" stroke-width="2.5" fill="none" />
                <!-- Top Branch -->
                <path id="gitTop" d="M 42 52 C 58 52, 62 20, 84 20 L 118 20 C 138 20, 144 52, 162 52" stroke="#38bdf8" stroke-width="2" fill="none" stroke-opacity="0.85" />
                <!-- Bottom Violet Branch -->
                <path id="gitBot" d="M 52 52 C 68 52, 74 84, 96 84 L 122 84 C 142 84, 148 52, 166 52" stroke="url(#branchViolet)" stroke-width="2" fill="none" stroke-opacity="0.9" />

                <!-- Static Nodes -->
                <circle cx="14" cy="52" r="4.5" fill="#8b5cf6" />
                <circle cx="84" cy="20" r="4" fill="#38bdf8" />
                <circle cx="118" cy="20" r="4" fill="#00ffa3" />
                <circle cx="96" cy="84" r="4.5" fill="#8b5cf6" />

                <!-- Animated Flowing Light Dots -->
                <circle r="3" fill="#00ffa3" class="git-flow-dot">
                  <animateMotion dur="2.6s" repeatCount="indefinite" path="M 14 52 L 182 52" />
                </circle>
                <circle r="2.8" fill="#38bdf8" class="git-flow-dot">
                  <animateMotion dur="3.1s" repeatCount="indefinite" path="M 42 52 C 58 52, 62 20, 84 20 L 118 20 C 138 20, 144 52, 162 52" />
                </circle>
                <circle r="2.8" fill="#a78bfa" class="git-flow-dot">
                  <animateMotion dur="3.4s" repeatCount="indefinite" path="M 52 52 C 68 52, 74 84, 96 84 L 122 84 C 142 84, 148 52, 166 52" />
                </circle>

                <!-- Final Merged Emerald Node -->
                <circle cx="182" cy="52" r="11" fill="#00ffa3" fill-opacity="0.2">
                  <animate attributeName="r" values="8;13;8" dur="2s" repeatCount="indefinite" />
                </circle>
                <circle cx="182" cy="52" r="5.5" fill="#00ffa3" stroke="#ffffff" stroke-width="1.5" />
              </svg>
            </div>

            <!-- Metric -->
            <div class="text-right shrink-0">
              <div id="mergedCommitsVal" class="font-display text-2xl sm:text-3xl font-extrabold text-emeraldNeon">+820</div>
              <div class="text-xs text-slate-400">Commits merged</div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ========================================================= -->
  <!-- 4. SECTION 02 // THE CONTRIBUTION TOPOGRAPHY (365 DAYS)   -->
  <!-- ========================================================= -->
  <section id="contributions" class="py-12 sm:py-16 relative ambient-terrain-glow">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 mb-4">
        <div>
          <div class="flex items-center gap-2.5">
            <span class="font-mono text-sm font-bold text-emeraldNeon">02 //</span>
            <h3 class="font-display text-lg sm:text-xl font-bold tracking-wide text-white uppercase">
              THE CONTRIBUTION TOPOGRAPHY (365 DAYS)
            </h3>
          </div>
          <p class="text-xs sm:text-sm text-slate-400 mt-1">
            Interactive 3D voxel activity terrain • <span class="font-mono text-cyanElectric">@altumiya</span>
          </p>
        </div>

        <div id="terrainDataStatus" class="inline-flex items-center gap-2 self-start sm:self-auto px-3 py-1 rounded-full bg-slate-900/90 border border-slate-700/80 text-[11px] font-mono text-slate-300">
          <span class="w-2 h-2 rounded-full bg-cyanElectric animate-pulse"></span>
          <span>LOADING GITHUB DATA...</span>
        </div>
      </div>

      <!-- Full-Width Interactive Canvas Container -->
      <div class="relative w-full rounded-2xl overflow-hidden border border-slate-800/80 bg-[#070c17]/75 shadow-[0_20px_60px_rgba(0,0,0,0.5)]">
        <div class="relative w-full h-[360px] sm:h-[440px] lg:h-[500px]">
          <canvas id="terrainCanvas" class="w-full h-full block cursor-crosshair"></canvas>

          <!-- Floating Glass Tooltip -->
          <div id="voxelTooltip" class="hidden pointer-events-none absolute z-20 px-3.5 py-2.5 rounded-xl bg-slate-900/95 border border-emeraldNeon/45 shadow-[0_8px_30px_rgba(0,0,0,0.65)] backdrop-blur-md min-w-[175px]">
            <div id="tooltipDate" class="font-mono text-xs font-bold text-white">Nov 18, 2026</div>
            <div class="mt-1 flex items-center gap-1.5 text-xs text-emeraldNeon font-mono">
              <span>•</span>
              <span id="tooltipCommits">24 Commits</span>
            </div>
            <div id="tooltipNote" class="mt-0.5 text-[11px] text-slate-400">Merged movieapp core</div>
          </div>
        </div>
      </div>

      <!-- Interactive Bottom Control Pill Bar -->
      <div class="mt-5 flex justify-center">
        <div class="inline-flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 px-3 py-2 rounded-xl bg-slate-900/90 border border-slate-700/70 backdrop-blur-md shadow-lg">
          <button id="btnPlayTimeline" type="button"
                  class="px-3 py-1.5 rounded-lg font-mono text-[11px] sm:text-xs font-medium text-emeraldNeon bg-emeraldNeon/10 hover:bg-emeraldNeon/20 border border-emeraldNeon/30 transition-all cursor-pointer">
            [▶ PLAY TIMELINE]
          </button>
          <button id="btnSpeed" type="button"
                  class="px-3 py-1.5 rounded-lg font-mono text-[11px] sm:text-xs font-medium text-slate-300 hover:text-white hover:bg-slate-800/90 border border-transparent hover:border-slate-700 transition-all cursor-pointer">
            [SPEED: 1.5X]
          </button>
          <button id="btnToggleView" type="button"
                  class="px-3 py-1.5 rounded-lg font-mono text-[11px] sm:text-xs font-medium text-cyanElectric hover:text-white hover:bg-slate-800/90 border border-transparent hover:border-cyanElectric/40 transition-all cursor-pointer">
            [TOGGLE VIEW: 3D VOXELS / HEATMAP]
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- ========================================================= -->
  <!-- 5. SECTION 03 // FEATURED PROJECTS & OPEN SOURCE REPOS    -->
  <!-- ========================================================= -->
  <section id="projects" class="py-12 sm:py-16">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="flex items-center justify-between mb-6">
        <div class="flex items-center gap-2.5">
          <span class="font-mono text-sm font-bold text-emeraldNeon">03 //</span>
          <h3 class="font-display text-lg sm:text-xl font-bold tracking-wide text-white uppercase">
            FEATURED PROJECTS &amp; OPEN SOURCE REPOSITORIES
          </h3>
        </div>
        <a href="https://github.com/altumiya?tab=repositories" target="_blank" rel="noopener noreferrer"
           class="hidden sm:inline-flex items-center gap-1 font-mono text-xs text-cyanElectric hover:text-emeraldNeon transition-colors">
          <span>View all on GitHub →</span>
        </a>
      </div>

      <!-- 4-Column Responsive Bento Grid -->
      <div id="projectsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
        <!-- Populated by JS with custom dark UI schematics + live GitHub stars/forks -->
      </div>
    </div>
  </section>

  <!-- ========================================================= -->
  <!-- 6. SECTION 04 // GOALS & GROWTH TIMELINE                  -->
  <!-- ========================================================= -->
  <section id="goals" class="py-12 sm:py-16">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="flex items-center gap-2.5 mb-6">
        <span class="font-mono text-sm font-bold text-emeraldNeon">04 //</span>
        <h3 class="font-display text-lg sm:text-xl font-bold tracking-wide text-white uppercase">
          GOALS &amp; GROWTH TIMELINE
        </h3>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
        <!-- Left (~65%): Horizontal Glowing Gradient Timeline -->
        <div class="lg:col-span-8 bento-card p-6 sm:p-8">
          <div class="relative pt-4 pb-2">
            <!-- Connecting Gradient Line -->
            <div class="hidden sm:block absolute top-[26px] left-[10%] right-[10%] h-[3px] rounded-full bg-gradient-to-r from-cyanElectric via-emeraldNeon via-amberWarm to-violetGlow shadow-[0_0_16px_rgba(0,255,163,0.45)]"></div>

            <!-- 4 Milestone Nodes -->
            <div class="grid grid-cols-1 sm:grid-cols-4 gap-6 sm:gap-3 relative z-10">
              <!-- Node 1 -->
              <div class="milestone-group flex sm:flex-col items-center sm:text-center gap-4 sm:gap-3 cursor-default">
                <div class="milestone-node w-6 h-6 rounded-full bg-slate-950 border-2 border-cyanElectric flex items-center justify-center shadow-[0_0_16px_rgba(56,189,248,0.85)] shrink-0">
                  <span class="w-2.5 h-2.5 rounded-full bg-cyanElectric"></span>
                </div>
                <div>
                  <div class="text-xs sm:text-[13px] font-semibold text-white">Frontend Architecture</div>
                  <div class="text-[11px] font-mono text-cyanElectric mt-0.5">(Next.js)</div>
                </div>
              </div>

              <!-- Node 2 -->
              <div class="milestone-group flex sm:flex-col items-center sm:text-center gap-4 sm:gap-3 cursor-default">
                <div class="milestone-node w-6 h-6 rounded-full bg-slate-950 border-2 border-emeraldNeon flex items-center justify-center shadow-[0_0_16px_rgba(0,255,163,0.85)] shrink-0">
                  <span class="w-2.5 h-2.5 rounded-full bg-emeraldNeon"></span>
                </div>
                <div>
                  <div class="text-xs sm:text-[13px] font-semibold text-white">Scalable Backend Logic</div>
                  <div class="text-[11px] font-mono text-emeraldNeon mt-0.5">(Node)</div>
                </div>
              </div>

              <!-- Node 3 -->
              <div class="milestone-group flex sm:flex-col items-center sm:text-center gap-4 sm:gap-3 cursor-default">
                <div class="milestone-node w-6 h-6 rounded-full bg-slate-950 border-2 border-amberWarm flex items-center justify-center shadow-[0_0_16px_rgba(245,158,11,0.85)] shrink-0">
                  <span class="w-2.5 h-2.5 rounded-full bg-amberWarm"></span>
                </div>
                <div>
                  <div class="text-xs sm:text-[13px] font-semibold text-white">Cloud Deployment</div>
                  <div class="text-[11px] font-mono text-amberWarm mt-0.5">(AWS)</div>
                </div>
              </div>

              <!-- Node 4 -->
              <div class="milestone-group flex sm:flex-col items-center sm:text-center gap-4 sm:gap-3 cursor-default">
                <div class="milestone-node w-6 h-6 rounded-full bg-slate-950 border-2 border-violetGlow flex items-center justify-center shadow-[0_0_16px_rgba(139,92,246,0.85)] shrink-0">
                  <span class="w-2.5 h-2.5 rounded-full bg-violetGlow"></span>
                </div>
                <div>
                  <div class="text-xs sm:text-[13px] font-semibold text-white">Clean, Scalable Practices</div>
                  <div class="text-[11px] font-mono text-violetGlow mt-0.5">(DSA &amp; OOPS)</div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Right (~35%): Fun Fact Bento Card -->
        <div class="lg:col-span-4 bento-card p-6 h-full flex flex-col justify-center">
          <div class="flex items-center gap-2 text-sm font-semibold text-white mb-2">
            <span class="text-emeraldNeon">⚡</span>
            <span>Fun Fact</span>
          </div>
          <p class="text-sm text-slate-300 leading-relaxed">
            I enjoy building projects that solve real problems, even if they start small. Consistency, experimentation &amp; curiosity drive tech growth.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- ========================================================= -->
  <!-- 7. CONNECT & FOOTER                                       -->
  <!-- ========================================================= -->
  <footer id="connect" class="mt-8 border-t border-slate-800/80 bg-[#060a12]/90">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
      <div class="font-display text-sm font-bold tracking-wider text-slate-300 uppercase mb-4">
        CONNECT &amp; FOOTER
      </div>

      <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-5">
        <!-- Left: Terminal Clone Box -->
        <div class="flex flex-wrap sm:flex-nowrap items-center justify-between gap-3 px-4 py-3 rounded-xl bg-slate-950/90 border border-slate-800 w-full lg:max-w-xl">
          <code id="cloneCmdText" class="font-mono text-xs sm:text-sm text-slate-300 truncate">
            <span class="text-emeraldNeon">~</span> git clone https://github.com/altumiya/altumiya.git
          </code>
          <div class="flex items-center gap-2 shrink-0">
            <button id="btnCopyClone" type="button"
                    class="px-3 py-1.5 rounded-md bg-slate-800 hover:bg-emeraldNeon/20 border border-slate-700 hover:border-emeraldNeon/50 font-mono text-[11px] font-semibold text-slate-200 hover:text-emeraldNeon transition-all cursor-pointer">
              COPY
            </button>
            <a href="https://github.com/altumiya" target="_blank" rel="noopener noreferrer"
               class="px-3 py-1.5 rounded-md bg-slate-800 hover:bg-slate-700 border border-slate-700 font-mono text-[11px] font-semibold text-slate-300 hover:text-white transition-all">
              FORK
            </a>
          </div>
        </div>

        <!-- Right: Sleek Action Buttons -->
        <div class="flex flex-wrap items-center gap-3">
          <a href="https://github.com/altumiya" target="_blank" rel="noopener noreferrer"
             class="flex items-center gap-2.5 px-4 py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 border border-slate-800 hover:border-emeraldNeon/45 transition-all">
            <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
              <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
            </svg>
            <div class="leading-tight">
              <div class="text-[10px] text-slate-400">GitHub</div>
              <div class="text-xs font-semibold text-white font-mono">@altumiya</div>
            </div>
          </a>

          <a href="https://www.linkedin.com/in/altaf-hussain-shaikh-0625b117b" target="_blank" rel="noopener noreferrer"
             class="flex items-center gap-2.5 px-4 py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 border border-slate-800 hover:border-cyanElectric/45 transition-all">
            <svg class="w-5 h-5 text-cyanElectric" fill="currentColor" viewBox="0 0 24 24">
              <path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z" />
            </svg>
            <div class="leading-tight">
              <div class="text-[10px] text-slate-400">LinkedIn</div>
              <div class="text-xs font-semibold text-white">Altaf Hussain Shaikh</div>
            </div>
          </a>

          <a href="https://github.com/altumiya?tab=repositories" target="_blank" rel="noopener noreferrer"
             class="flex items-center gap-2.5 px-4 py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 border border-slate-800 hover:border-violetGlow/50 transition-all">
            <svg class="w-5 h-5 text-emeraldNeon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 7v10a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-6l-2-2H5a2 2 0 00-2 2z" />
            </svg>
            <div class="leading-tight">
              <div class="text-[10px] text-slate-400">All Repositories</div>
              <div class="text-xs font-semibold text-white">Explore Repos</div>
            </div>
          </a>
        </div>
      </div>

      <!-- Bottom Minimal Footer Bar -->
      <div class="mt-8 pt-6 border-t border-slate-800/70 flex flex-col sm:flex-row items-center justify-between gap-3 text-[11px] font-mono text-slate-500">
        <div>DESIGNED WITH MOTION • ALL SYSTEMS OPERATIONAL • © 2026 ALTAF HUSSAIN</div>
        <a href="#top" class="text-slate-400 hover:text-emeraldNeon transition-colors">Back to Top ↑</a>
      </div>
    </div>
  </footer>

  <!-- ========================================================= -->
  <!-- INTERACTIVE JAVASCRIPT ENGINE                             -->
  <!-- ========================================================= -->
  <script>
    (function () {
      'use strict';

      const GITHUB_USERNAME = 'altumiya';

      /* ---------------------------------------------------------
         UTILITY: High-DPI Canvas Resize Helper
      --------------------------------------------------------- */
      function setupHiDPICanvas(canvas) {
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        const rect = canvas.getBoundingClientRect();
        const width = Math.max(1, Math.floor(rect.width));
        const height = Math.max(1, Math.floor(rect.height));
        if (canvas.width !== Math.floor(width * dpr) || canvas.height !== Math.floor(height * dpr)) {
          canvas.width = Math.floor(width * dpr);
          canvas.height = Math.floor(height * dpr);
        }
        const ctx = canvas.getContext('2d');
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        return { ctx, width, height };
      }

      /* ---------------------------------------------------------
         1. TERMINAL SINE WAVEFORM ANIMATION
      --------------------------------------------------------- */
      function initWaveform() {
        const canvas = document.getElementById('waveCanvas');
        if (!canvas) return;
        let phase = 0;

        function drawWave() {
          const { ctx, width, height } = setupHiDPICanvas(canvas);
          ctx.clearRect(0, 0, width, height);

          const midY = height * 0.5;
          const waves = [
            { amp: 10, freq: 0.022, speed: 0.045, color: 'rgba(56, 189, 248, 0.9)', width: 2.2, blur: 10 },
            { amp: 13, freq: 0.016, speed: 0.032, color: 'rgba(139, 92, 246, 0.85)', width: 1.8, blur: 10 },
            { amp: 8,  freq: 0.030, speed: 0.060, color: 'rgba(0, 255, 163, 0.92)', width: 1.6, blur: 12 },
          ];

          waves.forEach((w, idx) => {
            ctx.save();
            ctx.beginPath();
            ctx.strokeStyle = w.color;
            ctx.lineWidth = w.width;
            ctx.shadowColor = w.color;
            ctx.shadowBlur = w.blur;

            for (let x = 0; x <= width; x += 3) {
              const envelope = Math.sin((x / width) * Math.PI);
              const y = midY + Math.sin(x * w.freq + phase * (1 + idx * 0.28) + idx * 1.4) * w.amp * envelope;
              if (x === 0) ctx.moveTo(x, y);
              else ctx.lineTo(x, y);
            }
            ctx.stroke();
            ctx.restore();
          });

          phase += 0.045;
          requestAnimationFrame(drawWave);
        }
        drawWave();
      }

      /* ---------------------------------------------------------
         2. INTERACTIVE 3D ORBITING TECH SPHERE
      --------------------------------------------------------- */
      function initTechSphere() {
        const canvas = document.getElementById('sphereCanvas');
        if (!canvas) return;

        let mouseX = 0;
        let mouseY = 0;
        let targetMouseX = 0;
        let targetMouseY = 0;
        let time = 0;

        const container = document.getElementById('sphereContainer');
        container.addEventListener('mousemove', (e) => {
          const rect = container.getBoundingClientRect();
          targetMouseX = ((e.clientX - rect.left) / rect.width - 0.5) * 2;
          targetMouseY = ((e.clientY - rect.top) / rect.height - 0.5) * 2;
        });
        container.addEventListener('mouseleave', () => {
          targetMouseX = 0;
          targetMouseY = 0;
        });

        const nodes = [
          { label: 'React', color: '#38bdf8', orbitIdx: 0, angleOffset: 0.4, radius: 1.05 },
          { label: 'TS',    color: '#60a5fa', orbitIdx: 1, angleOffset: 1.8, radius: 0.85 },
          { label: 'JS',    color: '#facc15', orbitIdx: 2, angleOffset: 3.1, radius: 0.92 },
          { label: 'Node',  color: '#00ffa3', orbitIdx: 0, angleOffset: 3.6, radius: 1.02 },
          { label: 'Py',    color: '#c084fc', orbitIdx: 1, angleOffset: 4.9, radius: 1.12 },
          { label: 'AWS',   color: '#f59e0b', orbitIdx: 2, angleOffset: 5.5, radius: 1.08 },
          { label: '{}',    color: '#a3e635', orbitIdx: 0, angleOffset: 2.1, radius: 1.14 },
        ];

        const orbits = [
          { tiltX: 0.55, tiltY: 0.35, color: 'rgba(56, 189, 248, 0.42)', speed: 0.45 },
          { tiltX: -0.65, tiltY: 0.45, color: 'rgba(139, 92, 246, 0.45)', speed: -0.38 },
          { tiltX: 0.25, tiltY: -0.72, color: 'rgba(0, 255, 163, 0.38)', speed: 0.52 },
        ];

        function project3D(x, y, z, cx, cy, scale) {
          const fov = 500;
          const perspective = fov / (fov + z * scale);
          return {
            sx: cx + x * scale * perspective,
            sy: cy + y * scale * perspective,
            scale: perspective,
            z
          };
        }

        function drawSphere() {
          const { ctx, width, height } = setupHiDPICanvas(canvas);
          ctx.clearRect(0, 0, width, height);

          mouseX += (targetMouseX - mouseX) * 0.06;
          mouseY += (targetMouseY - mouseY) * 0.06;

          const cx = width * 0.5 + mouseX * 10;
          const cy = height * 0.5 + mouseY * 10;
          const baseR = Math.min(width, height) * 0.26;
          const orbitR = Math.min(width, height) * 0.40;

          // Faint X and Y Coordinate Axes
          ctx.save();
          ctx.strokeStyle = 'rgba(56, 189, 248, 0.22)';
          ctx.lineWidth = 1;
          ctx.beginPath();
          ctx.moveTo(cx - orbitR * 1.12, cy);
          ctx.lineTo(cx + orbitR * 1.12, cy);
          ctx.moveTo(cx, cy - orbitR * 1.12);
          ctx.lineTo(cx, cy + orbitR * 1.12);
          ctx.stroke();

          ctx.fillStyle = 'rgba(148, 163, 184, 0.65)';
          ctx.font = '12px "JetBrains Mono", monospace';
          ctx.fillText('x', cx + orbitR * 1.15, cy + 4);
          ctx.fillText('y', cx - 4, cy - orbitR * 1.15);
          ctx.restore();

          // Compute 3D node positions
          const computedNodes = nodes.map((n) => {
            const orb = orbits[n.orbitIdx];
            const a = time * orb.speed + n.angleOffset;
            let x = Math.cos(a) * n.radius;
            let y = Math.sin(a) * 0.38 * n.radius;
            let z = Math.sin(a) * n.radius;

            // Tilt orbit
            const tx = orb.tiltX + mouseY * 0.25;
            const ty = orb.tiltY + mouseX * 0.25;

            const y1 = y * Math.cos(tx) - z * Math.sin(tx);
            const z1 = y * Math.sin(tx) + z * Math.cos(tx);
            const x2 = x * Math.cos(ty) + z1 * Math.sin(ty);
            const z2 = -x * Math.sin(ty) + z1 * Math.cos(ty);

            return { ...n, ...project3D(x2, y1, z2, cx, cy, orbitR) };
          });

          // Draw Back Nodes (z > 0)
          computedNodes.filter(n => n.z > 0).sort((a, b) => b.z - a.z).forEach(n => drawNode(ctx, n));

          // Draw Orbital Ellipses + Moving Light Pulses
          orbits.forEach((orb, idx) => {
            ctx.save();
            ctx.beginPath();
            const tx = orb.tiltX + mouseY * 0.25;
            const ty = orb.tiltY + mouseX * 0.25;
            for (let i = 0; i <= 72; i++) {
              const a = (i / 72) * Math.PI * 2;
              const x = Math.cos(a);
              const y = Math.sin(a) * 0.38;
              const z = Math.sin(a);
              const y1 = y * Math.cos(tx) - z * Math.sin(tx);
              const z1 = y * Math.sin(tx) + z * Math.cos(tx);
              const x2 = x * Math.cos(ty) + z1 * Math.sin(ty);
              const z2 = -x * Math.sin(ty) + z1 * Math.cos(ty);
              const p = project3D(x2, y1, z2, cx, cy, orbitR);
              if (i === 0) ctx.moveTo(p.sx, p.sy);
              else ctx.lineTo(p.sx, p.sy);
            }
            ctx.strokeStyle = orb.color;
            ctx.lineWidth = 1.25;
            ctx.stroke();

            // Moving light pulse along orbit
            const pa = time * (orb.speed * 1.8) + idx * 2;
            const px = Math.cos(pa), py = Math.sin(pa) * 0.38, pz = Math.sin(pa);
            const py1 = py * Math.cos(tx) - pz * Math.sin(tx);
            const pz1 = py * Math.sin(tx) + pz * Math.cos(tx);
            const px2 = px * Math.cos(ty) + pz1 * Math.sin(ty);
            const pz2 = -px * Math.sin(ty) + pz1 * Math.cos(ty);
            const pulseP = project3D(px2, py1, pz2, cx, cy, orbitR);

            ctx.beginPath();
            ctx.arc(pulseP.sx, pulseP.sy, 3, 0, Math.PI * 2);
            ctx.fillStyle = '#00ffa3';
            ctx.shadowColor = '#00ffa3';
            ctx.shadowBlur = 10;
            ctx.fill();
            ctx.restore();
          });

          // Core Translucent Glowing Glass Sphere
          ctx.save();
          const sphereGrad = ctx.createRadialGradient(
            cx - baseR * 0.32, cy - baseR * 0.32, baseR * 0.1,
            cx, cy, baseR
          );
          sphereGrad.addColorStop(0, 'rgba(56, 189, 248, 0.35)');
          sphereGrad.addColorStop(0.55, 'rgba(139, 92, 246, 0.22)');
          sphereGrad.addColorStop(0.88, 'rgba(0, 255, 163, 0.16)');
          sphereGrad.addColorStop(1, 'rgba(15, 23, 42, 0.05)');

          ctx.beginPath();
          ctx.arc(cx, cy, baseR, 0, Math.PI * 2);
          ctx.fillStyle = sphereGrad;
          ctx.shadowColor = 'rgba(56, 189, 248, 0.38)';
          ctx.shadowBlur = 28;
          ctx.fill();

          ctx.lineWidth = 1.4;
          ctx.strokeStyle = 'rgba(56, 189, 248, 0.45)';
          ctx.stroke();

          // Inner subtle latitude rings
          ctx.beginPath();
          ctx.ellipse(cx, cy, baseR * 0.85, baseR * 0.32, 0.2, 0, Math.PI * 2);
          ctx.strokeStyle = 'rgba(0, 255, 163, 0.18)';
          ctx.lineWidth = 1;
          ctx.stroke();
          ctx.restore();

          // Draw Front Nodes (z <= 0)
          computedNodes.filter(n => n.z <= 0).sort((a, b) => b.z - a.z).forEach(n => drawNode(ctx, n));

          time += 0.012;
          requestAnimationFrame(drawSphere);
        }

        function drawNode(ctx, n) {
          const r = 20 * n.scale;
          ctx.save();
          ctx.globalAlpha = Math.max(0.45, Math.min(1, 0.82 - n.z * 0.28));
          ctx.beginPath();
          ctx.arc(n.sx, n.sy, r, 0, Math.PI * 2);
          ctx.fillStyle = 'rgba(11, 17, 32, 0.92)';
          ctx.shadowColor = n.color;
          ctx.shadowBlur = 14;
          ctx.fill();
          ctx.lineWidth = 1.6;
          ctx.strokeStyle = n.color;
          ctx.stroke();

          ctx.fillStyle = n.color;
          ctx.font = `700 ${Math.max(10, Math.round(12 * n.scale))}px "JetBrains Mono", monospace`;
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.fillText(n.label, n.sx, n.sy + 0.5);
          ctx.restore();
        }

        drawSphere();
      }

      /* ---------------------------------------------------------
         3. TECH STACK & MINI HEATMAP INITIALIZATION
      --------------------------------------------------------- */
      function initTechStack() {
        const techItems = [
          { name: 'JavaScript',   short: 'JS',  bg: '#f7df1e', fg: '#090d16' },
          { name: 'TypeScript',   short: 'TS',  bg: '#3178c6', fg: '#ffffff' },
          { name: 'Python',       short: 'Py',  bg: '#3776ab', fg: '#ffd43b' },
          { name: 'HTML5',        short: 'H5',  bg: '#e34f26', fg: '#ffffff' },
          { name: 'CSS3',         short: 'C3',  bg: '#1572b6', fg: '#ffffff' },
          { name: 'React',        short: '⚛',   bg: '#0f172a', fg: '#61dafb' },
          { name: 'Next.js',      short: 'N',   bg: '#000000', fg: '#ffffff' },
          { name: 'Bootstrap',    short: 'B',   bg: '#7952b3', fg: '#ffffff' },
          { name: 'Tailwind CSS', short: 'TW',  bg: '#06b6d4', fg: '#ffffff' },
          { name: 'Node.js',      short: 'JS',  bg: '#339933', fg: '#ffffff' },
          { name: 'Express.js',   short: 'Ex',  bg: '#1e293b', fg: '#e2e8f0' },
          { name: 'MongoDB',      short: 'M',   bg: '#14532d', fg: '#4ade80' },
          { name: 'AWS',          short: 'AWS', bg: '#232f3e', fg: '#ff9900' },
          { name: 'Postman',      short: 'PM',  bg: '#ff6c37', fg: '#ffffff' },
          { name: 'DSA',          short: 'DSA', bg: '#0a66c2', fg: '#ffffff' },
          { name: 'OOPS',         short: 'OOP', bg: '#6c5ce7', fg: '#ffffff' },
        ];

        const grid = document.getElementById('techStackGrid');
        if (!grid) return;

        grid.innerHTML = techItems.map(item => `
          <div class="tech-tile flex items-center justify-center h-12 rounded-lg bg-slate-900/90 border border-slate-800 cursor-default">
            <span class="w-8 h-8 rounded-md flex items-center justify-center font-mono text-xs font-extrabold shadow-inner"
                  style="background:${item.bg}; color:${item.fg};">
              ${item.short}
            </span>
            <span class="tech-tooltip absolute -top-8 left-1/2 whitespace-nowrap px-2 py-1 rounded bg-slate-950 border border-slate-700 text-[10px] font-mono text-white shadow-lg z-20">
              ${item.name}
            </span>
          </div>
        `).join('');
      }

      function renderMiniHeatmap(levels) {
        const container = document.getElementById('miniHeatmapGrid');
        if (!container) return;
        const palette = ['#1e293b', '#065f46', '#10b981', '#00ffa3'];
        container.innerHTML = levels.map(lvl => `
          <div class="h-3 rounded-[3px] transition-colors"
               style="background:${palette[lvl] || palette[0]}; ${lvl === 3 ? 'box-shadow:0 0 8px rgba(0,255,163,0.55);' : ''}">
          </div>
        `).join('');
      }

      /* ---------------------------------------------------------
         4. 3D ISOMETRIC VOXEL CONTRIBUTION TOPOGRAPHY
      --------------------------------------------------------- */
      const terrainState = {
        matrix: [],        // 52 weeks x 7 days
        mode: '3d',        // '3d' or 'heatmap'
        playing: false,
        playProgress: 52,  // current week sweep
        speeds: [1.0, 1.5, 2.5],
        speedIdx: 1,
        hovered: null,
        voxelHitboxes: [],
        peaks: [],
        arcT: 0,
      };

      function generateFallbackContributions() {
        const matrix = [];
        const now = new Date();
        const totalDays = 52 * 7;
        const start = new Date(now.getTime() - (totalDays - 1) * 86400000);
        const notes = [
          'Merged movieapp core',
          'Updated Next.js routing',
          'Built adminpanel analytics',
          'Refactored React TS hooks',
          'Deployed AWS workflow',
          'Optimized MongoDB queries',
          'Solved DSA algorithm set'
        ];

        for (let w = 0; w < 52; w++) {
          const week = [];
          for (let d = 0; d < 7; d++) {
            const idx = w * 7 + d;
            const dt = new Date(start.getTime() + idx * 86400000);
            // Deterministic organic wave + peaks
            const wave = Math.sin(w * 0.28 + d * 0.4) * 0.5 + 0.5;
            const spike = ((w === 14 && d === 3) || (w === 25 && d === 2) || (w === 36 && d === 4) || (w === 44 && d === 2)) ? 18 : 0;
            const pseudoRand = Math.abs(Math.sin(idx * 12.9898) * 43758.5453) % 1;
            let count = Math.floor(wave * pseudoRand * 10) + spike;
            if (pseudoRand < 0.26 && spike === 0) count = 0;
            week.push({
              date: dt.toISOString().slice(0, 10),
              count,
              note: count > 0 ? notes[idx % notes.length] : 'Rest day'
            });
          }
          matrix.push(week);
        }
        return matrix;
      }

      function computePeaks(matrix) {
        const flat = [];
        for (let w = 0; w < matrix.length; w++) {
          for (let d = 0; d < matrix[w].length; d++) {
            flat.push({ w, d, count: matrix[w][d].count });
          }
        }
        flat.sort((a, b) => b.count - a.count);
        const chosen = [];
        for (const item of flat) {
          if (item.count <= 0) break;
          if (chosen.every(c => Math.abs(c.w - item.w) >= 7)) {
            chosen.push(item);
          }
          if (chosen.length >= 4) break;
        }
        return chosen.sort((a, b) => a.w - b.w);
      }

      function getVoxelColors(count, maxCount) {
        if (count <= 0) {
          return { top: '#1e293b', left: '#131c2e', right: '#0d1424', glow: null };
        }
        const ratio = Math.min(1, count / Math.max(8, maxCount));
        if (ratio < 0.30) {
          // Deep violet / purple
          return { top: '#8b5cf6', left: '#6d28d9', right: '#4c1d95', glow: 'rgba(139, 92, 246, 0.35)' };
        } else if (ratio < 0.62) {
          // Electric cyan / blue
          return { top: '#38bdf8', left: '#0284c7', right: '#0369a1', glow: 'rgba(56, 189, 248, 0.45)' };
        } else {
          // Bright neon emerald-green
          return { top: '#00ffa3', left: '#10b981', right: '#059669', glow: 'rgba(0, 255, 163, 0.65)' };
        }
      }

      function initTerrain() {
        const canvas = document.getElementById('terrainCanvas');
        const tooltip = document.getElementById('voxelTooltip');
        const ttDate = document.getElementById('tooltipDate');
        const ttCommits = document.getElementById('tooltipCommits');
        const ttNote = document.getElementById('tooltipNote');
        if (!canvas) return;

        terrainState.matrix = generateFallbackContributions();
        terrainState.peaks = computePeaks(terrainState.matrix);

        // Mouse hover detection
        canvas.addEventListener('mousemove', (e) => {
          const rect = canvas.getBoundingClientRect();
          const mx = e.clientX - rect.left;
          const my = e.clientY - rect.top;

          let found = null;
          // Search in reverse (front-most voxels first)
          for (let i = terrainState.voxelHitboxes.length - 1; i >= 0; i--) {
            const hb = terrainState.voxelHitboxes[i];
            if (mx >= hb.x - hb.rx && mx <= hb.x + hb.rx && my >= hb.y - hb.ry && my <= hb.y + hb.ry) {
              found = hb;
              break;
            }
          }

          terrainState.hovered = found ? { w: found.w, d: found.d } : null;

          if (found) {
            const cell = terrainState.matrix[found.w][found.d];
            const dateObj = new Date(cell.date + 'T00:00:00');
            const formatted = dateObj.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });
            ttDate.textContent = formatted;
            ttCommits.textContent = `${cell.count} Commit${cell.count === 1 ? '' : 's'}`;
            ttNote.textContent = cell.note || (cell.count > 0 ? 'Active contribution day' : 'No recorded commits');

            tooltip.classList.remove('hidden');
            const tx = Math.min(rect.width - 190, Math.max(12, mx + 16));
            const ty = Math.max(12, my - 72);
            tooltip.style.left = `${tx}px`;
            tooltip.style.top = `${ty}px`;
          } else {
            tooltip.classList.add('hidden');
          }
        });

        canvas.addEventListener('mouseleave', () => {
          terrainState.hovered = null;
          tooltip.classList.add('hidden');
        });

        // Control buttons
        const btnPlay = document.getElementById('btnPlayTimeline');
        const btnSpeed = document.getElementById('btnSpeed');
        const btnToggle = document.getElementById('btnToggleView');

        btnPlay.addEventListener('click', () => {
          terrainState.playing = !terrainState.playing;
          if (terrainState.playing) {
            if (terrainState.playProgress >= 51.5) terrainState.playProgress = 0;
            btnPlay.textContent = '[⏸ PAUSE]';
          } else {
            btnPlay.textContent = '[▶ PLAY TIMELINE]';
          }
        });

        btnSpeed.addEventListener('click', () => {
          terrainState.speedIdx = (terrainState.speedIdx + 1) % terrainState.speeds.length;
          btnSpeed.textContent = `[SPEED: ${terrainState.speeds[terrainState.speedIdx].toFixed(1)}X]`;
        });

        btnToggle.addEventListener('click', () => {
          terrainState.mode = terrainState.mode === '3d' ? 'heatmap' : '3d';
          btnToggle.textContent = terrainState.mode === '3d'
            ? '[TOGGLE VIEW: 3D VOXELS / HEATMAP]'
            : '[TOGGLE VIEW: HEATMAP / 3D VOXELS]';
        });

        function renderLoop() {
          const { ctx, width, height } = setupHiDPICanvas(canvas);
          ctx.clearRect(0, 0, width, height);

          if (terrainState.playing) {
            terrainState.playProgress += 0.14 * terrainState.speeds[terrainState.speedIdx];
            if (terrainState.playProgress >= 52) {
              terrainState.playProgress = 52;
              terrainState.playing = false;
              btnPlay.textContent = '[▶ PLAY TIMELINE]';
            }
          }

          terrainState.arcT = (terrainState.arcT + 0.006 * terrainState.speeds[terrainState.speedIdx]) % 1;
          terrainState.voxelHitboxes = [];

          // Max count for scaling
          let maxCount = 1;
          for (let w = 0; w < terrainState.matrix.length; w++) {
            for (let d = 0; d < 7; d++) {
              if (terrainState.matrix[w][d].count > maxCount) maxCount = terrainState.matrix[w][d].count;
            }
          }

          if (terrainState.mode === '3d') {
            drawIsometric3D(ctx, width, height, maxCount);
          } else {
            draw2DHeatmap(ctx, width, height, maxCount);
          }

          requestAnimationFrame(renderLoop);
        }

        function drawIsometric3D(ctx, width, height, maxCount) {
          const weeks = terrainState.matrix.length;
          const days = 7;

          // Isometric projection parameters scaled to fit canvas cleanly
          const tileW = Math.max(6, Math.min(18, width / 62));
          const tileH = tileW * 0.52;
          const originX = width * 0.5 - ((weeks - days) * tileW * 0.42);
          const originY = height * 0.56 - ((weeks + days) * tileH * 0.12);

          function iso(w, d) {
            return {
              x: originX + (w - d) * tileW * 0.86,
              y: originY + (w + d) * tileH * 0.62 - (w * tileH * 0.48)
            };
          }

          // 1. Extended Dark Isometric Wireframe Grid Plane
          ctx.save();
          ctx.strokeStyle = 'rgba(56, 189, 248, 0.10)';
          ctx.lineWidth = 1;
          const padW = 5;
          const padD = 4;
          for (let w = -padW; w <= weeks + padW; w += 2) {
            const p1 = iso(w, -padD);
            const p2 = iso(w, days + padD);
            ctx.beginPath();
            ctx.moveTo(p1.x, p1.y);
            ctx.lineTo(p2.x, p2.y);
            ctx.stroke();
          }
          for (let d = -padD; d <= days + padD; d++) {
            const p1 = iso(-padW, d);
            const p2 = iso(weeks + padW, d);
            ctx.beginPath();
            ctx.moveTo(p1.x, p1.y);
            ctx.lineTo(p2.x, p2.y);
            ctx.stroke();
          }
          ctx.restore();

          const peakCoords = {};

          // 2. Render 52x7 Isometric Extruded Voxel Bars
          const bw = tileW * 0.72;
          const bh = tileH * 0.54;
          const maxBarH = Math.min(135, height * 0.30);

          for (let w = 0; w < weeks; w++) {
            // Timeline wave multiplier
            let waveMult = 1;
            if (terrainState.playing || terrainState.playProgress < 52) {
              const dist = terrainState.playProgress - w;
              if (dist < 0) waveMult = 0.05;
              else if (dist < 4) waveMult = 0.25 + (dist / 4) * 0.95;
            }

            for (let d = 0; d < days; d++) {
              const cell = terrainState.matrix[w][d];
              const base = iso(w, d);
              const rawH = cell.count === 0 ? 4 : Math.max(10, (cell.count / maxCount) * maxBarH);
              const h = rawH * waveMult;

              const isHovered = terrainState.hovered && terrainState.hovered.w === w && terrainState.hovered.d === d;
              const colors = getVoxelColors(cell.count, maxCount);

              // Store peak top coordinate for energy arcs
              if (terrainState.peaks.some(p => p.w === w && p.d === d)) {
                peakCoords[`${w}-${d}`] = { x: base.x, y: base.y - h - bh };
              }

              // Hitbox
              terrainState.voxelHitboxes.push({
                w, d,
                x: base.x,
                y: base.y - h * 0.5,
                rx: bw * 0.95,
                ry: Math.max(bh * 1.4, h * 0.55 + bh)
              });

              ctx.save();
              if (colors.glow || isHovered) {
                ctx.shadowColor = isHovered ? '#ffffff' : colors.glow;
                ctx.shadowBlur = isHovered ? 18 : 10;
              }

              // Top Face
              ctx.beginPath();
              ctx.moveTo(base.x, base.y - h - bh);
              ctx.lineTo(base.x + bw, base.y - h);
              ctx.lineTo(base.x, base.y - h + bh);
              ctx.lineTo(base.x - bw, base.y - h);
              ctx.closePath();
              ctx.fillStyle = isHovered ? '#ffffff' : colors.top;
              ctx.fill();

              // Left Face
              ctx.beginPath();
              ctx.moveTo(base.x - bw, base.y - h);
              ctx.lineTo(base.x, base.y - h + bh);
              ctx.lineTo(base.x, base.y + bh);
              ctx.lineTo(base.x - bw, base.y);
              ctx.closePath();
              ctx.fillStyle = colors.left;
              ctx.fill();

              // Right Face
              ctx.beginPath();
              ctx.moveTo(base.x + bw, base.y - h);
              ctx.lineTo(base.x, base.y - h + bh);
              ctx.lineTo(base.x, base.y + bh);
              ctx.lineTo(base.x + bw, base.y);
              ctx.closePath();
              ctx.fillStyle = colors.right;
              ctx.fill();
              ctx.restore();
            }
          }

          // 3. Smooth Parabolic Emerald/Cyan Energy Arcs Connecting Top Peaks
          const pts = terrainState.peaks.map(p => peakCoords[`${p.w}-${p.d}`]).filter(Boolean);
          for (let i = 0; i < pts.length - 1; i++) {
            const p0 = pts[i];
            const p2 = pts[i + 1];
            const cx = (p0.x + p2.x) * 0.5;
            const cy = Math.min(p0.y, p2.y) - 65;

            ctx.save();
            const grad = ctx.createLinearGradient(p0.x, p0.y, p2.x, p2.y);
            grad.addColorStop(0, '#38bdf8');
            grad.addColorStop(0.5, '#00ffa3');
            grad.addColorStop(1, '#38bdf8');

            ctx.beginPath();
            ctx.moveTo(p0.x, p0.y);
            ctx.quadraticCurveTo(cx, cy, p2.x, p2.y);
            ctx.strokeStyle = grad;
            ctx.lineWidth = 2;
            ctx.shadowColor = '#00ffa3';
            ctx.shadowBlur = 12;
            ctx.stroke();

            // Animated traveling light particle along quadratic Bezier
            const t = (terrainState.arcT + i * 0.33) % 1;
            const inv = 1 - t;
            const px = inv * inv * p0.x + 2 * inv * t * cx + t * t * p2.x;
            const py = inv * inv * p0.y + 2 * inv * t * cy + t * t * p2.y;

            ctx.beginPath();
            ctx.arc(px, py, 3.5, 0, Math.PI * 2);
            ctx.fillStyle = '#ffffff';
            ctx.shadowColor = '#00ffa3';
            ctx.shadowBlur = 14;
            ctx.fill();
            ctx.restore();
          }
        }

        function draw2DHeatmap(ctx, width, height, maxCount) {
          const weeks = terrainState.matrix.length;
          const days = 7;
          const padX = Math.max(20, width * 0.06);
          const cellSize = Math.min((width - padX * 2) / weeks - 3, (height - 100) / days - 4, 18);
          const gap = 3;
          const totalW = weeks * (cellSize + gap);
          const totalH = days * (cellSize + gap);
          const startX = (width - totalW) * 0.5;
          const startY = (height - totalH) * 0.5;

          for (let w = 0; w < weeks; w++) {
            for (let d = 0; d < days; d++) {
              const cell = terrainState.matrix[w][d];
              const x = startX + w * (cellSize + gap);
              const y = startY + d * (cellSize + gap);
              const isHovered = terrainState.hovered && terrainState.hovered.w === w && terrainState.hovered.d === d;
              const colors = getVoxelColors(cell.count, maxCount);

              terrainState.voxelHitboxes.push({
                w, d,
                x: x + cellSize * 0.5,
                y: y + cellSize * 0.5,
                rx: cellSize * 0.55,
                ry: cellSize * 0.55
              });

              ctx.save();
              if (colors.glow || isHovered) {
                ctx.shadowColor = isHovered ? '#ffffff' : colors.glow;
                ctx.shadowBlur = isHovered ? 14 : 7;
              }
              ctx.fillStyle = isHovered ? '#ffffff' : colors.top;
              ctx.beginPath();
              ctx.roundRect(x, y, cellSize, cellSize, 3);
              ctx.fill();
              ctx.restore();
            }
          }
        }

        renderLoop();
      }

      /* ---------------------------------------------------------
         5. FEATURED PROJECTS GRID + CUSTOM DARK SCHEMATICS
      --------------------------------------------------------- */
      const projectDefs = [
        {
          repo: 'movieapp',
          desc: 'Cinema & Media Web App / React & Tailwind CSS',
          stars: 42,
          forks: 8,
          schematic: `
            <div class="w-full h-24 rounded-lg bg-slate-950/90 border border-slate-800/90 p-2.5 flex flex-col justify-between overflow-hidden">
              <div class="flex items-center gap-1.5">
                <span class="w-1.5 h-1.5 rounded-full bg-rose-500"></span>
                <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
                <span class="ml-auto h-1.5 w-12 rounded bg-slate-800"></span>
              </div>
              <div class="grid grid-cols-4 gap-1.5 mt-2">
                <div class="h-14 rounded bg-gradient-to-b from-cyan-500/40 to-slate-900 border border-cyan-500/30"></div>
                <div class="h-14 rounded bg-gradient-to-b from-violet-500/45 to-slate-900 border border-violet-500/30"></div>
                <div class="h-14 rounded bg-gradient-to-b from-emerald-500/40 to-slate-900 border border-emerald-500/30"></div>
                <div class="h-14 rounded bg-gradient-to-b from-amber-500/40 to-slate-900 border border-amber-500/30"></div>
              </div>
            </div>`
        },
        {
          repo: 'reactts',
          desc: 'TypeScript + React UI Boilerplate',
          stars: 31,
          forks: 6,
          schematic: `
            <div class="w-full h-24 rounded-lg bg-slate-950/90 border border-slate-800/90 p-2.5 flex items-center justify-center gap-2">
              <div class="w-12 h-14 rounded bg-slate-900 border border-slate-800 p-1.5 space-y-1">
                <div class="h-1.5 w-full rounded bg-slate-700"></div>
                <div class="h-1.5 w-3/4 rounded bg-slate-800"></div>
              </div>
              <div class="w-16 h-16 rounded-lg bg-slate-900 border border-cyanElectric/50 flex flex-col items-center justify-center shadow-[0_0_15px_rgba(56,189,248,0.2)]">
                <span class="text-cyanElectric text-xl leading-none">⚛</span>
                <span class="text-[9px] font-mono text-cyanElectric mt-1">TSX</span>
              </div>
              <div class="w-12 h-14 rounded bg-slate-900 border border-slate-800 p-1.5 space-y-1">
                <div class="h-1.5 w-full rounded bg-emeraldNeon/50"></div>
                <div class="h-1.5 w-2/3 rounded bg-slate-800"></div>
              </div>
            </div>`
        },
        {
          repo: 'nextjsproject',
          desc: 'Next.js Production-Ready Web Application',
          stars: 28,
          forks: 5,
          schematic: `
            <div class="w-full h-24 rounded-lg bg-slate-950/90 border border-slate-800/90 p-2.5 flex items-center justify-center">
              <svg viewBox="0 0 180 64" class="w-full h-full">
                <rect x="6" y="20" width="44" height="24" rx="5" fill="#1e1b4b" stroke="#8b5cf6" stroke-width="1.2"/>
                <text x="28" y="35" text-anchor="middle" fill="#c4b5fd" font-size="8" font-family="monospace">App</text>
                <path d="M50 32 C72 32, 72 14, 96 14" stroke="#38bdf8" stroke-width="1.3" fill="none"/>
                <path d="M50 32 L96 32" stroke="#00ffa3" stroke-width="1.3" fill="none"/>
                <path d="M50 32 C72 32, 72 50, 96 50" stroke="#8b5cf6" stroke-width="1.3" fill="none"/>
                <rect x="96" y="6" width="74" height="14" rx="3" fill="#0f172a" stroke="#38bdf8" stroke-width="1"/>
                <rect x="96" y="25" width="74" height="14" rx="3" fill="#0f172a" stroke="#00ffa3" stroke-width="1"/>
                <rect x="96" y="44" width="74" height="14" rx="3" fill="#0f172a" stroke="#8b5cf6" stroke-width="1"/>
              </svg>
            </div>`
        },
        {
          repo: 'adminpanel',
          desc: 'Modern Responsive Admin Dashboard',
          stars: 19,
          forks: 4,
          schematic: `
            <div class="w-full h-24 rounded-lg bg-slate-950/90 border border-slate-800/90 p-2 flex gap-2">
              <div class="w-8 rounded bg-slate-900 border border-slate-800 p-1 flex flex-col gap-1">
                <div class="h-1.5 rounded bg-emeraldNeon/70"></div>
                <div class="h-1.5 rounded bg-slate-700"></div>
                <div class="h-1.5 rounded bg-slate-700"></div>
              </div>
              <div class="flex-1 flex items-center justify-between gap-2 bg-slate-900/60 rounded p-2 border border-slate-800/70">
                <svg viewBox="0 0 80 40" class="w-20 h-12">
                  <path d="M2 34 L18 22 L34 26 L54 10 L76 16" fill="none" stroke="#00ffa3" stroke-width="2" stroke-linecap="round"/>
                </svg>
                <div class="w-10 h-10 rounded-full border-4 border-slate-800 border-t-cyanElectric border-r-emeraldNeon shrink-0"></div>
              </div>
            </div>`
        },
        {
          repo: 'enquiryproject',
          desc: 'Service Workflow & Client Enquiry Platform',
          stars: 14,
          forks: 3,
          schematic: `
            <div class="w-full h-24 rounded-lg bg-slate-950/90 border border-slate-800/90 p-2.5 flex items-center justify-center">
              <svg viewBox="0 0 180 60" class="w-full h-full">
                <rect x="8" y="18" width="42" height="24" rx="5" fill="#0f172a" stroke="#38bdf8" stroke-width="1.2"/>
                <rect x="69" y="18" width="42" height="24" rx="5" fill="#0f172a" stroke="#00ffa3" stroke-width="1.2"/>
                <rect x="130" y="18" width="42" height="24" rx="5" fill="#0f172a" stroke="#8b5cf6" stroke-width="1.2"/>
                <path d="M50 30 L69 30 M111 30 L130 30" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="3 2"/>
              </svg>
            </div>`
        },
        {
          repo: 'basic',
          desc: 'Foundational Web Core & Component Practice',
          stars: 12,
          forks: 2,
          schematic: `
            <div class="w-full h-24 rounded-lg bg-slate-950/90 border border-slate-800/90 p-2.5 flex flex-col justify-between">
              <div class="flex items-center gap-1.5 border-b border-slate-800 pb-1.5">
                <span class="w-2 h-2 rounded-full bg-slate-700"></span>
                <span class="w-2 h-2 rounded-full bg-slate-700"></span>
                <span class="h-1.5 w-16 rounded bg-slate-800 ml-1"></span>
              </div>
              <div class="space-y-1.5 font-mono text-[9px]">
                <div class="h-1.5 w-3/4 rounded bg-cyanElectric/50"></div>
                <div class="h-1.5 w-1/2 rounded bg-emeraldNeon/50 ml-3"></div>
                <div class="h-1.5 w-2/3 rounded bg-violetGlow/50 ml-3"></div>
                <div class="h-1.5 w-1/3 rounded bg-slate-700"></div>
              </div>
            </div>`
        },
        {
          repo: 'basicpy2',
          desc: 'Python Scripting & Learning Algorithms',
          stars: 9,
          forks: 2,
          schematic: `
            <div class="w-full h-24 rounded-lg bg-slate-950/90 border border-slate-800/90 p-2.5 font-mono text-[9px] leading-tight text-emeraldNeon/75 overflow-hidden select-none">
              <div class="text-cyanElectric">def solve_algo(arr):</div>
              <div class="pl-2 text-emeraldNeon/80">01 10 11 00 10 01 11</div>
              <div class="pl-2 text-emeraldNeon/50">11 01 00 11 01 10 00</div>
              <div class="pl-2 text-cyanElectric/70">return sorted(arr)</div>
              <div class="text-slate-500 mt-1">&gt; python3 main.py ✓</div>
            </div>`
        }
      ];

      function renderProjects(liveReposMap) {
        const grid = document.getElementById('projectsGrid');
        if (!grid) return;

        grid.innerHTML = projectDefs.map(p => {
          const live = liveReposMap && liveReposMap[p.repo.toLowerCase()];
          const stars = live ? live.stargazers_count : p.stars;
          const forks = live ? live.forks_count : p.forks;

          return `
            <article class="bento-card p-4 flex flex-col justify-between group">
              <div>
                <div class="flex items-center justify-between gap-2">
                  <h4 class="font-mono text-sm font-bold text-white group-hover:text-emeraldNeon transition-colors truncate">
                    ${p.repo}
                  </h4>
                  <span class="w-2 h-2 rounded-full bg-emeraldNeon/70 shrink-0"></span>
                </div>
                <p class="text-xs text-slate-400 mt-1 mb-3 line-clamp-2 min-h-[32px]">
                  ${p.desc}
                </p>
                ${p.schematic}
              </div>

              <div class="mt-3.5 pt-3 border-t border-slate-800/80 flex items-center justify-between gap-2">
                <div class="flex items-center gap-3 text-xs font-mono text-slate-400">
                  <span class="inline-flex items-center gap-1"><span class="text-amberWarm">★</span> ${stars}</span>
                  <span class="inline-flex items-center gap-1">
                    <svg class="w-3.5 h-3.5 text-slate-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M8 7a2 2 0 100-4 2 2 0 000 4zm0 14a2 2 0 100-4 2 2 0 000 4zm8-10a2 2 0 100-4 2 2 0 000 4zM8 7v10m8-6v2a4 4 0 01-4 4H8" />
                    </svg>
                    ${forks}
                  </span>
                </div>
                <a href="https://github.com/${GITHUB_USERNAME}/${p.repo}" target="_blank" rel="noopener noreferrer"
                   class="px-2.5 py-1 rounded-md bg-slate-900 hover:bg-emeraldNeon/15 border border-slate-700/80 hover:border-emeraldNeon/50 text-[11px] font-mono text-slate-200 hover:text-emeraldNeon transition-all">
                  View Code
                </a>
              </div>
            </article>
          `;
        }).join('');
      }

      /* ---------------------------------------------------------
         6. LIVE GITHUB DATA FETCHING (WITH GRACEFUL FALLBACK)
      --------------------------------------------------------- */
      async function fetchLiveGitHubData() {
        const insightsBadge = document.getElementById('insightsSourceBadge');
        const terrainStatus = document.getElementById('terrainDataStatus');
        const totalContribEl = document.getElementById('totalContributionsVal');
        const streakEl = document.getElementById('streakDaysVal');
        const mergedEl = document.getElementById('mergedCommitsVal');

        // Default mini heatmap
        renderMiniHeatmap([
          1,2,1,2,3,2,3,3,2,1,2,1,
          2,3,2,1,2,3,2,2,1,2,1,0
        ]);

        // 1. Fetch Live Contributions
        try {
          const res = await fetch(`https://github-contributions-api.jogruber.de/v4/${GITHUB_USERNAME}?y=last`);
          if (!res.ok) throw new Error('Contributions API unavailable');
          const data = await res.json();

          if (data && Array.isArray(data.contributions) && data.contributions.length > 0) {
            const contribs = data.contributions;
            const total = contribs.reduce((sum, c) => sum + (c.count || 0), 0);
            totalContribEl.textContent = total.toLocaleString();
            mergedEl.textContent = `+${Math.max(total, 120).toLocaleString()}`;

            // Calculate longest or current streak
            let currentStreak = 0;
            let bestStreak = 0;
            for (const c of contribs) {
              if (c.count > 0) {
                currentStreak++;
                if (currentStreak > bestStreak) bestStreak = currentStreak;
              } else {
                currentStreak = 0;
              }
            }
            streakEl.textContent = bestStreak > 0 ? bestStreak : 1;

            // Build 52x7 matrix from last 364 days
            const sliced = contribs.slice(-364);
            const matrix = [];
            for (let w = 0; w < 52; w++) {
              const week = [];
              for (let d = 0; d < 7; d++) {
                const item = sliced[w * 7 + d] || { date: '2026-01-01', count: 0 };
                week.push({
                  date: item.date,
                  count: item.count || 0,
                  note: item.count > 0 ? 'Live GitHub contribution' : 'No commits recorded'
                });
              }
              matrix.push(week);
            }

            terrainState.matrix = matrix;
            terrainState.peaks = computePeaks(matrix);

            // Update mini heatmap (24 tiles representing 12 months x 2 rows)
            const chunk = Math.max(1, Math.floor(sliced.length / 24));
            const miniLevels = [];
            for (let i = 0; i < 24; i++) {
              const sum = sliced.slice(i * chunk, (i + 1) * chunk).reduce((s, x) => s + (x.count || 0), 0);
              miniLevels.push(sum === 0 ? 0 : sum < 4 ? 1 : sum < 12 ? 2 : 3);
            }
            renderMiniHeatmap(miniLevels);

            insightsBadge.textContent = 'LIVE API';
            insightsBadge.className = 'text-[10px] font-mono px-2 py-0.5 rounded bg-emeraldNeon/15 text-emeraldNeon border border-emeraldNeon/30';
            terrainStatus.innerHTML = `<span class="w-2 h-2 rounded-full bg-emeraldNeon"></span><span>LIVE GITHUB DATA • @altumiya</span>`;
          }
        } catch (err) {
          insightsBadge.textContent = 'PREVIEW DATA';
          terrainStatus.innerHTML = `<span class="w-2 h-2 rounded-full bg-amberWarm"></span><span>PREVIEW TERRAIN • @altumiya</span>`;
        }

        // 2. Fetch Live Repositories for Star/Fork Counts
        try {
          const repoRes = await fetch(`https://api.github.com/users/${GITHUB_USERNAME}/repos?per_page=100`);
          if (!repoRes.ok) throw new Error('GitHub Repos API unavailable');
          const repos = await repoRes.json();
          if (Array.isArray(repos)) {
            const repoMap = {};
            repos.forEach(r => {
              if (r && r.name) repoMap[r.name.toLowerCase()] = r;
            });
            renderProjects(repoMap);
          }
        } catch (err) {
          // Graceful fallback already rendered
        }
      }

      /* ---------------------------------------------------------
         7. COPY CLONE COMMAND BUTTON
      --------------------------------------------------------- */
      function initCopyButton() {
        const btn = document.getElementById('btnCopyClone');
        if (!btn) return;
        const cloneText = 'git clone https://github.com/altumiya/altumiya.git';

        btn.addEventListener('click', () => {
          const tempInput = document.createElement('textarea');
          tempInput.value = cloneText;
          tempInput.style.position = 'fixed';
          tempInput.style.opacity = '0';
          document.body.appendChild(tempInput);
          tempInput.select();
          try {
            document.execCommand('copy');
          } catch (e) {
            if (navigator.clipboard && navigator.clipboard.writeText) {
              navigator.clipboard.writeText(cloneText).catch(() => {});
            }
          }
          document.body.removeChild(tempInput);

          btn.textContent = 'COPIED!';
          btn.classList.add('text-emeraldNeon', 'border-emeraldNeon/60');
          setTimeout(() => {
            btn.textContent = 'COPY';
            btn.classList.remove('text-emeraldNeon', 'border-emeraldNeon/60');
          }, 1800);
        });
      }

      /* ---------------------------------------------------------
         BOOT APPLICATION
      --------------------------------------------------------- */
      window.addEventListener('DOMContentLoaded', () => {
        initTechStack();
        renderProjects(null);
        initCopyButton();
        initWaveform();
        initTechSphere();
        initTerrain();
        fetchLiveGitHubData();
      });
    })();
  </script>
</body>
</html>
