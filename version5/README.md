# 3D Design Studio v1.2.1

Root is latest. Snapshots: version2/ = v1.0, version3/ = v1.1, version4/ = v1.2. The ten v1.2 root files were preserved before root changes. GitHub's editor normalized some line endings/trailing newlines; version4 engine subsequently received snapshot-only autosave keys so opening it does not overwrite the live v1.2 project. Vendored Three.js/font and their licenses remain local; no external character assets or GLB imports.

## v1.2.1 — smooth stylized characters

- Continuous skinned rounded-tube limbs now have rounded caps, smoothly interpolated radii and a wider elbow/knee blend zone. Existing FK, gait and limited IK bindings are retained.
- Spline-sampled curved torso and garment profiles replace the abrupt shoulder/chest profile bands. Matching rounded shirt sleeves cover exposed shoulder patches; cuffs/neck/caps are rounded lathe shapes.
- Coincident-position normals are averaged at seams/poles. The existing sculpted face and descriptor controls remain; hands/feet stay rounded ellipsoid forms rather than box geometry.
- High uses 48x32 face segments, 24 longitudinal/16 radial limb segments plus rounded caps, and 32x24 torso sampling. Lite uses 16x12 face, 14x10 limbs plus caps and 16x12 torso sampling; small ellipsoid detail budgets are reduced. No subdivision/asset downloads are required.
- Root project version is 1.2.1; 1.0/1.1/1.2 JSON remains accepted. Character presets are still parameter-based with no format migration. Live autosave stays 3dds-project-v12. Version4 uses 3dds-project-v12-snapshot-v4 (and an isolated legacy migration key).
- Entry point requests studio.js?v=1.2.1. Service-worker cache is scope-qualified v1.2.1; deletion is limited to version caches belonging to the exact scope, not nested snapshot scopes.

### Verification on December 9, 2026

Live root reported v1.2.1 and the versioned engine returned HTTP 200 matching the committed source. Actual exported 1280x720 PNG closeups of face, torso, elbow and legs were inspected, not the browser's black WebGL screenshot. Preserved v1.1/v1.2 torso PNGs show the old abrupt chest band; the new silhouette is visibly more curved. Separate sleeve/torso, wrist and hip boundaries are still visible.

Two-character scene (man in shirt + female in kurta/head covering, no extra props/effects), counted from mesh geometry including ground: High 39,642 triangles (18,938 + 20,702 characters); Lite 10,886 (5,192 + 5,692). This tested High scene is below 60k. Lite is approximately 0.9k above a strict 10k two-character target, but individual character geometry is below the earlier tested Lite models. Arbitrary props, text, accessories and effects can raise totals; these are not universal caps or FPS promises.

All 14 design controls changed descriptors/geometry or transforms. A character preset saved by the v1.2 snapshot loaded with its design values intact. Programmatic hand/foot IK solver tests reduced target error; Reset Pose cleared rotations, ten keyframes were accepted, and High/Lite switching produced no captured app errors. Short walk and run WebM exports played continuously without blank/frozen frames. Motion still exposes joint/garment boundaries; not every seam is eliminated.

An actual 320px iframe had no document horizontal overflow and retained the phone dock's 44px-high controls. This is a browser layout check, not physical Galaxy J7 Prime/Redmi 8 performance certification. Snapshot v1.0/v1.1/v1.2 entry and engine URLs returned HTTP 200 and opened their version labels; snapshot storage keys do not use live v1.2 autosave. Opening v1.1/v1.2 left the live autosave unchanged.

### Honest limitations

Smooth stylized, not photorealistic or a VRoid-quality imported rig. Nose/hair/collar silhouettes can still look faceted. Meshes are not welded into one anatomical surface: shoulder sleeves can pinch/intersect, wrist/hip/garment joins remain, and extreme poses/proportions can overlap. No cloth/hair physics, facial animation or full-body collision/IK. GLB import remains a future v1.3 idea, not part of this release.

The retained editing features remain in the engine, but this pass was not an exhaustive regression of every prop/material/outliner operation, every keyframe/camera/export combination, offline flight-mode behavior, pointer-driven IK gesture, or old Android FPS. Keep portable JSON backups.

## Retained v1.2 editing studio

- Direct viewport Move / Rotate / Scale: world-axis arrows, rings, 44px drag targets, tap selection, frame selected, keyboard arrows and numeric XYZ transforms. Empty-canvas drag still orbits.
- Editable primitive dimensions/radius/segments; Lite caps segments at 16. Compound prop dimensions, separate part scaling and per-part color/metalness/roughness/pattern slots.
- Character proportions: shoulder width, torso length/width, arm/leg length/thickness; jaw/nose/eyes/eye spacing/brow, hair volume and beard length. Original height/build, colors, garments and starter presets remain.
- Joint overlay: tap to select, drag FK, numeric/slider rotations and Reset Pose. High includes a limited camera-plane CCD target-drag slice for hands/feet; Lite retains FK.
- Personal localStorage library (40 assets): named character presets, objects/groups and full scenes, Load/Rename/Delete. Characters retain design/pose/transforms; scenes retain camera and keys. JSON remains the portable backup.
- Existing two-character studio, pose library, timeline (10 keys), walk/run cycles, props/text, weather/textures/backdrop, outliner operations, grid/snap, undo/redo, camera motions, aspect guides, PNG/WebM exports, JSON/autosave and High/Lite remain in the engine.

### Controls and limits

Select an object, choose Move/Rotate/Scale and drag an axis handle. Use Shape/Parts for dimensions and material slots. Select a character before body/face edits. Save character preset uses the asset-name field; loading replaces the selected character and still limits the scene to two characters. Rename uses the same name field. Save object/group saves the outliner selection. Scene Load replaces the current scene (Undo available).

Procedural parametric editing, not arbitrary mesh sculpting/topology editing. IK is a small unconstrained two-bone CCD slice, not a full-body rig or collision system. Extreme proportions/poses can overlap garments. Editing a beveled-box primitive currently rebuilds a plain segmented box. Hair/beard controls scale the chosen generated style, not individual strands. In-place walk/run still has treadmill/world-foot-glide: no world-space foot-lock or root travel improvement is claimed. No GLB import, facial animation rig, lip-sync, cloth/hair physics or transparent video. Local storage is per browser and may be cleared; export JSON backups. Hardware performance on actual Galaxy J7 Prime/Redmi 8 requires device testing; Lite is bounded/simplified but no hardware benchmark is claimed.

## Previous v1.1 documentation (historical)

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
