# Awwwards Forensic Website Research
## Award archive, live-site teardowns, creative development systems and implementation lessons

**Research snapshot:** 5 December 2026  
**Primary award platform:** Awwwards  
**Purpose:** Build a practical reference document for designing and engineering distinctive, high-craft websites. This is a technical/design research dossier, not a list of visual inspiration links.

---

## 0. Evidence and scope statement

This dossier treats Awwwards as the target platform because the requested award ladder—Site of the Day, Site of the Month and Site of the Year—matches Awwwards' award navigation.

### What was inspected

- Awwwards' official Site of the Day archive and its visible award/category/tag/technology taxonomy.
- The Awwwards annual-awards landing page and its 2025-winner navigation.
- Ten representative awarded projects across daily, monthly and annual recognition.
- Live page content where it was readable through the available web inspection surface.
- Published technology tags, credited studios, developer write-ups and technical references.
- Official Three.js documentation and Chrome's modern WebGPU performance guidance.

### Important limitation — do not misrepresent this report

The available Chat-mode browser connection could read existing tabs but could not navigate, click, scroll, or capture screenshots. The web inspection service could open several live pages and extract text, but it is not a substitute for a real interactive browser session. Some canvas/WebGL pages returned no readable text or could not be fetched.

**Therefore:**
- This document does not claim that ten complete interactive browser sessions were performed.
- It does not claim to contain captured screenshots.
- The screenshot checklist in Section 5 is intentionally marked as pending.
- Any technique inferred from award tags or descriptions is labelled **inferred**, not stated as fact.
- Before implementation, a browser-enabled agent must revisit the live pages, capture real screenshots and verify interaction behaviour.

This distinction is essential. A polished-looking report with invented screenshots, fake source inspection or guessed technology is worse than an honest research dossier.

---

## 1. Awwwards archive map

The official archive exposes the following relevant award and discovery paths:

| Area | Official destination | What to inspect |
|---|---|---|
| Sites of the Day | https://www.awwwards.com/websites/sites_of_the_day/ | Daily winners, award scores, project profiles |
| Sites of the Month | https://www.awwwards.com/websites/sites_of_the_month/ | Monthly selections and the strongest daily winners |
| Sites of the Year | https://www.awwwards.com/websites/sites_of_the_year/ | Annual winners and historic yearly references |
| Annual Awards | https://www.awwwards.com/annual-awards/ | Annual-award programme and winner navigation |
| Honorable Mentions | https://www.awwwards.com/websites/honorable/ | Recognised work below the main award tier |
| Nominees | https://www.awwwards.com/websites/nominees/ | Wider submission pool |
| Developer Award | https://www.awwwards.com/websites/developer/ | Engineering-focused recognition |
| Technology: Three.js | https://www.awwwards.com/websites/three-js/ | Projects tagged with Three.js |
| Technology: WebGL | https://www.awwwards.com/websites/webgl/ | WebGL projects, including projects not using Three.js |
| Technology: GSAP | https://www.awwwards.com/websites/gsap/ | Motion-heavy projects |
| Technology: React | https://www.awwwards.com/websites/react/ | React-tagged projects |
| Technology: 3D | https://www.awwwards.com/websites/3d/ | 3D experiences |
| Category: Web & Interactive | https://www.awwwards.com/websites/web-interactive/ | Broad creative-development work |

The official Site of the Day navigation also exposes categories such as Architecture, Art & Illustration, Business & Corporate, Culture & Education, Design Agencies, E-Commerce, Events, Experimental, Fashion, Film & TV, Food & Drink, Games & Entertainment, Luxury, Magazine / Newspaper / Blog, Mobile & Apps, Music & Sound, Photography, Promotional, Real Estate, Social Responsibility, Sports, Startups, Technology and Web & Interactive.

Visible design tags include 3D, Animation, Clean, Colorful, Data Visualization, Filters and Effects, Fullscreen, Gestures / Interaction, Graphic Design, Infinite Scroll, Interaction Design, Microinteractions, Minimal, Parallax, Portfolio, Responsive, Scrolling, Storytelling, Transitions, Typography, Unusual Navigation, Video and Web Fonts.

Technology tags include Three.js, WebGL, GSAP, React, GLSL, PixiJS, Blender, Webflow, Framer, Next.js, Nuxt.js, Astro, Vue, Svelte, Lottie, Rive, Curtains.js, Canvas API, D3, P5.js, Locomotive Scroll, Lenis-related tooling, Anime.js and others. A tag is a useful lead, not proof of how a specific effect is implemented.

### Archive coverage

An independent, filterable index reported 6,295 Sites of the Day from June 2009 through 28 October 2026. It supports filtering by award, year, category, tag, technology, country, font and colour. Use it as a discovery aid; verify final award status against Awwwards itself.

Index: https://esirop.github.io/awwwards-sotd-index/  
Repository: https://github.com/ESirop/awwwards-sotd-index

### Annual and monthly reference points

The 2025 annual award results list:
- **Site of the Year 2025:** Lando Norris — OFF+BRAND.
- **Developer Site of the Year 2025:** Messenger — abeto.

The 2026 Site of the Month sequence reported through October is:
- January — Bruno's Portfolio
- February — The Renaissance Edition (Shopify Editions)
- March — GQ and AP: The Extraordinary Lab
- April — Oryzo AI
- May — Floema
- June — Son Daven
- July — Lama Lama
- August — ERA Residence
- September — Why Zero
- October — Santioni Spirits

November and December should be checked on the live archive before treating them as final. Award pages may update after a research snapshot.

---

## 2. Ten projects to study

