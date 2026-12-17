# Quantum Dot Arrays & Discrete Quantum Wires

**Analytical scattering theory · Non-equilibrium Green functions · Exact finite-temperature Landauer transport**

Amr Abdelwahab | Theoretical and computational condensed matter physics

![Research atlas](Quantum_Transport_Research_Atlas.png)

A computational investigation of coherent electronic transport in finite quantum lattices, from the elementary three-site quantum wire to multichannel rectangular quantum-dot arrays. The central result is an explicit analytical transmission for arbitrary uniform chain length, extended to rectangular arrays by transverse-mode separation, together with a closed-form current at zero and finite temperature. Every main analytical prediction is compared against an independently implemented full-matrix NEGF solver.

**[Download the complete research archive](Quantum_Dot_Arrays_and_Wires_v2.zip)** · **[Full analytical derivation](THEORY.md)**

## Scientific highlights

| Analytical transmission | Exact current | Independent numerical check |
|:--|:--|:--|
| Cofactor and Chebyshev determinant | Complex logarithms at 0 K | Full real-space Green-function solve |
| Transverse sine-mode decomposition | Digamma function at finite temperature | Direct adaptive Landauer quadrature |
| Transmission eigenchannels | Current–voltage characteristics | 35 automated tests |

**26 figures** in PNG and vector PDF · source code · raw comparison tables · complete analytical derivation · original source preserved.

## Model

A finite open lattice with $N_x$ columns and $N_y$ rows, uniform onsite energy $\varepsilon_0$, nearest-neighbour hoppings $t_x,t_y$, and independent wide-band channels on each site of the two opposite contact edges. One row is a discrete quantum wire. Multiple rows constitute a rectangular dot array.

| Baseline parameter | Value |
|:--|--:|
| Quantum wire | 3 sites |
| Dot array (chosen demonstration) | 5 × 3 sites |
| Longitudinal / transverse hopping | 1 eV |
| Onsite energy | 0 eV |
| Contact broadenings | 0.02 eV each |
| Chemical potentials | 1.100 / 0.085 eV |
| Baseline regulator | 0 eV |

$$H=\varepsilon_0 I+t_x(I_y\otimes A_x)+t_y(A_y\otimes I_x).$$

The Green function and Caroli transmission are

$$G^r=[EI-H+i\eta I+i(\Gamma_S+\Gamma_D)/2]^{-1},\qquad \mathcal T=\operatorname{Tr}(\Gamma_SG^r\Gamma_DG^a).$$

## Analytical framework

### 1 · Exact finite-chain transmission

Let $z=E-\varepsilon_0+i\eta$, $a=\gamma_S/2$, $b=\gamma_D/2$. For $N\ge2$, define $P_n=t^nU_n(z/(2t))$, where $U_n$ is a Chebyshev polynomial of the second kind. The contacted-chain determinant is

$$D_N=P_N+i(a+b)P_{N-1}-abP_{N-2}.$$

Cramer's rule gives $G^r_{1N}=t^{N-1}/D_N$ and hence

$$\mathcal T_N(E)=\frac{\gamma_S\gamma_Dt^{2N-2}}{|D_N|^2}.$$

For the original three-site wire with symmetric couplings and zero regulator, write $x=E-\varepsilon_0$ and $a=\gamma/2$:

$$\mathcal T_3(E)=\frac{\gamma^2t^4}{(x^2+a^2)[(x^2-2t^2)^2+a^2x^2]}.$$

### 2 · Multichannel quantum-dot arrays

The orthogonal transverse sine basis simultaneously diagonalizes the vertical hopping and the uniform edge contact operators. The mode energies are $\varepsilon_q=\varepsilon_0+2t_y\cos(q\pi/(N_y+1))$; the exact transmission is

$$\mathcal T_{N_x,N_y}(E)=\sum_{q=1}^{N_y}\mathcal T_{N_x}(E;\varepsilon_q).$$

Each term is an independent transmission eigenchannel. The same calculation is validated against singular values of the full contact-to-contact Green-function block.

