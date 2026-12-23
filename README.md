<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Debdip Mondal — Full-Stack Developer · Flutter · Entrepreneur</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            space: '#090d16',
            panel: 'rgba(15, 23, 42, 0.55)',
            cyanNeon: '#38bdf8',
            tealNeon: '#06b6d4',
          },
        },
      },
    };
  </script>
  <style>
    :root {
      --bg: #090d16;
      --cyan: #38bdf8;
      --teal: #06b6d4;
    }

    * {
      box-sizing: border-box;
    }

    body {
      background-color: var(--bg);
      color: #e2e8f0;
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
      margin: 0;
    }

    /* Fullscreen Interactive 3D Starfield Canvas */
    #starfield {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      z-index: 0;
      pointer-events: none;
    }

    /* Ambient Radial Glows */
    .ambient-glow {
      position: fixed;
      border-radius: 9999px;
      filter: blur(120px);
      opacity: 0.22;
      pointer-events: none;
      z-index: 0;
    }

    /* Subtle Cyber Grid Overlay */
    .cyber-grid {
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(to right, rgba(56, 189, 248, 0.03) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(56, 189, 248, 0.03) 1px, transparent 1px);
      background-size: 64px 64px;
      mask-image: radial-gradient(ellipse 80% 60% at 50% 20%, #000 40%, transparent 100%);
      pointer-events: none;
      z-index: 0;
    }

    /* Glassmorphism + 3D Tilt Cards */
    .tilt-card {
      position: relative;
      background: linear-gradient(145deg, rgba(15, 23, 42, 0.72), rgba(9, 13, 22, 0.85));
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(56, 189, 248, 0.16);
      border-radius: 1.25rem;
      transform-style: preserve-3d;
      transition: transform 0.18s ease-out, border-color 0.3s ease, box-shadow 0.3s ease;
      will-change: transform;
      overflow: hidden;
    }

    .tilt-card:hover {
      border-color: rgba(56, 189, 248, 0.48);
      box-shadow: 0 20px 50px -15px rgba(6, 182, 212, 0.25), 0 0 24px -6px rgba(56, 189, 248, 0.22);
    }

    .tilt-card .glare {
      position: absolute;
      inset: 0;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.3s ease;
      border-radius: inherit;
      background: radial-gradient(circle at 50% 50%, rgba(56, 189, 248, 0.2), transparent 60%);
      z-index: 1;
    }

    .tilt-card:hover .glare {
      opacity: 1;
    }

    .tilt-content {
      position: relative;
      z-index: 2;
      transform: translateZ(24px);
    }

    /* Neon Hero Title Glow */
    .hero-title {
      background: linear-gradient(135deg, #f8fafc 0%, #7dd3fc 48%, #06b6d4 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 0 28px rgba(56, 189, 248, 0.32));
    }

    /* Typing Cursor */
    .typing-cursor {
      display: inline-block;
      width: 2px;
      height: 1.15em;
      background-color: #38bdf8;
      margin-left: 4px;
      vertical-align: middle;
      animation: blink 0.85s step-end infinite;
      box-shadow: 0 0 8px #38bdf8;
    }

    @keyframes blink {
      0%, 100% { opacity: 1; }
      50% { opacity: 0; }
    }

    /* Neon Social Pills */
    .neon-pill {
      position: relative;
      background: rgba(15, 23, 42, 0.72);
      border: 1px solid rgba(56, 189, 248, 0.28);
      backdrop-filter: blur(12px);
      transition: all 0.25s ease;
    }

    .neon-pill:hover {
      border-color: #38bdf8;
      box-shadow: 0 0 20px rgba(56, 189, 248, 0.35), inset 0 0 12px rgba(56, 189, 248, 0.12);
      transform: translateY(-2px);
      color: #f8fafc;
    }

    /* Tech Stack Badges */
    .tech-badge {
      background: rgba(15, 23, 42, 0.65);
      border: 1px solid rgba(148, 163, 184, 0.16);
      backdrop-filter: blur(10px);
      transition: all 0.22s ease;
      cursor: default;
    }

    .tech-badge:hover {
      border-color: rgba(56, 189, 248, 0.65);
      color: #38bdf8;
      background: rgba(6, 182, 212, 0.12);
      box-shadow: 0 0 18px rgba(56, 189, 248, 0.22);
      transform: translateY(-3px) scale(1.04);
    }

    /* Scroll Reveal Animation */
    .reveal {
      opacity: 0;
      transform: translateY(28px);
      transition: opacity 0.7s cubic-bezier(0.22, 1, 0.36, 1), transform 0.7s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* Subtle Pulse Dot */
    .pulse-dot {
      box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7);
      animation: pulse-green 2s infinite;
    }

    @keyframes pulse-green {
      0% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7); }
      70% { box-shadow: 0 0 0 8px rgba(16, 185, 129, 0); }
      100% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0); }
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #090d16;
    }
    ::-webkit-scrollbar-thumb {
      background: #1e293b;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #38bdf8;
    }
  </style>