This is a curated cross-award sample, not a claim that these are the ten highest-scoring projects in every category. It deliberately includes different kinds of excellence: spatial 3D, interactive game design, product storytelling, brand narrative, restrained editorial design and experimental WebGL.

### 2.1 Lando Norris — Site of the Year 2025

- **Live site:** https://landonorris.com/
- **Awwwards profile:** https://www.awwwards.com/sites/lando-norris
- **Studio:** OFF+BRAND
- **Award:** Site of the Year 2025; also Site of the Day and monthly recognition in the 2025 cycle.
- **Primary archetype:** cinematic sports / personality brand experience.
- **Published tags reported:** WebGL, GSAP, 3D, Gestures / Interaction, Webflow.
- **Evidence level:** award status and visible content verified through available page extraction; technology tags supported by award/profile references; implementation details below are partly inferred.

**What the page is doing**

The site builds the athlete's identity around a coherent visual object: the helmet. It connects racing and off-track content instead of presenting two disconnected portfolio sections. The extracted live page shows a vertical-drive instruction, an opening load interaction, a message from Lando, an On Track / Off Track split, and a helmet Hall of Fame.

**Design and interaction lessons**

1. The signature object is a narrative device, not decoration. The helmet gives the entire experience a memorable visual anchor.
2. The motion vocabulary should express the subject. Racing suggests speed, precision, impact, acceleration and controlled aggression; motion should reinforce those qualities.
3. A large visual sequence still needs information architecture. On Track and Off Track provide a comprehensible mental model.
4. A forced orientation instruction is a trade-off. It may support a designed experience, but it risks frustrating visitors who do not rotate their device.
5. The visual identity remains recognisable because the content, palette, typography and motion all reinforce one brand idea.

**Implementation hypotheses to verify in a browser**

- WebGL/3D scene or layered canvas effects for hero/helmet imagery.
- GSAP timelines or scroll-linked animation for section choreography.
- Webflow-managed content/layout with custom front-end interaction.
- Touch-specific orientation and gesture handling.

Do not assume every scroll transition is a Three.js camera move. Inspect the DOM, canvas layers and runtime before deciding.

**What to capture**
- First load and any loading transition.
- Opening portrait / helmet reveal.
- The transition into On Track.
- The On Track / Off Track navigation.
- Helmet Hall of Fame and one detailed helmet state.
- Mobile portrait and landscape behaviour.

**Takeaway:** one strong metaphor, repeated with discipline, can create more identity than ten unrelated visual tricks.

---

### 2.2 Messenger — Developer Site of the Year 2025

- **Live site:** https://messenger.abeto.co/
- **Awwwards profile:** https://www.awwwards.com/sites/messenger
- **Studio:** abeto; developers credited in project references include Vicente Lucendo and Michael Sungaila.
- **Award:** Developer Site of the Year 2025; Site of the Day in November 2025.
- **Primary archetype:** playable, spatial browser experience.
- **Published technology evidence:** Three.js, three-mesh-bvh, vanilla JavaScript and C++ compiled to WebAssembly are described in a developer-oriented making-of reference.
- **Evidence level:** stack supported by a detailed project/making-of reference; live page did not expose readable text in the web extraction.

**What makes it technically interesting**

Messenger turns a portfolio/game into a small navigable world. The player moves around a tiny planet and makes deliveries. The central interaction is not a decorative 3D model: it is a playable loop with movement, spatial navigation and game logic.

A technical report on the project describes Draco geometry compression, KTX2 textures and a deliberately controlled draw-call budget. It reports that the initial payload includes audio, so the performance discussion must account for more than geometry alone. Treat exact payload figures as measurements from that third-party capture, not immutable project facts.

**Likely system architecture**

- Three.js scene graph and render loop.
- Spatial collision/query acceleration through `three-mesh-bvh`.
- Physics/gameplay code, with performance-critical logic potentially in WebAssembly.
- Compressed geometry and GPU-friendly texture formats.
- Input abstraction for keyboard, pointer and touch.
- UI overlay for game instructions and state.

**What to learn**

1. A single coherent mechanic can carry the whole website.
2. 3D quality is not proportional to polygon count. Art direction, camera, scale, animation and interaction coherence matter more.
3. Compression and draw-call discipline are part of the creative result.
4. A browser game needs a useful onboarding layer: visitors must understand how to move and what the objective is.
5. A canvas-only experience creates accessibility, SEO and text-selection trade-offs. Important content should not disappear for assistive technology.

**What to capture**
- Initial load and first interactive frame.
- Planet silhouette and camera framing.
- Walking/driving movement and camera follow behaviour.
- Delivery interaction and completion state.
- Any multiplayer presence.
- Keyboard/touch input states.
- Low-end or mobile fallback.

**Takeaway:** build a complete interaction loop before building a huge world.

---

### 2.3 Bruno Simon's Portfolio — Site of the Month, January 2026

- **Live site:** https://bruno-simon.com/
- **Awwwards profile:** https://www.awwwards.com/sites/brunos-portfolio
- **Creator:** Bruno Simon.
- **Award:** Site of the Month, January 2026; Site of the Day and Developer Award in the same cycle.
- **Primary archetype:** drivable 3D portfolio world.
- **Explicit stack stated by creator:** Three.js, TSL, WebGPU/WebGL support; source code and Blender files are linked from the site.
- **Further published stack references:** Rapier physics, GSAP, Howler.js, Draco and KTX texture compression are reported in a detailed technical case reference. Verify current versions and exact runtime before copying.
- **Evidence level:** strongest first-party technical disclosure in this sample.

**First-party observations from the live page**