### 3 · Closed-form Landauer current

For each transverse mode, let $p_j$ denote the simple lower-half-plane poles of the retarded chain and $r_j$ the associated residues of the rational transmission. Then

$$\mathcal T(E)=2\operatorname{Re}\sum_j\frac{r_j}{E-p_j},\qquad r_j=\frac{\gamma_S\gamma_Dt^{2N-2}}{\prod_{k\ne j}(p_j-p_k)\prod_k(p_j-\overline p_k)}.$$

With $G_0=2e^2/h$ and energies measured numerically in eV, the zero-temperature integral is

$$I(0)=2G_0\operatorname{Re}\sum_j r_j[\log(\mu_S-p_j)-\log(\mu_D-p_j)].$$

At finite temperature, the Fermi-window integral can be evaluated through the digamma function $\psi$:

$$I(T)=2G_0\operatorname{Re}\sum_j r_j\left[\psi\left(\frac12+\frac{i(p_j-\mu_S)}{2\pi k_BT}\right)-\psi\left(\frac12+\frac{i(p_j-\mu_D)}{2\pi k_BT}\right)\right].$$

For an array, sum the currents over transverse modes. The three-site symmetric poles are explicit algebraic expressions; for general chain lengths the small pole problem is evaluated numerically, with no energy quadrature in the analytical current. See `THEORY.md` inside the archive for the complete cofactor, transverse-mode, residue and digamma derivations, including the single-dot arctangent limit.

## Electronic spectroscopy: DOS and LDOS

The open-device density of states per spin is evaluated independently from the complex poles and from the full real-space Green function:

$$\rho(E)=-\frac{1}{\pi}\operatorname{Im}\operatorname{Tr}G^r(E)=\frac{1}{\pi}\sum_j\frac{\kappa_j}{(E-\epsilon_j)^2+\kappa_j^2},\quad p_j=\epsilon_j-i\kappa_j.$$

Site-resolved LDOS uses the diagonal cofactors of the longitudinal resolvent, projected through the transverse sine basis. It is compared with the diagonal of the full numerical inverse. The three-site and 15-site devices obey the spectral sum rule $\int\rho(E)dE=N_xN_y$ per spin. DOS is distinct from transmission; the former counts projected spectral weight, while the latter measures transport between contacts.

![Electronic spectroscopy atlas](26-spectral-transport-atlas.png)

| Spectral check | Three-site wire | 5 × 3 array |
|:--|--:|--:|
| Sampled energies | 17,601 | 34,401 |
| Maximum DOS discrepancy (states/eV) | 3.94 × 10⁻¹² | 7.78 × 10⁻¹¹ |
| Maximum LDOS discrepancy (states/eV) | 1.30 × 10⁻¹² | 3.57 × 10⁻¹² |
| Direct integrated DOS (states per spin) | 3.000000 | 15.000000 |

The logarithmic LDOS map clips values below $10^{-4}$ states/eV only for display. All raw data are preserved in CSV. See Section 7 of `THEORY.md` for the pole and cofactor derivations.

## Quantitative results

For the baseline device parameters above, the following values are in **µA** (spin degeneracy included):

| Temperature | Three-site wire | 5 × 3 array |
|--:|--:|--:|
| 0 K | 0.0969628085 | 2.8687602867 |
| 300 K | 0.1964338482 | 2.9049719353 |
| 3600 K | 1.3030956726 | 3.1284997455 |

The sampled current maxima occur near 4167 K (wire) and 3167 K (array) on the plotted grid. These are broad maxima of a fixed-parameter model, not critical temperatures or experimental predictions.

| Direct comparison | Maximum absolute discrepancy on sampled points |
|:--|--:|
| Wire transmission (8,801 energies) | 4.09 × 10⁻¹⁴ |
| Array transmission (8,601 energies) | 1.12 × 10⁻¹³ |
| Wire current vs temperature (10 checks) | 6.22 × 10⁻¹⁵ µA |
| Array current vs temperature (10 checks) | 3.80 × 10⁻¹³ µA |
| Automated tests | 35 passed |

