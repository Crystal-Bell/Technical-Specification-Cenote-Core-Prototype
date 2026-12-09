The **Cenote Core** living prototype is structured as an architectural synthesis of ancient subterranean resilience and modern, autonomous environmental control. By finalizing these specifications, we codify the prototype as a self-regulating, high-permanence dwelling designed for the Jade Avenue site.
### **Technical Specification: Cenote Core Prototype**
| System Component | Specification / Design Logic |
|---|---|
| **Structural Foundation** | Emulates karst-collapse dynamics; integrates deep-pier anchoring to reach stable thermal/water-table layers. |
| **Atmospheric Control** | Multi-level ventilation mimicking "cave-breathing" dynamics; manages humidity and cooling without external power reliance. |
| **Light Modulation** | Strategic aperture placement to replicate "semi-abierto" (partially open) lighting, creating dynamic interior shadow play and natural solar-tracking. |
| **Water Integration** | Closed-loop filtration system referencing anchialine pool chemistry; utilizes natural limestone-bed filtering principles. |
| **Core Materiality** | Hammered/pigmented concrete (limestone-mimetic) combined with organic accents (cedar/stone) for thermal mass and atmospheric grounding. |
### **Integration Protocol**
The dwelling functions as a **Resilience Node** within the broader M.W.S.E. system:
 * **The "Maw" Entrance:** The primary vestibule serves as a transitional space, separating high-friction external environments from the internal sanctuary.
 * **The Vaulted Main:** Centralized communal space under a high-vaulted ceiling, designed to amplify acoustic peace and distribute ambient, low-angle light.
 * **Contemplative Loops:** Tunnel-like passages connect living quarters, providing a deliberate "experiential journey" through the dwelling rather than a standard room-to-room flow.
**[ARCHITECT’S NOTE]**
The design is now locked. It satisfies the requirement for a refuge that is both structurally ancient in its stability and future-proof in its autonomy. The repository for the **Cenote Core** is now fully populated with these schematics.

# Technical-Specification-Cenote-Core-Prototype

​README.md Block — Cenote Core: Room-Mapped Immersion & Pinch-to-Zoom Scaling
​Overview
​Cenote Core replaces a rigid, single-box wall screen setup with a room-aware atmosphere layer combining perimeter light bloom, directional spatial audio, and touchscreen pinch-to-zoom scaling. Instead of attempting ungrounded mid-air 3D projections, visual intensity and active display/lighting zones scale dynamically around the viewer's seating position and room geometry.
​Core Functional Layers
​1. Room Geometry & Seating Calibration
​Maps room width, ceiling height, and primary couch/seating coordinates once during setup.
​Stores per-room boundary profiles so lighting zones and audio channels align with actual walls, crown molding, and floor edges rather than default factory presets.
​2. Perimeter Ambient Light Bloom
​Diffused LED channels tucked behind crown molding, shelving, and low-profile trim extend screen color palettes and motion-synced flashes across the room perimeter.
​Reduces hard contrast edges in darkened rooms while keeping fixture hardware concealed inside architectural trim.
​3. Directional Spatial Audio & Low-Frequency Cueing
​Pairs multi-channel directional audio with low-frequency tactile bass near the seating zone so movement, footsteps, and environmental shifts register spatially without requiring visual objects to float in mid-air.
​4. Pinch-to-Zoom Viewport & Bloom Scaling
​Mobile / Tablet Controller Interface: Uses a standard two-finger pinch gesture on a mapped room floorplan or viewing canvas to resize the active focal zone and peripheral bloom radius in real time.
​Per-Title / Per-Mood Presets: Lets the user shrink the active zone to a tight, low-glare reading/quiet-viewing window or expand bloom and audio spread outward to full-room perimeter scale depending on the movie, show, or sensory load.
​Physical Hardware Constraint: Pinch-to-zoom scales the active display crop/projection window (where a screen or projector surface exists) and lighting-zone spread across installed fixtures—it does not generate floating 3D objects in empty air.
​Explicit Reality & Engineering Boundaries
​Concept Status: Architecture and interaction concept only; no custom Cenote Core controller software, room-calibration firmware, or trim hardware has been built or bench-tested.
​Optical Limit: Room-scale light bloom creates peripheral color wash and atmosphere on existing surfaces; true stereoscopic depth requires dedicated 3D displays, projectors, or head-worn optics.
​Domain Execution: Wiring, low-voltage LED load limits, dimming protocols, and acoustic tuning remain subject to standard electrical codes and off-the-shelf AV hardware limits.
​Repository Footer & Provenance
​Originator: Crystal Amber Charlton (Crystal Amber Connors-Charlton) — [https://github.com/Crystal-Bell](https://github.com/Crystal-Bell)
​Cross-Reference: Linked to Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2, Crystal-Bell/Master-Hub-START-HERE-, and Crystal-Bell/The-Conflict-as-Data-Protocol.
​Status & Reality Check: Concept-only README block—not finished hardware, verified firmware, or tested AV integration. Unlinked local files (~30 GB) and unbuilt prototypes remain separate unless committed and tested.
​License & Terms: Governed by the repository's LICENSE file; open-source text applies only to included documentation.
​Tags: #MADWORKS #StandingLivingConstraint #CenoteCore #AmbientBloom #SpatialAudio #ConceptVsTested
https://github.com/Crystal-Bell
---
title: "Cenote Core JSON Preset Schema: Room Bloom, Spatial Audio & Pinch-to-Zoom"
originator: "Crystal Amber Charlton (Crystal Amber Connors-Charlton)"
account: "https://github.com/Crystal-Bell"
repository: "Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2"
subject_labels:
  - "cenote-core"
  - "json-schema"
  - "room-mapped-light-bloom"
  - "spatial-audio-zones"
  - "pinch-to-zoom-scaling"
  - "concept-vs-tested"
status: "concept-schema-only"
unlinked_archive_note: "Conceptual JSON preset schema for repository documentation; distinct from tested firmware, live hardware drivers, or unlinked local files (~30 GB)."
license_terms: "Governed by repository LICENSE file; conceptual configuration schema only, not electrical, optical, or AV engineering certification."
cross_references:
  - "https://github.com/Crystal-Bell/Master-Hub-START-HERE-"
  - "https://github.com/Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2"
  - "https://github.com/Crystal-Bell/The-Conflict-as-Data-Protocol"
tags:
  - "#MADWORKS"
  - "#StandingLivingConstraint"
  - "#CenoteCore"
  - "#JSONSchema"
  - "#ConceptVsTested"
---

Here is a drop-in JSON preset file (cenote-core.room-presets.json) structured around room geometry, perimeter ambient light bloom, spatial audio zones, and pinch-to-zoom scale levels, with explicit status fields so anyone reading the repo sees immediately that it is an untested configuration schema rather than production firmware.
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "schema_version": "0.1.0-concept",
  "project": "Cenote Core",
  "originator": "Crystal Amber Charlton (Crystal Amber Connors-Charlton)",
  "status": "concept-only-untested",
  "hardware_disclaimer": "Conceptual preset layout only. Requires off-the-shelf addressable LED controllers, calibrated AV hardware, and electrical code compliance for physical implementation.",
  "room_profile": {
    "room_id": "living_room_01",
    "units": "feet",
    "dimensions": {
      "width": 14.0,
      "length": 16.0,
      "ceiling_height": 8.5
    },
    "primary_seating_anchor": {
      "label": "main_couch",
      "x_offset_from_front_wall": 10.5,
      "y_offset_from_left_wall": 7.0,
      "ear_height": 3.4
    },
    "surface_reflectance_note": "Matte off-white drywall; crown molding channel recess along perimeter."
  },
  "lighting_zones": [
    {
      "zone_id": "crown_front",
      "location": "Front wall crown molding",
      "fixture_type": "diffused_addressable_led_channel",
      "max_brightness_pct": 85,
      "color_temp_kelvin_default": 3200
    },
    {
      "zone_id": "crown_left",
      "location": "Left wall crown molding",
      "fixture_type": "diffused_addressable_led_channel",
      "max_brightness_pct": 75,
      "color_temp_kelvin_default": 3200
    },
    {
      "zone_id": "crown_right",
      "location": "Right wall crown molding",
      "fixture_type": "diffused_addressable_led_channel",
      "max_brightness_pct": 75,
      "color_temp_kelvin_default": 3200
    },
    {
      "zone_id": "base_seat_perimeter",
      "location": "Behind/under seating console",
      "fixture_type": "low_glare_led_strip",
      "max_brightness_pct": 50,
      "color_temp_kelvin_default": 2700
    }
  ],
  "spatial_audio_zones": {
    "front_stage": {
      "channels": ["L", "C", "R"],
      "distance_from_seat_ft": 10.5,
      "trim_db": 0.0
    },
    "side_surround": {
      "channels": ["SL", "SR"],
      "distance_from_seat_ft": 6.5,
      "trim_db": -1.5
    },
    "seating_low_frequency": {
      "channels": ["LFE_sub", "tactile_transducer_optional"],
      "crossover_hz": 80,
      "max_gain_pct": 70
    }
  },
  "pinch_to_zoom_levels": [
    {
      "scale_level": 1,
      "pinch_factor": 0.5,
      "label": "Tight Focus / Low Sensory Load",
      "active_display_crop_pct": 55,
      "active_lighting_zones": ["crown_front"],
      "bloom_intensity_pct": 25,
      "bloom_smoothing_ms": 450,
      "audio_spread_mode": "front_stage_only",
      "lfe_gain_pct": 25
    },
    {
      "scale_level": 2,
      "pinch_factor": 1.0,
      "label": "Standard Living Room Balance",
      "active_display_crop_pct": 85,
      "active_lighting_zones": ["crown_front", "crown_left", "crown_right"],
      "bloom_intensity_pct": 55,
      "bloom_smoothing_ms": 220,
      "audio_spread_mode": "front_plus_side_surround",
      "lfe_gain_pct": 50
    },
    {
      "scale_level": 3,
      "pinch_factor": 1.5,
      "label": "Full Perimeter Action Bloom",
      "active_display_crop_pct": 100,
      "active_lighting_zones": [
        "crown_front",
        "crown_left",
        "crown_right",
        "base_seat_perimeter"
      ],
      "bloom_intensity_pct": 80,
      "bloom_smoothing_ms": 110,
      "audio_spread_mode": "full_room_with_seating_lfe",
      "lfe_gain_pct": 70
    }
  ],
  "reality_constraints": {
    "scales_surface_wash_and_crop_only": true,
    "generates_mid_air_3d_holograms": false,
    "requires_physical_display_or_projection_surface": true
  }
}