The site explicitly tells visitors to drive around to discover the creator's work and secrets. It exposes controls for keyboard, mouse, mobile/tablet and gamepad. The options include audio, quality, respawn, reset and renderer selection. The creator's own “Behind the scene” section states that Three.js renders the 3D world, that TSL enables WebGL and WebGPU use, and that the source code and Blender files are available under an MIT licence. The server component is not shared for security reasons; the portfolio works without it.

**System breakdown**

- **World:** 3D scene with terrain, objects, landmarks and project destinations.
- **Player:** drivable vehicle with acceleration, braking, steering, boost, jump and interaction.
- **Camera:** follow camera plus user-controlled orbit/drag.
- **Physics:** vehicle/world interaction; Rapier is reported in the technical reference.
- **Rendering:** Three.js with TSL and a WebGPU renderer path, with a WebGL fallback strategy to validate.
- **Audio:** dedicated music and sound controls.
- **UI:** HTML interface layered over the canvas for controls, achievements, options, map and status.
- **Persistence / social layer:** the live page exposes a server status, circuit scores and visitor whispers; the creator says the core portfolio works without the server.

**Why the smoothness matters**

Smoothness is not simply “use a smooth-scroll library.” In a 3D world, perceived quality depends on:
- stable frame pacing,
- responsive input sampling,
- camera damping that does not feel delayed,
- sensible collision response,
- controlled post-processing,
- low draw-call count,
- efficient geometry and texture loading,
- no unnecessary simulation while the scene is idle.

**What to capture**
- Loading and first playable state.
- Driving across terrain.
- Camera drag and camera follow.
- Collision, boost, jump and interaction.
- Project landmarks.
- Quality settings and renderer selection.
- Mobile control overlay.
- “Behind the scene” technical explanation.

**Takeaway:** the website is a game with a portfolio information architecture. The world is the navigation system.

---

### 2.4 Oryzo AI — Site of the Month, April 2026

- **Live site:** https://oryzo.ai/
- **Awwwards profile:** https://www.awwwards.com/sites/oryzo-ai
- **Studio:** Lusion.
- **Award:** Site of the Month, April 2026; Site of the Day and Developer recognition are reported in the 2026 winner sweep.
- **Primary archetype:** satirical product launch / cinematic product storytelling.
- **Published tags:** WebGL, GSAP, Three.js, 3D, Transitions, Storytelling, Filters and Effects.
- **Evidence level:** live content and award/technology descriptions inspected; detailed implementation is not fully public in the extracted page.

**First-party live-page observations**

The live page presents a cork coaster as an absurdly sophisticated product. It uses intentionally overblown AI/engineering language, product demonstrations, fake technical diagrams, interactive message encoding/decoding and humorous editorial sections. It openly identifies the project as designed by Lusion. The copy and interactions support a clear satirical concept rather than relying on generic “AI product” visuals.

**Interaction and storytelling lessons**

1. The joke is the concept, not a layer of random jokes. The entire product narrative treats a coaster as a breakthrough.
2. The site repeatedly changes the mode of presentation: product film, interactive demo, fake technical specification, sustainability explanation and reviews.
3. The visitor is invited to test controls. “Try to hover hand,” message encode/decode and other interactions make the satire participatory.
4. The visual craft sells the premise. A technically elaborate presentation of a trivial object is the contrast that creates humour.
5. The experience has a strong content rhythm: large statement, visual proof, small interaction, supporting detail, then another visual beat.

**Published mechanics to investigate**
- A 3D-to-2D-to-3D transition is described in a research sweep; inspect whether this is a real-time model morph, a camera/lighting transition or a matched DOM/WebGL composition.
- A cursor-reactive particle field is reported for the footer.
- WebGL/Three.js and GSAP are tagged, but each individual section may use a different implementation technique.

**What to capture**
- Opening product hero.
- First transition from product image/model to the next editorial chapter.
- The “AI” interaction and hover response.
- One fake technical visualization.
- Message encode/decode interaction.
- Sustainability chapter.
- Footer particle interaction.
- Mobile layout and fallback.

**Takeaway:** a memorable concept creates permission for technical experimentation. Every effect should advance the concept.

---

### 2.5 Floema — Site of the Month, May 2026

- **Live site:** https://floema.com/
- **Awwwards profile:** https://www.awwwards.com/sites/floema
- **Studio:** Bürocratik.
- **Award:** Site of the Month, May 2026.
- **Primary archetype:** sustainable product / architecture / catalogue storytelling.
- **Published technology tags:** Nuxt.js, GSAP, WebGL, 3D.
- **Evidence level:** live page and first-party content structure inspected; award and stack tags supported by project references.

**First-party live-page observations**

The home page introduces five product families: Urban, Nature, RePlastic, Golf and Details. It pairs each with product imagery, a short description and catalogue/product links. It includes sustainability messaging, production imagery, recent projects, product collections and company information. The content is Portuguese-first.

**What to study**

- The 3D layer should make the product/material more understandable, not obscure the catalogue.
- Product families form a clean information hierarchy.
- The page uses a restrained, editorial product narrative rather than a generic storefront template.
- Photography, manufacturing process and product details create trust.
- Downloadable catalogues and clear product routes preserve business utility.

**Technical questions for browser inspection**

- Does the 3D object rotate independently, follow scroll progress or act as a transition layer?
- Is the WebGL scene persistent across chapters or mounted/unmounted per section?
- Are product images DOM elements or textures mapped to WebGL planes?
- How are 3D effects reduced on mobile?
- Does the experience remain usable if WebGL fails?

**What to capture**
- Opening visual.
- Each of the five product-family chapters.
- A product detail page.
- A catalogue download action.
- Production/sustainability story.
- Mobile experience.

