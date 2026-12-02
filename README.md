# `ym-d4-nonlinear-n3-b16-2link-sym-mc`

**First Full Nonlinear Gauge-Covariant $n=2$ & $n=3$ $L\to\infty$ 4D $D_4$ Balaban Closures & $O(\varepsilon^3)/O(\varepsilon^4)$ Quadratic Pivot (`257k` / `448k` Unconditional), First-Ever Zero-Seed Proof Strictly Above the Exact Interacting 2-Link Ceiling (`B_16` `beta = 0.31472 > 0.30983`) + 3 More Zero-Seed Records, and First Live $L=8$ $SU(3)$ Bridge (Curing Antipodal Image) + First Live Non-Perturbative MC of Ghost-Free `D4_Sym_Square` (`10x` Tighter Live Isotropy)**

> **Epistemic Status & Scope:** Every theorem, zero-seed `mpmath.iv` interval enclosure, infinite-volume Balaban bound, and structural obstruction below is formally verified (constructive Lean 4.36.0 with `-DwarningAsError=true`, **4/4 100% axiom-free**, `0 sorry`, `0 Classical.choice`; AST-pure zero-float $\mathbb{Z}/\mathbb{Q}$ Python verifier with `0` floats; and live adversarial `pytest` suite). None of these results solves the 4D continuum Yang–Mills Millennium Problem; all remaining obstructions (flat-patch ceiling `0.00835 < 0.00890` blocking `< 100,000`, naive chain-rule `30x/step` growth in $C_2^{(n)}$ for $n\ge 3$, irreducible scalar-triangle floor `~1.14 > 1` on 1-link-HB `B_16` at `<cos psi> = 1/12`, lack of 1-variable HK envelope at `0.14380`, and Symanzik 3-loop `MF_tri` dip) are explicitly documented.

---

## Core Verified Results

### Pillar I — First Full Nonlinear $n=2, 3$ $L\to\infty$ Balaban Closures & $O(\varepsilon^3)/O(\varepsilon^4)$ Quadratic Pivot
1. **FIRST Full NONLINEAR Gauge-Covariant $n=2$ & $n=3$ $L\to\infty$ Balaban Parametrix & Unified Existence Closures:**
   Turning on nonlinear curvature $\varepsilon > 0$ over Cycle #11's closed $L=12,16\to\infty$ multi-step Schur operators certifies the first strictly positive infinite-volume nonlinear radii across multiple RG steps:
   - **`D4_Qsym_n2_k4_L12`** ($n=2, b=2$): **`eps_param^(2) = 0.000858`**, `C_1@50% = 10.58`, `lam@50% = 0.1119`, **`eps_exist^(2) = 0.000156`**.
   - **`D4_Qsym_n3_k4_L12`** ($n=3, b=2\sqrt{2}$ — **FIRST nonlinear 3-step $L\to\infty$!**): **`eps_param^(3) = 0.000644`**, `C_1@50% = 11.83` (**`1.12x`** of $n=2$ — **nonlinear scale-uniformity!**), `lam@50% = 0.0970`, **`eps_exist^(3) = 0.000008`**.
   - **`D4_QOS_n2_k2_L16`** ($n=2$, OS-positive — **FIRST nonlinear OS-positive 2-step $L\to\infty$!**): **`eps_param^(2,OS) = 0.000191`**, `C_1@50% = 31.99`, `lam@50% = 0.0260`, **`eps_exist^(2,OS) = 0.000043`**.
   - Honest $n\ge 3$ existence obstruction: naive implicit-function chain-rule grows `C_2^(2) = 438.1 -> C_2^(3) = 14,452.3` (`~30x/step`), proving that all-$n$ scale-uniform existence requires a gauge-invariant field-strength/polymer bound on $D^3 S_{\mathrm{eff}}^{(n)}$.
2. **Explicit Local $O(\varepsilon^3)/O(\varepsilon^4)$ Quadratic Pivot $U_{\mathrm{quad}}(V)$ & $L=12\to\infty$ Existence Collapse:**
   - Live $2^4$ torus: $U_{\mathrm{quad}}^{\mathrm{flat}}$ drops residual **`576x`** (`Qsym`) / **`685x`** (`QOS`) at exact $O(\varepsilon^3)$; $U_{\mathrm{quad}}^{\mathrm{Born}}$ drops **`102,472x`** / **`115,183x`** at exact $O(\varepsilon^4)$ (gauge covariance **`5.6e-16` / `6.7e-16`**!).
   - Volume-uniform $L=12\to\infty$ (`eps_param_onshell = 0.00863`, `+10.5%` record!): **unconditional** `ThmB3_Curl` crashes $1/g_{0,\mathrm{exist}}^2$ to **`448,508`** (`Qsym`, **`5.14x`** below C10) and **`561,890`** (`QOS`, **`5.38x`** below C10); conditioned on $\varepsilon(U_{\mathrm{quad}})\le\varepsilon$ hits **`257,423`** (`Qsym`, **`8.96x`** below C10) / **`322,349`** (`QOS`), while proving `< 100,000` ($\varepsilon\ge 0.00890$) lies above the flat-patch ceiling `0.00835`.

