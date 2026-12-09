# 3D Design Studio — v1.1

A focused browser-based film-design studio. Roman Urdu/Hinglish controls, smooth procedural geometry and physically based materials. This is a working v1 creative slice, not a replacement for a professional sculpting/DCC package and not scanned photorealistic humans.

## Open
https://mohdsohailbaig786-lab.github.io/3d-design-studio/

Use Chrome or Edge with WebGL enabled. No build step, account or runtime CDN. Three.js r128 is pinned locally as three.min.js (official script build, including TextGeometry and FontLoader). Font JSON is local. A service worker caches the app after a successful first online load. For local development serve this folder over HTTP; file:// cannot load the font/service worker reliably. No project content is uploaded by the app.

## Create a shot
1. Select a starter character. The default young man can be edited; add a second character if needed (two maximum).
2. Select an item in the outliner. Character controls and joint tools affect that character; material tools affect the selected prop or text.
3. Use skin/clothing, height/build, hair/head covering, and accessory controls. Accessories follow their rig parent; the sword/staff follow the right hand.
4. Add props or basic-Latin extruded text. Move, scale, yaw, mirror, duplicate or delete with the outliner tools. Group select selects props and moves them together by position delta. Snap rounds movement to quarter-unit increments.
5. Use standing/sitting/walking/wave/running and Extraordinary Poses, or rotate individual joints. Save custom poses in the browser library. Presets lift the rig when necessary to avoid below-ground geometry; extreme custom poses may need manual Move Y.
6. Add 2–10 keyframes. Each captures pose/placement of every existing scene item. Keys interpolate smoothly and loop last-to-first. Click a key to restore; right-click it to remove. Add objects before capturing keys for predictable interpolation. Style/material changes are not keyframed.
7. Choose duration, camera motion (static/orbit/dolly/crane), framing (16:9, 9:16, 1:1), lighting, weather and ground. Vignette is an artistic export overlay, not true optical depth of field.
8. Export PNG or WebM. Keep the tab open during recording. Video uses real-time canvas MediaRecorder without audio. Codec support, download behavior and dropped frames depend on the browser/device; PNG is the fallback. A download link remains in the UI if automatic download is blocked.
9. Save JSON as a portable backup. Autosave and custom poses stay in this browser only; private mode/storage limits may disable them. Imported background photos are resized and embedded in JSON. Use only photos you have rights to.

## Included tools
Smooth humanoid rig with face/ears/neck/torso/limbs/hands/feet; young man, boy, elder/beard and female/head-covering presets; six skin tones; five hair/covering styles; attachable accessories. Basic and dramatic poses include jump, flying, martial kick, boxing, dance, landing, reach, heroic point, crouch and dignified dua.

24 primitive/composed prop choices: sphere, cylinder, beveled box, cone, torus, table, chair, tree, pillar, bookshelf, house, mountain terrain, arch, dome, lantern, open book, sword, shield, lamp post, stairs, bridge, well, cart and car. All original code-generated models. Text uses Three.TextGeometry and bundled Helvetiker. Procedural wood grain, marble, brushed metal, stripes, dots and geometric Islamic patterns. Weather effects include rain, snow, dust, sparks, point fire glow and fog. Studio/day/golden-hour/starry-night environments, warm/cool/neon key and rim lighting, soft shadows in High.

## Performance
Start in Lite on old phones. Lite uses 12 radial segments, reduced particles, no shadows and pixel ratio capped at 1. High uses 32 radial segments for rounded primitives, more particles, shadows and pixel ratio capped at 2. Both use tone mapping (High ACES, Lite Reinhard). Heavy geometry, two characters, many props and 1080p recording can exceed old-phone memory/GPU budgets. Try 360p export and fewer props. Real Galaxy J7 Prime/Redmi 8 responsiveness must be tested on those devices; no frame-rate guarantee is made.

## Version snapshots
Root always contains the latest working app. Before a future major update, preserve the previous complete app under version2/ or version3/ as appropriate, with its own local scripts/assets and README noting the version. Those folders are a future snapshot convention, not extra versions already shipped. Do not edit old snapshots when updating root.

## Deliberately left for future versions
Importing custom meshes/textures (except a user's backdrop photo), facial expressions and lip-sync, hair/fur simulation, cloth physics, more than two characters, transparent video backgrounds, advanced IK/constraints, full-body unified skeletal skinning, realistic anatomy sculpting, audio tracks, multi-track editing, true depth of field, offline video encoding and physically simulated particles. Rain/fire are stylized procedural effects. Elbows and knees now use continuous two-bone skinned tubes; shoulder/hip caps overlap a continuous lathed torso. This is not a unified anatomical body mesh. Poses are artistic approximations; refine camera and joints for a final film shot.

## Third-party licenses
- three.min.js: Three.js r128, MIT, Copyright 2010–2021 Three.js Authors. Official source https://raw.githubusercontent.com/mrdoob/three.js/r128/build/three.min.js . Full notice in LICENSE-three.txt; source copyright header retained.
- helvetiker_regular.typeface.json: Helvetiker / MAGENTA Ltd 2004, MgOpen permissive font license. Full original license retained in the font metadata and LICENSE-font.txt. Official bundled Three.js font source https://raw.githubusercontent.com/mrdoob/three.js/r128/examples/fonts/helvetiker_regular.typeface.json . No external model or texture assets.
- App HTML/CSS/JavaScript and all procedural models/patterns are original for this project.

## v1.1 realism pass
Original procedural face layers (sclera/iris/pupils/brows/nose/lips/ears), preset proportions, clean/short/full beards, rounded hair and draped modest covering. Shaped shirt collar/cuffs, kurta stand collar and tapered trousers. Canvas weave on High; warm skin fill and soft procedural ground contact patches. Continuous skinned elbows/knees share existing pose controls. Timeline Chaal clips play walk/run in place, including WebM; pose keys remain usable. JSON v1.0 imports are accepted and saved as v1.1.

Snapshot version2/ preserves the complete v1.0 app at 45d3cba6d103be64103ed29bbcd6e1b71129f792 with local assets. Root is latest.

Limitations: stylized procedural humans, not photoreal scans; no cloth physics, lip sync or finger rig. Analytic two-link leg targets level the shoes and approximate a treadmill stance; there is no world-space travel foot-lock. In-place loops approximate treadmill motion; extreme poses and kurta may intersect. High contact patches are not ray-traced shadows. Lite removes weave, small facial detail and contact shadows; hardware testing on Galaxy J7 Prime / Redmi 8 is still required.
