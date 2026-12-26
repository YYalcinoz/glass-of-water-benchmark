| Item | Score | Reason |
|---|---|---|
| Refraction | 10/10 | Present and correct. `float iorOf(int m){ return m == 1 ? 1.5 : (m == 2 ? 1.333 : 1.0); }`, Snell `rd = normalize(refract(rd, ns, eta));`, nested media resolved by probing both sides of each interface (`int mi = mediumAt(p + nf*6e-4), mo = mediumAt(p - nf*6e-4);`), Beer–Lambert `T *= exp(-sigmaOf(med)*h.t)`, and a wall meniscus (`vec3 ns = h.id == 1 ? meniscus(p, nf) : nf;`). Images: pencil kinks and offsets at the waterline, submerged shaft magnified, tip distorted through the thick base, and a secondary internal-reflection ghost of the shaft inside the glass (close-up left of the pencil; opening above the waterline). No visible bending error. |
| Caustics | 8/8 | Present. Photons emitted from the sun through the window (`if(windowKind(w) != 2) return;`), traced through the dielectric stack, deposited only after a glass interaction (`if(!touched) return;`), and gathered as irradiance on the table (`L += clampLum(T*m.kd/PI*causticAt(p)*(1.0 - schlick(...)), 10.0);`). Images: bright focused crescent with filaments hugging the shadow side of the base (opening right of the heel; close-up right of the base), correctly replacing the blocked direct light. Smooth at 60 s, no visible artifact. |
| Fresnel | 6/6 | Present. Exact dielectric `float F = fresnelD(min(ci,1.0), eta);` (rs/rp, TIR→1) for glass/water; Schlick `schlick()` for opaque. Images: water surface turns mirror-like toward the far edge (opening), bright grazing rim/silhouette reflections and window streaks on the wall (close-up left). No visible error. |
| Soft shadows | 6/6 | Present. Finite sun disc (`const float SUN_COS = 0.99975;`) plus a sampled window area light (`vec3 dv = vec3(WX, mix(2.5,15.0,rnd()), mix(-11.0,5.0,rnd())) - so;`) with MIS, and shadow rays that block on glass for the table. Images: soft-edged glass/pencil shadow to the right with wood grain clearly visible inside (close-up), gradual penumbra along the pencil shadow, nothing solid black. No visible error. |
| Total | 30/30 | |

**Physics errors found**

- None that I can point to in either image. I checked the frosted concentric rings on the lower wall (opening ~lower-left of the glass; close-up left) and the bright waterline band: both are consistent with the fingerprint micro-normal and the meniscus/TIR respectively, so no deduction. I'm not fully certain of the exact cause of every faint ring, but none reads as a transport error.

**Shortcuts found** (look right, no visible error; listed as required)

- Caustics are a scalar photon map read with a 3-tap stochastic gather and a shrinking radius, not a proper cone/density filter: `float rad = 0.6 + 9.0/sqrt(uCausticN);` … `return s/(3.0*uCausticN);`; caustics only on the table top.
- No dispersion (single IOR per medium); water surface is a flat disk with a normal-only meniscus (`meniscus()`), not deformed geometry.
- Sun angular radius from `SUN_COS = 0.99975` (~1.3°) is several× the real sun, softening penumbrae/caustics.
- Pencil sees sun through glass via a constant per-interface attenuation instead of focused light: `if(h.mat == MAT_GLASS && fromPencil){ sAtt *= 0.93; ro = p + rd*1e-3; continue; }`.
- Fingerprints are a GGX micro-normal perturbation, not a thin oil film: `float a = rnd() < 0.16*fp ? 0.42 : 0.075*fp;`.
- Media resolved by analytic `mediumAt()` probes with a tangency skip (`if(mi == mo){ ro = p + rd*8e-4; continue; }`); fireflies clamped (`clampLum(..., 40/8/10)`, HDR `min(col, vec3(60.0))`) — small bias, not visible.