These are measured agreement values for the included configurations, not universal error bounds. Full-matrix solves do not use the analytic mode decomposition, and numerical currents use adaptive quadrature independently of the pole formulas.

## Figure collection

![Figure gallery](Quantum_Transport_26_Figures.jpg)

| Figures | Scientific content |
|:--|:--|
| 01–04 | Device geometries; wire and array analytical/NEGF transmission; narrow resonance zoom |
| 05–06 | Transverse modes and transmission eigenchannels |
| 07–10 | Length scaling, contact broadening, regulator sensitivity, asymmetric contacts |
| 11–14 | Wire and array temperature and bias currents, exact lines and numerical markers |
| 15–16 | Energy-resolved current, cumulative integral, isolated spectrum and complex poles |
| 17–19 | Width scaling and anisotropy maps (light-background logarithmic colour scale), differential conductance check |
| 20 | Four-panel research atlas |
| 21–26 | Analytical and NEGF DOS, site-resolved LDOS, spectral sum rule and spectral/transport atlas |

The transmission heatmaps in Figures 17 and 18 use a logarithmic colour normalization, with values below $10^{-6}$ shown in the lightest colour. The displayed transmission remains dimensionless; no transmission values are modified.

## Reproduction

Unpack the archive, enter `quantum-dot-transport/`, then run:

```bash
python -m venv .venv
# activate the environment using your platform's command
pip install -r requirements.txt
python -m pytest -q
python generate.py
```

Run a custom device (one row for a wire; multiple rows for an array):

```bash
python simulate.py --nx 3 --ny 1 --temperature 300 --check-current
python simulate.py --nx 6 --ny 5 --tx 1 --ty 0.8 --gs 0.02 --gd 0.02 --temperature 300 --check-current
```

The CLI exports analytical and direct numerical transmissions and DOS to CSV. `spectral.py` implements the spectral solvers; `spectral_figures.py` regenerates the six spectral figures and raw tables. The archive provides `transport.py` (model and solvers), `simulate.py` (CLI), `generate.py` (figures and data), `THEORY.md` (derivation), `tests/`, `data/`, `figures/`, and `original/` (unmodified supplied source). A GitHub Actions workflow runs the tests when these files are uploaded directly, not while they are inside the ZIP.

## Numerical and physical scope

The original lattice geometry, hopping convention, chemical potentials and contact strength are retained for the three-site reference; the original Fermi function is corrected to the actual Fermi–Dirac distribution, and the zero-temperature branch is handled explicitly. The exact baseline uses zero artificial absorption. The rectangular extension uses complete uniform edge contacts rather than fixed three-site indices.

The study is a one-electron, coherent wide-band model, not an interacting quantum-dot theory. It excludes Coulomb blockade, phonons, inelastic scattering and self-consistent electrostatics. Si/InSb reservoir labels from the original code are phenomenological: no microscopic electrode band structure is modeled. Finite-temperature calculations use a fixed Hamiltonian and fixed broadenings. The analytic separation requires uniform rectangular arrays and full edge contacts. The residue method assumes simple poles in each mode and is designed for moderate chain lengths; near exceptional points a separate higher-order-pole treatment is required. No claim of experimental validation or new physical law is made.

## References

- S. Datta, *Electronic Transport in Mesoscopic Systems*, Cambridge University Press (1995).
- H. Haug and A.-P. Jauho, *Quantum Kinetics in Transport and Optics of Semiconductors*, Springer (2008).
- M. Büttiker, “Four-Terminal Phase-Coherent Conductance,” *Physical Review Letters* **57**, 1761 (1986).
- C. Caroli et al., “Direct calculation of the tunneling current,” *Journal of Physics C* **4**, 916 (1971).
- NIST Digital Library of Mathematical Functions, §5.9 (digamma integral representations), https://dlmf.nist.gov/5.9 .
