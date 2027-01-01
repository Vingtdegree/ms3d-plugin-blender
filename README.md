Import/Export MS3D plugin addon (MilkShape 3D) for/pour Blender 2.80+

MilkShape 3D (.ms3d) importer/exporter for Blender 2.80+

Import and export of MilkShape3D MS3D files (conforms to MilkShape3D v1.8.4).

- Author of the Blender 2.80+ port: Sylvain Favron (2026)
- Based on io_scene_ms3d by Alexander Nussbaumer (2011-2022)
- License: GNU General Public License v2 or later (GPL-2.0-or-later)

Copyright (c) 2011-2022 Alexander Nussbaumer, Copyright (c) 2026 Sylvain Favron

This program is free software: you can redistribute it and/or modify it
under the terms of the GNU General Public License as published by the
Free Software Foundation, either version 2 of the License, or (at your
option) any later version.

The complete source code is included in the files of this package.

See the LICENSE file for the full text of the GNU General Public License.

The LICENSE file is reproduced verbatim from the official GPL v2
text published by the Free Software Foundation. You can check it against
the canonical version at:
https://www.gnu.org/licenses/old-licenses/gpl-2.0.txt

****************************************

Disclaimer

This add-on is provided "as is", without warranty of any kind, express or implied. The author is not liable for any damage, data loss, or issue arising from the use of this software. Since the source code is fully visible and the project is published under the GPL-2.0-or-later license, users are free to inspect, modify, and redistribute it. Use at your own risk.

**********************************
***********Important:************
**********************************

If you already have the original io_scene_ms3d add-on
installed (the 2011 version for Blender 2.6x/2.79), uninstall it first
before installing this port. The two share the same add-on name, and
having both installed at the same time can cause conflicts.

****************************************

Port to Blender 2.80+: Challenges encountered

The original plugin by Alexander Nussbaumer (2011) was written for
Blender 2.6x/2.79. Porting it to Blender 2.80 and later required
handling API breaking changes accumulated over more than 10 years of
Blender development.

The list below was compiled from the official Blender Python API release notes,
with a few entries (notably for 2.80) coming from other online sources that
were not verified line by line; treat it as indicative rather than exhaustive.

Blender 2.80 (major overhaul):

bpy.data.groups removed -> replaced by collections ("Group to Collection")
Scene.objects.active -> ViewLayer.objects.active
Object.select() -> Object.select_set() / select_get()
Object.is_visible() removed -> Object.visible_get(view_layer=...)
bpy.utils.register_module() removed -> explicit class registration
Object.to_mesh() API changed -> evaluated_get() + to_mesh(preserve_all_data_layers, depsgraph)
Matrix multiplication: * -> @ (PEP 465)
Keyword-only arguments: all optional arguments must be passed as keywords



Blender 3.2:

Context.temp_override() replaces the legacy context override dictionary
Passing the context to operators as a dictionary is deprecated



Blender 4.0:

Principled BSDF: Specular -> Specular IOR Level
Principled BSDF: Specular Tint changed from float to color
Principled BSDF: Emission -> Emission Color (with a new Emission Strength)
Legacy context override argument to bpy.ops removed -> use context.temp_override()
Mesh.calc_normals removed (no longer needed)
bmesh_from_object / BVHTree.FromObject now require an evaluated depsgraph



Blender 4.1:

use_auto_smooth removed (replaced by a modifier / sharp_edge attribute)
auto_smooth_angle removed
calc_normals_split(), create_normals_split(), free_normals_split() removed
  -> replaced by Mesh.corner_normals
MeshLoop.normal is now read-only



Blender 4.2:

EEVEE Next: Material > Blend Mode replaced by Material > Render Method
  (Material.blend_method aliased to surface_render_method, deprecated)
Material > Shadow Mode replaced by Object > Visibility > Ray Visibility > Shadow
EEVEE identifier changed to BLENDER_EEVEE_NEXT
show_transparent_back -> use_transparency_overlap
use_screen_refraction -> use_raytrace_refraction



Blender 4.3:

Legacy EEVEE properties removed: Material.shadow_method,
Light.use_contact_shadow and related contact shadow settings,
Scene.use_bloom and the other Bloom properties, Scene.sss_*,
Scene.gi_*, Scene.use_ssr_* and other legacy EEVEE settings



Blender 4.4 (legacy Action API deprecated; removed in 5.0):

Action.fcurves, action.groups and action.id_root become
"backward-compatible legacy API", removed in Blender 5.0
  action.fcurves -> action.layers.strips.channelbag(action.slots).fcurves
Video Sequencer: bpy.types.Sequence renamed to bpy.types.Strip
  (context.sequences -> context.strips, etc.)



Blender 5.0:

The legacy Action API has been removed: action.fcurves, action.groups
and action.id_root no longer exist -> read F-Curves through channelbags
  (layer -> strip -> channelbag, one per action slot)
bpy_extras.anim_utils provides action_ensure_channelbag_for_slot(action, slot)
  and channelbag.fcurves.ensure()
Material.use_nodes deprecated (always True, removal planned in 6.0)
EEVEE render engine identifier changed from BLENDER_EEVEE_NEXT to BLENDER_EEVEE


Sources: official Blender Python API release notes
(developer.blender.org/docs/release_notes/), consulted for each version above.


Practical consequence: Each breaking change required a dedicated helper (_set_attr_safe, _ms3d_action_fcurves, _ms3d_get_action_fcurves, _ms3d_bind_action_slot, _mode_set_safe, _run_with_override, etc.) with cascading fallbacks so that the same code works across the entire 2.80 → 5.0 range without modification.

******************************

Installation

> **Note:** This is a **Legacy** add-on (single-file `.py` add-on, installed from a
> ZIP or `.py` file rather than from the Blender extensions platform).

1. Download the ZIP file. Do **not** extract it, except if you want to see the codes and content. The zip file is what you need to install this plugin, because it have the things needed to install this Addon.
3. Open **Blender**.
4. In the top menu bar, go to **Edit ▸ Preferences**.
5. Open the **Add-ons** tab.
6. **Check that no Milkshape3D add-on is already installed.** Having two versions
   of the Milkshape3D add-on enabled at the same time can cause a conflict. If one
   is present, disable or remove it first.
7. Install the add-on. Depending on your Blender version, you will see one of:
   - an **Install Add-on...** button at the top of the Add-ons tab — click it and
     select the ZIP file you downloaded; or
   - a small **dropdown arrow (⌄)** button next to the search field — click it to
     open a menu, then choose **Install from Disk...** (or a similar entry) and
     select the ZIP file.
8. Once installed, the add-on may be enabled automatically. If it is not, tick the
   checkbox next to its name in the list to enable it.

Uninstallation

Depending on your Blender version:

- In some versions, find the add-on in the add-ons list and expand its details
  with the arrow next to its name. An **Uninstall** button should then appear.
- In other versions, click **Get Extensions** (or the extensions menu), open the
  list of installable extensions and pick the corresponding add-on, then remove it
  from there.
  
******************************

Sole Developer of the port

This package is a continuation of the original io_scene_ms3d add-on by Alexander Nussbaumer. I am the sole developer of the Blender 2.80+ port: the compatibility layer, the API migration work, the bug fixes, and the restructuring needed for Blender 2.80 through 5.0 are mine, written on top of the original codebase, which remains under its original copyright.

The work involved carefully tracing how each file references, imports, and depends on the others, and ensuring that every cross-file interaction remained consistent across the entire codebase. On top of that, every breaking API change in Blender (from 2.80 through 5.0) had to be identified, understood, and handled with dedicated compatibility helpers so that the same codebase works across all supported versions without modification.

******************************

Maintenance notice

I do not plan to maintain or update this plugin long-term. The reasons are the cumulative complexity of the Blender ecosystem across versions:

Breaking API changes between every Blender release (2.80 → 5.0+), requiring dedicated compatibility helpers for each one

Shape modeling: the way Blender handles geometry, subdivision, and surface representation changes between versions

Lighting and shading: the Principled BSDF node tree has been modified multiple times (specular, emission, alpha), and the interaction between lights, materials and textures evolves with each renderer update (EEVEE → EEVEE Next)

Armatures: bone matrices, pose channels, and the slotted action system have been restructured across versions

Animation: F-Curve storage migrated from a flat collection to a layered channelbag system, with deprecation and removal spanning three major versions

Advanced simulation effects: weight distribution, cloth elasticity, wind, fire, smoke, and other physics modifiers each have their own API surface that can change independently

Keeping a single codebase compatible with all of this across the entire 2.80+ range is a continuous effort that I am not in a position to sustain.

On top of the technical complexity, there are practical constraints: the cost of the hardware required to run the various tools and resources involved in testing, and the limited amount of time I have available to dedicate to this project.

Known state of the port: this port has not been tested against every Blender version in the 2.80 → 5.0 range, so bugs and version-specific issues may still remain.

Compatibility testing is still to be done, and may or may not be carried out later, depending on available time and hardware.

As stated in the Disclaimer above, this add-on is provided "as is", without warranty of any kind; use it at your own risk.

This plugin was created mainly for people who want to build their own 3D models in Blender and import them into FPM Editor. It makes it possible to bring those custom 3D models into Future Pinball.

— Sylvain Favron

Writing assistance: AI was used to help formulate parts of this text.