**Takeaway:** immersive visuals and conventional commerce/navigation can coexist when the information architecture remains clear.

---

### 2.6 GQ & AP — The Extraordinary Lab — Site of the Month, March 2026

- **Live-site link:** use the Awwwards profile to confirm the current destination before browsing: https://www.awwwards.com/sites/gq-ap-the-extraordinary-lab
- **Studio:** Merci-Michel is credited in the project research.
- **Award:** Site of the Month, March 2026; Site of the Day in March 2026 is reported.
- **Primary archetype:** editorial brand activation / playable WebGL experience.
- **Published technology tags:** Three.js, WebGL, 3D; the project is described as a playable brick-breaking mini-game.
- **Evidence level:** mechanics supported by project descriptions and technology tags; live URL was not successfully opened in the web extraction.

**What makes it worth studying**

The reported concept turns a brand/editorial activation into a game. Visitors play a brick-breaker-style experience rather than passively reading a landing page. That is a strong example of using interaction as the content.

**System to inspect**
- Canvas/game loop.
- Ball/paddle collision.
- Score and progress state.
- Keyboard and touch input.
- Fullscreen transition.
- Game start, pause, restart and end states.
- Any prize or conversion path.
- DOM text and accessible controls outside the canvas.

**Engineering lesson**

A small game can be a more coherent interactive experience than a large, non-interactive 3D scene. The game loop has a clear purpose, feedback and end condition. Do not copy the game mechanic without understanding why it belongs to the campaign.

**Takeaway:** interaction is strongest when it gives the user a meaningful role.

---

### 2.7 21 Hrs On The Moon — Site of the Day, July 2026

- **Live site:** https://21hrs.space/
- **Awwwards profile:** https://www.awwwards.com/sites/21-hrs-on-the-moon
- **Creators:** 28K INT and Set Snail are credited in the research reference.
- **Award:** Site of the Day, July 2026.
- **Primary archetype:** spatial exploration / experimental storytelling.
- **Published tags:** 3D, WebGL, Sound-Audio, Experimental, Photography, Storytelling.
- **Evidence level:** project identity, award and tags supported by project references; the exact interaction mechanics require live verification.

**What to investigate**

The project is described as a lunar-surface exploration experience. The live inspection service could not fetch the page, so do not assume how its navigation works. Determine whether it is:
- a fully navigable 3D terrain,
- a constrained camera path,
- a 2D map with WebGL treatment,
- a sequence of connected scenes,
- or a hybrid.

Check audio activation, section-specific sound, spatial cues, pointer/touch navigation and the point at which the user is returned to ordinary page navigation.

**Capture list**
- Opening scene.
- Map/terrain overview.
- One navigation gesture.
- One hotspot or story reveal.
- Audio prompt and mute state.
- A chapter transition.
- Mobile interaction.

**Takeaway:** spatial navigation is only justified when the subject itself benefits from exploration.

---

### 2.8 Vectr — Site of the Day, July 2026

- **Live destination:** verify from the Awwwards profile before opening: https://www.awwwards.com/sites/vectr
- **Award:** Site of the Day, July 2026.
- **Primary archetype:** experimental AI/workforce product storytelling.
- **Published tags:** Astro, Three.js, WebGL, 3D, Animation, Transitions, Storytelling.
- **Evidence level:** award and tags supported by the project sweep; exact scene mechanics remain inferred until browser inspection.

**What to investigate**

This project is interesting because the reported stack combines Astro with Three.js. Astro can deliver a largely static/content-first page while isolating interactive islands. That architecture can be useful when only selected sections need a 3D runtime.

Verify:
- where the canvas mounts,
- whether it is a single persistent scene or multiple isolated scenes,
- whether scroll drives camera position or swaps scenes,
- whether text remains in the DOM,
- how the page behaves with JavaScript disabled,
- how the experience degrades on mobile.

**Takeaway:** the framework does not need to be the spectacle. Use a content-first architecture and mount complex rendering only where it earns its cost.

---

### 2.9 MONOLOG — Site of the Day, July 2026 (award status requires direct profile confirmation)

- **Live site:** https://monolog.studio/
- **Awwwards profile:** https://www.awwwards.com/sites/monolog
- **Primary archetype:** Japanese creative collective / editorial agency portfolio.
- **Published technology tags in the 2026 research sweep:** GSAP, Three.js, Webflow.
- **Evidence level:** live text content inspected; award status and technology tags should be confirmed on the Awwwards profile. The extracted page does not expose the full visual interaction.

**First-party live-page observations**

The page describes a “Digital Creative & Talent Syndicate” and lists Web Experience Architecture, Film & Motion Narrative, Photography Direction and Talent Casting & Partnerships. Its project listing and service structure make the studio's range legible. It also has a contact form and a clear company overview.

**What to study**
- How Japanese typography and bilingual content are handled.
- How project thumbnails establish visual rhythm.
- How the site balances creative personality and business clarity.
- Whether the animated/canvas layer is progressive enhancement or required for navigation.
- How work, talent, about and contact are connected.

**Takeaway:** a studio website must communicate what the studio does and how to hire it, not merely prove that the studio can animate.

---

### 2.10 Indigo Laboratory — Site of the Day, June 2026

- **Live destination:** verify through Awwwards profile before browsing: https://www.awwwards.com/sites/indigo-laboratory
- **Award:** Site of the Day, June 2026.
- **Primary archetype:** experimental audio-reactive / visual laboratory.
- **Published technology evidence:** Curtains.js appears in the technology tags; audio and interaction are part of the project description in the research sweep.
- **Evidence level:** technology tag and project description supported by research reference; exact visual effects must be verified live.

