# LAB 68 — Model notes / ملاحظات النموذج

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

Educational only. This lab is **not design, not a code-compliance check, not certified
relief-valve sizing**, and not a substitute for a licensed engineer. ASME BPVC VIII,
ASME B31.3 and API 520/521 are cited as educational references only. Every simplified
model is labelled in the page in Arabic and English. The synthetic CSV sample is
labelled. No CFD and no real measurements are claimed for simplified models.

تعليمي فقط. ليس تصميماً ولا مطابقة كود ولا تحجيم صمام معتمداً. كل نموذج مبسّط موسوم،
والعيّنة الاصطناعية موسومة. لا CFD ولا قياسات حقيقية لنماذج مبسّطة.

## 1. Wall stress
Thin: hoop `PRi/t`, longitudinal `PRi/(2t)`, von Mises. Lamé at bore with closed ends.
Educational required `t = PRi/(SE − 0.6P)` + corrosion allowance (labelled).
Approx. burst `2t·UTS/(2Ri+t)` (labelled simplified). Remaining life from corrosion rate.

## 2. Hydraulics
Darcy–Weisbach, iterative Colebrook (laminar `64/Re` below 2300), minor losses `K`,
system curve, pump `H=H0−kpQ²`, operating point by bisection, shaft power/energy/cost.

## 3. Water hammer
Elastic wave speed `a=√(K/ρ)/√(1+(K/E)(D/t))` (simplified), Joukowsky `ΔP=ρaΔV`,
critical closure `2L/a`, slow-closure linear relief (labelled simplified; no MOC/cavitation).

## 4. Thermal & supports
Free expansion `αLΔT`, fully restrained `EαΔT`, guided-cantilever loop leg (labelled
simplified), simply-supported span from `δ=5wL⁴/(384EI) ≤ L/240` (labelled simplified).

## 5. Vessel
Educational shell/head thickness (hemispherical, 2:1 ellipsoidal, flat labelled
simplified), volume/mass approximations, nozzle area replacement (labelled simplified
educational), per-leg load/stress (labelled simplified).

## 6. External pressure
Long-cylinder elastic collapse and medium-length between-rings approximation
(both labelled simplified/educational; buckling is imperfection-sensitive).

## 7. PSV & flange
Ideal choked-gas orifice area (labelled very simplified educational — NOT certified
sizing), flange hydrostatic end load and per-bolt preload stress (labelled simplified).

## 8. Fatigue
S–N `N=C/Δσ^m` + Miner (labelled simplified educational), Paris crack growth
integrated numerically (labelled educational; no threshold/closure), educational
hydrotest factor check vs yield.

## 9. Strict CSV
Exact header `timestamp,pressure_kpa,flow_m3h`, 3 columns, plain finite non-negative
numbers, strictly increasing ISO-like timestamps, no blank/quoted/space-padded fields,
≤5000 rows, no silent normalisation. Trapezoidal volume and pressure–time integral.
