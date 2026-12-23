SINH NHAT VY — BUILD 2/8
=======================

BUILD 2 adds the one-story house, yard, locked shed, neighboring houses and night sky to the BUILD 1 foundation.

NEW FILES
---------
js/world/HouseWorld.js          Main house, room layout, doors, windows, switches, lights, furniture, collisions, yard and 20 m boundary.
js/world/HouseFurnishings.js    Toon materials and reusable furniture builders.
js/world/NightSky.js            Aurora shader, stars, moon and dark-yard fireflies.

UPDATED FILES
-------------
js/modules/moduleList.js        Loads NightSky and HouseWorld instead of the BUILD 1 test room.
README.txt                      This build note.
STATE-CARD.txt                  Updated project source of truth.

All BUILD 1 core modules, UI, controls, configuration, audio and HTML entry point are preserved. TestRoom.js remains in the repository but is no longer loaded. No new library or build step was added. Three.js remains pinned at 0.188.0 in the existing import map.

WORLD CONTENT
-------------
- Living room, kitchen, two bedrooms, toilet and bathroom.
- Furnished rooms with wood, tile, fabric, trim, handles, switches and soft toon materials.
- Seven hinged doors; one living/kitchen passage starts open to keep the BUILD 1 spawn clear.
- Four openable windows on the side walls.
- Six lamp fixtures with individual switches. Four use low-range point lights; bathroom/toilet fixtures use emissive-only lighting to limit real lights.
- Four ceiling fans and four wall-mounted air conditioners.
- Backyard storage shed is locked and shows a Vietnamese message when inspected.
- Neighboring houses, low-poly trees, path, porch and garden.
- Aurora shader, 520 stars, moon and fireflies placed in the unlit rear garden.
- Soft radial movement slowdown begins at 18.4 m and caps movement at 20 m from the house origin.
- Furniture and wall segments use the BUILD 1 AABB collision registry.

PERFORMANCE DESIGN
------------------
- No external textures, models, physics packages or extra CDN dependencies.
- Toon/fabric materials are shared; most room objects use simple box/cylinder geometry.
- Four real room point lights plus ambient and moon fill. Two smaller rooms use emissive-only lamps.
- No shadow-casting lights are enabled by this world module. BUILD 1 Low graphics profile disables renderer shadow maps.
- Aurora runs in one sky shader; stars and fireflies use point clouds.

UPLOAD FROM ANDROID
-------------------
1. Download and extract sinh-nhat-vy-build-2.zip.
2. Open the existing GitHub repository. Do not create a new repository for this update.
3. Upload the contents of the extracted project folder into the repository root, preserving all directory names and letter casing.
4. GitHub may not let the Android file picker select folders. If so, upload files one folder at a time, keeping the same paths.
5. Replace js/modules/moduleList.js with the BUILD 2 version. Add the two new files under js/world/.
6. Keep .nojekyll at the repository root. Do not upload the ZIP itself as a replacement for the project.
7. Settings > Pages must remain Deploy from a branch, branch main, folder /(root).

TEST CHECKLIST
--------------
[ ] GitHub Pages loads the main menu without module import errors.
[ ] Start the game in landscape; the player appears in the living/kitchen passage.
[ ] Walk between the living room and kitchen.
[ ] Open and close the main door, rear door, both bedroom doors, toilet door, bathroom door and living/kitchen door.
[ ] Aim at each of the four windows and open/close it.
[ ] Aim at each of the six wall switches and verify the matching lamp changes state.
[ ] Confirm four ceiling fans rotate and four air conditioners are visible.
[ ] Visit both bedrooms, toilet and bathroom; check that furniture blocks movement where expected.
[ ] Approach the shed and verify the locked message appears.
[ ] Observe the aurora, moon, stars and fireflies in the rear yard.
[ ] Walk outward and verify movement slows near 18.4 m and stops at 20 m.
[ ] Set Graphics to Low and check for stable play on the target Android phone.

VALIDATION STATUS
-----------------
- JavaScript syntax checks: PASS for the changed modules.
- game-config.json parse: PASS (unchanged from BUILD 1).
- Relative module paths and required files: statically checked.
- ZIP integrity: checked before delivery.
- Direct WebGL runtime and Android 30 FPS: NOT VERIFIED. Headless Chromium in the build environment could not initialize EGL/WebGL. Confirm the checklist on the deployed GitHub Pages URL and the target phone.

NEXT
----
BUILD 3/8 should add character/model foundations and story-facing world interaction hooks without rebuilding the renderer or controls.
