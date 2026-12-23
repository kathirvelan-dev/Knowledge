SUPERCAR RACER v3.0 — Realistic 3D Architecture & Telemetry Edition
========================================================================

WHAT'S NEW IN v3.0 (REALISTIC 3D & TELEMETRY OVERHAUL)
------------------------------------------------------------------------
1. CRITICAL BUG FIXES FROM v2:
   - Fixed Broken Multi-Lap & Missing Road Bug: Previously, road segments
     ended at 2,560m (Lap 1) and Laps 2/3 finished instantaneously in 6
     frames while cars drove into empty void. Now features a seamless
     leapfrogging 2,400m/lap 3D circuit system that supports unlimited
     laps without ever running out of road, buildings, ramps, or boost pads.
   - Fixed "Always Shows You Win!" Bug: Post-race screen now accurately
     evaluates your final standing (1st Place Victory, Podium P2/P3, or
     Race Complete) with a full FIA-style classification table.
   - Fixed Starting Grid Spawn: Pre-start highway extension (+160m to 0m)
     ensures all solo and multiplayer cars spawn cleanly on the road in
     front of the Start/Finish Gantry Arch.
   - Fixed Frame-Rate Dependent Wall & Car Collision Buzzing: Added
     physics cooldowns, smooth lateral pushback, and heading stabilization.

2. HIGH-CLARITY 3D BUILDINGS, ROADS & ENVIRONMENT:
   - Procedural 1024px 4-Lane Asphalt Texture: Crisp stone grain, tire wear
     tracks, solid outer lines, dashed lane dividers, center double lines,
     and reflective road studs.
   - Racing Curbs & Sidewalks: Alternating high-contrast angled racing
     curbs, raised concrete sidewalks, and metallic guardrails.
   - 4 Architectural Skyscraper Styles: High-resolution procedural window
     grids, illuminated office interiors, upper setback crown tiers, neon
     rooftop parapets, and communication spires.
   - Overhead Gantry Arches: Full Start/Finish Truss Gantry with starting
     lights and Sector 1 / Sector 2 distance split bridges.
   - Speed Boost Pads & Stunt Ramps: Glowing chevron boost pads (+35 km/h
     speed surge + 18% Nitro recharge) and hazard-striped launch ramps.
   - 3 Distinct Circuits:
     * Neon Metropolis GP (98% Grip Asphalt)
     * Desert Canyon Highway (93% Canyon Tarmac + Red Rock Mesas)
     * Coastal Bay Circuit (96% Marine Grade Asphalt + Palm Boulevard)

3. SCULPTED 3D SUPERCARS & LIVE 3D SHOWROOM:
   - 6 Homologated Hypercars: Vento GT-R, Falcone X-Proto, Raptor V12 AMR,
     Onyx Storm EV-X, Solis Valkyrie SVR, and Cyberion Apex Zero.
   - Detailed 3D Car Geometry: Carbon front splitter, rear diffuser fins,
     sloped aerodynamic hood, side air intakes, wing mirrors, teardrop
     glass canopy, swan-neck GT wing, 5-spoke alloy rims, active brake
     light bar, real SpotLight headlight beams, and dual nitro exhaust
     flames.
   - Live 3D Showroom: Rotating turntable in the Main Menu with live
     chassis & circuit telemetry cards.

4. COMPREHENSIVE LIVE TELEMETRY & ANALYTICS DASHBOARD:
   - Digital Speedometer (KM/H), Peak Speed Tracker, 6-Speed Sequential
     Gearbox (R, N, 1–6), Live RPM Readout & Color-Graded Tachometer Bar.
   - Lap Progress Bar, Distance Traveled (km), Gap to Leader, Live 5-Car
     Standings Leaderboard, Sector 1/2/3 Split Times, Current & Best Lap.
   - Longitudinal & Lateral G-Force Telemetry, Tire Temperature (°C),
     Drift Score Counter, FPS Monitor, and Enhanced Circuit Radar Minimap.

HOW TO RUN
------------------------------------------------------------------------
Open index.html in any modern browser. Zero build step or installation
required. Solo Grand Prix works immediately out of the box.

CONTROLS (Desktop)
------------------------------------------------------------------------
- W / Up Arrow      : Accelerate
- S / Down Arrow    : Brake / Reverse
- A / D or Left/Right: Steer
- Space             : Handbrake / Drift (builds Drift Score)
- Shift             : N2O Hyper-Boost
- C                 : Cycle Camera View (Chase / Far / Hood Cockpit)
- H                 : Toggle Headlight Road Beams
- Esc               : Pause / Resume Race
- R                 : Quick Restart Race (Solo Mode)

CONTROLS (Mobile / Touch)
------------------------------------------------------------------------
On-screen touch controls appear automatically on mobile/tablet screens.

ONLINE MULTIPLAYER SETUP (Optional — Firebase Realtime Database)
------------------------------------------------------------------------
1. Create a free project at https://console.firebase.google.com
2. Go to Build -> Realtime Database -> Create Database (start in Test Mode).
3. Copy your web app's firebaseConfig object from Project Settings and
   paste it into the FIREBASE_CONFIG block near the top of index.html.