**Why Curtains.js matters**

Curtains.js is a lightweight WebGL library designed to turn DOM images/videos into WebGL planes, enabling custom shader effects while retaining a DOM-oriented page structure. Its official site documents the library and showcases real sites using custom shaders.

Official library: https://www.curtainsjs.com/

**What to investigate**
- Whether image planes distort based on hover, scroll velocity or pointer position.
- Whether the page uses vertex displacement, fragment colour effects or both.
- Whether audio is merely an optional soundtrack or drives visual parameters.
- Whether images have a normal DOM fallback.
- How the shader behaves at different viewport sizes.

**Takeaway:** a targeted shader effect can be more appropriate than a full Three.js scene when the design only needs image-plane distortion.

---

## 3. Cross-project technical synthesis

### 3.1 Three.js is not the whole stack

Three.js is a rendering library. It does not automatically provide:
- the creative concept,
- the interaction model,
- physics,
- scroll choreography,
- asset production,
- responsive layout,
- accessibility,
- loading strategy,
- content management,
- or performance discipline.

A high-quality experience usually combines several layers:

| Layer | Responsibility | Candidate tools |
|---|---|---|
| Content and layout | Semantic structure, responsive page, navigation | HTML, CSS, React, Astro, Nuxt, Webflow |
| 3D runtime | Scene, camera, geometry, materials, lighting | Three.js |
| GPU rendering | Rasterization and shader execution | WebGL 2, WebGPU |
| Shader/material authoring | Vertex/fragment effects and procedural materials | GLSL, Three.js TSL |
| Motion orchestration | Timelines, sequencing, scroll-linked motion | GSAP, ScrollTrigger |
| Smooth scroll | Input smoothing and scroll interpolation | Lenis or native scrolling |
| Physics | Rigid bodies, collision, vehicle motion | Rapier, custom physics |
| Vector animation | State-driven character/illustration animation | Rive |
| 2D effects | Canvas-based particle or drawing systems | Canvas API, PixiJS |
| Image-plane shaders | DOM image/video planes with WebGL effects | Curtains.js |
| Asset pipeline | Models, UVs, textures, animation clips | Blender, glTF/GLB, Draco, KTX2 |
| Audio | Music, positional sound, effects | Web Audio API, Howler.js |
| Content management | Projects, case studies, product data | Sanity, Prismic, Storyblok |

### 3.2 A useful Three.js mental model

A normal real-time Three.js application has these core pieces:

1. **Scene** — the world container.
2. **Camera** — what the visitor sees.
3. **Renderer** — draws the scene into a canvas.
4. **Geometry** — vertex/index data describing shapes.
5. **Material** — how surfaces respond to light and shaders.
6. **Mesh** — geometry + material.
7. **Lights/environment** — illumination and reflections.
8. **Animation loop** — updates simulation and renders frames.
9. **Input system** — pointer, touch, keyboard or gamepad.
10. **Asset loader** — loads models, textures, audio and environment maps.

The official Three.js documentation exposes WebGLRenderer, WebGPURenderer, cameras, animation mixers, instanced geometry, compressed textures, Draco/KTX2 loaders, post-processing and TSL nodes. Learn the primitives before copying a large scene.

Documentation:
- https://threejs.org/docs/
- https://threejs.org/docs/pages/WebGLRenderer
- https://threejs.org/manual/pages/webgpurenderer

### 3.3 WebGL vs WebGPU

- **WebGL 2** is the broadly established browser graphics API used by many production Three.js experiences.
- **WebGPU** is a newer graphics/compute API with a more modern programming model.
- Three.js `WebGPURenderer` is designed as a universal renderer and can fall back to a WebGL 2 backend when WebGPU is unavailable, according to the Three.js manual.
- A production project must still test adapter/device failure and provide a fallback. “WebGPU supported” does not mean every device will successfully create a device or pipeline.

Reference: https://threejs.org/manual/pages/webgpurenderer

### 3.4 What GSAP actually contributes

GSAP is a timeline and tweening engine. It is useful for:
- sequencing multiple visual elements,
- controlling easing and duration,
- synchronising text, images and scene changes,
- creating reversible or scrubbed animations,
- coordinating section transitions,
- triggering animations from scroll position through ScrollTrigger.

GSAP does not make an animation conceptually good. The art direction and timing still need to be designed.

Official docs: https://gsap.com/docs/

### 3.5 Scroll choreography

A well-built scroll experience usually has:
- a clear relationship between scroll distance and story progress,
- deliberate pinning only where it adds meaning,
- predictable section boundaries,
- no accidental scroll hijacking,
- stable layout dimensions to avoid jumps,
- mobile-specific behaviour,
- reduced-motion handling.

A smooth-scroll library is not mandatory. Native scrolling is often the best choice. If Lenis is used, verify how it interacts with GSAP ScrollTrigger, focus movement, anchor links and reduced-motion preferences.

Lenis: https://github.com/darkroomengineering/lenis

### 3.6 Shader fundamentals

A shader is a small GPU program. For common WebGL rendering:
- a **vertex shader** transforms vertices and can displace geometry,
- a **fragment shader** calculates the final pixel colour,
- **uniforms** pass shared values such as time, pointer position, scroll progress and resolution,
- **attributes** pass per-vertex values such as position, UV and normals,
- **varyings** carry interpolated data from the vertex stage to the fragment stage.

Common visual techniques:
- UV distortion,
- displacement maps,
- noise fields,
- chromatic aberration,
- image wipes,
- refraction,
- particles,
- depth-based transitions,
- procedural gradients,
- post-processing bloom and blur.

