<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Birthday, Sister! 💝</title>

  <!-- Google Fonts: Playfair Display -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;0,800;1,600&display=swap"
    rel="stylesheet"
  />

  <!-- Fontshare: Satoshi -->
  <link
    href="https://api.fontshare.com/v2/css?f[]=satoshi@300,400,500,700,900&display=swap"
    rel="stylesheet"
  />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            serif: ['"Playfair Display"', 'Georgia', 'serif'],
            sans: ['"Satoshi"', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
          },
        },
      },
    };
  </script>

  <!-- Three.js (r128 UMD) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

  <!-- GSAP (Core) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>

  <!-- canvas-confetti -->
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.4/dist/confetti.browser.min.js"></script>

  <style>
    :root {
      --bg-base: #0c0a09;
    }

    * {
      box-sizing: border-box;
    }

    html,
    body {
      margin: 0;
      padding: 0;
      min-height: 100%;
      background-color: var(--bg-base);
      color: #e7e5e4;
      font-family: 'Satoshi', -apple-system, BlinkMacSystemFont, sans-serif;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    /* =========================================
       LAYER 1: Animated Aurora Gradient
       ========================================= */
    .aurora-wrapper {
      position: fixed;
      inset: 0;
      z-index: 0;
      overflow: hidden;
      background-color: #0c0a09;
      pointer-events: none;
    }

    .aurora-layer {
      position: absolute;
      inset: -35%;
      width: 170%;
      height: 170%;
      background:
        radial-gradient(circle at 22% 28%, hsla(333, 70%, 55%, 0.4) 0%, transparent 45%),
        radial-gradient(circle at 78% 24%, hsla(282, 82%, 54%, 0.3) 0%, transparent 48%),
        radial-gradient(circle at 68% 76%, hsla(210, 89%, 60%, 0.3) 0%, transparent 46%),
        radial-gradient(circle at 25% 78%, hsla(35, 90%, 60%, 0.3) 0%, transparent 45%);
      filter: blur(55px);
      animation: auroraFlow 22s ease-in-out infinite alternate;
      will-change: transform, opacity;
    }

    .aurora-layer-secondary {
      position: absolute;
      inset: -30%;
      width: 160%;
      height: 160%;
      background:
        radial-gradient(circle at 50% 45%, hsla(333, 70%, 55%, 0.32) 0%, transparent 42%),
        radial-gradient(circle at 18% 60%, hsla(282, 82%, 54%, 0.25) 0%, transparent 45%),
        radial-gradient(circle at 82% 58%, hsla(35, 90%, 60%, 0.25) 0%, transparent 44%),
        radial-gradient(circle at 48% 15%, hsla(210, 89%, 60%, 0.24) 0%, transparent 42%);
      filter: blur(70px);
      animation: auroraBreathe 17s ease-in-out infinite alternate-reverse;
      will-change: transform, opacity;
    }

    /* Subtle film grain overlay for ultra-modern 2026 depth */
    .noise-overlay {
      position: fixed;
      inset: 0;
      z-index: 1;
      pointer-events: none;
      opacity: 0.035;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
    }

    @keyframes auroraFlow {
      0% {
        transform: translate3d(-4%, -3%, 0) scale(1) rotate(0deg);
        opacity: 0.85;
      }
      50% {
        transform: translate3d(5%, 4%, 0) scale(1.08) rotate(5deg);
        opacity: 1;
      }
      100% {
        transform: translate3d(-2%, 6%, 0) scale(0.98) rotate(-4deg);
        opacity: 0.9;
      }
    }

    @keyframes auroraBreathe {
      0% {
        transform: translate3d(4%, 2%, 0) scale(1.05);
        opacity: 0.75;
      }
      50% {
        transform: translate3d(-5%, -4%, 0) scale(0.95);
        opacity: 0.95;
      }
      100% {
        transform: translate3d(2%, -5%, 0) scale(1.08);
        opacity: 0.8;
      }
    }

    /* =========================================
       LAYER 2: Three.js 3D Hearts Canvas
       ========================================= */
    #hearts-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 2;
      pointer-events: none;
    }

    /* =========================================
       Typography & Gradient Headings
       ========================================= */
    .heading-gradient {
      font-family: 'Playfair Display', Georgia, serif;
      background: linear-gradient(135deg, #ffffff 0%, #fce7f3 38%, #f9a8d4 72%, #f472b6 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      line-height: 1.18;
      letter-spacing: -0.015em;
    }

    /* =========================================
       Glassmorphism Cards
       ========================================= */
    .glass-card {
      background: rgba(16, 13, 16, 0.56);
      backdrop-filter: blur(26px) saturate(165%);
      -webkit-backdrop-filter: blur(26px) saturate(165%);
      border: 1px solid rgba(255, 255, 255, 0.13);
      box-shadow:
        inset 0 1px 0 0 rgba(255, 255, 255, 0.15),
        0 30px 70px -15px rgba(0, 0, 0, 0.78),
        0 0 60px -20px rgba(236, 72, 153, 0.18);
    }

    .bento-card {
      background: rgba(255, 255, 255, 0.045);
      border: 1px solid rgba(255, 255, 255, 0.1);
      box-shadow: inset 0 1px 0 0 rgba(255, 255, 255, 0.08);
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1),
                  border-color 0.35s ease,
                  background-color 0.35s ease;
    }

    .bento-card:hover {
      transform: translateY(-3px);
      border-color: rgba(244, 114, 182, 0.35);
      background: rgba(255, 255, 255, 0.075);
    }

    /* =========================================
       Pill Gradient Buttons
       ========================================= */
    .glow-btn {
      position: relative;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      padding: 0.9rem 2.25rem;
      border-radius: 9999px;
      font-family: 'Satoshi', sans-serif;
      font-weight: 700;
      font-size: 1rem;
      letter-spacing: 0.015em;
      color: #ffffff;
      background: linear-gradient(135deg, #ec4899 0%, #f43f5e 52%, #e11d48 100%);
      border: 1px solid rgba(255, 255, 255, 0.22);
      box-shadow:
        0 10px 28px -6px rgba(244, 63, 94, 0.58),
        0 0 22px rgba(236, 72, 153, 0.4),
        inset 0 1px 0 rgba(255, 255, 255, 0.32);
      cursor: pointer;
      user-select: none;
      transition:
        transform 0.26s cubic-bezier(0.22, 1, 0.36, 1),
        box-shadow 0.26s ease,
        filter 0.26s ease;
    }

    .glow-btn:hover:not(:disabled) {
      transform: translateY(-3px) scale(1.05);
      box-shadow:
        0 16px 38px -6px rgba(244, 63, 94, 0.78),
        0 0 36px rgba(236, 72, 153, 0.68),
        inset 0 1px 0 rgba(255, 255, 255, 0.42);
      filter: brightness(1.06);
    }

    .glow-btn:active:not(:disabled) {
      transform: translateY(1px) scale(0.96);
      box-shadow:
        0 6px 18px -4px rgba(244, 63, 94, 0.5),
        0 0 16px rgba(236, 72, 153, 0.38);
    }

    .glow-btn:disabled {
      cursor: default;
      pointer-events: none;
    }

    /* =========================================
       Beating Heart Glow (Step 1)
       ========================================= */
    .heart-pulse-wrap {
      position: relative;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .heart-pulse-glow {
      position: absolute;
      width: 5.5rem;
      height: 5.5rem;
      border-radius: 9999px;
      background: radial-gradient(circle, rgba(244, 63, 94, 0.55) 0%, rgba(236, 72, 153, 0.2) 50%, transparent 72%);
      filter: blur(12px);
      animation: glowPulse 1.8s ease-in-out infinite;
    }

    .heart-beat-emoji {
      position: relative;
      display: inline-block;
      filter: drop-shadow(0 0 18px rgba(244, 63, 94, 0.7));
      animation: heartBeat 1.8s ease-in-out infinite;
    }

    @keyframes heartBeat {
      0%, 100% {
        transform: scale(1);
      }
      18% {
        transform: scale(1.16);
      }
      34% {
        transform: scale(1.03);
      }
      50% {
        transform: scale(1.12);
      }
      72% {
        transform: scale(1);
      }
    }

    @keyframes glowPulse {
      0%, 100% {
        transform: scale(0.95);
        opacity: 0.65;
      }
      20%, 50% {
        transform: scale(1.3);
        opacity: 1;
      }
    }

    /* =========================================
       Floating Polaroid 3D Tilt (Step 4)
       ========================================= */
    .polaroid-stage {
      perspective: 1100px;
    }

    .polaroid-frame {
      position: relative;
      background: linear-gradient(165deg, #ffffff 0%, #f5f3f0 100%);
      padding: 0.85rem 0.85rem 2.35rem 0.85rem;
      border-radius: 0.35rem;
      box-shadow:
        0 25px 50px -12px rgba(0, 0, 0, 0.72),
        0 0 30px -8px rgba(244, 114, 182, 0.22);
      transform: rotateX(4deg) rotateY(-6deg) rotateZ(-2.5deg);
      transform-style: preserve-3d;
      will-change: transform;
      cursor: pointer;
    }

    .polaroid-sheen {
      position: absolute;
      inset: 0;
      border-radius: 0.35rem;
      pointer-events: none;
      background: radial-gradient(
        circle at 50% 50%,
        rgba(255, 255, 255, 0.35) 0%,
        rgba(255, 255, 255, 0) 60%
      );
      opacity: 0;
      transition: opacity 0.3s ease;
    }

    .polaroid-frame:hover .polaroid-sheen {
      opacity: 1;
    }

    /* Step container initial state */
    .step-section {
      display: none;
    }

    .step-section.active {
      display: block;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-center relative selection:bg-pink-500/30 selection:text-pink-100">

  <!-- Background Layer 1: Animated Aurora Gradient -->
  <div class="aurora-wrapper" aria-hidden="true">
    <div class="aurora-layer"></div>
    <div class="aurora-layer-secondary"></div>
  </div>
  <div class="noise-overlay" aria-hidden="true"></div>

  <!-- Background Layer 2: Three.js 3D Floating Hearts -->
  <canvas id="hearts-canvas" aria-hidden="true"></canvas>

  <!-- Fixed Top-Center Progress Bar -->
  <header class="fixed top-5 left-1/2 -translate-x-1/2 z-30 w-[min(86vw,340px)]">
    <div
      class="w-full h-2 rounded-full bg-white/10 backdrop-blur-md border border-white/15 p-[2px] shadow-[0_4px_20px_rgba(0,0,0,0.4)]"
      role="progressbar"
      aria-valuemin="1"
      aria-valuemax="5"
      aria-valuenow="1"
      id="progress-track"
    >
      <div
        id="progress-fill"
        class="h-full rounded-full bg-gradient-to-r from-pink-500 via-rose-500 to-red-500 shadow-[0_0_14px_rgba(244,63,94,0.75)] transition-all duration-700 ease-out"
        style="width: 20%;"
      ></div>
    </div>
  </header>

  <!-- Main Interactive Stage -->
  <main class="relative z-10 w-full px-4 sm:px-6 pt-14 pb-10 flex items-center justify-center min-h-screen">
    <div class="w-full max-w-3xl flex items-center justify-center">

      <!-- =========================================
           STEP 1: The Grand Welcome
           ========================================= -->
      <section
        id="step-1"
        class="step-section active glass-card w-full max-w-xl rounded-3xl p-7 sm:p-11 text-center"
      >
        <div class="step-animate mb-6">
          <div class="heart-pulse-wrap">
            <span class="heart-pulse-glow" aria-hidden="true"></span>
            <span class="heart-beat-emoji text-6xl sm:text-7xl select-none" role="img" aria-label="Heart">❤️</span>
          </div>
        </div>

        <h1 class="step-animate heading-gradient text-4xl sm:text-5xl font-bold mb-5">
          Hey Sister 💝,
        </h1>

        <p class="step-animate text-stone-300 text-base sm:text-lg leading-relaxed max-w-md mx-auto mb-8 font-normal">
          I built a little world for you, just to bring a smile to your face on your special day.
        </p>

        <div class="step-animate">
          <button type="button" class="glow-btn next-step-btn" data-next="2">
            <span>Let's Begin</span>
          </button>
        </div>
      </section>

      <!-- =========================================
           STEP 2: The Core Message
           ========================================= -->
      <section
        id="step-2"
        class="step-section glass-card w-full max-w-xl rounded-3xl p-7 sm:p-11 text-center"
      >
        <div class="step-animate mb-5">
          <span
            class="inline-block text-6xl sm:text-7xl select-none drop-shadow-[0_0_20px_rgba(251,191,36,0.45)]"
            role="img"
            aria-label="Party Popper"
          >🎉</span>
        </div>

        <h2 class="step-animate heading-gradient text-3xl sm:text-5xl font-bold mb-5">
          Happy Birthday Happy !
        </h2>

        <p class="step-animate text-stone-300 text-base sm:text-lg leading-relaxed max-w-lg mx-auto mb-8">
          Happy birthday to the women who knows my heart best. The person I love more than words can say. Not trying to flatter you, I genuinely mean it. Having you as my sister is the greatest blessing of my life.
        </p>

        <div class="step-animate">
          <button type="button" class="glow-btn next-step-btn" data-next="3">
            <span>There's more...</span>
          </button>
        </div>
      </section>

      <!-- =========================================
           STEP 3: The Reasons Why (Bento Grid)
           ========================================= -->
      <section
        id="step-3"
        class="step-section glass-card w-full max-w-3xl rounded-3xl p-6 sm:p-10 text-center"
      >
        <h2 class="step-animate heading-gradient text-3xl sm:text-4xl font-bold mb-7">
          A Few Things I Adore About You
        </h2>

        <div class="step-animate grid grid-cols-1 md:grid-cols-3 gap-4 text-left mb-8">
          <!-- Card 1 (Larger, spans two columns) -->
          <article class="bento-card md:col-span-2 rounded-2xl p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <h3 class="text-lg sm:text-xl font-bold text-pink-100 mb-2">
                ✨ Your Kindness
              </h3>
              <p class="text-stone-300/95 text-sm sm:text-base leading-relaxed">
                Your passion for life is infectious. Being around you makes everything feel more exciting. But sometime you act a little rude, and honestly, it hurts so much 😥.
              </p>
            </div>
          </article>

          <!-- Card 2 (Smaller) -->
          <article class="bento-card md:col-span-1 rounded-2xl p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <h3 class="text-lg sm:text-xl font-bold text-pink-100 mb-2">
                😊 That Smile
              </h3>
              <p class="text-stone-300/95 text-sm sm:text-base leading-relaxed">
                The genuine smile you show to everyone is something truly rare and beautiful .
              </p>
            </div>
          </article>

          <!-- Card 3 (Larger, spans two columns) -->
          <article class="bento-card md:col-span-2 rounded-2xl p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <h3 class="text-lg sm:text-xl font-bold text-pink-100 mb-2">
                🌟 Your Radiant Spirit
              </h3>
              <p class="text-stone-300/95 text-sm sm:text-base leading-relaxed">
                It’s a work of art, i can't describe this 😅.
              </p>
            </div>
          </article>

          <!-- Subtle decorative Bento accent tile for balanced 3x2 desktop grid -->
          <div
            class="hidden md:flex bento-card md:col-span-1 rounded-2xl p-5 items-center justify-center text-center bg-gradient-to-br from-pink-500/10 via-rose-500/5 to-purple-500/10"
            aria-hidden="true"
          >
            <div class="space-y-1.5">
              <span class="text-3xl block drop-shadow-[0_0_12px_rgba(244,114,182,0.65)]">💝</span>
              <p class="text-xs uppercase tracking-[0.2em] text-pink-200/75 font-medium">
                Always Special
              </p>
            </div>
          </div>
        </div>

        <div class="step-animate">
          <button type="button" class="glow-btn next-step-btn" data-next="4">
            <span>Remember this?</span>
          </button>
        </div>
      </section>

      <!-- =========================================
           STEP 4: The Shared Memory
           ========================================= -->
      <section
        id="step-4"
        class="step-section glass-card w-full max-w-xl rounded-3xl p-7 sm:p-10 text-center"
      >
        <h2 class="step-animate heading-gradient text-3xl sm:text-4xl font-bold mb-6">
          That One Time...
        </h2>

        <!-- Floating 3D Polaroid -->
        <div class="step-animate polaroid-stage flex justify-center mb-7">
          <figure id="polaroid" class="polaroid-frame w-60 sm:w-68 max-w-[80vw]">
            <div class="relative overflow-hidden rounded-sm bg-stone-900 aspect-[4/4.2]">
              <img
                src="https://i.ibb.co/6Z6XgCg/crush.webp"
                alt="A cherished memory"
                class="w-full h-full object-cover block select-none"
                draggable="false"
                onerror="this.onerror=null;this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 400 420%22><defs><linearGradient id=%22g%22 x1=%220%22 y1=%220%22 x2=%221%22 y2=%221%22><stop offset=%220%25%22 stop-color=%22%23ec4899%22/><stop offset=%22100%25%22 stop-color=%22%238b5cf6%22/></linearGradient></defs><rect width=%22400%22 height=%22420%22 fill=%22url(%23g)%22/><text x=%2250%25%22 y=%2250%25%22 dominant-baseline=%22middle%22 text-anchor=%22middle%22 font-size=%2272%22>💝</text></svg>';"
              />
            </div>
            <figcaption class="mt-3 text-stone-800 font-serif italic text-base sm:text-lg tracking-wide">
              Something favorite.
            </figcaption>
            <div class="polaroid-sheen" id="polaroid-sheen"></div>
          </figure>
        </div>

        <p class="step-animate text-stone-300 text-base sm:text-lg leading-relaxed max-w-md mx-auto mb-7">
          Every moment with you i spend feels like a sweet dream for me.
        </p>

        <div class="step-animate">
          <button type="button" class="glow-btn next-step-btn" data-next="5">
            <span>One last thing...</span>
          </button>
        </div>
      </section>

      <!-- =========================================
           STEP 5: The Birthday Wish & Finale
           ========================================= -->
      <section
        id="step-5"
        class="step-section glass-card w-full max-w-xl rounded-3xl p-7 sm:p-11 text-center"
      >
        <div class="step-animate mb-5">
          <span
            class="inline-block text-6xl sm:text-7xl select-none drop-shadow-[0_0_24px_rgba(244,114,182,0.5)]"
            role="img"
            aria-label="Birthday Cake"
          >🎂</span>
        </div>

        <h2 class="step-animate heading-gradient text-3xl sm:text-5xl font-bold mb-5">
          My Wish For You
        </h2>

        <p class="step-animate text-stone-300 text-base sm:text-lg leading-relaxed max-w-lg mx-auto mb-7">
          I pray to Allah, may the next year bring you all the love, success, and pure happiness you so rightfully deserve. May your dreams soar higher than ever. Wishing you get everything your heart desires, and I want to be right there to see all your happiest moments..
        </p>

        <!-- Reserved space for Final Celebration Message -->
        <div id="finale-message-wrap" class="min-h-[3.5rem] flex items-center justify-center mb-5 overflow-hidden">
          <p
            id="finale-message"
            class="heading-gradient text-2xl sm:text-4xl font-bold opacity-0 translate-y-5 pointer-events-none"
          >
            Happy Birthday, Azmira Happy ! ❤️
          </p>
        </div>

        <div class="step-animate" id="celebrate-btn-wrap">
          <button type="button" id="celebrate-btn" class="glow-btn">
            <span>Celebrate!</span>
          </button>
        </div>
      </section>

    </div>
  </main>

  <script>
    (function () {
      'use strict';

      /* =========================================================
         1. THREE.JS 3D FLOATING HEARTS BACKGROUND (LAYER 2)
         ========================================================= */
      const canvas = document.getElementById('hearts-canvas');
      let scene, camera, renderer;
      const hearts = [];
      let isFinaleActive = false;
      let finaleStartTime = 0;

      function createHeartGeometry() {
        const shape = new THREE.Shape();
        // Centered, plump, upward-oriented heart shape
        shape.moveTo(0, 0.35);
        shape.bezierCurveTo(0.05, 0.72, 0.58, 0.88, 0.85, 0.45);
        shape.bezierCurveTo(1.12, 0.02, 0.72, -0.52, 0, -0.95);
        shape.bezierCurveTo(-0.72, -0.52, -1.12, 0.02, -0.85, 0.45);
        shape.bezierCurveTo(-0.58, 0.88, -0.05, 0.72, 0, 0.35);

        const extrudeSettings = {
          depth: 0.28,
          bevelEnabled: true,
          bevelSegments: 5,
          steps: 1,
          bevelSize: 0.1,
          bevelThickness: 0.1,
          curveSegments: 24,
        };

        const geometry = new THREE.ExtrudeGeometry(shape, extrudeSettings);
        geometry.center();
        return geometry;
      }

      function initThreeHearts() {
        if (typeof THREE === 'undefined') return;

        scene = new THREE.Scene();

        camera = new THREE.PerspectiveCamera(
          55,
          window.innerWidth / window.innerHeight,
          0.1,
          100
        );
        camera.position.z = 16;

        renderer = new THREE.WebGLRenderer({
          canvas,
          alpha: true,
          antialias: true,
          powerPreference: 'high-performance',
        });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        renderer.setClearColor(0x000000, 0);

        // Lighting for luscious specular sheen
        const ambientLight = new THREE.AmbientLight(0xffd6e7, 0.75);
        scene.add(ambientLight);

        const keyLight = new THREE.DirectionalLight(0xffffff, 1.35);
        keyLight.position.set(8, 12, 14);
        scene.add(keyLight);

        const rimLightPink = new THREE.PointLight(0xff4d8d, 2.2, 45);
        rimLightPink.position.set(-10, -6, 8);
        scene.add(rimLightPink);

        const rimLightWarm = new THREE.PointLight(0xffb347, 1.1, 40);
        rimLightWarm.position.set(10, 6, 6);
        scene.add(rimLightWarm);

        const heartGeometry = createHeartGeometry();
        const palette = [
          0xf43f5e, // rose-500
          0xec4899, // pink-500
          0xe11d48, // rose-600
          0xfb7185, // rose-400
          0xf472b6, // pink-400
          0xbe123c, // rose-700
        ];

        const HEART_COUNT = 24;

        for (let i = 0; i < HEART_COUNT; i++) {
          const color = palette[Math.floor(Math.random() * palette.length)];
          const material = new THREE.MeshPhysicalMaterial({
            color,
            roughness: 0.22,
            metalness: 0.12,
            clearcoat: 0.85,
            clearcoatRoughness: 0.15,
            transparent: true,
            opacity: 0.78 + Math.random() * 0.18,
          });

          const mesh = new THREE.Mesh(heartGeometry, material);

          const scale = 0.26 + Math.random() * 0.44;
          mesh.scale.set(scale, scale, scale);

          const baseX = (Math.random() - 0.5) * 26;
          const baseY = (Math.random() - 0.5) * 16;
          const baseZ = (Math.random() - 0.5) * 12 - 2;

          mesh.position.set(baseX, baseY, baseZ);
          mesh.rotation.set(
            (Math.random() - 0.5) * 0.6,
            Math.random() * Math.PI * 2,
            (Math.random() - 0.5) * 0.5
          );

          scene.add(mesh);

          // Store animation metadata
          const angleFromCenter = Math.atan2(baseY, baseX) || Math.random() * Math.PI * 2;
          hearts.push({
            mesh,
            material,
            baseOpacity: material.opacity,
            baseX,
            baseY,
            baseZ,
            phaseX: Math.random() * Math.PI * 2,
            phaseY: Math.random() * Math.PI * 2,
            speedX: 0.25 + Math.random() * 0.35,
            speedY: 0.35 + Math.random() * 0.45,
            ampX: 0.45 + Math.random() * 0.75,
            ampY: 0.5 + Math.random() * 0.85,
            rotSpeedY: (Math.random() - 0.5) * 0.012,
            rotSpeedZ: (Math.random() - 0.5) * 0.006,
            // Finale swirl parameters
            swirlAngle: angleFromCenter,
            swirlDir: Math.random() > 0.5 ? 1 : -1,
            swirlRadiusSpeed: 2.2 + Math.random() * 2.4,
            riseSpeed: 2.6 + Math.random() * 2.5,
          });
        }

        window.addEventListener('resize', onWindowResize);
        animateHearts();
      }

      function onWindowResize() {
        if (!camera || !renderer) return;
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
      }

      const clock = typeof THREE !== 'undefined' ? new THREE.Clock() : null;

      function animateHearts() {
        requestAnimationFrame(animateHearts);
        if (!renderer || !scene || !camera || !clock) return;

        const elapsed = clock.getElapsedTime();

        if (!isFinaleActive) {
          for (let i = 0; i < hearts.length; i++) {
            const h = hearts[i];
            h.mesh.position.x = h.baseX + Math.sin(elapsed * h.speedX + h.phaseX) * h.ampX;
            h.mesh.position.y = h.baseY + Math.sin(elapsed * h.speedY + h.phaseY) * h.ampY;
            h.mesh.rotation.y += h.rotSpeedY;
            h.mesh.rotation.z += h.rotSpeedZ;
          }
        } else {
          const finaleElapsed = elapsed - finaleStartTime;
          const fadeProgress = Math.min(finaleElapsed / 4.4, 1);

          for (let i = 0; i < hearts.length; i++) {
            const h = hearts[i];
            if (h.material.opacity <= 0.002) {
              h.mesh.visible = false;
              continue;
            }
            // Swirl outwards & float up off the screen
            const dt = 0.016;
            h.swirlAngle += h.swirlDir * 1.45 * dt;
            const outward = h.swirlRadiusSpeed * finaleElapsed;

            h.mesh.position.x = h.baseX + Math.cos(h.swirlAngle) * outward;
            h.mesh.position.y += h.riseSpeed * dt * (1 + finaleElapsed * 0.45);
            h.mesh.position.z += Math.sin(h.swirlAngle) * 1.2 * dt;

            h.mesh.rotation.y += h.rotSpeedY * 4.5;
            h.mesh.rotation.z += h.rotSpeedZ * 3.0;

            h.material.opacity = Math.max(0, h.baseOpacity * (1 - Math.pow(fadeProgress, 1.35)));
          }
        }

        renderer.render(scene, camera);
      }

      function triggerHeartsFinale() {
        if (!clock) return;
        isFinaleActive = true;
        finaleStartTime = clock.getElapsedTime();
        // Capture current positions as starting points for smooth outward swirl
        hearts.forEach((h) => {
          h.baseX = h.mesh.position.x;
          h.baseY = h.mesh.position.y;
        });
      }

      initThreeHearts();

      /* =========================================================
         2. 5-STEP INTERACTIVE JOURNEY & GSAP TRANSITIONS
         ========================================================= */
      let currentStep = 1;
      const totalSteps = 5;
      let isTransitioning = false;

      const progressFill = document.getElementById('progress-fill');
      const progressTrack = document.getElementById('progress-track');

      function updateProgressBar(step) {
        const pct = (step / totalSteps) * 100;
        progressFill.style.width = `${pct}%`;
        progressTrack.setAttribute('aria-valuenow', String(step));
      }

      // Initial entrance animation for Step 1
      function animateStepIn(stepEl) {
        const items = stepEl.querySelectorAll('.step-animate');
        gsap.set(stepEl, { opacity: 0, scale: 0.95, y: 24 });
        gsap.set(items, { opacity: 0, y: 18 });

        const tl = gsap.timeline({
          onComplete: () => {
            isTransitioning = false;
          },
        });

        tl.to(stepEl, {
          opacity: 1,
          scale: 1,
          y: 0,
          duration: 0.55,
          ease: 'power3.out',
        }).to(
          items,
          {
            opacity: 1,
            y: 0,
            duration: 0.52,
            stagger: 0.085,
            ease: 'power3.out',
          },
          '-=0.36'
        );
      }

      function goToStep(nextStepNumber) {
        if (isTransitioning || nextStepNumber === currentStep) return;
        isTransitioning = true;

        const currentEl = document.getElementById(`step-${currentStep}`);
        const nextEl = document.getElementById(`step-${nextStepNumber}`);

        currentStep = nextStepNumber;
        updateProgressBar(currentStep);

        gsap.to(currentEl, {
          opacity: 0,
          scale: 0.93,
          y: -14,
          duration: 0.4,
          ease: 'power2.in',
          onComplete: () => {
            currentEl.classList.remove('active');
            nextEl.classList.add('active');
            animateStepIn(nextEl);
          },
        });
      }

      // Attach click handlers for Steps 1-4 buttons
      document.querySelectorAll('.next-step-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const next = parseInt(btn.getAttribute('data-next'), 10);
          goToStep(next);
        });
      });

      // Animate Step 1 on load
      window.addEventListener('DOMContentLoaded', () => {
        const step1 = document.getElementById('step-1');
        animateStepIn(step1);
      });

      /* =========================================================
         3. STEP 4: FLOATING POLAROID 3D CURSOR PARALLAX
         ========================================================= */
      const polaroid = document.getElementById('polaroid');
      const polaroidSheen = document.getElementById('polaroid-sheen');

      if (polaroid) {
        polaroid.addEventListener('mousemove', (e) => {
          const rect = polaroid.getBoundingClientRect();
          const x = e.clientX - rect.left;
          const y = e.clientY - rect.top;

          const centerX = rect.width / 2;
          const centerY = rect.height / 2;

          const rotateY = ((x - centerX) / centerX) * 14;
          const rotateX = ((centerY - y) / centerY) * 14;

          gsap.to(polaroid, {
            rotateX,
            rotateY,
            rotateZ: 0,
            scale: 1.04,
            duration: 0.35,
            ease: 'power2.out',
          });

          if (polaroidSheen) {
            const percentX = (x / rect.width) * 100;
            const percentY = (y / rect.height) * 100;
            polaroidSheen.style.background = `radial-gradient(circle at ${percentX}% ${percentY}%, rgba(255,255,255,0.4) 0%, rgba(255,255,255,0) 62%)`;
          }
        });

        polaroid.addEventListener('mouseleave', () => {
          gsap.to(polaroid, {
            rotateX: 4,
            rotateY: -6,
            rotateZ: -2.5,
            scale: 1,
            duration: 0.65,
            ease: 'elastic.out(1, 0.55)',
          });
        });
      }

      /* =========================================================
         4. STEP 5: GRAND FINALE CELEBRATION SEQUENCE
         ========================================================= */
      const celebrateBtn = document.getElementById('celebrate-btn');
      const celebrateBtnWrap = document.getElementById('celebrate-btn-wrap');
      const finaleMessage = document.getElementById('finale-message');

      function launchConfettiFinale() {
        if (typeof confetti !== 'function') return;

        const colors = ['#ec4899', '#f43f5e', '#a855f7', '#3b82f6', '#fbbf24', '#ffffff'];

        // Prepare emoji confetti shapes safely
        let emojiShapes = [];
        try {
          if (typeof confetti.shapeFromText === 'function') {
            emojiShapes = [
              confetti.shapeFromText({ text: '❤️', scalar: 2 }),
              confetti.shapeFromText({ text: '💖', scalar: 2 }),
              confetti.shapeFromText({ text: '✨', scalar: 2 }),
            ];
          }
        } catch (err) {
          emojiShapes = [];
        }

        // Stage 1: Powerful bursts from bottom-left and bottom-right corners
        const cornerBurst = (particleCount, spread) => {
          confetti({
            particleCount,
            angle: 62,
            spread,
            startVelocity: 62,
            origin: { x: 0.04, y: 0.96 },
            colors,
            zIndex: 50,
          });
          confetti({
            particleCount,
            angle: 118,
            spread,
            startVelocity: 62,
            origin: { x: 0.96, y: 0.96 },
            colors,
            zIndex: 50,
          });
        };

        cornerBurst(75, 65);
        setTimeout(() => cornerBurst(55, 78), 240);

        // Stage 2: Continuous 5-second gentle shower of colorful + emoji confetti
        const duration = 5000;
        const end = Date.now() + duration;

        (function frame() {
          // Standard colorful confetti shower
          confetti({
            particleCount: 3,
            angle: 90,
            spread: 80,
            startVelocity: 18,
            gravity: 0.65,
            ticks: 260,
            origin: { x: Math.random(), y: -0.05 },
            colors,
            zIndex: 50,
          });

          // Emoji confetti shower
          if (emojiShapes.length > 0 && Math.random() < 0.42) {
            confetti({
              particleCount: 2,
              angle: 90,
              spread: 70,
              startVelocity: 14,
              gravity: 0.55,
              scalar: 1.8,
              ticks: 280,
              flat: true,
              shapes: emojiShapes,
              origin: { x: Math.random(), y: -0.05 },
              zIndex: 50,
            });
          }

          if (Date.now() < end) {
            requestAnimationFrame(frame);
          }
        })();
      }

      if (celebrateBtn) {
        celebrateBtn.addEventListener('click', () => {
          celebrateBtn.disabled = true;

          // 1. Fade out and collapse the Celebrate! button
          gsap.to(celebrateBtnWrap, {
            opacity: 0,
            scale: 0.88,
            y: 8,
            duration: 0.45,
            ease: 'power2.inOut',
            onComplete: () => {
              celebrateBtnWrap.style.pointerEvents = 'none';
            },
          });

          // 2. Elegantly fade and slide up the final wish text
          gsap.fromTo(
            finaleMessage,
            { opacity: 0, y: 26, scale: 0.96 },
            {
              opacity: 1,
              y: 0,
              scale: 1,
              duration: 0.95,
              delay: 0.25,
              ease: 'power3.out',
            }
          );

          // 3. Multi-layered 5-second confetti explosion
          launchConfettiFinale();

          // 4. Background 3D hearts swirl outwards, float up, and fade away
          triggerHeartsFinale();
        });
      }
    })();
  </script>
</body>
</html>
