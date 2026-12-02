```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MUSCLE PHIENS | BUILT DIFFERENT — Official Streetwear & Iron Culture</title>
  
  <!-- Google Fonts: Anton / Chakra Petch for Heavy Industrial Stencil Vibe + Inter for clean body -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Anton&family=Chakra+Petch:ital,wght@0,600;0,700;1,700&family=Inter:wght@400;500;600;700;900&display=swap" rel="stylesheet">
  
  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Tailwind Custom Config -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['"Anton"', 'sans-serif'],
            tech: ['"Chakra Petch"', 'sans-serif'],
            sans: ['"Inter"', 'sans-serif'],
          },
          colors: {
            mp: {
              black: '#09090B',
              charcoal: '#121215',
              card: '#18181C',
              border: '#27272A',
              crimson: '#E11D48',
              crimsonHover: '#BE123C',
              gold: '#FACC15',
              muted: '#A1A1AA',
            }
          },
          backgroundImage: {
            'grid-pattern': "linear-gradient(to right, rgba(255,255,255,0.03) 1px, transparent 1px), linear-gradient(to bottom, rgba(255,255,255,0.03) 1px, transparent 1px)",
          }
        }
      }
    }
  </script>
</head>
<body class="bg-mp-black text-white font-sans antialiased selection:bg-mp-crimson selection:text-white overflow-x-hidden">

  <!-- Top Drop Ticker Bar -->
  <div class="bg-mp-crimson text-white text-xs font-tech font-bold uppercase tracking-widest py-2 px-4 text-center border-b border-white/10">
    DROP 004: "SANTA ANA IRON" LIVE NOW — FREE U.S. SHIPPING ON ORDERS OVER $100
  </div>

  <!-- Sticky Navigation Bar -->
  <header class="sticky top-0 z-40 bg-mp-black/90 backdrop-blur-md border-b border-mp-border">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
      
      <!-- Brand Logo (Custom Geometric Stencil MP Monogram + Wordmark) -->
      <a href="#" class="flex items-center gap-3 group focus:outline-none">
        <div class="w-12 h-10 flex items-center justify-center bg-mp-charcoal border border-mp-border rounded-md group-hover:border-mp-crimson transition-colors">
          <!-- Custom Sharp Geometric MP Stencil SVG -->
          <svg viewBox="0 0 120 84" class="w-9 h-7 fill-current text-white group-hover:text-mp-crimson transition-colors" aria-label="Muscle Phiens Monogram">
            <!-- Top & Bottom Horizontal Framing Bars -->
            <rect x="4" y="4" width="112" height="6" />
            <rect x="4" y="74" width="112" height="6" />
            <!-- Left Pillar of M -->
            <polygon points="8,16 22,16 22,68 8,68" />
            <!-- M Center Chevron with Stencil Cuts -->
            <polygon points="26,16 37,16 46,38 40,50 26,24" />
            <polygon points="66,16 55,16 46,38 52,50 66,24" />
            <!-- Shared Center Spine (Right of M / Left of P) with Stencil Gap -->
            <polygon points="62,16 76,16 76,68 62,68" />
            <!-- P Bowl Top & Right with Industrial Angles -->
            <polygon points="80,16 104,16 112,24 112,42 104,50 80,50 80,39 98,39 98,27 80,27" />
          </svg>
        </div>
        <div class="flex flex-col">
          <span class="font-display text-2xl tracking-wider leading-none text-white">MUSCLE PHIENS</span>
          <span class="font-tech text-[10px] tracking-[0.28em] text-mp-gold uppercase font-bold">EST. SANTA ANA, CA</span>
        </div>
      </a>

      <!-- Desktop Navigation Links -->
      <nav class="hidden md:flex items-center gap-8 font-tech text-sm font-bold uppercase tracking-widest">
        <a href="#drops" class="text-white hover:text-mp-crimson transition-colors py-2">Drops</a>
        <a href="#lookbook" class="text-mp-muted hover:text-white transition-colors py-2">Lookbook</a>
        <a href="#manifesto" class="text-mp-muted hover:text-white transition-colors py-2">About</a>
        <a href="#contact" class="text-mp-muted hover:text-white transition-colors py-2">Contact</a>
      </nav>

      <!-- Right Controls: Mobile Menu & Cart Drawer Toggle -->
      <div class="flex items-center gap-3">
        <button id="cart-toggle-btn" aria-label="Open Shopping Bag" class="relative flex items-center gap-2 bg-mp-charcoal hover:bg-mp-card border border-mp-border hover:border-mp-crimson text-white px-4 py-2.5 rounded-lg transition-all cursor-pointer">
          <svg class="w-5 h-5 text-mp-crimson" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" />
          </svg>
          <span class="font-tech text-xs font-bold uppercase tracking-wider hidden sm:inline">Bag</span>
          <span id="cart-badge" class="bg-mp-crimson text-white font-tech text-xs font-bold px-2 py-0.5 rounded-md min-w-[22px] text-center">0</span>
        </button>

        <!-- Mobile Menu Toggle -->
        <button id="mobile-menu-btn" aria-label="Toggle Menu" class="md:hidden p-2.5 rounded-lg bg-mp-charcoal border border-mp-border text-white hover:border-mp-crimson">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Dropdown Navigation -->
    <div id="mobile-menu" class="hidden md:hidden bg-mp-charcoal border-b border-mp-border px-4 pt-3 pb-5 space-y-2 font-tech uppercase tracking-widest text-sm font-bold">
      <a href="#drops" class="block py-2.5 px-3 rounded-lg hover:bg-mp-card text-white">Drops</a>
      <a href="#lookbook" class="block py-2.5 px-3 rounded-lg hover:bg-mp-card text-mp-muted hover:text-white">Lookbook</a>
      <a href="#manifesto" class="block py-2.5 px-3 rounded-lg hover:bg-mp-card text-mp-muted hover:text-white">About</a>
      <a href="#contact" class="block py-2.5 px-3 rounded-lg hover:bg-mp-card text-mp-muted hover:text-white">Contact</a>
    </div>
  </header>

  <!-- Hero Section: Full-Viewport Impact Banner -->
  <section class="relative min-h-[88vh] flex items-center bg-mp-black bg-grid-pattern bg-[size:40px_40px] border-b border-mp-border overflow-hidden">
    <!-- Ambient Crimson & Gold Glows -->
    <div class="absolute -top-32 -left-32 w-96 h-96 bg-mp-crimson/20 rounded-full blur-[120px] pointer-events-none"></div>
    <div class="absolute bottom-0 right-0 w-[30rem] h-[30rem] bg-mp-gold/10 rounded-full blur-[140px] pointer-events-none"></div>

    <!-- Watermark Giant MP Monogram in Background -->
    <div class="absolute right-[-5%] top-1/2 -translate-y-1/2 opacity-[0.04] pointer-events-none select-none hidden lg:block">
      <svg viewBox="0 0 120 84" class="w-[680px] h-[480px] fill-white">
        <rect x="4" y="4" width="112" height="6" />
        <rect x="4" y="74" width="112" height="6" />
        <polygon points="8,16 22,16 22,68 8,68" />
        <polygon points="26,16 37,16 46,38 40,50 26,24" />
        <polygon points="66,16 55,16 46,38 52,50 66,24" />
        <polygon points="62,16 76,16 76,68 62,68" />
        <polygon points="80,16 104,16 112,24 112,42 104,50 80,50 80,39 98,39 98,27 80,27" />
      </svg>
    </div>

    <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 w-full">
      <div class="max-w-3xl">
        <!-- Industrial Spec Tag -->
        <div class="inline-flex items-center gap-2.5 px-3.5 py-1.5 rounded-md bg-mp-charcoal border border-mp-border mb-6">
          <span class="w-2 h-2 rounded-full bg-mp-crimson animate-pulse"></span>
          <span class="font-tech text-xs font-bold uppercase tracking-[0.2em] text-mp-gold">HEAVYWEIGHT STREET & IRON UNIFORMS // SA-714</span>
        </div>

        <!-- Main Headline -->
        <h1 class="font-display text-6xl sm:text-7xl md:text-8xl lg:text-9xl uppercase tracking-tight leading-[0.92] text-white mb-6">
          MUSCLE PHIENS <br/>
          <span class="text-transparent bg-clip-text bg-gradient-to-r from-mp-crimson via-red-500 to-mp-gold">
            BUILT DIFFERENT
          </span>
        </h1>

        <!-- Subheadline -->
        <p class="text-base sm:text-lg md:text-xl text-mp-muted max-w-2xl leading-relaxed mb-10 font-normal">
          Forged in late-night iron sessions and concrete street culture. Heavyweight 300 GSM pump covers, structured headwear, and unapologetic gear rooted in <span class="text-white font-semibold">Santa Ana, California</span>. No shortcuts. Only obsession.
        </p>

        <!-- Primary & Secondary CTAs -->
        <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
          <a href="#drops" class="inline-flex items-center justify-center gap-3 bg-mp-crimson hover:bg-mp-crimsonHover text-white font-tech font-bold uppercase tracking-widest text-sm px-8 py-4 rounded-lg shadow-lg shadow-mp-crimson/25 transition-all transform hover:-translate-y-0.5">
            <span>Shop The Drop</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17 8l4 4m0 0l-4 4m4-4H3" />
            </svg>
          </a>
          <a href="#manifesto" class="inline-flex items-center justify-center gap-2 bg-mp-charcoal hover:bg-mp-card border border-mp-border hover:border-white/30 text-white font-tech font-bold uppercase tracking-widest text-sm px-8 py-4 rounded-lg transition-all">
            Read The Manifesto
          </a>
        </div>

        <!-- Key Stats / Specs Strip -->
        <div class="grid grid-cols-3 gap-4 sm:gap-8 mt-14 pt-8 border-t border-mp-border max-w-xl">
          <div>
            <div class="font-display text-2xl sm:text-3xl text-white tracking-wide">300 GSM</div>
            <div class="font-tech text-xs text-mp-muted uppercase tracking-wider">Combed Heavy Cotton</div>
          </div>
          <div>
            <div class="font-display text-2xl sm:text-3xl text-mp-gold tracking-wide">DROP 004</div>
            <div class="font-tech text-xs text-mp-muted uppercase tracking-wider">Limited Batch Run</div>
          </div>
          <div>
            <div class="font-display text-2xl sm:text-3xl text-mp-crimson tracking-wide">714 / SA</div>
            <div class="font-tech text-xs text-mp-muted uppercase tracking-wider">Santa Ana Roots</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Featured Apparel & Merch Grid (Interactive Storefront) -->
  <section id="drops" class="py-20 sm:py-28 bg-mp-black border-b border-mp-border">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Section Header & Category Filters -->
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
        <div>
          <span class="font-tech text-xs font-bold uppercase tracking-[0.25em] text-mp-crimson block mb-2">// LIMITED RELEASE ARCHIVE</span>
          <h2 class="font-display text-4xl sm:text-5xl md:text-6xl uppercase tracking-tight text-white">FEATURED DROP</h2>
        </div>

        <!-- Filter Buttons -->
        <div id="category-filters" class="flex flex-wrap gap-2">
          <button data-filter="all" class="filter-btn active px-4 py-2.5 rounded-lg font-tech text-xs font-bold uppercase tracking-widest bg-mp-crimson text-white border border-mp-crimson transition-all cursor-pointer">
            All Gear
          </button>
          <button data-filter="tees" class="filter-btn px-4 py-2.5 rounded-lg font-tech text-xs font-bold uppercase tracking-widest bg-mp-charcoal text-mp-muted hover:text-white border border-mp-border transition-all cursor-pointer">
            Tees
          </button>
          <button data-filter="headwear" class="filter-btn px-4 py-2.5 rounded-lg font-tech text-xs font-bold uppercase tracking-widest bg-mp-charcoal text-mp-muted hover:text-white border border-mp-border transition-all cursor-pointer">
            Headwear
          </button>
          <button data-filter="gear" class="filter-btn px-4 py-2.5 rounded-lg font-tech text-xs font-bold uppercase tracking-widest bg-mp-charcoal text-mp-muted hover:text-white border border-mp-border transition-all cursor-pointer">
            Stickers &amp; Gear
          </button>
        </div>
      </div>

      <!-- Product Grid Container (Populated via JS for interactive size state & filtering) -->
      <div id="product-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 lg:gap-8">
        <!-- Cards injected dynamically by script -->
      </div>
    </div>
  </section>

  <!-- Lookbook Strip / Street & Gym Editorial Grid -->
  <section id="lookbook" class="py-20 bg-mp-charcoal border-b border-mp-border">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between mb-10 gap-4">
        <div>
          <span class="font-tech text-xs font-bold uppercase tracking-[0.25em] text-mp-gold block mb-2">// VISUAL DISPATCH 04</span>
          <h2 class="font-display text-4xl sm:text-5xl uppercase tracking-tight text-white">IRON &amp; CONCRETE LOOKBOOK</h2>
        </div>
        <p class="text-sm text-mp-muted max-w-md font-tech uppercase tracking-wider">
          Engineered for oversized pump sessions and late-night street runs across Orange County.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <!-- Editorial Panel 1 -->
        <div class="group relative bg-mp-card border border-mp-border rounded-xl p-6 min-h-[280px] flex flex-col justify-between overflow-hidden">
          <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/40 to-transparent z-10"></div>
          <!-- Abstract Barbell + Stencil Graphic -->
          <svg viewBox="0 0 300 200" class="absolute inset-0 w-full h-full object-cover opacity-35 group-hover:scale-105 transition-transform duration-500">
            <rect x="20" y="96" width="260" height="8" fill="#E11D48"/>
            <rect x="45" y="55" width="16" height="90" rx="2" fill="#FFFFFF"/>
            <rect x="66" y="65" width="12" height="70" rx="2" fill="#A1A1AA"/>
            <rect x="239" y="55" width="16" height="90" rx="2" fill="#FFFFFF"/>
            <rect x="222" y="65" width="12" height="70" rx="2" fill="#A1A1AA"/>
          </svg>
          <div class="relative z-20 flex justify-between items-center">
            <span class="font-tech text-xs font-bold bg-mp-crimson text-white px-2.5 py-1 rounded">01 // HEAVY IRON</span>
            <span class="font-tech text-xs text-mp-muted">300 GSM DROP-SHOULDER</span>
          </div>
          <div class="relative z-20">
            <h3 class="font-display text-2xl uppercase tracking-wide text-white mb-1">THE PUMP COVER STANDARD</h3>
            <p class="text-xs text-mp-muted">Boxy, structured silhouette built to drape over heavy traps and shoulders.</p>
          </div>
        </div>

        <!-- Editorial Panel 2 -->
        <div class="group relative bg-mp-card border border-mp-border rounded-xl p-6 min-h-[280px] flex flex-col justify-between overflow-hidden">
          <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/40 to-transparent z-10"></div>
          <!-- Santa Ana Water Tower Silhouette Graphic -->
          <svg viewBox="0 0 300 200" class="absolute inset-0 w-full h-full object-cover opacity-35 group-hover:scale-105 transition-transform duration-500">
            <path d="M115 35 L185 35 L195 75 L105 75 Z" fill="#FACC15"/>
            <rect x="112" y="75" width="76" height="10" fill="#FFFFFF"/>
            <line x1="120" y1="85" x2="100" y2="185" stroke="#A1A1AA" stroke-width="5"/>
            <line x1="180" y1="85" x2="200" y2="185" stroke="#A1A1AA" stroke-width="5"/>
            <line x1="150" y1="85" x2="150" y2="185" stroke="#A1A1AA" stroke-width="4"/>
            <line x1="112" y1="125" x2="188" y2="125" stroke="#E11D48" stroke-width="3"/>
            <line x1="106" y1="155" x2="194" y2="155" stroke="#E11D48" stroke-width="3"/>
          </svg>
          <div class="relative z-20 flex justify-between items-center">
            <span class="font-tech text-xs font-bold bg-mp-gold text-black px-2.5 py-1 rounded">02 // SA ROOTS</span>
            <span class="font-tech text-xs text-mp-muted">SANTA ANA, CALIFORNIA</span>
          </div>
          <div class="relative z-20">
            <h3 class="font-display text-2xl uppercase tracking-wide text-white mb-1">TOWER DISTRICT HERITAGE</h3>
            <p class="text-xs text-mp-muted">Paying homage to the iconic Santa Ana landmark and relentless local hustle.</p>
          </div>
        </div>

        <!-- Editorial Panel 3 -->
        <div class="group relative bg-mp-card border border-mp-border rounded-xl p-6 min-h-[280px] flex flex-col justify-between overflow-hidden">
          <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/40 to-transparent z-10"></div>
          <!-- Industrial Grid & Stencil Graphic -->
          <svg viewBox="0 0 300 200" class="absolute inset-0 w-full h-full object-cover opacity-30 group-hover:scale-105 transition-transform duration-500">
            <circle cx="150" cy="100" r="65" stroke="#E11D48" stroke-width="6" fill="none" stroke-dasharray="24 10"/>
            <circle cx="150" cy="100" r="42" stroke="#FFFFFF" stroke-width="3" fill="none"/>
            <text x="150" y="109" text-anchor="middle" fill="#FFFFFF" font-family="Anton, sans-serif" font-size="28" letter-spacing="4">MP</text>
          </svg>
          <div class="relative z-20 flex justify-between items-center">
            <span class="font-tech text-xs font-bold bg-white text-black px-2.5 py-1 rounded">03 // MINDSET</span>
            <span class="font-tech text-xs text-mp-muted">ZERO EXCUSES</span>
          </div>
          <div class="relative z-20">
            <h3 class="font-display text-2xl uppercase tracking-wide text-white mb-1">THE PHIEN MENTALITY</h3>
            <p class="text-xs text-mp-muted">Addicted to progress. Rep after rep, brick by brick, day after day.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Brand Story / Manifesto Section -->
  <section id="manifesto" class="py-24 bg-mp-black relative overflow-hidden border-b border-mp-border">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
        
        <!-- Left Monogram Emblem Display -->
        <div class="lg:col-span-5 flex justify-center">
          <div class="relative w-full max-w-sm aspect-square bg-mp-charcoal border border-mp-border rounded-2xl p-8 flex flex-col items-center justify-center shadow-2xl">
            <div class="absolute top-4 left-4 font-tech text-[11px] text-mp-muted uppercase tracking-widest">SPEC // MP-001</div>
            <div class="absolute top-4 right-4 font-tech text-[11px] text-mp-crimson font-bold uppercase tracking-widest">AUTH GEAR</div>
            
            <!-- Large MP Stencil Emblem -->
            <svg viewBox="0 0 120 84" class="w-56 h-40 fill-white mb-6">
              <rect x="4" y="4" width="112" height="6" fill="#E11D48" />
              <rect x="4" y="74" width="112" height="6" fill="#E11D48" />
              <polygon points="8,16 22,16 22,68 8,68" />
              <polygon points="26,16 37,16 46,38 40,50 26,24" />
              <polygon points="66,16 55,16 46,38 52,50 66,24" />
              <polygon points="62,16 76,16 76,68 62,68" />
              <polygon points="80,16 104,16 112,24 112,42 104,50 80,50 80,39 98,39 98,27 80,27" />
            </svg>

            <div class="text-center">
              <div class="font-display text-2xl tracking-wider uppercase text-white">MUSCLE PHIENS</div>
              <div class="font-tech text-xs text-mp-gold tracking-[0.25em] uppercase mt-1">DISCIPLINE OVER MOTIVATION</div>
            </div>
          </div>
        </div>

        <!-- Right Manifesto Copy -->
        <div class="lg:col-span-7">
          <span class="font-tech text-xs font-bold uppercase tracking-[0.25em] text-mp-crimson block mb-3">// THE MANIFESTO</span>
          <h2 class="font-display text-4xl sm:text-5xl md:text-6xl uppercase tracking-tight text-white leading-[0.98] mb-6">
            IRON DOESN'T LIE. <br/>NEITHER DO THE STREETS.
          </h2>
          <div class="space-y-5 text-mp-muted text-base sm:text-lg leading-relaxed">
            <p>
              <strong class="text-white">Muscle Phiens (MP)</strong> was born out of a simple truth: the mindset required to move heavy iron at 5:00 AM is the exact same grit needed to build something real from the ground up.
            </p>
            <p>
              Rooted in <strong class="text-white">Santa Ana, California</strong>, we bridge raw bodybuilding culture with heavyweight street-ready aesthetics. Every cut, stitch, and screenprint is designed to withstand chalk, sweat, steel, and concrete—never losing its edge when you step out of the gym.
            </p>
            <p class="font-tech text-white uppercase tracking-wider text-sm pt-2 border-l-4 border-mp-crimson pl-4">
              "Motivation fades when the weight gets heavy. Obsession is what finishes the set."
            </p>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- Footer: Newsletter Signup, Socials & Copyright -->
  <footer id="contact" class="bg-mp-charcoal pt-16 pb-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 md:grid-cols-12 gap-10 pb-12 border-b border-mp-border">
        
        <!-- Brand Column -->
        <div class="md:col-span-5">
          <div class="flex items-center gap-3 mb-4">
            <svg viewBox="0 0 120 84" class="w-9 h-7 fill-mp-crimson">
              <rect x="4" y="4" width="112" height="6" />
              <rect x="4" y="74" width="112" height="6" />
              <polygon points="8,16 22,16 22,68 8,68" />
              <polygon points="26,16 37,16 46,38 40,50 26,24" />
              <polygon points="66,16 55,16 46,38 52,50 66,24" />
              <polygon points="62,16 76,16 76,68 62,68" />
              <polygon points="80,16 104,16 112,24 112,42 104,50 80,50 80,39 98,39 98,27 80,27" />
            </svg>
            <span class="font-display text-2xl tracking-wider text-white">MUSCLE PHIENS</span>
          </div>
          <p class="text-sm text-mp-muted max-w-sm leading-relaxed mb-6">
            Heavyweight gym apparel &amp; street uniforms designed in Santa Ana, CA. Built for lifters, grinders, and iron phiens worldwide.
          </p>
          <div class="flex items-center gap-3">
            <!-- Instagram -->
            <a href="#contact" aria-label="Instagram" class="w-10 h-10 rounded-lg bg-mp-card border border-mp-border hover:border-mp-crimson flex items-center justify-center text-white transition-colors">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>
            </a>
            <!-- TikTok -->
            <a href="#contact" aria-label="TikTok" class="w-10 h-10 rounded-lg bg-mp-card border border-mp-border hover:border-mp-crimson flex items-center justify-center text-white transition-colors">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M19.59 6.69a4.83 4.83 0 0 1-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 0 1-5.2 1.74 2.89 2.89 0 0 1 2.31-4.64 2.93 2.93 0 0 1 .88.13V9.4a6.84 6.84 0 0 0-1-.05A6.33 6.33 0 0 0 5 20.1a6.34 6.34 0 0 0 10.86-4.43v-7a8.16 8.16 0 0 0 4.77 1.52v-3.4a4.85 4.85 0 0 1-1-.1z"/></svg>
            </a>
            <!-- YouTube -->
            <a href="#contact" aria-label="YouTube" class="w-10 h-10 rounded-lg bg-mp-card border border-mp-border hover:border-mp-crimson flex items-center justify-center text-white transition-colors">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>
            </a>
          </div>
        </div>

        <!-- Quick Links -->
        <div class="md:col-span-3">
          <h3 class="font-tech text-xs font-bold uppercase tracking-[0.2em] text-white mb-4">Navigation</h3>
          <ul class="space-y-2.5 text-sm text-mp-muted">
            <li><a href="#drops" class="hover:text-mp-crimson transition-colors">Drop 004 Storefront</a></li>
            <li><a href="#lookbook" class="hover:text-mp-crimson transition-colors">Iron &amp; Concrete Lookbook</a></li>
            <li><a href="#manifesto" class="hover:text-mp-crimson transition-colors">Brand Manifesto</a></li>
            <li><a href="mailto:support@musclephiens.com" class="hover:text-mp-crimson transition-colors">support@musclephiens.com</a></li>
          </ul>
        </div>

        <!-- Early Drop Access Newsletter -->
        <div class="md:col-span-4">
          <h3 class="font-tech text-xs font-bold uppercase tracking-[0.2em] text-mp-gold mb-2">JOIN THE INNER CIRCLE</h3>
          <p class="text-sm text-mp-muted mb-4">Get SMS/Email passwords 2 hours before public drops go live.</p>
          <form id="newsletter-form" class="flex flex-col sm:flex-row gap-2">
            <input type="email" id="newsletter-email" required placeholder="ENTER YOUR EMAIL" class="w-full bg-mp-card border border-mp-border focus:border-mp-crimson rounded-lg px-4 py-3 text-sm text-white placeholder-mp-muted focus:outline-none" />
            <button type="submit" class="bg-mp-crimson hover:bg-mp-crimsonHover text-white font-tech font-bold uppercase tracking-widest text-xs px-5 py-3 rounded-lg whitespace-nowrap transition-colors cursor-pointer">
              Unlock
            </button>
          </form>
          <p id="newsletter-feedback" class="text-xs font-tech text-mp-gold mt-2 hidden"></p>
        </div>
      </div>

      <!-- Bottom Copyright -->
      <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-mp-muted font-tech uppercase tracking-wider">
        <p>&copy; 2026 MUSCLE PHIENS LLC. ALL RIGHTS RESERVED. BUILT DIFFERENT.</p>
        <p>DESIGNED IN SANTA ANA, CA // WORLDWIDE DISPATCH</p>
      </div>
    </div>
  </footer>

  <!-- Toast Notification Banner (Non-intrusive replacement for alert) -->
  <div id="toast-notification" class="fixed bottom-5 right-5 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
    <div class="bg-mp-card border border-mp-crimson text-white px-4 py-3 rounded-xl shadow-2xl flex items-center gap-3">
      <span class="w-2.5 h-2.5 rounded-full bg-mp-crimson"></span>
      <span id="toast-message" class="font-tech text-xs font-bold uppercase tracking-wider">Added to bag</span>
    </div>
  </div>

  <!-- Interactive Slide-Over Shopping Cart Drawer & Checkout Preview -->
  <div id="cart-drawer-backdrop" class="fixed inset-0 bg-black/75 backdrop-blur-sm z-50 hidden transition-opacity">
    <div id="cart-drawer" class="fixed top-0 right-0 h-full w-full max-w-md bg-mp-charcoal border-l border-mp-border shadow-2xl flex flex-col transform translate-x-full transition-transform duration-300">
      
      <!-- Drawer Header -->
      <div class="px-6 py-5 border-b border-mp-border flex items-center justify-between bg-mp-black">
        <div class="flex items-center gap-2.5">
          <span class="font-display text-2xl tracking-wider uppercase text-white">YOUR GEAR BAG</span>
          <span id="drawer-count-label" class="font-tech text-xs font-bold bg-mp-crimson text-white px-2 py-0.5 rounded">0</span>
        </div>
        <button id="close-cart-btn" aria-label="Close Cart" class="p-2 rounded-lg bg-mp-card border border-mp-border text-mp-muted hover:text-white hover:border-mp-crimson transition-colors cursor-pointer">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Free Shipping Progress Bar -->
      <div class="px-6 py-3 bg-mp-card border-b border-mp-border">
        <p id="shipping-status-text" class="font-tech text-xs uppercase tracking-wider text-mp-muted mb-1.5">
          Add <span class="text-mp-gold font-bold">$100.00</span> more for FREE U.S. Shipping
        </p>
        <div class="w-full h-1.5 bg-mp-black rounded-full overflow-hidden">
          <div id="shipping-progress-bar" class="h-full bg-gradient-to-r from-mp-crimson to-mp-gold transition-all duration-300" style="width: 0%"></div>
        </div>
      </div>

      <!-- Cart Items List OR Checkout Confirmation View -->
      <div id="cart-body" class="flex-1 overflow-y-auto p-6 space-y-4">
        <!-- Injected dynamically -->
      </div>

      <!-- Cart Footer / Checkout Controls -->
      <div id="cart-footer" class="p-6 border-t border-mp-border bg-mp-black">
        <div class="flex items-center justify-between mb-2">
          <span class="font-tech text-xs uppercase tracking-widest text-mp-muted">Subtotal</span>
          <span id="cart-subtotal" class="font-display text-2xl tracking-wide text-white">$0.00</span>
        </div>
        <p class="text-[11px] text-mp-muted mb-4">Taxes and express shipping calculated at final step.</p>
        <button id="checkout-btn" disabled class="w-full bg-mp-crimson hover:bg-mp-crimsonHover disabled:bg-mp-card disabled:text-mp-muted disabled:cursor-not-allowed text-white font-tech font-bold uppercase tracking-widest text-sm py-4 rounded-lg shadow-lg transition-all cursor-pointer">
          Proceed To Checkout
        </button>
      </div>

    </div>
  </div>

  <!-- Application Logic -->
  <script>
    // Product Catalog with Custom SVG Apparel Mockups
    const PRODUCTS = [
      {
        id: 'mp-stencil-tee',
        name: 'MP Stencil Heavyweight Pump Cover Tee',
        category: 'tees',
        badge: 'BESTSELLER',
        price: 44.00,
        fabric: '300 GSM Vintage Washed Black',
        sizes: ['S', 'M', 'L', 'XL', 'XXL'],
        defaultSize: 'L',
        svgMockup: `
          <svg viewBox="0 0 240 240" class="w-full h-full">
            <!-- Oversized Drop-Shoulder Tee Silhouette -->
            <path d="M68 38 L94 30 Q120 42 146 30 L172 38 L215 72 L192 104 L172 88 L172 206 L68 206 L68 88 L48 104 L25 72 Z" fill="#141417" stroke="#3F3F46" stroke-width="2.5"/>
            <!-- Collar Ribbing -->
            <path d="M94 30 Q120 48 146 30" fill="none" stroke="#52525B" stroke-width="4"/>
            
            <!-- Official Stacked MUSCLE PHIENS White-Outlined Stencil Wordmark on Chest -->
            <g transform="translate(82, 74) scale(0.38)">
              <!-- ROW 1: MUSCLE -->
              <!-- Top Horizontal Bar to the right of M's angled peak -->
              <rect x="28" y="6" width="166" height="12" rx="3" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5"/>
              <!-- M with iconic angled top-left peak & left base bar -->
              <polygon points="8,4 22,22 22,82 8,82" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>
              <polygon points="22,24 31,42 40,24 40,82 26,82 26,48 22,40" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>
              <!-- U -->
              <path d="M46,24 H58 V66 H66 V24 H78 V82 H46 Z" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>
              <!-- S -->
              <path d="M84,24 H114 V38 H96 V46 H114 V82 H84 V68 H102 V58 H84 Z" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>
              <!-- C -->
              <path d="M120,24 H146 V38 H132 V68 H146 V82 H120 Z" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>
              <!-- L -->
              <path d="M152,24 H164 V68 H174 V82 H152 Z" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>
              <!-- E -->
              <path d="M178,24 H196 V38 H189 V46 H195 V58 H189 V68 H196 V82 H178 Z" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>
              <!-- Row 1 Bottom Stencil Bars -->
              <rect x="8" y="88" width="16" height="10" rx="2.5" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5"/>
              <rect x="44" y="88" width="152" height="10" rx="2.5" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5"/>

              <!-- ROW 2: PHIENS -->
              <!-- Top Stencil Bars above PHIENS -->
              <rect x="2" y="106" width="38" height="11" rx="2.5" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5"/>
              <rect x="46" y="106" width="14" height="11" rx="2.5" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5"/>
              <rect x="66" y="106" width="14" height="11" rx="2.5" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5"/>
              <rect x="86" y="106" width="12" height="11" rx="2.5" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5"/>
              <rect x="104" y="106" width="26" height="11" rx="2.5" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5"/>
              <rect x="148" y="106" width="46" height="11" rx="2.5" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5"/>

              <!-- P -->
              <path d="M10,123 H40 V158 H22 V178 H10 Z M22,135 V146 H28 V135 Z" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round" fill-rule="evenodd"/>
              <!-- H -->
              <path d="M46,123 H58 V144 H68 V123 H80 V195 H68 V158 H58 V195 H46 Z" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>
              <!-- I -->
              <rect x="86" y="123" width="12" height="55" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>
              <!-- E -->
              <path d="M104,123 H130 V136 H116 V144 H128 V156 H116 V165 H130 V178 H104 Z" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>
              <!-- N with iconic extended bottom-right diagonal drop -->
              <polygon points="136,106 146,123 146,178 136,178" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>
              <polygon points="146,125 162,155 162,123 172,123 172,197 160,178 146,152" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>
              <!-- S -->
              <path d="M177,123 H196 V136 H186 V144 H196 V178 H177 V165 H187 V156 H177 Z" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5" stroke-linejoin="round"/>

              <!-- Row 2 Bottom Stencil Bars -->
              <rect x="10" y="184" width="32" height="11" rx="2.5" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5"/>
              <rect x="86" y="184" width="68" height="11" rx="2.5" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5"/>
              <rect x="177" y="184" width="19" height="11" rx="2.5" fill="#09090B" stroke="#FFFFFF" stroke-width="3.5"/>
            </g>
          </svg>
        `
      },
      {
        id: 'sa-tower-snapback',
        name: 'Santa Ana Tower Edition Snapback',
        category: 'headwear',
        badge: 'LIMITED 714',
        price: 38.00,
        fabric: 'Structured Wool-Blend 6-Panel',
        sizes: ['One Size'],
        defaultSize: 'One Size',
        svgMockup: `
          <svg viewBox="0 0 240 240" class="w-full h-full">
            <!-- Structured Crown -->
            <path d="M52 135 C52 72, 188 72, 188 135 Z" fill="#16161A" stroke="#3F3F46" stroke-width="2.5"/>
            <!-- Panel Seam Lines -->
            <path d="M120 76 L120 135" stroke="#27272A" stroke-width="2"/>
            <path d="M84 85 L76 135" stroke="#27272A" stroke-width="1.5"/>
            <path d="M156 85 L164 135" stroke="#27272A" stroke-width="1.5"/>
            <!-- Top Button -->
            <rect x="115" y="71" width="10" height="5" rx="2" fill="#E11D48"/>
            <!-- Flat Visor / Brim -->
            <path d="M44 135 Q120 124 196 135 L208 152 Q120 144 32 152 Z" fill="#09090B" stroke="#E11D48" stroke-width="2"/>
            <!-- Santa Ana Water Tower + MP Embroidery Patch -->
            <rect x="96" y="95" width="48" height="32" rx="3" fill="#09090B" stroke="#FACC15" stroke-width="1.5"/>
            <path d="M111 101 L129 101 L132 110 L108 110 Z" fill="#FACC15"/>
            <line x1="112" y1="110" x2="108" y2="122" stroke="#FFFFFF" stroke-width="2"/>
            <line x1="128" y1="110" x2="132" y2="122" stroke="#FFFFFF" stroke-width="2"/>
            <text x="120" y="121" text-anchor="middle" fill="#E11D48" font-family="Anton, sans-serif" font-size="9" letter-spacing="1">SA</text>
          </svg>
        `
      },
      {
        id: 'iron-phien-tee',
        name: 'Muscle Phiens Heritage Oversized Tee',
        category: 'tees',
        badge: 'HERITAGE DROP',
        price: 46.00,
        fabric: '300 GSM Acid-Charcoal Cotton',
        sizes: ['S', 'M', 'L', 'XL', 'XXL'],
        defaultSize: 'L',
        svgMockup: `
          <svg viewBox="0 0 240 240" class="w-full h-full">
            <defs>
              <!-- Vertical Mexican Flag Tricolor Gradient (Green / White / Crimson Red) -->
              <linearGradient id="mxTricolor" x1="0%" y1="0%" x2="100%" y2="0%">
                <stop offset="0%" stop-color="#0E6B3E"/>
                <stop offset="33%" stop-color="#14804B"/>
                <stop offset="33.5%" stop-color="#F8FAFC"/>
                <stop offset="66.5%" stop-color="#E2E8F0"/>
                <stop offset="67%" stop-color="#C8102E"/>
                <stop offset="100%" stop-color="#9B0B22"/>
              </linearGradient>
              <!-- Clip path for clean tricolor fill inside the stacked stencil geometry -->
              <clipPath id="mxLogoClip">
                <rect x="28" y="6" width="166" height="12" rx="3"/>
                <polygon points="8,4 22,22 22,82 8,82"/>
                <polygon points="22,24 31,42 40,24 40,82 26,82 26,48 22,40"/>
                <path d="M46,24 H58 V66 H66 V24 H78 V82 H46 Z"/>
                <path d="M84,24 H114 V38 H96 V46 H114 V82 H84 V68 H102 V58 H84 Z"/>
                <path d="M120,24 H146 V38 H132 V68 H146 V82 H120 Z"/>
                <path d="M152,24 H164 V68 H174 V82 H152 Z"/>
                <path d="M178,24 H196 V38 H189 V46 H195 V58 H189 V68 H196 V82 H178 Z"/>
                <rect x="8" y="88" width="16" height="10" rx="2.5"/>
                <rect x="44" y="88" width="152" height="10" rx="2.5"/>
                <rect x="2" y="106" width="38" height="11" rx="2.5"/>
                <rect x="46" y="106" width="14" height="11" rx="2.5"/>
                <rect x="66" y="106" width="14" height="11" rx="2.5"/>
                <rect x="86" y="106" width="12" height="11" rx="2.5"/>
                <rect x="104" y="106" width="26" height="11" rx="2.5"/>
                <rect x="148" y="106" width="46" height="11" rx="2.5"/>
                <path d="M10,123 H40 V158 H22 V178 H10 Z M22,135 V146 H28 V135 Z" fill-rule="evenodd"/>
                <path d="M46,123 H58 V144 H68 V123 H80 V195 H68 V158 H58 V195 H46 Z"/>
                <rect x="86" y="123" width="12" height="55"/>
                <path d="M104,123 H130 V136 H116 V144 H128 V156 H116 V165 H130 V178 H104 Z"/>
                <polygon points="136,106 146,123 146,178 136,178"/>
                <polygon points="146,125 162,155 162,123 172,123 172,197 160,178 146,152"/>
                <path d="M177,123 H196 V136 H186 V144 H196 V178 H177 V165 H187 V156 H177 Z"/>
                <rect x="10" y="184" width="32" height="11" rx="2.5"/>
                <rect x="86" y="184" width="68" height="11" rx="2.5"/>
                <rect x="177" y="184" width="19" height="11" rx="2.5"/>
              </clipPath>
            </defs>

            <!-- Oversized Tee Silhouette -->
            <path d="M68 38 L94 30 Q120 42 146 30 L172 38 L215 72 L192 104 L172 88 L172 206 L68 206 L68 88 L48 104 L25 72 Z" fill="#1C1C21" stroke="#3F3F46" stroke-width="2.5"/>
            <path d="M94 30 Q120 48 146 30" fill="none" stroke="#52525B" stroke-width="4"/>

            <!-- Stacked MUSCLE PHIENS Mexican Tricolor & Eagle Logo on Chest -->
            <g transform="translate(82, 74) scale(0.38)">
              <!-- Outer White Die-Cut Border Layer -->
              <g fill="#FFFFFF" stroke="#FFFFFF" stroke-width="6.5" stroke-linejoin="round">
                <rect x="28" y="6" width="166" height="12" rx="3"/>
                <polygon points="8,4 22,22 22,82 8,82"/>
                <polygon points="22,24 31,42 40,24 40,82 26,82 26,48 22,40"/>
                <path d="M46,24 H58 V66 H66 V24 H78 V82 H46 Z"/>
                <path d="M84,24 H114 V38 H96 V46 H114 V82 H84 V68 H102 V58 H84 Z"/>
                <path d="M120,24 H146 V38 H132 V68 H146 V82 H120 Z"/>
                <path d="M152,24 H164 V68 H174 V82 H152 Z"/>
                <path d="M178,24 H196 V38 H189 V46 H195 V58 H189 V68 H196 V82 H178 Z"/>
                <rect x="8" y="88" width="16" height="10" rx="2.5"/>
                <rect x="44" y="88" width="152" height="10" rx="2.5"/>
                <rect x="2" y="106" width="38" height="11" rx="2.5"/>
                <rect x="46" y="106" width="14" height="11" rx="2.5"/>
                <rect x="66" y="106" width="14" height="11" rx="2.5"/>
                <rect x="86" y="106" width="12" height="11" rx="2.5"/>
                <rect x="104" y="106" width="26" height="11" rx="2.5"/>
                <rect x="148" y="106" width="46" height="11" rx="2.5"/>
                <path d="M10,123 H40 V158 H22 V178 H10 Z M22,135 V146 H28 V135 Z" fill-rule="evenodd"/>
                <path d="M46,123 H58 V144 H68 V123 H80 V195 H68 V158 H58 V195 H46 Z"/>
                <rect x="86" y="123" width="12" height="55"/>
                <path d="M104,123 H130 V136 H116 V144 H128 V156 H116 V165 H130 V178 H104 Z"/>
                <polygon points="136,106 146,123 146,178 136,178"/>
                <polygon points="146,125 162,155 162,123 172,123 172,197 160,178 146,152"/>
                <path d="M177,123 H196 V136 H186 V144 H196 V178 H177 V165 H187 V156 H177 Z"/>
                <rect x="10" y="184" width="32" height="11" rx="2.5"/>
                <rect x="86" y="184" width="68" height="11" rx="2.5"/>
                <rect x="177" y="184" width="19" height="11" rx="2.5"/>
              </g>

              <!-- Tricolor Flag Fill Clipped to Letters -->
              <rect x="0" y="0" width="204" height="204" fill="url(#mxTricolor)" clip-path="url(#mxLogoClip)"/>

              <!-- Dark Inner Bevel Outline for Crisp Definition -->
              <g fill="none" stroke="#09090B" stroke-width="2.2" stroke-linejoin="round">
                <rect x="28" y="6" width="166" height="12" rx="3"/>
                <polygon points="8,4 22,22 22,82 8,82"/>
                <polygon points="22,24 31,42 40,24 40,82 26,82 26,48 22,40"/>
                <path d="M46,24 H58 V66 H66 V24 H78 V82 H46 Z"/>
                <path d="M84,24 H114 V38 H96 V46 H114 V82 H84 V68 H102 V58 H84 Z"/>
                <path d="M120,24 H146 V38 H132 V68 H146 V82 H120 Z"/>
                <path d="M152,24 H164 V68 H174 V82 H152 Z"/>
                <path d="M178,24 H196 V38 H189 V46 H195 V58 H189 V68 H196 V82 H178 Z"/>
                <rect x="8" y="88" width="16" height="10" rx="2.5"/>
                <rect x="44" y="88" width="152" height="10" rx="2.5"/>
                <rect x="2" y="106" width="38" height="11" rx="2.5"/>
                <rect x="46" y="106" width="14" height="11" rx="2.5"/>
                <rect x="66" y="106" width="14" height="11" rx="2.5"/>
                <rect x="86" y="106" width="12" height="11" rx="2.5"/>
                <rect x="104" y="106" width="26" height="11" rx="2.5"/>
                <rect x="148" y="106" width="46" height="11" rx="2.5"/>
                <path d="M10,123 H40 V158 H22 V178 H10 Z M22,135 V146 H28 V135 Z"/>
                <path d="M46,123 H58 V144 H68 V123 H80 V195 H68 V158 H58 V195 H46 Z"/>
                <rect x="86" y="123" width="12" height="55"/>
                <path d="M104,123 H130 V136 H116 V144 H128 V156 H116 V165 H130 V178 H104 Z"/>
                <polygon points="136,106 146,123 146,178 136,178"/>
                <polygon points="146,125 162,155 162,123 172,123 172,197 160,178 146,152"/>
                <path d="M177,123 H196 V136 H186 V144 H196 V178 H177 V165 H187 V156 H177 Z"/>
                <rect x="10" y="184" width="32" height="11" rx="2.5"/>
                <rect x="86" y="184" width="68" height="11" rx="2.5"/>
                <rect x="177" y="184" width="19" height="11" rx="2.5"/>
              </g>

              <!-- Center Mexican Eagle, Serpent, Nopal Cactus & Oak/Laurel Wreath Emblem -->
              <g transform="translate(100, 102)">
                <!-- Oak & Laurel Wreath Base -->
                <path d="M-24,2 C-28,16 -14,26 0,27 C14,26 28,16 24,2" fill="none" stroke="#15803D" stroke-width="3.5" stroke-linecap="round"/>
                <path d="M-24,2 C-28,16 -14,26 0,27 C14,26 28,16 24,2" fill="none" stroke="#09090B" stroke-width="1" stroke-dasharray="3 2"/>
                <!-- Tricolor Ribbon Tie -->
                <path d="M-6,26 L0,23 L6,26 L4,30 L0,27 L-4,30 Z" fill="#C8102E" stroke="#09090B" stroke-width="1"/>
                <!-- Water/Lake Base & Nopal Cactus -->
                <ellipse cx="0" cy="18" rx="13" ry="4" fill="#38BDF8" stroke="#09090B" stroke-width="1.2"/>
                <path d="M-16,10 Q-18,3 -10,5 Q-6,0 0,4 Q6,0 11,5 Q18,4 15,11 Q8,16 0,15 Q-9,16 -16,10 Z" fill="#16A34A" stroke="#09090B" stroke-width="1.4"/>
                <!-- Golden Eagle Body & Spread Wing -->
                <path d="M-6,-28 Q4,-34 16,-22 Q28,-12 24,2 Q14,0 8,-4 Q6,4 0,6 L-4,2 Q-8,-8 -6,-28 Z" fill="#92400E" stroke="#09090B" stroke-width="1.6"/>
                <path d="M4,-24 Q18,-18 22,-4 M2,-18 Q14,-12 18,0 M0,-12 Q10,-8 13,2" stroke="#D97706" stroke-width="1.5" fill="none"/>
                <!-- Eagle Head, Gold Beak & Talons -->
                <circle cx="-6" cy="-24" r="5" fill="#B45309" stroke="#09090B" stroke-width="1.4"/>
                <polygon points="-10,-25 -16,-23 -10,-21" fill="#FACC15" stroke="#09090B" stroke-width="1"/>
                <path d="M-2,6 L-4,11 M2,6 L3,11" stroke="#FACC15" stroke-width="2" stroke-linecap="round"/>
                <!-- Coiled Green Rattlesnake in Beak & Talon -->
                <path d="M-15,-23 C-22,-18 -12,-12 -18,-6 C-22,-1 -12,4 -4,7" fill="none" stroke="#65A30D" stroke-width="3" stroke-linecap="round"/>
                <path d="M-15,-23 C-22,-18 -12,-12 -18,-6 C-22,-1 -12,4 -4,7" fill="none" stroke="#09090B" stroke-width="0.9"/>
              </g>
            </g>
          </svg>
        `
      },
      {
        id: 'mp-sticker-pack',
        name: 'MP Die-Cut Vinyl Sticker Pack',
        category: 'gear',
        badge: '5-PACK',
        price: 14.00,
        fabric: 'Weatherproof Matte UV Vinyl',
        sizes: ['One Size'],
        defaultSize: 'One Size',
        svgMockup: `
          <svg viewBox="0 0 240 240" class="w-full h-full">
            <!-- Sticker 1: Tilted MP Monogram Badge -->
            <g transform="translate(45, 45) rotate(-10)">
              <rect x="0" y="0" width="84" height="62" rx="10" fill="#09090B" stroke="#FFFFFF" stroke-width="3"/>
              <g transform="translate(14, 12) scale(0.46)">
                <rect x="4" y="4" width="112" height="6" fill="#E11D48" />
                <rect x="4" y="74" width="112" height="6" fill="#E11D48" />
                <polygon points="8,16 22,16 22,68 8,68" fill="#FFFFFF" />
                <polygon points="26,16 37,16 46,38 40,50 26,24" fill="#FFFFFF" />
                <polygon points="66,16 55,16 46,38 52,50 66,24" fill="#FFFFFF" />
                <polygon points="62,16 76,16 76,68 62,68" fill="#FFFFFF" />
                <polygon points="80,16 104,16 112,24 112,42 104,50 80,50 80,39 98,39 98,27 80,27" fill="#FFFFFF" />
              </g>
            </g>
            <!-- Sticker 2: Gold High-Vis Caution Strip -->
            <g transform="translate(95, 118) rotate(8)">
              <rect x="0" y="0" width="108" height="36" rx="8" fill="#FACC15" stroke="#FFFFFF" stroke-width="3"/>
              <text x="54" y="24" text-anchor="middle" fill="#09090B" font-family="Anton, sans-serif" font-size="16" letter-spacing="1.5">BUILT DIFFERENT</text>
            </g>
            <!-- Sticker 3: Crimson Circular Weight Plate -->
            <g transform="translate(42, 130) rotate(-6)">
              <circle cx="34" cy="34" r="32" fill="#E11D48" stroke="#FFFFFF" stroke-width="3"/>
              <circle cx="34" cy="34" r="9" fill="#09090B" stroke="#FFFFFF" stroke-width="2"/>
              <text x="34" y="16" text-anchor="middle" fill="#FFFFFF" font-family="Chakra Petch, sans-serif" font-size="8" font-weight="700">45 LBS</text>
              <text x="34" y="57" text-anchor="middle" fill="#FFFFFF" font-family="Chakra Petch, sans-serif" font-size="8" font-weight="700">MP IRON</text>
            </g>
          </svg>
        `
      }
    ];

    // State Management
    let activeCategory = 'all';
    let selectedSizes = {};
    PRODUCTS.forEach(p => { selectedSizes[p.id] = p.defaultSize; });
    
    // Load Cart from LocalStorage if available
    let cart = [];
    try {
      const saved = localStorage.getItem('mp_cart_v1');
      if (saved) cart = JSON.parse(saved);
    } catch (e) {
      cart = [];
    }

    function saveCart() {
      try {
        localStorage.setItem('mp_cart_v1', JSON.stringify(cart));
      } catch (e) {
        // Fallback if storage blocked in iframe
      }
    }

    // DOM Elements
    const productGrid = document.getElementById('product-grid');
    const filterButtons = document.querySelectorAll('.filter-btn');
    const cartToggleBtn = document.getElementById('cart-toggle-btn');
    const closeCartBtn = document.getElementById('close-cart-btn');
    const cartBackdrop = document.getElementById('cart-drawer-backdrop');
    const cartDrawer = document.getElementById('cart-drawer');
    const cartBody = document.getElementById('cart-body');
    const cartFooter = document.getElementById('cart-footer');
    const cartBadge = document.getElementById('cart-badge');
    const drawerCountLabel = document.getElementById('drawer-count-label');
    const cartSubtotalEl = document.getElementById('cart-subtotal');
    const checkoutBtn = document.getElementById('checkout-btn');
    const shippingStatusText = document.getElementById('shipping-status-text');
    const shippingProgressBar = document.getElementById('shipping-progress-bar');

    // Render Product Grid
    function renderProducts() {
      const filtered = activeCategory === 'all' 
        ? PRODUCTS 
        : PRODUCTS.filter(p => p.category === activeCategory);

      productGrid.innerHTML = filtered.map(product => {
        const currentSize = selectedSizes[product.id];
        return `
          <article class="bg-mp-card border border-mp-border hover:border-mp-crimson/60 rounded-xl overflow-hidden flex flex-col justify-between transition-all duration-300 group">
            <div>
              <!-- Product Artwork / SVG Mockup Container -->
              <div class="relative bg-mp-charcoal aspect-square p-6 flex items-center justify-center border-b border-mp-border overflow-hidden">
                <span class="absolute top-3 left-3 font-tech text-[10px] font-bold uppercase tracking-widest px-2.5 py-1 rounded bg-mp-black/80 border border-mp-border text-mp-gold">
                  ${product.badge}
                </span>
                <div class="w-full h-full transform group-hover:scale-105 transition-transform duration-300">
                  ${product.svgMockup}
                </div>
              </div>

              <!-- Product Details -->
              <div class="p-5">
                <div class="flex items-start justify-between gap-2 mb-1">
                  <h3 class="font-display text-xl uppercase tracking-wide text-white leading-tight">${product.name}</h3>
                  <span class="font-tech text-base font-bold text-mp-gold shrink-0">$${product.price.toFixed(2)}</span>
                </div>
                <p class="text-xs text-mp-muted mb-4">${product.fabric}</p>

                <!-- Size Selector -->
                <div class="mb-4">
                  <div class="flex items-center justify-between mb-1.5">
                    <span class="font-tech text-[11px] uppercase tracking-wider text-mp-muted">Select Size:</span>
                    <span class="font-tech text-[11px] font-bold text-white">${currentSize}</span>
                  </div>
                  <div class="flex flex-wrap gap-1.5">
                    ${product.sizes.map(size => {
                      const isSelected = size === currentSize;
                      return `
                        <button 
                          type="button"
                          onclick="selectSize('${product.id}', '${size}')"
                          class="px-2.5 py-1.5 rounded text-xs font-tech font-bold uppercase transition-all cursor-pointer ${
                            isSelected 
                              ? 'bg-white text-black border border-white' 
                              : 'bg-mp-black text-mp-muted border border-mp-border hover:border-white/40 hover:text-white'
                          }">
                          ${size}
                        </button>
                      `;
                    }).join('')}
                  </div>
                </div>
              </div>
            </div>

            <!-- Add to Cart Button -->
            <div class="px-5 pb-5">
              <button 
                type="button"
                onclick="addToCart('${product.id}')"
                class="w-full bg-mp-crimson hover:bg-mp-crimsonHover active:scale-[0.99] text-white font-tech font-bold uppercase tracking-widest text-xs py-3.5 rounded-lg transition-all flex items-center justify-center gap-2 cursor-pointer shadow-md shadow-mp-crimson/15">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
                </svg>
                <span>Add To Bag</span>
              </button>
            </div>
          </article>
        `;
      }).join('');
    }

    // Select Size Handler
    window.selectSize = function(productId, size) {
      selectedSizes[productId] = size;
      renderProducts();
    };

    // Category Filter Handlers
    filterButtons.forEach(btn => {
      btn.addEventListener('click', () => {
        activeCategory = btn.getAttribute('data-filter');
        filterButtons.forEach(b => {
          b.classList.remove('bg-mp-crimson', 'text-white', 'border-mp-crimson');
          b.classList.add('bg-mp-charcoal', 'text-mp-muted', 'border-mp-border');
        });
        btn.classList.remove('bg-mp-charcoal', 'text-mp-muted', 'border-mp-border');
        btn.classList.add('bg-mp-crimson', 'text-white', 'border-mp-crimson');
        renderProducts();
      });
    });

    // Add To Cart Handler
    window.addToCart = function(productId) {
      const product = PRODUCTS.find(p => p.id === productId);
      const size = selectedSizes[productId];
      if (!product) return;

      const existingIndex = cart.findIndex(item => item.id === productId && item.size === size);
      if (existingIndex > -1) {
        cart[existingIndex].qty += 1;
      } else {
        cart.push({
          id: product.id,
          name: product.name,
          price: product.price,
          size: size,
          qty: 1,
          svgMockup: product.svgMockup
        });
      }

      saveCart();
      updateCartUI();
      showToast(`${product.name} (${size}) added`);
    };

    // Update Quantity in Cart
    window.updateItemQty = function(index, delta) {
      if (!cart[index]) return;
      cart[index].qty += delta;
      if (cart[index].qty <= 0) {
        cart.splice(index, 1);
      }
      saveCart();
      updateCartUI();
    };

    // Remove Item from Cart
    window.removeItem = function(index) {
      cart.splice(index, 1);
      saveCart();
      updateCartUI();
    };

    // Update Cart UI & Totals
    function updateCartUI() {
      const totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
      const subtotal = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);

      cartBadge.textContent = totalItems;
      drawerCountLabel.textContent = totalItems;
      cartSubtotalEl.textContent = `$${subtotal.toFixed(2)}`;

      // Free Shipping Bar ($100 threshold)
      const threshold = 100;
      const pct = Math.min(100, (subtotal / threshold) * 100);
      shippingProgressBar.style.width = `${pct}%`;
      if (subtotal >= threshold) {
        shippingStatusText.innerHTML = `<span class="text-mp-gold font-bold">UNLOCKED:</span> FREE U.S. PRIORITY SHIPPING APPLIED`;
      } else {
        const diff = (threshold - subtotal).toFixed(2);
        shippingStatusText.innerHTML = `Add <span class="text-mp-gold font-bold">$${diff}</span> more for FREE U.S. Shipping`;
      }

      // Restore footer visibility if coming back from checkout confirmation
      cartFooter.classList.remove('hidden');

      if (cart.length === 0) {
        checkoutBtn.disabled = true;
        cartBody.innerHTML = `
          <div class="h-full flex flex-col items-center justify-center text-center py-16">
            <div class="w-16 h-16 rounded-full bg-mp-card border border-mp-border flex items-center justify-center mb-4 text-mp-muted">
              <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" />
              </svg>
            </div>
            <h4 class="font-display text-2xl uppercase tracking-wide text-white mb-1">YOUR BAG IS EMPTY</h4>
            <p class="text-xs text-mp-muted max-w-xs mb-6">Load up on heavyweight pump covers, headwear, and Santa Ana edition gear.</p>
            <button type="button" onclick="closeCart()" class="bg-mp-crimson hover:bg-mp-crimsonHover text-white font-tech text-xs font-bold uppercase tracking-widest px-6 py-3 rounded-lg cursor-pointer">
              Explore Drop 004
            </button>
          </div>
        `;
        return;
      }

      checkoutBtn.disabled = false;
      cartBody.innerHTML = cart.map((item, idx) => `
        <div class="bg-mp-card border border-mp-border rounded-xl p-3.5 flex gap-3.5 items-center">
          <div class="w-16 h-16 rounded-lg bg-mp-black border border-mp-border p-1.5 shrink-0">
            ${item.svgMockup}
          </div>
          <div class="flex-1 min-w-0">
            <div class="flex items-start justify-between gap-2">
              <h4 class="font-display text-base uppercase tracking-wide text-white truncate">${item.name}</h4>
              <button type="button" onclick="removeItem(${idx})" aria-label="Remove item" class="text-mp-muted hover:text-mp-crimson text-xs font-tech uppercase cursor-pointer">
                ✕
              </button>
            </div>
            <div class="flex items-center gap-2 mt-0.5 mb-2">
              <span class="font-tech text-[11px] bg-mp-black border border-mp-border px-2 py-0.5 rounded text-mp-muted">SIZE: <strong class="text-white">${item.size}</strong></span>
              <span class="font-tech text-xs font-bold text-mp-gold">$${(item.price * item.qty).toFixed(2)}</span>
            </div>
            <div class="inline-flex items-center bg-mp-black border border-mp-border rounded-lg">
              <button type="button" onclick="updateItemQty(${idx}, -1)" class="px-2.5 py-1 text-xs font-bold text-mp-muted hover:text-white cursor-pointer">-</button>
              <span class="px-2.5 py-1 text-xs font-tech font-bold text-white">${item.qty}</span>
              <button type="button" onclick="updateItemQty(${idx}, 1)" class="px-2.5 py-1 text-xs font-bold text-mp-muted hover:text-white cursor-pointer">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    // Simulated Checkout Confirmation Flow
    checkoutBtn.addEventListener('click', () => {
      if (cart.length === 0) return;
      const orderNum = 'MP-' + Math.floor(100000 + Math.random() * 900000);
      const totalPaid = cart.reduce((sum, item) => sum + (item.price * item.qty), 0).toFixed(2);

      // Clear cart
      cart = [];
      saveCart();
      cartBadge.textContent = '0';
      drawerCountLabel.textContent = '0';
      shippingProgressBar.style.width = '0%';
      shippingStatusText.innerHTML = `ORDER DISPATCH QUEUED // SANTA ANA HQ`;
      cartFooter.classList.add('hidden');

      cartBody.innerHTML = `
        <div class="bg-mp-card border border-mp-gold/50 rounded-xl p-6 text-center my-4">
          <div class="w-14 h-14 rounded-full bg-mp-gold/20 text-mp-gold flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
            </svg>
          </div>
          <span class="font-tech text-xs font-bold uppercase tracking-widest text-mp-gold block mb-1">ORDER CONFIRMED</span>
          <h4 class="font-display text-3xl uppercase tracking-wide text-white mb-2">WELCOME TO THE PHIEN FAMILY</h4>
          <p class="text-xs text-mp-muted leading-relaxed mb-5">
            Your Drop 004 order <strong class="text-white">#${orderNum}</strong> ($${totalPaid}) has been locked in at our Santa Ana fulfillment warehouse.
          </p>
          <div class="bg-mp-black border border-mp-border rounded-lg p-3 text-left font-tech text-xs space-y-1 mb-6">
            <div class="flex justify-between"><span class="text-mp-muted">STATUS:</span><span class="text-mp-crimson font-bold">PREPARING HEAVYWEIGHT PACK</span></div>
            <div class="flex justify-between"><span class="text-mp-muted">ORIGIN:</span><span class="text-white">SANTA ANA, CA 92701</span></div>
          </div>
          <button type="button" onclick="closeCart(); updateCartUI();" class="w-full bg-white hover:bg-gray-200 text-black font-tech font-bold uppercase tracking-widest text-xs py-3.5 rounded-lg cursor-pointer transition-colors">
            Continue Shopping
          </button>
        </div>
      `;
    });

    // Drawer Open / Close Controls
    function openCart() {
      cartBackdrop.classList.remove('hidden');
      requestAnimationFrame(() => {
        cartDrawer.classList.remove('translate-x-full');
      });
    }

    window.closeCart = function() {
      cartDrawer.classList.add('translate-x-full');
      setTimeout(() => {
        cartBackdrop.classList.add('hidden');
      }, 300);
    };

    cartToggleBtn.addEventListener('click', openCart);
    closeCartBtn.addEventListener('click', closeCart);
    cartBackdrop.addEventListener('click', (e) => {
      if (e.target === cartBackdrop) closeCart();
    });

    // Toast Notification Helper
    let toastTimer;
    function showToast(msg) {
      const toast = document.getElementById('toast-notification');
      const toastMsg = document.getElementById('toast-message');
      toastMsg.textContent = msg;
      toast.classList.remove('translate-y-24', 'opacity-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('translate-y-24', 'opacity-0');
      }, 2600);
    }

    // Mobile Menu Toggle
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });

    // Newsletter Signup Handler
    const newsletterForm = document.getElementById('newsletter-form');
    const newsletterFeedback = document.getElementById('newsletter-feedback');
    newsletterForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const emailInput = document.getElementById('newsletter-email');
      if (emailInput.value.trim()) {
        newsletterFeedback.textContent = `LOCKED IN. EARLY DROP ACCESS SENT TO ${emailInput.value.toUpperCase()}`;
        newsletterFeedback.classList.remove('hidden');
        emailInput.value = '';
      }
    });

    // Initial Render
    renderProducts();
    updateCartUI();
  </script>
</body>
</html>
```# MusclePhiens