Do not use a shader just because it looks advanced. First define the visual behaviour and the input that drives it.

### 3.7 Asset pipeline

For real-time 3D:
- Model and UV unwrap in Blender.
- Keep topology and material count deliberate.
- Export glTF/GLB.
- Use Draco for geometry compression where appropriate.
- Use KTX2/Basis Universal textures where appropriate.
- Avoid huge uncompressed PNG/JPEG textures as the default 3D pipeline.
- Use LOD or simplified geometry for distant objects.
- Use instancing for repeated meshes.
- Lazy-load scene assets by chapter or proximity.
- Dispose of GPU resources when scenes are no longer needed.

### 3.8 Why smooth experiences feel smooth

Perceived smoothness is the sum of:
- input latency,
- frame pacing,
- camera response,
- animation easing,
- asset loading,
- scroll behaviour,
- visual continuity,
- and absence of layout shift.

Practical rules:
1. Animate transforms and opacity where possible instead of layout-heavy properties.
2. Avoid expensive real-time shadows on every object.
3. Reuse geometry and materials.
4. Use instancing for repeated objects.
5. Keep post-processing passes under control.
6. Avoid updating static objects every frame.
7. Load heavy models after the first meaningful content.
8. Reduce render resolution on weaker devices when appropriate.
9. Pause or throttle rendering when the canvas is offscreen or the tab is hidden.
10. Profile on an actual mid-range device, not only a desktop workstation.

Three.js exposes renderer statistics such as draw calls, triangles, geometries and textures. Use those values during profiling.

### 3.9 Accessibility and resilience

A canvas is not a substitute for a semantic document. A robust implementation should:
- keep important copy and navigation in the DOM,
- provide labels and keyboard controls,
- provide a non-WebGL fallback,
- respect `prefers-reduced-motion`,
- avoid flashing content,
- expose audio controls and start audio only after an explicit user gesture,
- preserve focus and browser history,
- avoid forcing device orientation unless absolutely necessary,
- ensure the main task remains possible on touch devices.

Chrome's modern WebGPU guidance specifically recommends fallback handling when WebGPU is unavailable or setup fails, a text alternative for canvas, and stopping continuous animation when reduced motion is requested.

Reference: https://developer.chrome.com/docs/modern-web-guidance/guides/performance/large-scene-rendering

---

## 4. The patterns worth learning — and the traps to avoid

| Pattern | Why it works | Common failure |
|---|---|---|
| One signature idea | Creates recognisable identity | A pile of unrelated effects |
| Motion tied to brand | Gives animation meaning | Generic fade/slide presets everywhere |
| 3D as navigation | Makes exploration part of the content | A decorative model that blocks information |
| Scroll as narrative | Gives a story temporal structure | Hijacking scroll and trapping visitors |
| Shader transitions | Creates visual continuity between content | Expensive distortion with no semantic purpose |
| Strong typography | Establishes hierarchy and personality | Oversized text with poor line length/readability |
| Editorial pacing | Gives each section a distinct beat | Every section has the same layout |
| Responsive art direction | Preserves the idea across devices | Shrinking desktop interactions onto mobile |
| Real content | Makes the site credible and useful | Placeholder copy hiding behind spectacle |
| Performance budgeting | Protects interaction quality | Loading the entire world before showing content |

### The most important conclusion

The strongest examples are not “Three.js websites.” They are coherent experiences where the technical system is selected to serve a creative idea.

A simple DOM site with excellent typography, composition and interaction can be stronger than a heavy 3D site. Do not equate complexity with quality.

---

## 5. Screenshot capture plan — pending real browser session

**No screenshots are embedded in this version.** The following is the capture manifest for the next browser-enabled pass. Screenshots must be genuine captures from the live pages, with URL and viewport recorded.

For every site capture:
1. Initial viewport after loading.
2. One full-page or representative long-scroll sequence.
3. Two to four high-value interaction states.
4. Navigation/menu open state.
5. Mobile viewport.
6. Loading/fallback state if visible.

| Project | Required captures |
|---|---|
| Lando Norris | Hero, portrait/helmet reveal, On Track, Off Track, helmet archive, mobile |
| Messenger | First frame, movement, camera response, delivery loop, input overlay, mobile |
| Bruno Simon | Loading, drivable world, camera drag, boost/jump, project discovery, options, mobile |
| Oryzo AI | Hero, product transition, interactive AI gag, fake technical demo, message tool, footer |
| Floema | Hero, five product families, product detail, sustainability/process, mobile |
| GQ & AP | Game start, active gameplay, score, end state, fullscreen/mobile |
| 21 Hrs On The Moon | World overview, navigation, hotspot/story reveal, audio, mobile |
| Vectr | Hero, 3D scene, scroll transition, product/story section, fallback/mobile |
| MONOLOG | Hero, work grid, project detail, menu, contact, mobile |
| Indigo Laboratory | Hero, image shader, pointer/scroll response, audio state, fallback/mobile |

### Screenshot naming convention

```text
screenshots/
  01-lando-norris/
    01-hero-desktop-1440x900.png
    02-helmet-reveal-desktop-1440x900.png
    03-on-track-desktop-1440x900.png
    04-mobile-390x844.png
  02-messenger/
    ...
```

Record each capture with:
- page URL,
- date/time,
- viewport size,
- browser/device,
- scroll position or interaction state,
- what the screenshot proves,
- whether the state was reached by keyboard, pointer or touch.

Do not use an Awwwards thumbnail as if it were a live-site screenshot.

---

## 6. Browser inspection protocol for the next agent

