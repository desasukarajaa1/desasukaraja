<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Swiss Luxury-Brutalist Design System</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Fontshare for Clash Display & Satoshi + Google Fonts for Editorial Serif -->
  <link href="https://api.fontshare.com/v2/css?f[]=clash-display@700&f[]=satoshi@500,700&display=swap" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital@1&display=swap" rel="stylesheet">
  
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            'bg-main': '#f2f2f2',
            'text-main': '#111111',
            'muted-1': '#838282',
            'muted-2': '#b6b5b5',
            'border-dark': 'rgba(30, 30, 30, 0.1)',
            'footer-bg': '#1e1e1e',
            'footer-text': 'rgba(246, 246, 246, 0.6)',
          },
          fontFamily: {
            'clash': ['"Clash Display"', 'sans-serif'],
            'satoshi': ['"Satoshi"', 'sans-serif'],
            'editorial': ['"Playfair Display"', 'serif'],
          }
        }
      }
    }
  </script>

  <style>
    /* Custom Typography & Micro-interactions */
    body {
      background-color: #f2f2f2;
      color: #111111;
      font-family: 'Satoshi', sans-serif;
    }

    /* Headline Styling Spec */
    h1, h2, .font-clash {
      font-family: 'Clash Display', sans-serif;
      font-weight: 700;
      letter-spacing: -0.05em;
      line-height: 0.9;
    }

    /* The Typographic Echo Stack */
    .echo-stack {
      position: relative;
      display: inline-block;
      z-index: 10;
    }
    .echo-layer {
      position: absolute;
      top: 0;
      left: 0;
      pointer-events: none;
      user-select: none;
      z-index: -1;
      white-space: nowrap;
    }
    .echo-1 { transform: translate(-0.04em, -0.04em); color: #bfbfbf; }
    .echo-2 { transform: translate(-0.08em, -0.08em); color: #c9c9c9; }
    .echo-3 { transform: translate(-0.12em, -0.12em); color: #d1d1d1; }
    .echo-4 { transform: translate(-0.16em, -0.16em); color: #d9d9d9; }

    /* Micro-interactions: 700ms Cubic-Bezier */
    .showcase-img {
      filter: grayscale(20%);
      transition: all 700ms cubic-bezier(0.77, 0, 0.175, 1);
    }
    .showcase-container:hover .showcase-img {
      filter: grayscale(0%);
      transform: scale(1.05);
    }

    /* Bespoke Service Cards Hover */
    .service-card {
      transition: background-color 300ms ease, border-color 300ms ease;
    }
    .service-card:hover {
      background-color: #ffffff;
    }
    .service-icon {
      transition: transform 700ms cubic-bezier(0.77, 0, 0.175, 1);
    }
    .service-card:hover .service-icon {
      transform: rotate(12deg);
    }

    /* Pill Showcase Overlay Transition */
    .pill-overlay {
      opacity: 0;
      transition: opacity 500ms cubic-bezier(0.77, 0, 0.175, 1);
    }
    .showcase-container:hover .pill-overlay {
      opacity: 1;
    }
  </style>
</head>
<body class="antialiased selection:bg-[#111111] selection:text-[#f2f2f2]">

  <!-- NAVIGATION -->
  <header class="sticky top-0 z-50 h-[80px] bg-bg-main/90 backdrop-blur-md border-b border-border-dark flex items-center px-8 md:px-16 justify-between transition-all">
    <a href="#" class="font-clash text-2xl tracking-tighter">BRUTALIST.</a>
    <nav class="hidden md:flex space-x-8">
      <a href="#philosophy" class="text-[14px] uppercase font-satoshi font-medium tracking-wider hover:text-muted-2 transition-colors duration-120">Philosophy</a>
      <a href="#work" class="text-[14px] uppercase font-satoshi font-medium tracking-wider hover:text-muted-2 transition-colors duration-120">Showcase</a>
      <a href="#services" class="text-[14px] uppercase font-satoshi font-medium tracking-wider hover:text-muted-2 transition-colors duration-120">Services</a>
    </nav>
    <a href="#contact" class="px-6 py-2 rounded-full border border-[#1e1e1e] text-[14px] uppercase font-satoshi font-medium transition-all duration-300 hover:bg-[#111111] hover:text-[#f2f2f2]">
      Initiate
    </a>
  </header>

  <!-- HERO SECTION -->
  <section class="min-h-[85vh] flex flex-col justify-center items-center px-4 overflow-hidden relative">
    <div class="text-center">
      <div class="echo-stack text-[14vw] md:text-[180px] font-clash text-text-main uppercase select-none">
        STRUCTURE
        <span class="echo-layer echo-1" aria-hidden="true">STRUCTURE</span>
        <span class="echo-layer echo-2" aria-hidden="true">STRUCTURE</span>
        <span class="echo-layer echo-3" aria-hidden="true">STRUCTURE</span>
        <span class="echo-layer echo-4" aria-hidden="true">STRUCTURE</span>
      </div>
    </div>
    <p class="mt-8 text-muted-1 uppercase tracking-[0.2em] text-sm md:text-base font-medium">
      Pure Typographic Weight &middot; Zero Illustrative Fluff
    </p>
  </section>

  <!-- PHILOSOPHY / NARRATIVE SECTION -->
  <section id="philosophy" class="px-8 md:px-16 py-24 max-w-7xl mx-auto flex flex-col items-center">
    <!-- Hairline Divider -->
    <div class="w-[1px] h-24 bg-border-dark mb-16"></div>
    
    <!-- Large Quote with Editorial Serif -->
    <h2 class="text-4xl md:text-6xl text-center max-w-4xl mb-24 leading-tight">
      We reject decoration in favor of structural <span class="font-editorial italic font-normal text-5xl md:text-7xl lowercase px-1">purity</span>, elevating geometric precision above all else.
    </h2>

    <!-- 3-Column Informational Grid -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-8 w-full border-t border-border-dark pt-12">
      <div>
        <h3 class="font-clash text-xl mb-4">01 / GEOMETRY</h3>
        <p class="text-muted-1 font-light leading-relaxed">
          Rooted in Swiss minimalism, our layouts prioritize asymmetrical balance and mathematical accuracy over ornamental noise. Every coordinate serves a distinct structural purpose.
        </p>
      </div>
      <div>
        <h3 class="font-clash text-xl mb-4">02 / CONTRAST</h3>
        <p class="text-muted-1 font-light leading-relaxed">
          High-impact font pairings anchor the visual hierarchy. By juxtaposing heavy geometric weights against razor-sharp functional text, we dictate the user's focus effortlessly.
        </p>
      </div>
      <div>
        <h3 class="font-clash text-xl mb-4">03 / FUNCTION</h3>
        <p class="text-muted-1 font-light leading-relaxed">
          De-cluttered interfaces empower fluid navigation. We strip away traditional iconography, allowing whitespace and raw typographic scale to drive the experience.
        </p>
      </div>
    </div>
  </section>

  <!-- ASYMMETRICAL SHOWCASE GRID -->
  <section id="work" class="px-8 md:px-16 py-24 max-w-[1600px] mx-auto">
    <div class="w-full border-t border-border-dark pt-8 mb-12 flex justify-between items-end">
      <h2 class="text-3xl md:text-5xl">SELECTED WORKS</h2>
      <span class="text-muted-1 text-sm tracking-widest uppercase">Grid Spec / 12-Col</span>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-start">
      
      <!-- 1. Large 8-column rectangular card -->
      <div class="md:col-span-8 showcase-container overflow-hidden rounded-sm bg-border-dark aspect-[16/10] relative cursor-pointer">
        <img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=1200&q=80" alt="Architecture 1" class="w-full h-full object-cover showcase-img">
        <div class="absolute bottom-6 left-6 bg-bg-main/90 backdrop-blur-md px-4 py-2 text-xs uppercase tracking-widest font-bold">
          01 // Monolith Residence
        </div>
      </div>

      <!-- 2. Vertical 4-column pill-shaped card -->
      <div class="md:col-span-4 showcase-container overflow-hidden rounded-full h-[500px] bg-border-dark relative cursor-pointer flex items-center justify-center">
        <img src="https://images.unsplash.com/photo-1513694203232-719a280e022f?auto=format&fit=crop&w=800&q=80" alt="Architecture 2" class="w-full h-full object-cover showcase-img">
        <!-- Circular Overlay -->
        <div class="pill-overlay absolute w-32 h-32 rounded-full bg-[#111111]/80 backdrop-blur-md border border-[#f2f2f2]/20 flex items-center justify-center text-[#f2f2f2] text-xs uppercase tracking-widest text-center p-2">
          View<br>Spec
        </div>
      </div>

      <!-- 3. Circular 5-column aspect-square image -->
      <div class="md:col-span-5 showcase-container overflow-hidden rounded-full aspect-square bg-border-dark relative cursor-pointer">
        <img src="https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format&fit=crop&w=800&q=80" alt="Architecture 3" class="w-full h-full object-cover showcase-img">
        <div class="absolute bottom-8 left-1/2 -translate-x-1/2 bg-bg-main/90 backdrop-blur-md px-4 py-2 rounded-full text-xs uppercase tracking-widest font-bold whitespace-nowrap">
          03 // Brutalist Tower
        </div>
      </div>

      <!-- 4. Wide 7-column rectangle -->
      <div class="md:col-span-7 showcase-container overflow-hidden rounded-sm bg-border-dark aspect-[16/9] md:h-full relative cursor-pointer">
        <img src="https://images.unsplash.com/photo-1493976040374-85c8e12f0c0e?auto=format&fit=crop&w=1200&q=80" alt="Architecture 4" class="w-full h-full object-cover showcase-img">
        <div class="absolute bottom-6 left-6 bg-bg-main/90 backdrop-blur-md px-4 py-2 text-xs uppercase tracking-widest font-bold">
          04 // Geometric Pavilion
        </div>
      </div>

    </div>
  </section>

  <!-- BESPOKE SERVICE CARDS -->
  <section id="services" class="px-8 md:px-16 py-24 max-w-7xl mx-auto">
    <div class="w-full border-t border-border-dark pt-8 mb-12">
      <h2 class="text-3xl md:text-5xl">CAPABILITIES</h2>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
      <!-- Card 1 -->
      <div class="service-card p-8 border border-border-dark flex flex-col justify-between min-h-[360px] cursor-pointer">
        <div>
          <div class="service-icon w-16 h-16 border border-[#111111] flex items-center justify-center mb-8 bg-bg-main">
            <div class="w-6 h-6 bg-[#111111]"></div>
          </div>
          <h3 class="font-clash text-2xl mb-4">STRUCTURAL AUDIT</h3>
          <p class="text-muted-1 text-sm leading-relaxed">
            Rigorous evaluation of existing digital products to strip away bloat and re-align visual grids with Swiss mathematical standards.
          </p>
        </div>
        <div class="pt-8 flex items-center justify-between border-t border-border-dark mt-8 font-bold tracking-wide uppercase text-sm">
          <span>Explore Service</span>
          <span class="text-xl">&rarr;</span>
        </div>
      </div>

      <!-- Card 2 -->
      <div class="service-card p-8 border border-border-dark flex flex-col justify-between min-h-[360px] cursor-pointer">
        <div>
          <div class="service-icon w-16 h-16 border border-[#111111] rounded-full flex items-center justify-center mb-8 bg-bg-main">
            <div class="w-6 h-6 rounded-full border-2 border-[#111111]"></div>
          </div>
          <h3 class="font-clash text-2xl mb-4">TYPOGRAPHIC SYSTEMS</h3>
          <p class="text-muted-1 text-sm leading-relaxed">
            Bespoke type hierarchy curation, implementing high-contrast pairing and programmatic layering like our signature Echo Stack.
          </p>
        </div>
        <div class="pt-8 flex items-center justify-between border-t border-border-dark mt-8 font-bold tracking-wide uppercase text-sm">
          <span>Explore Service</span>
          <span class="text-xl">&rarr;</span>
        </div>
      </div>

      <!-- Card 3 -->
      <div class="service-card p-8 border border-border-dark flex flex-col justify-between min-h-[360px] cursor-pointer">
        <div>
          <div class="service-icon w-16 h-16 border border-[#111111] flex items-center justify-center mb-8 bg-bg-main rotate-45">
            <div class="w-6 h-6 bg-[#111111]"></div>
          </div>
          <h3 class="font-clash text-2xl mb-4">DESIGN ARCHITECTURE</h3>
          <p class="text-muted-1 text-sm leading-relaxed">
            End-to-end design system engineering. We build resilient, high-contrast UI frameworks optimized for luxury and editorial brands.
          </p>
        </div>
        <div class="pt-8 flex items-center justify-between border-t border-border-dark mt-8 font-bold tracking-wide uppercase text-sm">
          <span>Explore Service</span>
          <span class="text-xl">&rarr;</span>
        </div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer id="contact" class="bg-footer-bg text-footer-text pt-20 pb-12 px-8 md:px-16 border-t border-white/5 mt-24">
    <div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-4 gap-12 pb-16 border-b border-white/10">
      
      <!-- Col 1: Brand Summary -->
      <div class="md:col-span-1">
        <div class="font-clash text-2xl text-[#f6f6f6] tracking-tighter mb-4">BRUTALIST.</div>
        <p class="text-sm leading-relaxed text-footer-text">
          A luxury-brutalist design system engineered for structural purity and maximum typographic impact.
        </p>
      </div>

      <!-- Col 2: Navigation -->
      <div>
        <div class="text-[#f6f6f6] font-clash text-sm tracking-widest uppercase mb-4">Navigation</div>
        <ul class="space-y-2 text-sm">
          <li><a href="#" class="hover:text-[#f6f6f6] transition-colors">Philosophy</a></li>
          <li><a href="#" class="hover:text-[#f6f6f6] transition-colors">Showcase Grid</a></li>
          <li><a href="#" class="hover:text-[#f6f6f6] transition-colors">Capabilities</a></li>
          <li><a href="#" class="hover:text-[#f6f6f6] transition-colors">System Spec</a></li>
        </ul>
      </div>

      <!-- Col 3: Company Links -->
      <div>
        <div class="text-[#f6f6f6] font-clash text-sm tracking-widest uppercase mb-4">Legal &middot; Spec</div>
        <ul class="space-y-2 text-sm">
          <li><a href="#" class="hover:text-[#f6f6f6] transition-colors">Imprint</a></li>
          <li><a href="#" class="hover:text-[#f6f6f6] transition-colors">Privacy Policy</a></li>
          <li><a href="#" class="hover:text-[#f6f6f6] transition-colors">Typography License</a></li>
          <li><a href="#" class="hover:text-[#f6f6f6] transition-colors">GitHub Repository</a></li>
        </ul>
      </div>

      <!-- Col 4: Contact & Line Icons -->
      <div>
        <div class="text-[#f6f6f6] font-clash text-sm tracking-widest uppercase mb-4">Initiate Dialogue</div>
        <p class="text-sm mb-6">hello@brutalist-system.ch</p>
        <!-- Simple SVG line icons mimicking Lucide -->
        <div class="flex space-x-4 text-[#f6f6f6]">
          <a href="#" class="p-2 border border-white/10 rounded-full hover:bg-white hover:text-footer-bg transition-all">
            <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"/></svg>
          </a>
          <a href="#" class="p-2 border border-white/10 rounded-full hover:bg-white hover:text-footer-bg transition-all">
            <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
          </a>
        </div>
      </div>

    </div>
    
    <div class="max-w-7xl mx-auto pt-8 flex flex-col md:flex-row justify-between items-center text-xs text-footer-text">
      <p>&copy; 2026 BRUTALIST SYSTEM. ALL RIGHTS RESERVED.</p>
      <p class="mt-2 md:mt-0 uppercase tracking-widest">Designed for Structural Purity</p>
    </div>
  </footer>

</body>
</html>