</head>
<body class="antialiased selection:bg-sky-500/30 selection:text-sky-200">
  <!-- Interactive 3D Starfield Background -->
  <canvas id="starfield"></canvas>
  <div class="cyber-grid"></div>
  <div class="ambient-glow w-96 h-96 bg-sky-500 -top-24 -left-24"></div>
  <div class="ambient-glow w-[28rem] h-[28rem] bg-cyan-500 top-1/3 -right-32"></div>
  <div class="ambient-glow w-80 h-80 bg-blue-600 bottom-10 left-1/4"></div>

  <!-- Floating Glass Navigation -->
  <header class="fixed top-4 left-1/2 -translate-x-1/2 z-50 w-[92%] max-w-4xl">
    <nav class="flex items-center justify-between px-5 py-3 rounded-2xl bg-slate-950/65 backdrop-blur-xl border border-sky-400/20 shadow-lg shadow-black/40">
      <a href="#hero" class="font-mono text-sm font-bold tracking-wider text-sky-400 flex items-center gap-2">
        <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 pulse-dot"></span>
        DEBDIP<span class="text-slate-400">.DEV</span>
      </a>
      <div class="hidden sm:flex items-center gap-6 text-xs font-mono uppercase tracking-wider text-slate-300">
        <a href="#build" class="hover:text-sky-400 transition-colors">Build</a>
        <a href="#stack" class="hover:text-sky-400 transition-colors">Stack</a>
        <a href="#projects" class="hover:text-sky-400 transition-colors">Projects</a>
        <a href="#ventures" class="hover:text-sky-400 transition-colors">Ventures</a>
        <a href="#off-clock" class="hover:text-sky-400 transition-colors">Life</a>
      </div>
      <a href="https://github.com/Tatz21" target="_blank" rel="noopener noreferrer"
         class="text-xs font-mono px-3 py-1.5 rounded-lg bg-sky-500/15 border border-sky-400/35 text-sky-300 hover:bg-sky-400/25 transition-all">
        @Tatz21
      </a>
    </nav>
  </header>

  <!-- Main Content Container -->
  <main class="relative z-10 max-w-6xl mx-auto px-5 sm:px-8 pt-32 pb-20 space-y-28">

    <!-- 1. HERO SECTION -->
    <section id="hero" class="min-h-[78vh] flex flex-col items-center justify-center text-center">
      <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-slate-900/80 border border-sky-400/25 text-xs font-mono text-sky-300 mb-6 reveal">
        <span class="w-2 h-2 rounded-full bg-emerald-400 pulse-dot"></span>
        Full-Stack Developer · Flutter Developer · Entrepreneur
      </div>

      <h1 class="hero-title text-5xl sm:text-7xl lg:text-8xl font-extrabold tracking-tight leading-none mb-6 reveal">
        DEBDIP MONDAL
      </h1>

      <div class="h-10 sm:h-12 flex items-center justify-center mb-10 reveal">
        <p class="font-mono text-base sm:text-xl md:text-2xl text-sky-300/95">
          <span class="text-slate-500 mr-2">&gt;</span><span id="typed-text"></span><span class="typing-cursor"></span>
        </p>
      </div>

      <!-- Neon Social Links -->
      <div class="flex flex-wrap items-center justify-center gap-3 sm:gap-4 mb-12 reveal">
        <a href="https://github.com/Tatz21" target="_blank" rel="noopener noreferrer"
           class="neon-pill inline-flex items-center gap-2.5 px-5 py-2.5 rounded-xl text-sm font-medium text-slate-200">
          <svg class="w-4 h-4 text-sky-400" fill="currentColor" viewBox="0 0 24 24"><path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12"/></svg>
          GitHub
        </a>
        <a href="https://www.linkedin.com/in/debdip-m-6b9837129" target="_blank" rel="noopener noreferrer"
           class="neon-pill inline-flex items-center gap-2.5 px-5 py-2.5 rounded-xl text-sm font-medium text-slate-200">
          <svg class="w-4 h-4 text-sky-400" fill="currentColor" viewBox="0 0 24 24"><path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"/></svg>
          LinkedIn
        </a>
        <a href="https://www.instagram.com/shady.dmg" target="_blank" rel="noopener noreferrer"
           class="neon-pill inline-flex items-center gap-2.5 px-5 py-2.5 rounded-xl text-sm font-medium text-slate-200">
          <svg class="w-4 h-4 text-pink-400" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>
          Instagram
        </a>
        <a href="https://www.facebook.com/share/19efMeydw9/" target="_blank" rel="noopener noreferrer"
           class="neon-pill inline-flex items-center gap-2.5 px-5 py-2.5 rounded-xl text-sm font-medium text-slate-200">
          <svg class="w-4 h-4 text-blue-400" fill="currentColor" viewBox="0 0 24 24"><path d="M22.675 0h-21.35c-.732 0-1.325.593-1.325 1.325v21.351c0 .731.593 1.324 1.325 1.324h11.495v-9.294h-3.128v-3.622h3.128v-2.671c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12v9.293h6.116c.73 0 1.323-.593 1.323-1.325v-21.35c0-.732-.593-1.325-1.325-1.325z"/></svg>
          Facebook
        </a>
      </div>

      <a href="#build" class="inline-flex flex-col items-center gap-2 text-xs font-mono text-slate-400 hover:text-sky-400 transition-colors reveal">
        <span>SCROLL TO EXPLORE</span>
        <svg class="w-4 h-4 animate-bounce text-sky-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
      </a>
    </section>

    <!-- 2. WHAT I BUILD (4 3D Tilt Cards) -->
    <section id="build" class="space-y-8">
      <div class="reveal">
        <p class="font-mono text-xs tracking-widest uppercase text-sky-400 mb-2">01 // Capabilities</p>
        <h2 class="text-3xl sm:text-4xl font-bold text-slate-100">What I Build</h2>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <!-- Card 1: Mobile Apps -->
        <div class="tilt-card p-6 reveal">
          <div class="glare"></div>
          <div class="tilt-content flex flex-col h-full">
            <div class="w-12 h-12 rounded-xl bg-sky-500/15 border border-sky-400/30 flex items-center justify-center text-2xl mb-5">
              📱
            </div>
            <h3 class="text-lg font-bold text-slate-100 mb-2">Mobile Apps</h3>
            <p class="text-sm text-slate-400 leading-relaxed mb-5 flex-grow">
              Cross-platform & native mobile experiences engineered for speed, fluidity, and scale.
            </p>
            <div class="flex flex-wrap gap-1.5 font-mono text-[11px]">
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-sky-400/20 text-sky-300">Flutter</span>
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-sky-400/20 text-sky-300">Kotlin</span>
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-sky-400/20 text-sky-300">Android</span>
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-sky-400/20 text-sky-300">Firebase</span>
            </div>
          </div>
        </div>

        <!-- Card 2: Full-Stack Web -->
        <div class="tilt-card p-6 reveal" style="transition-delay: 80ms;">
          <div class="glare"></div>
          <div class="tilt-content flex flex-col h-full">
            <div class="w-12 h-12 rounded-xl bg-cyan-500/15 border border-cyan-400/30 flex items-center justify-center text-2xl mb-5">
              💻
            </div>
            <h3 class="text-lg font-bold text-slate-100 mb-2">Full-Stack Web</h3>
            <p class="text-sm text-slate-400 leading-relaxed mb-5 flex-grow">
              Fast web apps, SaaS dashboards, and resilient REST/GraphQL backend architectures.
            </p>
            <div class="flex flex-wrap gap-1.5 font-mono text-[11px]">
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-cyan-400/20 text-cyan-300">React</span>
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-cyan-400/20 text-cyan-300">Next.js</span>
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-cyan-400/20 text-cyan-300">Node.js</span>
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-cyan-400/20 text-cyan-300">Express</span>
            </div>
          </div>
        </div>

        <!-- Card 3: AI & Automation -->
        <div class="tilt-card p-6 reveal" style="transition-delay: 160ms;">
          <div class="glare"></div>
          <div class="tilt-content flex flex-col h-full">
            <div class="w-12 h-12 rounded-xl bg-indigo-500/15 border border-indigo-400/30 flex items-center justify-center text-2xl mb-5">
              🤖
            </div>
            <h3 class="text-lg font-bold text-slate-100 mb-2">AI & Automation</h3>
            <p class="text-sm text-slate-400 leading-relaxed mb-5 flex-grow">
              LLM-powered workflows, micro-SaaS utilities, and intelligent system integrations.
            </p>
            <div class="flex flex-wrap gap-1.5 font-mono text-[11px]">
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-sky-400/20 text-sky-300">AI Agents</span>
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-sky-400/20 text-sky-300">APIs</span>
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-sky-400/20 text-sky-300">Automation</span>
            </div>
          </div>
        </div>

        <!-- Card 4: Products -->
        <div class="tilt-card p-6 reveal" style="transition-delay: 240ms;">
          <div class="glare"></div>
          <div class="tilt-content flex flex-col h-full">
            <div class="w-12 h-12 rounded-xl bg-emerald-500/15 border border-emerald-400/30 flex items-center justify-center text-2xl mb-5">
              🚀
            </div>
            <h3 class="text-lg font-bold text-slate-100 mb-2">Products</h3>
            <p class="text-sm text-slate-400 leading-relaxed mb-5 flex-grow">
              Zero-to-one commercial tools, hyperlocal marketplaces & scalable platforms.
            </p>
            <div class="flex flex-wrap gap-1.5 font-mono text-[11px]">
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-emerald-400/20 text-emerald-300">SaaS</span>
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-emerald-400/20 text-emerald-300">B2B Tools</span>
              <span class="px-2 py-1 rounded-md bg-slate-900/90 border border-emerald-400/20 text-emerald-300">Startups</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. TECH STACK -->
    <section id="stack" class="space-y-8">
      <div class="reveal">
        <p class="font-mono text-xs tracking-widest uppercase text-sky-400 mb-2">02 // Arsenal</p>
        <h2 class="text-3xl sm:text-4xl font-bold text-slate-100">Tech Stack</h2>
      </div>

      <div class="tilt-card p-6 sm:p-8 reveal">
        <div class="glare"></div>
        <div class="tilt-content flex flex-wrap justify-center gap-3">
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">TypeScript</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">JavaScript</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">Dart</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">Kotlin</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">Flutter</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">React</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">Next.js</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">Node.js</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">Express</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">Firebase</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">MongoDB</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">MySQL</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">PHP</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">Laravel</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">Git</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">GitHub</span>
          <span class="tech-badge px-4 py-2 rounded-xl font-mono text-sm text-slate-200">Vercel</span>
        </div>
      </div>
    </section>

    <!-- 4. FEATURED PROJECTS -->
    <section id="projects" class="space-y-8">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 reveal">
        <div>
          <p class="font-mono text-xs tracking-widest uppercase text-sky-400 mb-2">03 // Flagship Builds</p>
          <h2 class="text-3xl sm:text-4xl font-bold text-slate-100">Featured Projects</h2>
        </div>
        <a href="https://github.com/Tatz21?tab=repositories" target="_blank" rel="noopener noreferrer"
           class="font-mono text-xs text-sky-400 hover:text-sky-300 inline-flex items-center gap-1.5 transition-colors">
          View All Repositories <span>→</span>
        </a>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <!-- Estatora -->
        <div class="tilt-card p-8 reveal">
          <div class="glare"></div>
          <div class="tilt-content flex flex-col h-full">
            <div class="flex items-center justify-between mb-6">
              <span class="text-3xl">🏢</span>
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-500/15 border border-sky-400/35 text-[11px] font-mono text-sky-300">
                <span class="w-1.5 h-1.5 rounded-full bg-sky-400"></span>
                LIVE PLATFORM
              </span>
            </div>
            <h3 class="text-2xl font-bold text-slate-100 mb-1">Estatora</h3>
            <p class="text-sm font-medium text-sky-400 mb-4">Real Estate Management & Broker Platform</p>
            <p class="text-sm text-slate-400 leading-relaxed mb-8 flex-grow">
              End-to-end CRM for managing properties, buyer leads, site visits, and broker pipelines with streamlined workflows built for real estate teams.
            </p>
            <a href="https://estatora.in" target="_blank" rel="noopener noreferrer"
               class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-xl bg-sky-500/20 hover:bg-sky-500/30 border border-sky-400/40 text-sm font-medium text-sky-200 transition-all w-fit">
              Visit estatora.in
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3"/></svg>
            </a>
          </div>
        </div>

        <!-- Maachwala -->
        <div class="tilt-card p-8 reveal" style="transition-delay: 100ms;">
          <div class="glare"></div>
          <div class="tilt-content flex flex-col h-full">
            <div class="flex items-center justify-between mb-6">
              <span class="text-3xl">🐟</span>
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-400/35 text-[11px] font-mono text-emerald-300">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 pulse-dot"></span>
                PRODUCT BUILD
              </span>
            </div>
            <h3 class="text-2xl font-bold text-slate-100 mb-1">Maachwala</h3>
            <p class="text-sm font-medium text-teal-400 mb-4">Hyperlocal Fish Delivery Marketplace</p>
            <p class="text-sm text-slate-400 leading-relaxed mb-8 flex-grow">
              Direct-to-consumer ordering, live inventory management, and hyperlocal delivery logistics platform designed for rapid fresh-catch fulfillment.
            </p>
            <span class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-slate-900/90 border border-emerald-400/25 text-sm font-mono text-emerald-300 w-fit">
              Status: Product Build
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- 5. VENTURES & CREATIVE STUDIOS -->
    <section id="ventures" class="space-y-8">
      <div class="reveal">
        <p class="font-mono text-xs tracking-widest uppercase text-sky-400 mb-2">04 // Creative Ecosystem</p>
        <h2 class="text-3xl sm:text-4xl font-bold text-slate-100">Ventures & Creative Studios</h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <!-- Lumina Studio -->
        <div class="tilt-card p-8 reveal">
          <div class="glare"></div>
          <div class="tilt-content flex flex-col h-full">
            <p class="font-mono text-xs text-cyan-400 mb-2">✦ CREATIVE PRODUCTION HOUSE</p>
            <h3 class="text-2xl font-bold text-slate-100 mb-2">Lumina Studio</h3>
            <p class="text-sm text-slate-400 leading-relaxed mb-8 flex-grow">
              Wedding Photography · Cinematography · Commercial & Brand Content
            </p>
            <a href="https://www.luminastudio.in" target="_blank" rel="noopener noreferrer"
               class="neon-pill inline-flex items-center gap-2 px-5 py-2.5 rounded-xl text-sm font-medium text-slate-200 w-fit">
              luminastudio.in ↗
            </a>
          </div>
        </div>

        <!-- The Timeliners -->
        <div class="tilt-card p-8 reveal" style="transition-delay: 100ms;">
          <div class="glare"></div>
          <div class="tilt-content flex flex-col h-full">
            <p class="font-mono text-xs text-cyan-400 mb-2">✦ VIDEO & POST-PRODUCTION AGENCY</p>
            <h3 class="text-2xl font-bold text-slate-100 mb-2">The Timeliners</h3>
            <p class="text-sm text-slate-400 leading-relaxed mb-8 flex-grow">
              Wedding Films · Commercials · VFX · 2D/3D Motion
            </p>
            <a href="https://www.thetimelinerskolkata.com" target="_blank" rel="noopener noreferrer"
               class="neon-pill inline-flex items-center gap-2 px-5 py-2.5 rounded-xl text-sm font-medium text-slate-200 w-fit">
              thetimelinerskolkata.com ↗
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. OFF THE CLOCK -->
    <section id="off-clock" class="space-y-8">
      <div class="reveal">
        <p class="font-mono text-xs tracking-widest uppercase text-sky-400 mb-2">05 // Beyond the Terminal</p>
        <h2 class="text-3xl sm:text-4xl font-bold text-slate-100">Off the Clock</h2>
      </div>

      <div class="tilt-card p-8 reveal">
        <div class="glare"></div>
        <div class="tilt-content flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
          <div class="space-y-2 max-w-xl">
            <h3 class="text-xl sm:text-2xl font-bold text-slate-100 flex items-center gap-2.5">
              <span>🐺</span> Huskies & App Crafting
            </h3>
            <p class="text-sm text-slate-400 leading-relaxed">
              When I'm not shipping production builds or editing films, I'm hanging out with huskies, exploring new tech, or prototyping late-night app ideas with a good playlist running in the background.
            </p>
          </div>

          <a href="https://open.spotify.com/user/31bxumgnqhfyg2y4awa7eyj6ey7m" target="_blank" rel="noopener noreferrer"
             class="inline-flex items-center gap-3 px-6 py-3.5 rounded-2xl bg-emerald-500/15 hover:bg-emerald-500/25 border border-emerald-400/35 text-emerald-300 font-medium text-sm transition-all shrink-0 shadow-lg shadow-emerald-950/30">
            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/></svg>
            Listen on Spotify
          </a>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="pt-10 border-t border-slate-800/80 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs font-mono text-slate-500">
      <p>© <span id="year"></span> Debdip Mondal. Built with curiosity & clean code.</p>
      <p class="text-slate-400">Think <span class="text-sky-400">→</span> Build <span class="text-sky-400">→</span> Ship</p>
    </footer>
  </main>

  <script>
    // Set current year in footer
    document.getElementById('year').textContent = new Date().getFullYear();

    // =====================================================
    // 1. INTERACTIVE 3D PARTICLE / STARFIELD CANVAS
    // =====================================================
    const canvas = document.getElementById('starfield');
    const ctx = canvas.getContext('2d');
    let width, height, particles = [];
    const PARTICLE_COUNT = 120;
    const mouse = { x: 0, y: 0, targetX: 0, targetY: 0 };

    function resizeCanvas() {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
    }

    function initParticles() {
      particles = [];
      for (let i = 0; i < PARTICLE_COUNT; i++) {
        particles.push({
          x: (Math.random() - 0.5) * width * 1.4,
          y: (Math.random() - 0.5) * height * 1.4,
          z: Math.random() * 1000 + 100,
          size: Math.random() * 2 + 0.6,
          speed: Math.random() * 0.6 + 0.2,
          color: Math.random() > 0.35 ? '#38bdf8' : '#06b6d4',
        });
      }
    }

    window.addEventListener('resize', () => {
      resizeCanvas();
      initParticles();
    });

    window.addEventListener('mousemove', (e) => {
      mouse.targetX = (e.clientX / width - 0.5) * 140;
      mouse.targetY = (e.clientY / height - 0.5) * 140;
    });

    window.addEventListener('touchmove', (e) => {
      if (e.touches.length > 0) {
        mouse.targetX = (e.touches[0].clientX / width - 0.5) * 100;
        mouse.targetY = (e.touches[0].clientY / height - 0.5) * 100;
      }
    }, { passive: true });

    function animateStarfield() {
      ctx.clearRect(0, 0, width, height);

      // Smoothly interpolate mouse parallax
      mouse.x += (mouse.targetX - mouse.x) * 0.05;
      mouse.y += (mouse.targetY - mouse.y) * 0.05;

      const cx = width / 2;
      const cy = height / 2;

      for (let i = 0; i < particles.length; i++) {
        const p = particles[i];
        p.z -= p.speed;

        if (p.z <= 1) {
          p.z = 1100;
          p.x = (Math.random() - 0.5) * width * 1.4;
          p.y = (Math.random() - 0.5) * height * 1.4;
        }

        const scale = 380 / p.z;
        const sx = cx + (p.x - mouse.x) * scale;
        const sy = cy + (p.y - mouse.y) * scale;
        const radius = Math.max(0.4, p.size * scale * 0.85);
        const alpha = Math.min(0.9, (1100 - p.z) / 900);

        if (sx < -20 || sx > width + 20 || sy < -20 || sy > height + 20) continue;

        ctx.beginPath();
        ctx.arc(sx, sy, radius, 0, Math.PI * 2);
        ctx.fillStyle = p.color;
        ctx.globalAlpha = alpha * 0.7;
        ctx.fill();
      }

      ctx.globalAlpha = 1;
      requestAnimationFrame(animateStarfield);
    }

    resizeCanvas();
    initParticles();
    animateStarfield();

    // =====================================================
    // 2. MOUSE-DRIVEN 3D TILT + GLARE SHEEN
    // =====================================================
    const tiltCards = document.querySelectorAll('.tilt-card');
    tiltCards.forEach((card) => {
      const glare = card.querySelector('.glare');

      card.addEventListener('mousemove', (e) => {
        const rect = card.getBoundingClientRect();
        const x = e.clientX - rect.left;
        const y = e.clientY - rect.top;
        const centerX = rect.width / 2;
        const centerY = rect.height / 2;

        const rotateX = ((y - centerY) / centerY) * -9;
        const rotateY = ((x - centerX) / centerX) * 9;

        card.style.transform = `perspective(1000px) rotateX(${rotateX.toFixed(2)}deg) rotateY(${rotateY.toFixed(2)}deg) scale3d(1.015, 1.015, 1.015)`;

        if (glare) {
          const percentX = (x / rect.width) * 100;
          const percentY = (y / rect.height) * 100;
          glare.style.background = `radial-gradient(circle at ${percentX}% ${percentY}%, rgba(56, 189, 248, 0.22), transparent 62%)`;
        }
      });

      card.addEventListener('mouseleave', () => {
        card.style.transform = 'perspective(1000px) rotateX(0deg) rotateY(0deg) scale3d(1, 1, 1)';
      });
    });

    // =====================================================
    // 3. TYPING SUBTITLE ANIMATION
    // =====================================================
    const phrases = [
      'Building mobile apps, SaaS platforms & AI tools.',
      'Think → Build → Ship.',
      'Turning zero-to-one ideas into live products.',
    ];
    const typedEl = document.getElementById('typed-text');
    let phraseIndex = 0;
    let charIndex = 0;
    let isDeleting = false;

    function typeLoop() {
      const currentPhrase = phrases[phraseIndex];
      if (isDeleting) {
        charIndex--;
        typedEl.textContent = currentPhrase.substring(0, charIndex);
      } else {
        charIndex++;
        typedEl.textContent = currentPhrase.substring(0, charIndex);
      }

      let delay = isDeleting ? 32 : 60;

      if (!isDeleting && charIndex === currentPhrase.length) {
        delay = 1800;
        isDeleting = true;
      } else if (isDeleting && charIndex === 0) {
        isDeleting = false;
        phraseIndex = (phraseIndex + 1) % phrases.length;
        delay = 400;
      }

      setTimeout(typeLoop, delay);
    }

    typeLoop();

    // =====================================================
    // 4. SCROLL REVEAL OBSERVER
    // =====================================================
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add('visible');
          }
        });
      },
      { threshold: 0.12 }
    );

    document.querySelectorAll('.reveal').forEach((el) => observer.observe(el));
  </script>
</body>
</html>