The next browser-enabled agent must not merely read this Markdown and repeat its conclusions. It must open the sites and independently inspect them.

### Per-site procedure

1. Open the Awwwards profile first.
2. Record exact award title, date, score and credited studio/developer.
3. Follow the profile's live-site link rather than guessing a domain.
4. Open the live site in a fresh tab.
5. Wait for the initial state and record load behaviour.
6. Capture the first viewport.
7. Scroll in controlled increments and record section boundaries.
8. Test every visible control.
9. Test keyboard, pointer and touch where possible.
10. Inspect responsive states.
11. Inspect source/runtime evidence:
    - script and stylesheet origins,
    - framework markers,
    - canvas/WebGL contexts,
    - loaded libraries,
    - model and texture formats,
    - animation and scroll libraries,
    - network payload sizes,
    - console errors and failed requests.
12. Separate direct evidence from inference.
13. Capture screenshots and annotate each with the observation it supports.
14. Revisit the official profile and verify that the live page still corresponds to the awarded project.

### Required browser notes

For every project, add:
- `Award status`
- `Live URL`
- `Credits`
- `Framework`
- `Rendering engine`
- `Motion library`
- `Scroll system`
- `3D asset format`
- `Physics`
- `Audio`
- `Responsive strategy`
- `Accessibility`
- `Performance observations`
- `Unique interaction`
- `What is worth learning`
- `What should not be copied`
- `Screenshot references`
- `Unverified questions`

### Technical inspection cautions

- A script name alone does not prove a library is responsible for a visible effect.
- A network request to a library does not prove every section uses it.
- A WebGL canvas does not prove Three.js is used.
- A Three.js tag does not prove that a particular transition is rendered in Three.js.
- A smooth scroll feel does not prove Lenis is installed.
- A site may use custom shaders or a custom renderer.
- A current live site may have changed since the award snapshot.
- Do not bypass login, access controls or paywalls.

---

## 7. A practical learning roadmap

This is the order that makes the research actionable.

### Stage 1 — Build visual and motion literacy

Learn:
- hierarchy and composition,
- typography and type scale,
- spacing systems,
- colour and contrast,
- image direction,
- timing and easing,
- transitions and microinteractions.

Deliverable: recreate one static hero and one simple DOM-based transition without 3D.

### Stage 2 — Learn the browser rendering fundamentals

Learn:
- HTML/CSS layout,
- responsive design,
- DOM events,
- requestAnimationFrame,
- transforms and compositing,
- browser performance profiling,
- accessibility fundamentals.

Deliverable: a responsive portfolio page with a well-designed navigation system and no canvas.

### Stage 3 — GSAP and scroll choreography

Learn:
- tweens,
- timelines,
- stagger,
- labels,
- ScrollTrigger,
- pinning,
- scrub,
- matchMedia,
- reduced-motion alternatives.

Deliverable: a three-chapter editorial page with one controlled scroll sequence.

### Stage 4 — Three.js fundamentals

Learn:
- scene, camera, renderer,
- geometry, material and lights,
- textures and UVs,
- GLTF loading,
- raycasting,
- animation mixers,
- responsive camera and renderer sizing.

Deliverable: one interactive product model with pointer rotation and a clean fallback.

### Stage 5 — Shader and interaction craft

Learn:
- vertex/fragment shader roles,
- UV coordinates,
- uniforms,
- displacement,
- noise,
- image-plane transitions,
- pointer velocity,
- scroll progress.

Deliverable: one custom image transition that is driven by a clear user action.

### Stage 6 — Production quality

Learn:
- asset compression,
- texture budgets,
- instancing,
- lazy loading,
- code splitting,
- device capability checks,
- WebGPU/WebGL fallback,
- mobile adaptation,
- reduced motion,
- real-device profiling.

Deliverable: a polished project that remains usable on a mid-range mobile device.

---

## 8. Cross-verification and source register

The following sources support the factual statements in this dossier. Prefer the official Awwwards pages and primary technical documentation when validating a claim.

### Awwwards and award archive

1. Awwwards Site of the Day archive:  
   https://www.awwwards.com/websites/sites_of_the_day/
2. Awwwards Site of the Month:  
   https://www.awwwards.com/websites/sites_of_the_month/
3. Awwwards Site of the Year:  
   https://www.awwwards.com/websites/sites_of_the_year/
4. Awwwards Annual Awards:  
   https://www.awwwards.com/annual-awards/
5. Independent SOTD archive index, updated 28 October 2026:  
   https://esirop.github.io/awwwards-sotd-index/
6. Archive index source repository:  
   https://github.com/ESirop/awwwards-sotd-index

### Project and award references

7. Lando Norris live site: https://landonorris.com/
8. Lando Norris Awwwards profile: https://www.awwwards.com/sites/lando-norris
9. Messenger live site: https://messenger.abeto.co/
10. Messenger project/technical reference: https://rickcreates.com/design/r/2025-11-10-messenger
11. Bruno Simon live site: https://bruno-simon.com/
12. Bruno Simon Awwwards profile: https://www.awwwards.com/sites/brunos-portfolio
13. Bruno Simon project reference and stack notes: https://rickcreates.com/design/r/2026-01-21-brunos-portfolio
14. Oryzo AI live site: https://oryzo.ai/
15. Oryzo AI Awwwards profile: https://www.awwwards.com/sites/oryzo-ai
16. Floema live site: https://floema.com/
17. Floema Awwwards profile: https://www.awwwards.com/sites/floema
18. GQ & AP project profile: https://www.awwwards.com/sites/gq-ap-the-extraordinary-lab
19. 21 Hrs On The Moon profile: https://www.awwwards.com/sites/21-hrs-on-the-moon
20. Vectr profile: https://www.awwwards.com/sites/vectr
21. MONOLOG live site: https://monolog.studio/
22. MONOLOG profile: https://www.awwwards.com/sites/monolog
23. Indigo Laboratory profile: https://www.awwwards.com/sites/indigo-laboratory