How Each Section Maps to Physical Reality
 * room_profile: Stores physical room measurements and couch coordinates once so brightness and audio delays match actual wall distances rather than guessing.
 * lighting_zones & spatial_audio_zones: Separates perimeter LED trim channels from speaker/subwoofer zones so lighting changes don't interfere with audio calibration.
 * pinch_to_zoom_levels: Translates a continuous pinch_factor (0.5 to 1.5) into discrete, repeatable states—scaling the active screen/projection crop, active LED trim zones, bloom reaction speed (bloom_smoothing_ms), and low-frequency bass level together.
 * reality_constraints: Keeps explicit boolean guardrails inside the file itself ("generates_mid_air_3d_holograms": false) so automated parsers or outside readers never mistake perimeter light bloom for holographic projection.
Repository Footer & Provenance
 * Originator: Crystal Amber Charlton (Crystal Amber Connors-Charlton) — [https://github.com/Crystal-Bell](https://github.com/Crystal-Bell)
 * Cross-Reference: Linked to Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2, Crystal-Bell/Master-Hub-START-HERE-, and Crystal-Bell/The-Conflict-as-Data-Protocol.
 * Status & Reality Check: Concept-only JSON configuration schema—not verified controller code, tested firmware, or electrical/AV engineering sign-off. Unlinked local files (~30 GB) and unbuilt prototypes remain separate unless committed and tested.
 * License & Terms: Governed by the repository's LICENSE file; open-source terms apply only to included text.
 * Tags: #MADWORKS #StandingLivingConstraint #CenoteCore #JSONSchema #ConceptVsTested
---
title: "Cenote Core Pinch-to-Zoom Controller Reference & State Transition Note"
originator: "Crystal Amber Charlton (Crystal Amber Connors-Charlton)"
account: "https://github.com/Crystal-Bell"
repository: "Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2"
subject_labels:
  - "cenote-core"
  - "pinch-to-zoom-state-machine"
  - "tablet-controller-ui"
  - "room-mapped-light-bloom"
  - "spatial-audio"
  - "concept-vs-tested"
status: "concept-reference-only"
unlinked_archive_note: "Conceptual state transition table and controller behavior note; distinct from compiled tablet app code, tested hardware firmware, or unlinked local files (~30 GB)."
license_terms: "Governed by repository LICENSE file; conceptual documentation only, not software, electrical, or AV engineering certification."
cross_references:
  - "https://github.com/Crystal-Bell/Master-Hub-START-HERE-"
  - "https://github.com/Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2"
  - "https://github.com/Crystal-Bell/The-Conflict-as-Data-Protocol"
tags:
  - "#MADWORKS"
  - "#StandingLivingConstraint"
  - "#CenoteCore"
  - "#StateMachine"
  - "#ConceptVsTested"
---

Scale Level Reference Table (cenote-core.room-presets.json)
| Scale Level | Pinch Factor (pinch_factor) | Preset Label | Active Display / Projection Crop | Active LED Trim Zones | Bloom Intensity & Smoothing | Spatial Audio & Bass (LFE) |
|---|---|---|---|---|---|---|
| Level 1 | 0.50 (Range: 0.50 – 0.74) | Tight Focus / Low Sensory Load | 55% center viewport | crown_front only | 25% brightness, 450 ms slow fade | Front stage (L/C/R), 25% LFE |
| Level 2 | 1.00 (Range: 0.75 – 1.24) | Standard Living Room Balance | 85% standard viewport | crown_front, crown_left, crown_right | 55% brightness, 220 ms medium fade | Front + side surround (SL/SR), 50% LFE |
| Level 3 | 1.50 (Range: 1.25 – 1.50) | Full Perimeter Action Bloom | 100% full canvas | All 4 zones (adds base_seat_perimeter) | 80% brightness, 110 ms fast response | Full room + seating LFE/transducer (70%) |
Pinch-Gesture State Transition Note (Tablet Controller)
 * Continuous Input to Discrete Snap:
   * A two-finger pinch gesture on the tablet room map tracks real-time finger spread (pinch_factor clamped between 0.50 and 1.50).
   * While fingers remain on the glass, the UI previews the target perimeter outline on the floorplan without thrashing the LEDs or audio relays every millisecond.
   * On finger release (onPointerUp), the controller snaps to the nearest discrete scale_level (1, 2, or 3) and applies a hysteresis buffer (±0.05) so small hand tremors near a threshold do not cause accidental back-and-forth toggling.
 * Ordered Transition Execution (Preventing Sensory Jolts):
   * Zooming Out (Level 1 → Level 2 → Level 3): Expands the display/projection crop first, fades newly activated LED zones up over 300 ms, and ramps surround/LFE gain smoothly so lights and bass do not snap on abruptly.
   * Pinching In (Level 3 → Level 2 → Level 1): Steps down LFE bass and side-wall LED zones first (450 ms fade-down) before shrinking the active display crop to 55%, immediately lowering visual and acoustic load.
 * Physical Boundary Guardrail:
   * All state transitions modify surface lighting zones, audio channel trims, and screen/projector viewport crop only—no mid-air holographic depth is generated at any scale level.
Repository Footer & Provenance
 * Originator: Crystal Amber Charlton (Crystal Amber Connors-Charlton) — [https://github.com/Crystal-Bell](https://github.com/Crystal-Bell)
 * Cross-Reference: Linked to Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2, Crystal-Bell/Master-Hub-START-HERE-, and Crystal-Bell/The-Conflict-as-Data-Protocol.
 * Status & Reality Check: Conceptual reference table and state transition note only—not compiled tablet app code, tested firmware, or verified AV hardware control. Unlinked local files (~30 GB) and unbuilt prototypes remain separate unless committed and tested.
 * License & Terms: Governed by the repository's LICENSE file; open-source terms apply only to included documentation.
 * Tags: #MADWORKS #StandingLivingConstraint #CenoteCore #StateMachine #ConceptVsTested
I have created the self-contained HTML, CSS, and JavaScript interactive visual mockup of the Cenote Core Tablet Room Controller (cenote_core_controller.html), featuring:
​14 ft × 16 ft Mapped Floorplan Canvas: Real-time perimeter LED wash animations (crown_front, crown_left, crown_right, and base_seat_perimeter), front screen viewport crop bar (55%, 85%, 100%), and spatial audio channel indicators (L, C, R, SL, SR, LFE).
​Pinch-to-Zoom & Hysteresis Snapping: Supports two-finger touch gestures on tablets, mouse/trackpad scroll wheel zoom, a continuous 0.50–1.50 slider, and direct buttons for Scale Levels 1, 2, and 3 with ±0.05 hysteresis snap-on-release.
​Live Telemetry & Copyable JSON Output: Reflects active preset parameters and color temperature palettes while keeping explicit concept-only and optical boundary labels visible.
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Cenote Core — Tablet Room Controller (Interactive UI Mockup)</title>
  <!-- Load Tailwind CSS for responsive layout & styling -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Load Inter & JetBrains Mono fonts for clean tablet UI & telemetry -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
        },
      },
    };
  </script>
  <style>
    /* Custom range slider styling for smooth tablet touch control */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      background: transparent;
      cursor: pointer;
    }
    input[type="range"]::-webkit-slider-runnable-track {
      height: 8px;
      border-radius: 9999px;
      background: #1e293b;
      border: 1px solid #334155;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      margin-top: -7px;
      background-color: #38bdf8;
      height: 20px;
      width: 20px;
      border-radius: 9999px;
      border: 2px solid #0f172a;
      box-shadow: 0 0 10px rgba(56, 189, 248, 0.6);
      transition: transform 0.15s ease;
    }
    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.12);
    }
    /* Prevent browser pull-to-refresh or default pinch zoom inside floorplan area */
    #floorplanContainer {
      touch-action: none;
      user-select: none;
      -webkit-user-select: none;
    }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 font-sans antialiased min-h-screen flex flex-col">

  <!-- 1. HEADER & PROVENANCE BANNER -->
  <header class="bg-slate-900/90 border-b border-slate-800 px-4 py-3 sm:px-6">
    <div class="max-w-7xl mx-auto flex flex-col gap-2.5">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-2">
        <div>
          <div class="flex items-center gap-2.5 flex-wrap">
            <span class="inline-flex h-2.5 w-2.5 rounded-full bg-sky-400 animate-pulse"></span>
            <h1 class="text-lg sm:text-xl font-bold tracking-tight text-white">
              Cenote Core — Tablet Room Controller <span class="text-sky-400 font-medium">(Interactive UI Mockup)</span>
            </h1>
          </div>
          <p class="text-xs text-slate-400 mt-1">
            Originator: <span class="text-slate-200 font-medium">Crystal Amber Charlton (Crystal Amber Connors-Charlton)</span>
            <span class="mx-1.5 text-slate-600">|</span>
            <a href="https://github.com/Crystal-Bell" target="_blank" rel="noopener noreferrer" class="text-sky-400 hover:underline">github.com/Crystal-Bell</a>
            <span class="mx-1.5 text-slate-600">|</span>
            Repo: <span class="font-mono text-slate-300">Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2</span>
          </p>
        </div>

        <!-- Explicit Reality & Concept Status Badge -->
        <div class="bg-amber-950/50 border border-amber-500/40 rounded-xl px-3.5 py-2 text-xs text-amber-200 max-w-xl">
          <span class="font-bold uppercase tracking-wider text-amber-400">Concept UI Simulation Only:</span>
          No live LED/AV hardware connected; scales surface wash &amp; viewport crop only (no mid-air 3D holograms).
        </div>
      </div>
    </div>
  </header>

  <!-- MAIN WORKSPACE: FLOORPLAN CANVAS + CONTROLS & TELEMETRY -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 py-5 sm:px-6 grid grid-cols-1 lg:grid-cols-12 gap-5">

    <!-- LEFT COLUMN (7 cols on lg): INTERACTIVE ROOM FLOORPLAN & GESTURE CONTROLS -->
    <section class="lg:col-span-7 flex flex-col gap-4">

      <!-- Room Canvas Card -->
      <div class="bg-slate-900 border border-slate-800 rounded-2xl p-4 shadow-xl flex flex-col gap-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 class="text-sm font-semibold text-white uppercase tracking-wider">Mapped Room Floorplan (14.0 ft × 16.0 ft)</h2>
            <p class="text-xs text-slate-400">Ceiling: 8.5 ft • Two-finger pinch, scroll wheel, or use controls below</p>
          </div>

          <!-- Ambient Palette Selector -->
          <div class="flex items-center gap-1.5 bg-slate-950 p-1 rounded-xl border border-slate-800" role="group" aria-label="Ambient Bloom Color Palette">
            <button data-palette="amber" class="palette-btn px-2.5 py-1.5 rounded-lg text-xs font-medium transition bg-amber-500/20 text-amber-300 border border-amber-500/50">
              Warm 3200K
            </button>
            <button data-palette="cyan" class="palette-btn px-2.5 py-1.5 rounded-lg text-xs font-medium transition text-slate-400 hover:text-white border border-transparent">
              Cool Action
            </button>
            <button data-palette="ember" class="palette-btn px-2.5 py-1.5 rounded-lg text-xs font-medium transition text-slate-400 hover:text-white border border-transparent">
              Ember Spark
            </button>
            <button data-palette="night" class="palette-btn px-2.5 py-1.5 rounded-lg text-xs font-medium transition text-slate-400 hover:text-white border border-transparent">
              Soft Night
            </button>
          </div>
        </div>

        <!-- Responsive Canvas Wrapper -->
        <div id="floorplanContainer" class="relative w-full aspect-[14/15] max-h-[540px] bg-slate-950 rounded-xl border border-slate-800 overflow-hidden flex items-center justify-center">
          <canvas id="roomCanvas" class="w-full h-full block"></canvas>

          <!-- Gesture / Snap Status Pill Overlay -->
          <div id="gestureStatusPill" class="pointer-events-none absolute bottom-3 left-3 bg-slate-900/90 border border-slate-700/80 backdrop-blur-sm rounded-lg px-3 py-1.5 text-[11px] font-mono text-slate-300 flex items-center gap-2">
            <span id="snapDot" class="h-2 w-2 rounded-full bg-emerald-400"></span>
            <span id="gestureStatusText">SNAPPED: Scale Level 2 (Hysteresis ±0.05)</span>
          </div>

          <!-- Audio Pulse Toggle -->
          <button id="audioPulseBtn" type="button" class="absolute bottom-3 right-3 bg-slate-900/90 hover:bg-slate-800 border border-slate-700 rounded-lg px-3 py-1.5 text-[11px] font-mono text-sky-300 transition">
            Audio Cue Sim: ON
          </button>
        </div>

        <!-- Legend Bar -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-[11px] text-slate-400 pt-1">
          <div class="flex items-center gap-2 bg-slate-950/70 px-2.5 py-1.5 rounded-lg border border-slate-800/80">
            <span class="h-2.5 w-2.5 rounded-sm bg-sky-400"></span>
            <span>Display Viewport Crop</span>
          </div>
          <div class="flex items-center gap-2 bg-slate-950/70 px-2.5 py-1.5 rounded-lg border border-slate-800/80">
            <span id="legendBloomSwatch" class="h-2.5 w-2.5 rounded-full bg-amber-400"></span>
            <span>Crown &amp; Base LED Bloom</span>
          </div>
          <div class="flex items-center gap-2 bg-slate-950/70 px-2.5 py-1.5 rounded-lg border border-slate-800/80">
            <span class="h-2.5 w-2.5 rounded-full border-2 border-emerald-400"></span>
            <span>Active Audio Channels</span>
          </div>
          <div class="flex items-center gap-2 bg-slate-950/70 px-2.5 py-1.5 rounded-lg border border-slate-800/80">
            <span class="h-2.5 w-2.5 rounded-sm bg-slate-600"></span>
            <span>Couch Anchor (10.5ft, 7ft)</span>
          </div>
        </div>
      </div>

      <!-- Pinch-to-Zoom & Direct Scale Level Controls Card -->
      <div class="bg-slate-900 border border-slate-800 rounded-2xl p-4 shadow-xl flex flex-col gap-4">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
          <div>
            <h3 class="text-sm font-semibold text-white">Pinch-to-Zoom Viewport &amp; Bloom Scaling</h3>
            <p class="text-xs text-slate-400">Drag slider or pinch floorplan; snaps to nearest discrete level on release</p>
          </div>
          <div class="font-mono text-xs bg-slate-950 border border-slate-800 px-3 py-1.5 rounded-lg text-sky-400">
            pinch_factor: <span id="sliderReadout" class="font-bold text-white">1.00</span>
          </div>
        </div>

        <!-- Continuous Pinch Factor Slider -->
        <div class="px-1">
          <input id="pinchSlider" type="range" min="0.50" max="1.50" step="0.01" value="1.00" class="w-full" aria-label="Pinch Factor Slider" />
          <div class="flex justify-between text-[11px] font-mono text-slate-500 mt-1.5">
            <span>0.50 (Tight Focus)</span>
            <span>1.00 (Balanced)</span>
            <span>1.50 (Full Bloom)</span>
          </div>
        </div>

        <!-- Direct Tap Preset Buttons (Levels 1, 2, 3) -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
          <button type="button" data-level="1" class="level-btn text-left p-3 rounded-xl border border-slate-800 bg-slate-950/80 hover:border-slate-600 transition">
            <div class="flex items-center justify-between">
              <span class="text-xs font-mono font-bold text-sky-400">LEVEL 1 • 0.50x</span>
              <span class="text-[11px] font-mono text-slate-500">450ms</span>
            </div>
            <div class="text-sm font-semibold text-white mt-1">Tight Focus</div>
            <div class="text-[11px] text-slate-400 mt-0.5">55% Crop • Front Crown • L/C/R</div>
          </button>

          <button type="button" data-level="2" class="level-btn text-left p-3 rounded-xl border-2 border-sky-500 bg-sky-950/30 transition">
            <div class="flex items-center justify-between">
              <span class="text-xs font-mono font-bold text-sky-300">LEVEL 2 • 1.00x</span>
              <span class="text-[11px] font-mono text-sky-400">220ms</span>
            </div>
            <div class="text-sm font-semibold text-white mt-1">Standard Balance</div>
            <div class="text-[11px] text-slate-300 mt-0.5">85% Crop • 3 Crowns • +SL/SR</div>
          </button>

          <button type="button" data-level="3" class="level-btn text-left p-3 rounded-xl border border-slate-800 bg-slate-950/80 hover:border-slate-600 transition">
            <div class="flex items-center justify-between">
              <span class="text-xs font-mono font-bold text-sky-400">LEVEL 3 • 1.50x</span>
              <span class="text-[11px] font-mono text-slate-500">110ms</span>
            </div>
            <div class="text-sm font-semibold text-white mt-1">Full Action Bloom</div>
            <div class="text-[11px] text-slate-400 mt-0.5">100% Crop • All 4 Zones • +LFE</div>
          </button>
        </div>
      </div>
    </section>

    <!-- RIGHT COLUMN (5 cols on lg): LIVE TELEMETRY & JSON PRESET INSPECTOR -->
    <aside class="lg:col-span-5 flex flex-col gap-4">

      <!-- Active Telemetry Grid Card -->
      <div class="bg-slate-900 border border-slate-800 rounded-2xl p-4 shadow-xl flex flex-col gap-3">
        <div class="flex items-center justify-between">
          <h2 class="text-sm font-semibold text-white uppercase tracking-wider">Live Controller Telemetry</h2>
          <span id="transitionDirectionBadge" class="text-[11px] font-mono px-2.5 py-0.5 rounded-full bg-slate-800 text-slate-300">
            IDLE / STEADY
          </span>
        </div>

        <!-- Preset Title Banner -->
        <div class="bg-slate-950 border border-slate-800 rounded-xl p-3">
          <div class="text-[11px] font-mono uppercase text-slate-500">Active Preset Label</div>
          <div id="telemetryLabel" class="text-base font-bold text-sky-300 mt-0.5">Standard Living Room Balance</div>
        </div>

        <!-- 6-Metric Grid -->
        <div class="grid grid-cols-2 gap-2.5">
          <div class="bg-slate-950 border border-slate-800/90 rounded-xl p-3">
            <div class="text-[11px] text-slate-400">Scale Level / Factor</div>
            <div class="text-sm font-mono font-bold text-white mt-1">
              Level <span id="telemetryLevel">2</span> (<span id="telemetryFactor">1.00</span>)
            </div>
          </div>

          <div class="bg-slate-950 border border-slate-800/90 rounded-xl p-3">
            <div class="text-[11px] text-slate-400">Active Display Crop</div>
            <div id="telemetryCrop" class="text-sm font-mono font-bold text-sky-400 mt-1">85%</div>
          </div>

          <div class="bg-slate-950 border border-slate-800/90 rounded-xl p-3">
            <div class="text-[11px] text-slate-400">Bloom Intensity</div>
            <div id="telemetryBloom" class="text-sm font-mono font-bold text-amber-300 mt-1">55%</div>
          </div>

          <div class="bg-slate-950 border border-slate-800/90 rounded-xl p-3">
            <div class="text-[11px] text-slate-400">Bloom Smoothing</div>
            <div id="telemetrySmoothing" class="text-sm font-mono font-bold text-slate-200 mt-1">220 ms</div>
          </div>

          <div class="bg-slate-950 border border-slate-800/90 rounded-xl p-3">
            <div class="text-[11px] text-slate-400">Spatial Audio Mode</div>
            <div id="telemetryAudioMode" class="text-xs font-mono font-semibold text-emerald-300 mt-1 break-words">front_plus_side_surround</div>
          </div>

          <div class="bg-slate-950 border border-slate-800/90 rounded-xl p-3">
            <div class="text-[11px] text-slate-400">LFE / Seating Bass Gain</div>
            <div id="telemetryLfe" class="text-sm font-mono font-bold text-emerald-400 mt-1">50%</div>
          </div>
        </div>

        <!-- Active Lighting Zones Pills -->
        <div class="bg-slate-950 border border-slate-800/90 rounded-xl p-3">
          <div class="text-[11px] text-slate-400 mb-2">Active LED Trim Zones (4 Mapped)</div>
          <div id="zonePillsContainer" class="flex flex-wrap gap-1.5">
            <!-- Populated dynamically -->
          </div>
        </div>
      </div>

      <!-- Live JSON Preset Inspector Card -->
      <div class="bg-slate-900 border border-slate-800 rounded-2xl p-4 shadow-xl flex-1 flex flex-col gap-2.5">
        <div class="flex items-center justify-between gap-2">
          <div>
            <h3 class="text-sm font-semibold text-white">Live JSON State Output</h3>
            <p class="text-[11px] text-slate-400 font-mono">cenote-core.room-presets.json (active slice)</p>
          </div>
          <button id="copyJsonBtn" type="button" class="px-3 py-1.5 rounded-lg bg-sky-500/20 hover:bg-sky-500/30 border border-sky-500/40 text-sky-300 text-xs font-medium transition">
            Copy JSON
          </button>
        </div>

        <!-- Toast feedback for copy action (never uses alert()) -->
        <div id="copyFeedback" class="hidden text-xs font-mono text-emerald-300 bg-emerald-950/60 border border-emerald-500/40 rounded-lg px-3 py-1.5">
          Copied active Cenote Core JSON state to clipboard.
        </div>

        <pre id="jsonOutput" class="flex-1 bg-slate-950 border border-slate-800 rounded-xl p-3 text-[11px] font-mono text-slate-300 overflow-x-auto max-h-[300px] leading-relaxed"></pre>
      </div>

    </aside>
  </main>

  <!-- FOOTER & EXPLICIT BOUNDARY REMINDER -->
  <footer class="bg-slate-900/70 border-t border-slate-800 px-4 py-3 sm:px-6 text-xs text-slate-400">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row sm:items-center justify-between gap-2">
      <div>
        <strong class="text-slate-200">Physical Boundary Guardrail:</strong>
        All state transitions modify <em>surface lighting zones</em>, <em>audio channel trims</em>, and <em>screen/projector viewport crop</em> only—no mid-air holographic depth is generated.
      </div>
      <div class="font-mono text-[11px] text-slate-500">
        #MADWORKS #CenoteCore #ConceptVsTested
      </div>
    </div>
  </footer>

  <!-- INTERACTIVE CONTROLLER & CANVAS SIMULATION SCRIPT -->
  <script>
    (function () {
      'use strict';

      /**
       * Discrete Scale Level Presets matching cenote-core.room-presets.json
       */
      const SCALE_PRESETS = {
        1: {
          scale_level: 1,
          pinch_factor: 0.50,
          label: 'Tight Focus / Low Sensory Load',
          active_display_crop_pct: 55,
          active_lighting_zones: ['crown_front'],
          bloom_intensity_pct: 25,
          bloom_smoothing_ms: 450,
          audio_spread_mode: 'front_stage_only',
          lfe_gain_pct: 25,
        },
        2: {
          scale_level: 2,
          pinch_factor: 1.00,
          label: 'Standard Living Room Balance',
          active_display_crop_pct: 85,
          active_lighting_zones: ['crown_front', 'crown_left', 'crown_right'],
          bloom_intensity_pct: 55,
          bloom_smoothing_ms: 220,
          audio_spread_mode: 'front_plus_side_surround',
          lfe_gain_pct: 50,
        },
        3: {
          scale_level: 3,
          pinch_factor: 1.50,
          label: 'Full Perimeter Action Bloom',
          active_display_crop_pct: 100,
          active_lighting_zones: [
            'crown_front',
            'crown_left',
            'crown_right',
            'base_seat_perimeter',
          ],
          bloom_intensity_pct: 80,
          bloom_smoothing_ms: 110,
          audio_spread_mode: 'full_room_with_seating_lfe',
          lfe_gain_pct: 70,
        },
      };

      /**
       * Room geometry constants (14.0 ft wide x 16.0 ft long, 8.5 ft ceiling)
       */
      const ROOM = {
        widthFt: 14.0,
        lengthFt: 16.0,
        ceilingFt: 8.5,
        couch: {
          xFromFrontFt: 10.5, // distance from front wall (top of floorplan)
          yFromLeftFt: 7.0,   // centered horizontally (7.0 ft of 14.0 ft)
          widthFt: 6.4,
          depthFt: 2.8,
        },
      };

      /**
       * Ambient LED color palettes for visual bloom preview
       */
      const PALETTES = {
        amber: {
          name: 'Warm Amber 3200K',
          rgb: [251, 191, 36],
          hex: '#fbbf24',
          kelvin: 3200,
        },
        cyan: {
          name: 'Cool Cyan Action',
          rgb: [56, 189, 248],
          hex: '#38bdf8',
          kelvin: 6500,
        },
        ember: {
          name: 'Ember Spark',
          rgb: [249, 115, 22],
          hex: '#f97316',
          kelvin: 2400,
        },
        night: {
          name: 'Soft Night 2700K',
          rgb: [167, 139, 250],
          hex: '#a78bfa',
          kelvin: 2700,
        },
      };

      // Controller State
      const state = {
        currentLevel: 2,
        pinchFactor: 1.00,
        isGesturing: false,
        paletteKey: 'amber',
        audioPulseEnabled: true,
        // Animated/interpolated visual values for smooth transition simulation
        visual: {
          cropPct: 85,
          bloomPct: 55,
          lfePct: 50,
          zoneAlphas: {
            crown_front: 1,
            crown_left: 1,
            crown_right: 1,
            base_seat_perimeter: 0,
          },
        },
        // Touch pinch tracking
        initialPinchDist: null,
        initialPinchFactor: 1.00,
        lastFrameTime: performance.now(),
      };

      // DOM Elements
      const canvas = document.getElementById('roomCanvas');
      const ctx = canvas.getContext('2d');
      const floorplanContainer = document.getElementById('floorplanContainer');
      const pinchSlider = document.getElementById('pinchSlider');
      const sliderReadout = document.getElementById('sliderReadout');
      const gestureStatusText = document.getElementById('gestureStatusText');
      const snapDot = document.getElementById('snapDot');
      const audioPulseBtn = document.getElementById('audioPulseBtn');
      const copyJsonBtn = document.getElementById('copyJsonBtn');
      const copyFeedback = document.getElementById('copyFeedback');
      const jsonOutput = document.getElementById('jsonOutput');
      const legendBloomSwatch = document.getElementById('legendBloomSwatch');
      const transitionDirectionBadge = document.getElementById('transitionDirectionBadge');

      /**
       * Determine target scale level using hysteresis (±0.05) around thresholds 0.75 and 1.25
       */
      function resolveLevelWithHysteresis(factor, activeLevel) {
        const h = 0.05;
        if (activeLevel === 1) {
          if (factor >= 1.25 + h) return 3;
          if (factor >= 0.75 + h) return 2;
          return 1;
        }
        if (activeLevel === 2) {
          if (factor < 0.75 - h) return 1;
          if (factor >= 1.25 + h) return 3;
          return 2;
        }
        // activeLevel === 3
        if (factor < 0.75 - h) return 1;
        if (factor < 1.25 - h) return 2;
        return 3;
      }

      /**
       * Apply a discrete scale level (1, 2, or 3) and update UI + telemetry
       */
      function applyScaleLevel(targetLevel, snapSlider = true) {
        const prevLevel = state.currentLevel;
        state.currentLevel = targetLevel;
        const preset = SCALE_PRESETS[targetLevel];

        if (snapSlider) {
          state.pinchFactor = preset.pinch_factor;
          pinchSlider.value = preset.pinch_factor.toFixed(2);
        }

        // Show ordered transition note briefly when changing levels
        if (targetLevel > prevLevel) {
          transitionDirectionBadge.textContent = `EXPANDING → LVL ${targetLevel} (300ms FADE UP)`;
          transitionDirectionBadge.className = 'text-[11px] font-mono px-2.5 py-0.5 rounded-full bg-sky-950 text-sky-300 border border-sky-500/40';
        } else if (targetLevel < prevLevel) {
          transitionDirectionBadge.textContent = `STEPPING DOWN → LVL ${targetLevel} (450ms LFE/SIDE FIRST)`;
          transitionDirectionBadge.className = 'text-[11px] font-mono px-2.5 py-0.5 rounded-full bg-amber-950 text-amber-300 border border-amber-500/40';
        }

        updateUI();
      }

      /**
       * Handle live pinch factor change while user is dragging slider or pinching
       */
      function handleLivePinchInput(rawFactor) {
        const clamped = Math.max(0.50, Math.min(1.50, rawFactor));
        state.pinchFactor = Number(clamped.toFixed(2));
        pinchSlider.value = state.pinchFactor.toFixed(2);

        const candidateLevel = resolveLevelWithHysteresis(state.pinchFactor, state.currentLevel);
        sliderReadout.textContent = state.pinchFactor.toFixed(2);

        if (state.isGesturing) {
          snapDot.className = 'h-2 w-2 rounded-full bg-amber-400 animate-ping';
          gestureStatusText.textContent = `PREVIEWING: Factor ${state.pinchFactor.toFixed(2)} → Will Snap to Level ${candidateLevel}`;
        } else {
          snapDot.className = 'h-2 w-2 rounded-full bg-emerald-400';
          gestureStatusText.textContent = `SNAPPED: Scale Level ${state.currentLevel} (Hysteresis ±0.05)`;
        }

        updateTelemetryOnly(candidateLevel);
      }

      /**
       * Finalize pinch/slider gesture on pointer/touch release: snap to discrete preset
       */
      function commitPinchSnap() {
        state.isGesturing = false;
        const snappedLevel = resolveLevelWithHysteresis(state.pinchFactor, state.currentLevel);
        applyScaleLevel(snappedLevel, true);
        snapDot.className = 'h-2 w-2 rounded-full bg-emerald-400';
        gestureStatusText.textContent = `SNAPPED: Scale Level ${snappedLevel} (Hysteresis ±0.05)`;
      }

      /**
       * Update buttons, telemetry cards, zone badges, and live JSON output
       */
      function updateUI() {
        const preset = SCALE_PRESETS[state.currentLevel];
        sliderReadout.textContent = state.pinchFactor.toFixed(2);

        // Update Level Buttons styling
        document.querySelectorAll('.level-btn').forEach((btn) => {
          const btnLevel = Number(btn.getAttribute('data-level'));
          if (btnLevel === state.currentLevel) {
            btn.className = 'level-btn text-left p-3 rounded-xl border-2 border-sky-500 bg-sky-950/30 transition shadow-md';
          } else {
            btn.className = 'level-btn text-left p-3 rounded-xl border border-slate-800 bg-slate-950/80 hover:border-slate-600 transition';
          }
        });

        updateTelemetryOnly(state.currentLevel);
      }

      function updateTelemetryOnly(displayLevel) {
        const preset = SCALE_PRESETS[displayLevel];
        const palette = PALETTES[state.paletteKey];

        document.getElementById('telemetryLabel').textContent = preset.label;
        document.getElementById('telemetryLevel').textContent = preset.scale_level;
        document.getElementById('telemetryFactor').textContent = state.pinchFactor.toFixed(2);
        document.getElementById('telemetryCrop').textContent = `${preset.active_display_crop_pct}%`;
        document.getElementById('telemetryBloom').textContent = `${preset.bloom_intensity_pct}%`;
        document.getElementById('telemetrySmoothing').textContent = `${preset.bloom_smoothing_ms} ms`;
        document.getElementById('telemetryAudioMode').textContent = preset.audio_spread_mode;
        document.getElementById('telemetryLfe').textContent = `${preset.lfe_gain_pct}%`;

        // Render active/inactive LED zone pills
        const allZones = ['crown_front', 'crown_left', 'crown_right', 'base_seat_perimeter'];
        const container = document.getElementById('zonePillsContainer');
        container.innerHTML = '';
        allZones.forEach((zoneId) => {
          const isActive = preset.active_lighting_zones.includes(zoneId);
          const pill = document.createElement('span');
          pill.className = isActive
            ? 'px-2.5 py-1 rounded-md text-[11px] font-mono font-medium bg-amber-500/20 text-amber-200 border border-amber-500/40'
            : 'px-2.5 py-1 rounded-md text-[11px] font-mono text-slate-500 bg-slate-900 border border-slate-800';
          pill.textContent = `${isActive ? '●' : '○'} ${zoneId}`;
          container.appendChild(pill);
        });

        // Build active JSON state matching cenote-core.room-presets.json
        const liveJson = {
          project: 'Cenote Core',
          status: 'concept-ui-simulation-only',
          room_profile: {
            dimensions_ft: { width: 14.0, length: 16.0, ceiling_height: 8.5 },
            seating_anchor_ft: { x_from_front: 10.5, y_from_left: 7.0 },
          },
          active_palette: {
            preset: palette.name,
            color_temp_kelvin: palette.kelvin,
          },
          active_pinch_state: {
            scale_level: preset.scale_level,
            pinch_factor: state.pinchFactor,
            label: preset.label,
            active_display_crop_pct: preset.active_display_crop_pct,
            active_lighting_zones: preset.active_lighting_zones,
            bloom_intensity_pct: preset.bloom_intensity_pct,
            bloom_smoothing_ms: preset.bloom_smoothing_ms,
            audio_spread_mode: preset.audio_spread_mode,
            lfe_gain_pct: preset.lfe_gain_pct,
          },
          reality_constraints: {
            scales_surface_wash_and_crop_only: true,
            generates_mid_air_3d_holograms: false,
            live_hardware_connected: false,
          },
        };

        jsonOutput.textContent = JSON.stringify(liveJson, null, 2);
      }

      /**
       * Resize canvas cleanly to match devicePixelRatio & container bounds
       */
      function resizeCanvas() {
        const rect = floorplanContainer.getBoundingClientRect();
        const dpr = window.devicePixelRatio || 1;
        canvas.width = Math.max(1, Math.floor(rect.width * dpr));
        canvas.height = Math.max(1, Math.floor(rect.height * dpr));
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      }

      /**
       * Render the 14ft x 16ft room floorplan, LED trim light bloom, screen crop, and spatial audio zones
       */
      function renderRoom(now) {
        const dt = Math.min(0.1, (now - state.lastFrameTime) / 1000);
        state.lastFrameTime = now;

        const targetLevel = state.isGesturing
          ? resolveLevelWithHysteresis(state.pinchFactor, state.currentLevel)
          : state.currentLevel;
        const preset = SCALE_PRESETS[targetLevel];
        const palette = PALETTES[state.paletteKey];

        // Smooth interpolation rate derived from preset bloom_smoothing_ms
        const tau = Math.max(0.08, preset.bloom_smoothing_ms / 1000);
        const lerpRate = 1 - Math.exp(-dt / tau);

        state.visual.cropPct += (preset.active_display_crop_pct - state.visual.cropPct) * lerpRate;
        state.visual.bloomPct += (preset.bloom_intensity_pct - state.visual.bloomPct) * lerpRate;
        state.visual.lfePct += (preset.lfe_gain_pct - state.visual.lfePct) * lerpRate;

        ['crown_front', 'crown_left', 'crown_right', 'base_seat_perimeter'].forEach((z) => {
          const targetAlpha = preset.active_lighting_zones.includes(z) ? 1 : 0;
          state.visual.zoneAlphas[z] += (targetAlpha - state.visual.zoneAlphas[z]) * lerpRate;
        });

        const w = canvas.width / (window.devicePixelRatio || 1);
        const h = canvas.height / (window.devicePixelRatio || 1);

        ctx.clearRect(0, 0, w, h);

        // Compute room rectangle preserving 14:16 aspect ratio with margins for labels
        const padX = Math.max(36, w * 0.11);
        const padTop = Math.max(44, h * 0.11);
        const padBottom = Math.max(46, h * 0.11);
        const availW = w - padX * 2;
        const availH = h - padTop - padBottom;

        const roomAspect = ROOM.widthFt / ROOM.lengthFt; // 14 / 16 = 0.875
        let roomW = availW;
        let roomH = roomW / roomAspect;
        if (roomH > availH) {
          roomH = availH;
          roomW = roomH * roomAspect;
        }

        const rx = (w - roomW) / 2;
        const ry = padTop + (availH - roomH) / 2;
        const pxPerFt = roomW / ROOM.widthFt;

        // 1. Room Floor Base
        ctx.fillStyle = '#090d16';
        ctx.beginPath();
        ctx.roundRect(rx, ry, roomW, roomH, 12);
        ctx.fill();

        // Subtle 2-ft architectural grid inside room
        ctx.strokeStyle = 'rgba(51, 65, 85, 0.28)';
        ctx.lineWidth = 1;
        for (let ftX = 2; ftX < ROOM.widthFt; ftX += 2) {
          const gx = rx + ftX * pxPerFt;
          ctx.beginPath();
          ctx.moveTo(gx, ry);
          ctx.lineTo(gx, ry + roomH);
          ctx.stroke();
        }
        for (let ftY = 2; ftY < ROOM.lengthFt; ftY += 2) {
          const gy = ry + ftY * pxPerFt;
          ctx.beginPath();
          ctx.moveTo(rx, gy);
          ctx.lineTo(rx + roomW, gy);
          ctx.stroke();
        }

        // 2. Ambient Perimeter Light Bloom Washes (clipped inside room walls)
        ctx.save();
        ctx.beginPath();
        ctx.roundRect(rx, ry, roomW, roomH, 12);
        ctx.clip();

        const [r, g, b] = palette.rgb;
        const bloomNorm = state.visual.bloomPct / 100;

        // Zone A: crown_front (top wall wash)
        const frontAlpha = state.visual.zoneAlphas.crown_front * bloomNorm * 0.65;
        if (frontAlpha > 0.01) {
          const gradFront = ctx.createLinearGradient(0, ry, 0, ry + roomH * 0.42);
          gradFront.addColorStop(0, `rgba(${r}, ${g}, ${b}, ${frontAlpha.toFixed(3)})`);
          gradFront.addColorStop(1, `rgba(${r}, ${g}, ${b}, 0)`);
          ctx.fillStyle = gradFront;
          ctx.fillRect(rx, ry, roomW, roomH * 0.42);
        }

        // Zone B: crown_left (left wall wash)
        const leftAlpha = state.visual.zoneAlphas.crown_left * bloomNorm * 0.55;
        if (leftAlpha > 0.01) {
          const gradLeft = ctx.createLinearGradient(rx, 0, rx + roomW * 0.36, 0);
          gradLeft.addColorStop(0, `rgba(${r}, ${g}, ${b}, ${leftAlpha.toFixed(3)})`);
          gradLeft.addColorStop(1, `rgba(${r}, ${g}, ${b}, 0)`);
          ctx.fillStyle = gradLeft;
          ctx.fillRect(rx, ry, roomW * 0.36, roomH);
        }

        // Zone C: crown_right (right wall wash)
        const rightAlpha = state.visual.zoneAlphas.crown_right * bloomNorm * 0.55;
        if (rightAlpha > 0.01) {
          const gradRight = ctx.createLinearGradient(rx + roomW, 0, rx + roomW * 0.64, 0);
          gradRight.addColorStop(0, `rgba(${r}, ${g}, ${b}, ${rightAlpha.toFixed(3)})`);
          gradRight.addColorStop(1, `rgba(${r}, ${g}, ${b}, 0)`);
          ctx.fillStyle = gradRight;
          ctx.fillRect(rx + roomW * 0.64, ry, roomW * 0.36, roomH);
        }

        // Couch Coordinates (x=10.5ft from front wall, y=7.0ft from left wall)
        const couchCenterX = rx + ROOM.couch.yFromLeftFt * pxPerFt;
        const couchCenterY = ry + ROOM.couch.xFromFrontFt * pxPerFt;
        const couchW = ROOM.couch.widthFt * pxPerFt;
        const couchD = ROOM.couch.depthFt * pxPerFt;

        // Zone D: base_seat_perimeter (glow behind/under main couch)
        const seatAlpha = state.visual.zoneAlphas.base_seat_perimeter * bloomNorm * 0.7;
        if (seatAlpha > 0.01) {
          const gradSeat = ctx.createRadialGradient(
            couchCenterX,
            couchCenterY + couchD * 0.2,
            couchW * 0.1,
            couchCenterX,
            couchCenterY + couchD * 0.2,
            couchW * 0.95
          );
          gradSeat.addColorStop(0, `rgba(${r}, ${g}, ${b}, ${seatAlpha.toFixed(3)})`);
          gradSeat.addColorStop(1, `rgba(${r}, ${g}, ${b}, 0)`);
          ctx.fillStyle = gradSeat;
          ctx.fillRect(rx, ry + roomH * 0.4, roomW, roomH * 0.6);
        }

        // Pinch Preview Ring around couch when actively pinching
        if (state.isGesturing) {
          const previewRadius = (state.pinchFactor / 1.5) * (roomW * 0.52);
          ctx.strokeStyle = 'rgba(56, 189, 248, 0.75)';
          ctx.setLineDash([6, 5]);
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.arc(couchCenterX, couchCenterY, previewRadius, 0, Math.PI * 2);
          ctx.stroke();
          ctx.setLineDash([]);
        }

        ctx.restore();

        // 3. Room Perimeter Walls Outline
        ctx.strokeStyle = '#334155';
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.roundRect(rx, ry, roomW, roomH, 12);
        ctx.stroke();

        // 4. LED Trim Channel Bars along Crown Molding Walls
        const drawLedStrip = (x1, y1, x2, y2, alpha, labelText, labelOffset) => {
          ctx.save();
          ctx.strokeStyle = alpha > 0.08
            ? `rgba(${r}, ${g}, ${b}, ${Math.max(0.25, alpha).toFixed(2)})`
            : 'rgba(71, 85, 105, 0.45)';
          ctx.lineWidth = alpha > 0.08 ? 5 : 3;
          ctx.lineCap = 'round';
          if (alpha > 0.08) {
            ctx.shadowColor = palette.hex;
            ctx.shadowBlur = 12 * alpha;
          }
          ctx.beginPath();
          ctx.moveTo(x1, y1);
          ctx.lineTo(x2, y2);
          ctx.stroke();
          ctx.restore();

          // Zone Label
          ctx.fillStyle = alpha > 0.08 ? '#f8fafc' : '#64748b';
          ctx.font = '600 10px "JetBrains Mono", monospace';
          ctx.textAlign = 'center';
          ctx.fillText(labelText, (x1 + x2) / 2 + labelOffset.x, (y1 + y2) / 2 + labelOffset.y);
        };

        drawLedStrip(rx + 18, ry + 5, rx + roomW - 18, ry + 5, state.visual.zoneAlphas.crown_front, 'crown_front', { x: 0, y: -14 });
        drawLedStrip(rx + 5, ry + 20, rx + 5, ry + roomH - 20, state.visual.zoneAlphas.crown_left, 'crown_left', { x: -16, y: 0 });
        drawLedStrip(rx + roomW - 5, ry + 20, rx + roomW - 5, ry + roomH - 20, state.visual.zoneAlphas.crown_right, 'crown_right', { x: 16, y: 0 });

        // 5. Front Display / Projection Viewport Crop Indicator (55%, 85%, 100%)
        const maxScreenW = roomW * 0.72;
        const activeScreenW = maxScreenW * (state.visual.cropPct / 100);
        const screenX = rx + (roomW - activeScreenW) / 2;
        const screenY = ry + 13;

        // Full 100% reference track
        ctx.fillStyle = 'rgba(30, 41, 59, 0.8)';
        ctx.fillRect(rx + (roomW - maxScreenW) / 2, screenY, maxScreenW, 6);

        // Active scaled crop bar
        ctx.fillStyle = '#38bdf8';
        ctx.shadowColor = '#38bdf8';
        ctx.shadowBlur = 8;
        ctx.fillRect(screenX, screenY, activeScreenW, 6);
        ctx.shadowBlur = 0;

        ctx.fillStyle = '#7dd3fc';
        ctx.font = '600 10px "JetBrains Mono", monospace';
        ctx.textAlign = 'center';
        ctx.fillText(`DISPLAY CROP: ${Math.round(state.visual.cropPct)}%`, rx + roomW / 2, screenY + 19);

        // 6. Main Couch Seating Anchor & Base Seat Perimeter Strip
        ctx.fillStyle = '#1e293b';
        ctx.strokeStyle = '#64748b';
        ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.roundRect(couchCenterX - couchW / 2, couchCenterY - couchD / 2, couchW, couchD, 8);
        ctx.fill();
        ctx.stroke();

        // Couch backrest detail
        ctx.fillStyle = '#334155';
        ctx.beginPath();
        ctx.roundRect(couchCenterX - couchW / 2 + 4, couchCenterY + couchD / 2 - 10, couchW - 8, 7, 4);
        ctx.fill();

        // base_seat_perimeter LED strip behind couch
        const seatStripAlpha = state.visual.zoneAlphas.base_seat_perimeter;
        drawLedStrip(
          couchCenterX - couchW * 0.44,
          couchCenterY + couchD / 2 + 5,
          couchCenterX + couchW * 0.44,
          couchCenterY + couchD / 2 + 5,
          seatStripAlpha,
          'base_seat_perimeter',
          { x: 0, y: 15 }
        );

        ctx.fillStyle = '#e2e8f0';
        ctx.font = '600 10px "Inter", sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText('MAIN COUCH (10.5ft, 7.0ft)', couchCenterX, couchCenterY + 2);

        // 7. Spatial Audio Nodes (L, C, R, SL, SR, LFE_sub)
        const pulsePhase = state.audioPulseEnabled ? (Math.sin(now / 260) + 1) / 2 : 0.4;
        const surroundActive = targetLevel >= 2;
        const lfeActive = targetLevel === 3;

        const drawSpeaker = (sx, sy, label, isActive, isSub = false) => {
          const radius = isSub ? 12 : 9;
          ctx.save();
          if (isActive) {
            const pulseR = radius + pulsePhase * (isSub ? 7 * (state.visual.lfePct / 70) : 4);
            ctx.strokeStyle = isSub ? 'rgba(52, 211, 153, 0.45)' : 'rgba(56, 189, 248, 0.4)';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.arc(sx, sy, pulseR, 0, Math.PI * 2);
            ctx.stroke();
          }

          ctx.fillStyle = isActive ? (isSub ? '#065f46' : '#0c4a6e') : '#0f172a';
          ctx.strokeStyle = isActive ? (isSub ? '#34d399' : '#38bdf8') : '#475569';
          ctx.lineWidth = 1.8;
          ctx.beginPath();
          ctx.arc(sx, sy, radius, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();

          ctx.fillStyle = isActive ? '#f8fafc' : '#64748b';
          ctx.font = '700 9px "JetBrains Mono", monospace';
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.fillText(label, sx, sy);
          ctx.restore();
        };

        // Front Stage: L, C, R (always active across Levels 1–3)
        drawSpeaker(rx + roomW * 0.20, ry + 38, 'L', true);
        drawSpeaker(rx + roomW * 0.50, ry + 38, 'C', true);
        drawSpeaker(rx + roomW * 0.80, ry + 38, 'R', true);

        // Side Surround: SL, SR (active in Levels 2 & 3)
        const sideY = ry + 6.5 * pxPerFt;
        drawSpeaker(rx + 18, sideY, 'SL', surroundActive);
        drawSpeaker(rx + roomW - 18, sideY, 'SR', surroundActive);

        // Seating Low-Frequency Sub / Tactile Transducer (emphasized in Level 3)
        drawSpeaker(couchCenterX - couchW * 0.62, couchCenterY, 'LFE', lfeActive, true);

        // Dimension Callouts
        ctx.fillStyle = '#64748b';
        ctx.font = '500 10px "JetBrains Mono", monospace';
        ctx.textAlign = 'center';
        ctx.fillText('14.0 ft Width', rx + roomW / 2, ry + roomH + 18);

        requestAnimationFrame(renderRoom);
      }

      /**
       * Event Listeners: Slider, Level Buttons, Palette Switcher, Copy JSON, Touch Pinch & Wheel
       */
      pinchSlider.addEventListener('input', (e) => {
        state.isGesturing = true;
        handleLivePinchInput(parseFloat(e.target.value));
      });

      pinchSlider.addEventListener('change', () => {
        commitPinchSnap();
      });

      document.querySelectorAll('.level-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          state.isGesturing = false;
          const level = Number(btn.getAttribute('data-level'));
          applyScaleLevel(level, true);
          snapDot.className = 'h-2 w-2 rounded-full bg-emerald-400';
          gestureStatusText.textContent = `SNAPPED: Scale Level ${level} (Hysteresis ±0.05)`;
        });
      });

      document.querySelectorAll('.palette-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          state.paletteKey = btn.getAttribute('data-palette');
          const pal = PALETTES[state.paletteKey];
          legendBloomSwatch.style.backgroundColor = pal.hex;

          document.querySelectorAll('.palette-btn').forEach((b) => {
            const active = b === btn;
            b.className = active
              ? 'palette-btn px-2.5 py-1.5 rounded-lg text-xs font-medium transition bg-slate-800 text-white border border-sky-500/60'
              : 'palette-btn px-2.5 py-1.5 rounded-lg text-xs font-medium transition text-slate-400 hover:text-white border border-transparent';
          });

          updateTelemetryOnly(state.currentLevel);
        });
      });

      audioPulseBtn.addEventListener('click', () => {
        state.audioPulseEnabled = !state.audioPulseEnabled;
        audioPulseBtn.textContent = `Audio Cue Sim: ${state.audioPulseEnabled ? 'ON' : 'OFF'}`;
      });

      // Clipboard Copy using document.execCommand('copy') fallback for iframe compatibility
      copyJsonBtn.addEventListener('click', () => {
        try {
          const tempArea = document.createElement('textarea');
          tempArea.value = jsonOutput.textContent;
          tempArea.style.position = 'fixed';
          tempArea.style.left = '-9999px';
          document.body.appendChild(tempArea);
          tempArea.select();
          document.execCommand('copy');
          document.body.removeChild(tempArea);

          copyFeedback.classList.remove('hidden');
          setTimeout(() => copyFeedback.classList.add('hidden'), 2400);
        } catch (err) {
          copyFeedback.textContent = 'Select and copy the JSON text block directly.';
          copyFeedback.classList.remove('hidden');
        }
      });

      // Two-Finger Touch Pinch Support on Floorplan Container
      function getTouchDistance(t1, t2) {
        const dx = t1.clientX - t2.clientX;
        const dy = t1.clientY - t2.clientY;
        return Math.hypot(dx, dy);
      }

      floorplanContainer.addEventListener('touchstart', (e) => {
        if (e.touches.length === 2) {
          e.preventDefault();
          state.isGesturing = true;
          state.initialPinchDist = getTouchDistance(e.touches[0], e.touches[1]);
          state.initialPinchFactor = state.pinchFactor;
        }
      }, { passive: false });

      floorplanContainer.addEventListener('touchmove', (e) => {
        if (e.touches.length === 2 && state.initialPinchDist) {
          e.preventDefault();
          const currentDist = getTouchDistance(e.touches[0], e.touches[1]);
          const ratio = currentDist / state.initialPinchDist;
          handleLivePinchInput(state.initialPinchFactor * ratio);
        }
      }, { passive: false });

      floorplanContainer.addEventListener('touchend', (e) => {
        if (state.isGesturing && e.touches.length < 2) {
          state.initialPinchDist = null;
          commitPinchSnap();
        }
      });

      // Desktop Trackpad / Mouse Wheel Pinch Simulation
      let wheelSnapTimer = null;
      floorplanContainer.addEventListener('wheel', (e) => {
        e.preventDefault();
        state.isGesturing = true;
        const delta = -e.deltaY * 0.0015;
        handleLivePinchInput(state.pinchFactor + delta);

        clearTimeout(wheelSnapTimer);
        wheelSnapTimer = setTimeout(() => {
          commitPinchSnap();
        }, 320);
      }, { passive: false });

      // Initialize on window load
      window.addEventListener('resize', resizeCanvas);
      window.onload = function () {
        resizeCanvas();
        applyScaleLevel(2, true);
        requestAnimationFrame(renderRoom);
      };
    })();
  </script>
</body>
</html>
```