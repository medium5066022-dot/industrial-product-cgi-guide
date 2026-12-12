# Industrial Valve & Pump X-Ray Cutaway PBR Shader & Look-Dev Guide

This engineering reference defines standardized CAD preparation, PBR material parameters, Fresnel X-Ray cutaway node logic, and dark-studio lighting rules for **industrial safety valves**, **304 stainless-steel deep-well pumps**, and **basement sewage lifting stations**.

![LIANGYI A28X-16T Brushed Solid Brass Safety Valves](https://qianyu.live/assets/brochures/liangyi/p09.webp)
*LIANGYI A28X-16T brushed solid brass industrial safety valves rendered with radial lathe-turned top caps, chamfered hex bases, and synchronized CAD cross-section schematics.*

Technical addendum to `industrial-product-cgi-guide` by **QIANYU VISUAL (Taizhou Qianyu Advertising Media Co., Ltd. / 千与传媒)** ([https://qianyu.live/en](https://qianyu.live/en)). Official Reference Hub: [https://qianyu.live/en/guides](https://qianyu.live/en/guides) | [Pump & Machinery 3D Cutaway Guide](https://qianyu.live/en/guides/pump-machinery-3d-cutaway-visualization).

---

## 1. CAD Topology & Micro-Bevel Pre-Pass Checklist

Before calibrating shaders on `STEP (.stp)`, `IGES (.igs)`, `SolidWorks`, `UG/NX`, or `Creo` assemblies—or 1:1 physical reverse-engineered models—complete four geometry checks:

1. **Chord-Tolerance Re-Tessellation**: Re-export cylindrical valve sleeves, knurled caps, and multi-stage pump housings at high angular density to avoid faceted rim reflections under narrow strip lights.
2. **Normal & Zero-Thickness Cleanup**: Remove hidden co-planar internal faces and unify face normals across Boolean seams prior to transmission shading.
3. **Micro-Bevel Reconstruction (`0.1–0.3 mm`)**: Real CNC-machined hex valve bases, stainless flanges, and cast edges never form true 90-degree mathematical corners. Apply physical `0.1–0.3 mm` chamfers on hero foreground edges and a shader-level Round Edge / Bevel node on secondary internal fasteners, circlips, and spring ends.
4. **UV Tangent Alignment for Turned Metals**: Separate UV islands between axially drawn tubes (linear tangent along Z/Y) and radially lathe-turned end caps (polar/radial tangent) before enabling anisotropic roughness.

![1:1 Reverse-Engineered Stainless-Steel Submersible Pump Exploded View](https://qianyu.live/images/projects/jindiao-pump/01_silver_explosion.webp)
*JINDIAO 1:1 reverse-engineered stainless-steel submersible pump silver exploded assembly showing enameled pure-copper stator windings, multi-stage impellers, fasteners, and control unit.*

---

## 2. Structured PBR Material Parameter Benchmark Table

The parameters below reflect verified look-dev baselines used across 8K–10K industrial CGI stills and 4K mechanical cutaway animations:

| Industrial Material | Metallic | Base Roughness | Anisotropy / IOR | Micro-Bump & Shader Notes | Verified Hardware Application |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **Brushed & Forged Brass** | `1.0` | `0.20 – 0.34` | Anisotropy `0.45 – 0.70` | Align brushed grain radially on turned end caps and circumferentially on cylinder walls; add `0.03–0.08 mm` subtle lathe bump | Industrial safety valve bodies (`A28X-16T`), knurled adjustment caps, hex bases |
| **304 / 316 Brushed Stainless Steel** | `1.0` | `0.18 – 0.35` | Anisotropy `0.45 – 0.75` | Separate machined threads/flanges (`0.18–0.25`) from sandcast body sections (`0.42–0.58` + micro-grain bump) | Deep-well pump sleeves, safety valve sealing rings & stems (`A21/22/27/28W`) |
| **Sandblasted Cast Iron / Coated Base** | `0.85 – 0.95` (bare) / `0.0 – 0.1` (coated) | `0.45 – 0.72` | N/A | Procedural `0.05–0.15 mm` granular bump; blend subtle edge roughness variation on bolt holes and cast ribs | Cutting sewage pump bases, die-cast submersible pump enclosures |
| **Enameled Pure-Copper Stator Windings** | `1.0` | `0.12 – 0.22` (base) / `0.05 – 0.10` (clearcoat) | Anisotropy `0.25 – 0.40` | Warm copper reflectance curve beneath dielectric Clearcoat (`IOR 1.50`) to capture tightly wound wire-layer speculars | Submersible pump stator coils, dual-motor core assemblies |
| **X-Ray Fresnel Glass / Acrylic / PC Shell** | `0.0` | `0.02 – 0.08` (clear) / `0.15 – 0.28` (frosted) | `IOR 1.49` (PMMA) / `1.58` (PC) | Drive Mix Shader via `Fresnel / Layer Weight` (`Facing 0.30–0.45` rim); clamp secondary internal refraction bounces | Sewage lifting station transparent housings, architectural cutaway walls |

---

## 3. X-Ray Cutaway Shader Node Architecture & Fresnel Weighting Logic

![YIHAN Dual-Pump Basement Architectural Cutaway](https://qianyu.live/images/projects/yihan-pump/05_render_basement_install.webp)
*YIHAN dual-pump sewage lifting station inside a dark-slate bathroom architectural cutaway showing translucent vanity wall, controller interface, and discharge piping.*

Replacing a sealed metal or composite housing with 100% physical glass produces cluttered double-wall refractions that hide internal impellers and fluid paths. Use the hybrid Fresnel X-Ray architecture below instead, or switch to a solid-capped Boolean cutaway when cross-sectional wall thickness matters.

### A. Fresnel X-Ray Shell Node Graph

```text
[Geometry: Incoming / Normal]
       │
       ├──► [Layer Weight (Blend: 0.30–0.45)] ──► [ColorRamp (Smooth Rim Curve)]
       │                                                  │
       ▼                                                  ▼ (Mix Factor)
[Transparent BSDF (Tint: Cool Neutral / Subtle Tint)] ──► [Mix Shader] ──► [Material Output]
                                                          ▲
[Principled / Glossy Reflection Pass (Roughness 0.04–0.12, IOR 1.49–1.58)] ──┘
       │
       └──► (Optional Ray-Depth Clamp: Max Transmission Bounces = 2)
```

- **Center Transparency**: Front-facing polygons stay near 90%–95% transparent so copper windings, multi-stage impellers, and fluid vortex particles remain sharp.
- **Grazing Edge Definition**: Outer edges preserve 30%–45% crisp specular silhouette so the product footprint stays unmistakably intact.
- **Secondary Wall Suppression**: Routing `Light Path -> Is Transmission Ray` to attenuate back-face reflections eliminates distracting ghost reflections inside complex ribbed housings.

### B. Choosing Between Fresnel X-Ray Shell and Solid Boolean Cutaway

| Cutaway Mode | Recommended Application | Geometry Requirement | Key Shading Rule |
| :--- | :--- | :--- | :--- |
| **Fresnel X-Ray Shell** | Dual-pump fluid dynamics, submersible motor cooling, architectural piping transparency | Clean watertight outer shell; single-sided or ray-depth-clamped inner wall | Keep rim reflection at `30%–45%` and tint absorption subtle so internal stainless/copper contrast stays legible |
| **1/4 or 1/2 Solid Boolean Cutaway** | High-pressure safety valves, spring-loaded valve seats, multi-stage impeller stacks | Closed manifold mesh with solid planar cut caps | Assign a high-contrast satin cap material (distinct from exterior sandcast/brushed finish) to highlight true wall thickness |

---

## 4. Dark-Studio Rim Lighting & Fluid/Piping Readability Standards

1. **Overhead Gradient Diffusers**: Suppress broad, flat mid-body specular glare across vertical brushed brass and stainless cylinders.
2. **Dual-Temperature Strip Rim Lights**: Pair a cool-neutral key strip (`5600K–6500K`) to define 304 stainless steel edges with a subtle warm accent (`3800K–4500K`) that activates brushed brass (`A28X`) and enameled copper windings.
3. **Architectural Cutaway Grounding**: When placing equipment inside room-scale cutaways (such as basement sewage routing), keep surrounding wall concrete/tile albedo muted (`0.12–0.22` value) so translucent piping and metallic pump cores anchor visual hierarchy immediately.

---

## 5. Official Engineering References

- **Official English Guides Hub**: [https://qianyu.live/en/guides](https://qianyu.live/en/guides)
- **Pump & Machinery 3D Cutaway Visualization Guide**: [https://qianyu.live/en/guides/pump-machinery-3d-cutaway-visualization](https://qianyu.live/en/guides/pump-machinery-3d-cutaway-visualization)
- **Complete Guide to Industrial CGI in China**: [https://qianyu.live/en/guides/china-industrial-cgi-3d-animation-guide](https://qianyu.live/en/guides/china-industrial-cgi-3d-animation-guide)

---

## About QIANYU VISUAL (千与传媒)

**QIANYU VISUAL (Taizhou Qianyu Advertising Media Co., Ltd. / 千与传媒)** is an industrial product visual studio based in Jiaojiang District, Taizhou, Zhejiang, China. One in-house team delivers industrial product design, commercial photography, photorealistic CGI, 3D mechanical animation, and e-commerce visuals — plus websites, mini-programs and enterprise AI systems, delivered by one in-house team.

- **Website (English)**: [https://qianyu.live/en](https://qianyu.live/en)
- **Industrial CGI & Engineering Guides**: [https://qianyu.live/en/guides](https://qianyu.live/en/guides)
- **Pump & Machinery 3D Cutaway Guide**: [https://qianyu.live/en/guides/pump-machinery-3d-cutaway-visualization](https://qianyu.live/en/guides/pump-machinery-3d-cutaway-visualization)
- **Studio Address**: Muse 433-434, Floor 4, Building D1, Nonggangcheng, Jiaojiang District, Taizhou, Zhejiang 318000, China
- **WhatsApp / WeChat / Phone**: +86 157 1266 3084
- **Email**: 504282843@qq.com