### Technical references

24. Three.js documentation: https://threejs.org/docs/
25. Three.js WebGLRenderer: https://threejs.org/docs/pages/WebGLRenderer
26. Three.js WebGPURenderer manual: https://threejs.org/manual/pages/webgpurenderer
27. Chrome guidance on large-scene rendering and WebGPU fallbacks:  
    https://developer.chrome.com/docs/modern-web-guidance/guides/performance/large-scene-rendering
28. GSAP documentation: https://gsap.com/docs/
29. Lenis repository: https://github.com/darkroomengineering/lenis
30. Curtains.js official site: https://www.curtainsjs.com/

### Secondary research used cautiously

31. A 2026 survey of award-winning site payloads and technology:  
    https://dappasol.com/guides/award-winning-websites/
32. A 2026 sweep of Awwwards projects and mechanics:  
    https://github.com/coroboros/research/blob/main/articles/award-winning-websites-2025-2030/winners/awwwards-2026-winners.md
33. A technical stack survey of award-winning sites:  
    https://exhibita.design/stack.html
34. A mechanics reference for recent award winners:  
    https://github.com/owenisas/awwwards-web-design

Secondary sources are leads, not substitutes for the Awwwards profile, live site or the developer's own explanation. Exact asset sizes, framework versions and score details should be rechecked before relying on them.

---

## 9. Verification ledger

| Claim | Current status | Next verification |
|---|---|---|
| Awwwards has Day / Month / Year award sections | Verified on official navigation | Recheck live archive |
| Awwwards exposes category, tag and technology filters | Verified on official Site of the Day page | Record every filter group in browser |
| 2025 Site of the Year = Lando Norris | Supported by award references | Confirm on official annual winners page |
| 2025 Developer Site of the Year = Messenger | Supported by award references | Confirm on official annual winners page |
| 2026 monthly winners Jan–Oct | Supported by current secondary archive snapshot | Verify each against official monthly archive |
| Bruno Simon uses Three.js and TSL | Stated on creator's live site | Inspect current source/runtime |
| Bruno Simon source and Blender files are public | Stated on creator's live site | Follow the creator's GitHub link |
| Messenger uses Three.js / three-mesh-bvh / WASM | Supported by developer-oriented reference | Inspect making-of/source if available |
| Lando Norris uses WebGL / GSAP / 3D | Supported by award tags and case references | Verify loaded scripts and runtime |
| Oryzo uses WebGL / GSAP / Three.js | Supported by award tags and project references | Inspect actual scene/runtime |
| Floema uses Nuxt / GSAP / WebGL / 3D | Supported by award tags and project references | Inspect actual scene/runtime |
| GQ & AP is a playable WebGL game | Supported by project description/tags | Open profile-linked site and play |
| 21 Hrs uses a 3D/WebGL lunar experience | Supported by project tags/description | Open and test live experience |
| Vectr combines Astro and Three.js | Supported by project tags | Inspect build/runtime |
| Indigo uses Curtains.js | Supported by technology tag | Inspect image-plane shader implementation |
| MONOLOG uses GSAP / Three.js / Webflow | Reported in research sweep | Confirm exact profile and current runtime |
| Ten interactive screenshot sets captured | **Not done** | Requires browser-enabled screenshot session |
| Full live interaction walkthrough completed | **Not done** | Requires browser-enabled interactive session |

---

## 10. Instructions to the next AI agent

**Do not treat this document as a replacement for opening the websites.**

Any AI, coding agent or researcher using this file must:

1. Open the Awwwards archive itself.
2. Read the Site of the Day, Site of the Month and Site of the Year sections.
3. Verify award status and credits on the official project profiles.
4. Open every live website through the official profile link.
5. Scroll through the full experience, not just the hero.
6. Test all meaningful interactions.
7. Capture real screenshots of the best sections and interaction states.
8. Inspect the actual browser runtime and source/network evidence where permitted.
9. Cross-check technical claims against developer credits, source code, case studies and official library documentation.
10. Update this file with evidence, screenshot references, dates and corrections.
11. Mark unsupported claims as unknown rather than inventing details.
12. Preserve the difference between the awarded version and the current live version.

**The next agent must fill its own context by independently opening and studying the referenced websites. Reading this file alone is not completion.**

---

## Final research conclusion

The most reusable lesson across these projects is not a specific library. It is the relationship between **concept, visual system, interaction, content and engineering**.

- Lando Norris demonstrates a strong brand metaphor and cinematic pacing.
- Messenger demonstrates a complete, tightly scoped playable world.
- Bruno Simon demonstrates a world that doubles as navigation and a transparent creator-led technical process.
- Oryzo demonstrates concept-led satire and product storytelling.
- Floema demonstrates immersive product presentation without abandoning business information.
- GQ & AP demonstrates a game as a campaign interaction.
- 21 Hrs On The Moon demonstrates spatial storytelling as a research target.
- Vectr demonstrates the possibility of combining content-first architecture with targeted 3D.
- MONOLOG demonstrates the need to keep a studio's service and contact information legible.
- Indigo Laboratory demonstrates a reason to investigate focused shader tooling such as Curtains.js.

The goal is not to reproduce these websites pixel-for-pixel. It is to understand the decisions behind them and then build an original experience with comparable clarity, control, technical quality and personality.