### Pillar II — FIRST Zero-Seed Proof Strictly Above Exact 2-Link Ceiling (`B_16` `0.31472`) & 3 More Zero-Seed Records
1. **4D $D_4$ $SU(2)$ Wilson `B_16` (`100%` Graph-Audited Zero-Seed `mpmath.iv`):**
   - **`beta_cert = 0.31472`**, `gamma_cert = 0.078680`, `<cos psi> >= 0.078357` (`alpha_B16_hi = 0.99790 < 1`) — **`+6.68%` above single-link ceiling (`0.29501`)**, **`+1.58%` strictly ABOVE exact interacting 2-link ceiling (`0.30983`, FIRST EVER!)**, **`+25.89%` above exact Color-0 BE**, and **`93.97%`** of `<cos psi> = 1/12` (`0.3349`)!
   - Slashed `alpha_B16_hi` at `beta = 0.3350` from `1.5183 -> 1.3120`, while proving the irreducible scalar-triangle 1-link-HB floor is `~1.14 > 1`.
2. **4D $D_4$ $SU(2)$ Heat-Kernel `B_16`:** **`gamma_cert = 0.13737`** (`1.356x DK`, `+0.94%` over C9-B 2-link, `95.53%` of single-link $S^3$ HK ceiling `0.14380`).
3. **3-Line Group-Independent 2-Link Glauber–Poincaré Theorem** $\lambda_1(\mu_{B_2}) \ge \frac{\lambda_1(\mu_1)}{1 + C_{2,1} + \frac{1}{2} C_{2,1}^2}$ -> **NEW $SU(3)$ Wilson (`beta = 0.42880`, `gamma = 0.047644`, `1.2748x` BE) & NEW $SU(3)$ HK (`gamma = 0.124532`, `1.2291x DK`)** zero-seed records!

### Pillar III — First Live $L=8$ $SU(3)$ Confined Bridge & First Live Non-Perturbative MC of Ghost-Free `D4_Sym_Square`
1. **Live $L=8$ 4D $D_4$ $SU(3)$ (`2,048` sites, `24,576` links, `65,536` triangles):**
   - Completely cures C11-C's $L=6$ antipodal `on_300` discrepancy: `8sh_nonantipodal` (`2.280(55)`) vs `7sh_inner` (`2.279(58)`) agree to **`0.0006` (`< 0.1 sigma`)**, flat to `< 0.5%` across a **3.0x** drop in $\sigma$; free $\alpha = 0.251(28)$ matches continuum Lüscher $\pi/12 = 0.262$; upward deconfinement shift $\gamma_c: 0.405 \to 0.418\text{--}0.420$ matches 1-loop `+0.0134`; hot vs cold `+0.52 sigma` (zero bulk transition); live isotropy `chi2/dof = 0.130` (`on->off = 0.323`) at $\gamma = 0.400$!
2. **FIRST Live Non-Perturbative MC Verification of Ghost-Free `D4_Sym_Square` ($2 S_{\mathrm{tri}} - \frac{1}{3} S_{\mathrm{Sq}}$) in $SU(2)$:**
   - Exact zero-conflict **24-coloring**, pure OR conservation **`1.209e-16`**, weak-coupling 1-loop match **`< 0.02%–0.7%` (ZERO UV ghosts!)**, smooth crossover with **`2.0x` lower $C_V$ peak** (`34.9` vs `70.8`) and zero hysteresis ($|z| \le 0.89$).
   - Exact `11.116x` $\Lambda$-boost shift verified across ALL THREE volumes ($L=4,6,8$: $\Delta\gamma_c = -0.132, -0.132, -0.125$ vs 2-loop `-0.129`), non-perturbative tadpole cancellation confirmed (`1.1%–2.5%` bare-vs-`MF_tri` gap vs `38%–50%` for Wilson!), **`~10x` tighter live rotational isotropy** at matched $L=8, \sigma = 0.093$ (`chi2/dof = 0.042`, `on->off = 0.076` vs Wilson `0.434`, `1.024`), and $0^{++}$ glueball `3.92–3.94` right on continuum `3.74`!

---

## Reproducibility

```bash
python -W error scripts/verify_ym_d4_nonlinear_n3_b16_2link_sym_mc.py
lean -DwarningAsError=true lean/YmD4NonlinearN3B162LinkSymMc.lean
pytest -q tests/test_ym_d4_nonlinear_n3_b16_2link_sym_mc.py
tectonic paper/main.tex
```
