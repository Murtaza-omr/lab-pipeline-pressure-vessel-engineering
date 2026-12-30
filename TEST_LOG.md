# LAB 68 — Test log / سجل الاختبار

Date: 2026-12-30 (Asia/Baghdad slot 20:00). Built and tested locally only;
publishing is handled separately. Developer: المطور مرتضى / Developer Mortada.

## Default values (hand-computed independently in Python, matched by page)

- S1 wall: hoop 62.5 MPa, longitudinal 31.25, thin von Mises 54.13,
  Lamé hoop 63.77 / radial −2.5 / longitudinal 30.64, Lamé von Mises 57.40 MPa,
  educational required t 6.477 + 3 corrosion = 9.477 mm, labelled approx.
  burst 19.216 MPa (7.69×), SF vs yield 6.19, remaining life 55.2 yr.
- S2 hydraulics: V 1.238 m/s, Re 742,723, Colebrook f 0.013480, hf 8.77 m,
  hm 0.62 m, system head 34.40 m at Q=0.35, operating point
  Qop 0.5329 m³/s at Hop 45.93 m (pump−system residual ~2×10⁻¹⁴),
  shaft power 307.8 kW, energy 6,156 kWh/day, cost $738.70/day.
- S3 surge: wave speed 1191 m/s, Joukowsky ΔP 1.477 MPa (ΔH 150.6 m),
  critical closure 8.39 s, labelled simplified effective surge 0.620 MPa,
  max pressure 3.120 MPa, hoop at max 78.0 MPa.
- S4 thermal/supports: expansion 72.0 mm, restrained stress 144 MPa,
  simplified loop leg 11.61 m, mass 478.9 kg/m, support span 24.29 m
  (min of deflection L/240 and bending-stress limit), bending 100.0 MPa.
- S5 vessel: educational shell 13.75 mm, hemi head 6.83, 2:1 ellipsoidal
  13.66, flat (labelled simplified, incl. E) 127.94 mm, volume 20.94 m³,
  steel 5,028 kg, full mass 22,830 kg, leg load 56.0 kN, leg stress
  12.44 MPa, nozzle reinforcement ratio 1.45×.
- S6 buckling: t/D 0.007, simplified long-cylinder collapse 0.151 MPa
  (SF 1.51), ring-spacing estimate 2.993 MPa (SF 29.93).
- S7 PSV/flange: P1 2.081 MPa abs, ideal choked flux 4,616 kg/m²·s,
  very simplified educational area 617 mm² (equivalent Ø 28.0 mm),
  flange hydrostatic load 829.6 kN, per-bolt 62.2 kN, bolt stress 176 MPa.
- S8 fatigue: N = 3,906,250 / 1,157,407 / 488,281, Miner damage 0.00470,
  Paris cycles 340,246 (matches analytic m=3 solution to ~5×10⁻¹³),
  educational hydrotest 3.25 MPa, hoop 81.25 MPa, ratio to yield 0.229.
- S9 strict CSV synthetic sample (labelled): 24 rows, mean pressure
  2,462.5 kPa, max 2,676, exceedances >2600 kPa = 7 (29.17%),
  trapezoidal volume 27,100.5 m³, pressure–time integral 56,703 kPa·h.

## 20 test agents (first round) + 8 re-check agents

20 agents tested in parallel from different angles (each section vs
independent hand calculation, dashboard, Sabouna, bilingual, phone/animation,
edge cases, footer/links, scientific labelling, charts, supporting files,
security, accessibility, Iraqi iPhone user view, adversarial). All core
calculations matched independent hand calculations. Real defects found and
fixed (grouped; ~30 distinct issues):

1. **Critical:** `ctx.ellipse()` missing rotation argument in vessel drawing
   killed the hero animation loop on load (headless-verified). Fixed +
   rAF scheduled before frame body with try/catch + hero canvas size cached.
2. Strict CSV accepted `1e999` (Infinity) and impossible calendar dates
   (`2026-02-30`, `24:00`) via silent Date.parse normalisation. Fixed:
   finite ≤1e12 check + calendar round-trip validation.
3. Edge validation: `psvK=Infinity`, Kd>1, ring-spacing formula → ∞ SF,
   unbounded magnitudes → NaN, nozzle ≥ vessel, roughness ≥ diameter.
   Fixed with bounds/cross-checks.
4. Hydraulics: friction jump at Re=2300 (labelled transitional blend),
   weak-pump fake operating point drawn, negative pump head unflagged,
   no-intersection case. Fixed.
5. Invalid inputs left stale results silently and exportable. Fixed:
   visible bilingual banner, field highlighting/aria-invalid, export blocked.
6. CSV export lost educational/synthetic labelling. Fixed: meta rows
   (lab, developer EN+AR, note, synthetic flag, date, units); JSON
   Infinity serialised as string instead of null.
7. Sabouna keyword hijacking of general questions (كيف/what is/stress/
   vessel/paris…), local live-data answers leaking into sent history, no
   fetch timeout, raw server error, eyes not tracking tap. Fixed: narrowed
   lab-specific phrases, identity phrases added, history isolation,
   20 s AbortController timeout, busy guard, generic bilingual failure.
8. Bilingual gaps: equation blocks English-only (Arabic summary line added,
   hidden in English mode), aria-labels not switching, credit duplication in
   English, PSV label wording, nav missing m4/m6/m8. Fixed.
9. Accessibility: 75 labels unlinked (for/id now assigned at load incl.
   CSV textarea), Sabouna dialog aria-expanded/Escape/focus/aria-live,
   warning roles. Fixed.
10. Phone: sticky nav too tall, anchor titles hidden (scroll-margin
    205 px mobile / 110 px desktop), Sabouna input iOS zoom (16 px),
    chart legend clipped (stacked under 520 px), x-axis end values added,
    vessel head/legs drawing reflects inputs. Fixed.
11. Section warnings/dependencies: support bending, leg/bolt stress vs
    yield, crack ≥ wall, hydrotest factor <1, buckling elastic-range
    (hoop-based), pad extension sanity, hidden cross-section dependencies
    labelled, flat head includes E, support span = min(deflection, stress).
12. Charts: ds=0 S–N breakage, constant CSV series blank, stale CSV chart
    after rejection. Fixed.

Re-check: 8 agents re-tested the failed angles (headless Chromium for
animation/phone, Node for CSV/edge/hydraulics, Sabouna/bilingual, charts/
accessibility, sections 4–8 warnings, adversarial, supporting files).
Remaining minor items they found were fixed in a final pass (scroll-margin,
label init placement, keyword narrowing, buckling threshold, span limit,
dead code). Final self-check: `node --check` both scripts OK, defaults
finite, span 24.29 m / bending 100.0 MPa, hoop 62.5 MPa, Qop 0.5329 m³/s.

## Video

`make_cartoon.py` generated
`~/workspace/daily-projects/youtube/videos-voiced/lab-pipeline-pressure-vessel-engineering.mp4`
— 43.1 s, AAC audio verified (first render 31.8 s was below the 35–45 s
target and was regenerated with longer dialogue).

## Not tested

- Real iPhone rendering/animation (headless Chromium 390×844 and 428 px
  tested; Mortada's iPhone verdict still needed after publishing).
- Live Sabouna general-question POST (endpoint/code path inspected; no live
  production call made by test agents).
- Published URLs (404 before publishing, expected; publishing handled
  separately — PUBLISH_NOTES lines are ready-to-paste templates).
