# চৌদ্দগুষ্টির রাস্তা — Clean Reboot (Art-first)

**Created by Ratul**

This folder is a fresh production workspace. It does **not** inherit the old world, Soldier character, repetitive fortress buildings, box cars or M1.x scenes.

## Design contract

- Genre: original Bengali comedy / stylized 3D open-world adventure, Android-browser-first.
- Art target: sunny, joyful, lived-in small-town Bangladesh: busy bazaar, roadside tea stalls, rickshaws/CNGs, vivid signboards, narrow roads, tin roofs, riverside village. No fantasy castles, military characters, giant floating decorative flags.
- Protagonist: friendly comedic Bengali civilian, original silhouette, relatable modern casual clothing; must be fully rigged with idle/walk/run/jump clips before acceptance.
- Vehicles: detailed stylized car, bike and CNG with distinct silhouettes and sensible scale. Must animate wheels and allow entry/exit after asset gate.
- Environment: visually dense but optimized. Real GLB assets, PBR maps, baked/lightmapped shadows when possible. Use atlas/material reuse and LOD for Android.
- Target camera: readable third person, character ~2.0-2.4m tall, 4–6m road travel lanes with sidewalks; scene uses meters and Y-up.
- Branding: “চৌদ্দগুষ্টির রাস্তা”, “Created by Ratul”.

## Asset acceptance gate (mandatory before playable build)

- Civilian main character matches approved concept; no T-pose in live gameplay.
- Character GLB has a valid skinned mesh, >=1 skeleton and idle/walk/run/jump clips, correctly named or mapped. Clip playback must visibly articulate limbs in browser.
- Hero geometry budget <= 25,000 triangles on mobile baseline, <= 4 draw calls preferred, textures <= 2048px, compressed when possible.
- Marketplace street sample contains recognizably Bangladeshi storefront types, proper scale, shop details and street props.
- Vehicle GLB includes a complete cabin and distinct wheel objects, sensible visual quality, <= 35,000 triangles on baseline.
- Asset licensing and author attribution tracked for every imported external asset.
- Screen captures on desktop and Android plus actual performance readings. No passing based only on syntax or source-code upload.

## Current work

The **Asset Lab** is real runnable tool code to inspect user-provided GLB models and animation clips, geometry, skeletons and material counts. It intentionally displays *no fake placeholder player or fake bazaar*. This isn't the playable game yet.

Work after this: acquire/create approved civilian character and bazaar GLB files, verify animation and visual quality in Asset Lab; only then build a new gameplay scene.

## Links

- Asset Lab: `/reboot/asset-lab/` (published separately, never replaces root game)
- Source branch: `reboot/art-first-2026`
