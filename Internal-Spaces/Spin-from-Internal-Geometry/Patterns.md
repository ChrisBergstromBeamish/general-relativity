# III-pat-sp · The pattern of the spin space

*29 November 2026*

**Abstract.** The frozen particle list contains four definite spin labels, \(0,\tfrac12,1,\tfrac32\). The wider listing contains definite integer labels through \(6\) and half-integer labels through \(\tfrac{15}{2}\). On the agreed round spin Geometry, one unit of winding gives a lowest doublet and all higher half-integer degrees. Two units give a lowest triplet. A bounded rotation-invariant scalar has exactly zero spin, action and energy in this store. These results give explicit wave comparisons for every definite label. The neutron interference experiment constrains the sign under a full turn. The silver experiment constrains the number of resolved analyser branches. Neither supplies an absolute spin-store frequency or angular impulse. The eligible observations have rank **zero for the three registered constants**. The published identification \(s_*=\hbar\) retains its separate status as a received physical calibration.

## The pattern of this space

| Question | Result |
|---|---|
| What the existing particles show | Of 109 frozen particle rows, 25 list \(J=0\), 60 list \(\tfrac12\), 8 list \(1\), 10 list \(\tfrac32\), and 6 print `?`. A further line is a joint entry for light quarks. On an actual neutron beam the one-arm fringe returns after \(4\pi\). A silver-atom beam gives two resolved deposits. |
| The pattern | The four labels exhaust the **definite frozen entries**. For the hadrons with measured spin in the agreed roster, baryons and antibaryons have half-integer spin and mesons have integer spin. The wider listing has 327 rows definitely outside the four-label set. It has 189 further rows with a question mark or a blank. |
| The standing waves that give it | On the occupied \(k=1\) branch, \(\ell=1,3,5,\ldots\) and \(j=\ell/2\). The lowest wave has two axial channels and changes sign at \(2\pi\). The separately calculated \(k=2,\ell=2\) triplet gives \(j=1\). The \(k=\ell=0\) scalar gives the empty spin reading. Light’s two circular readings belong to the transverse plane of external \(M^{3,1}\). |
| What the particles fix | The neutron turn fixes an odd full-turn character on its registered preparation, conditional on the physical turn map. Tagged spin magnitudes, where established, select degrees. No frozen particle supplies an eligible number for \(I,\Omega\), or \(s_*\). |
| Numerical definition | **Not numerically defined.** Three registered constants \(I,\Omega,s_*\), \(r=0\). The storage coefficient \(I\) is exchangeable with the unit of the wave's value, which I-sp's verdict V-fix records as a convention and not a physical stop. Separating that convention leaves \(N=2\) physical scales, \(\Omega\) and \(s_*\), with \(r=0,\ N-r=2\); counted with \(I\), \(N=3,\ N-r=3\). The received calibration supplies one conditional numerical value. |
| What is not yet understood | The map from a tagged whole to its occupied spin wave, the allocation of its rest energy among distinct stores, and the independent physical fixing of the three constants. The equations and the measurements that close these questions are in [Appendix D](#sp-gaps). |

**Verified in Lean.** The mathematical claims of this document are checked in Lean 4. The claims page for this space, [https://github.com/ChrisBergstromBeamish/particle-reconstruction-lean-proofs/tree/main/internal-spaces/Spin-from-Internal-Geometry](https://github.com/ChrisBergstromBeamish/particle-reconstruction-lean-proofs/tree/main/internal-spaces/Spin-from-Internal-Geometry), lists each claim with its Lean name and its status: verified under its stated premises, blocked with the exact missing step, a formalization mismatch (the Lean theorem offered for it states something else), or non-formal. Lean checks the mathematics. It does not by itself establish empirical truth. The status of each constant and unknown of this space, proved in Lean, is in [N7](#sp-lean-status).

**The author’s setup. HINT.** 29 November 2026, `msg_792`, no ruling ID supplied.

> What I was expecting a list of the internal spaces, and the pattern that shows the available patterns for each internal space. We can use the list of existing particles to establish these patterns.

**HINT.** 29 November 2026, `msg_793`, no ruling ID supplied.

> Yes. We should also add a test to make sure they're fully numerically defined. Also, let's make sure we use the iron man protocal.

**HINT.** 16 November 2026, proton setup, BN-E15, `msg_112`, OPL-0108, no ruling ID supplied.

> This is an important point... Only afterwards do we look at it and ask whether it looks like three smaller patterns inside

The spin experiment uses the packet clock and an oriented laboratory triad. A turn is made relative to an unturned coherent path. A projection requires a registered analyser axis. A collider detector measures tracks, showers and their directions in its own apparatus. A daughter direction, a magnetic moment, a full-turn sign and a parent’s spin magnitude are four different readings.

The obligation proofs in [§1](#sp-scope) give two domain corrections before calculation. OPL-0177 identifies a laboratory turn on a specified internal packet. It supplies no identification of a PDG row with that packet. C-DOMAIN tests projective lines of an admitted coefficient family. It supplies no species list. Both corrections follow from the agreed spin appendix. [Physical turns](I-sp.md#isp-turn) · [Complete families](I-sp.md#isp-grain)

## V · The values

<a id="sp-values"></a>

The source is the Particle Data Group, *Review of Particle Physics*, database release `pdgall-2026.0`, 30 May 2026. The row number below is the one-based data-row number in the frozen extract. The entry code and particle sign identify the row without its number. \(J\) is dimensionless. \(P\) is the listing’s spatial parity. A dot denotes an empty cell. The entries in these two columns are **IMPORT** as listing statements. The database attaches **no numerical uncertainty and no AC, FC, V, E or L value type to these columns**. The types printed farther right on the same source line belong to the rest energy, width or mean life. They cannot be transferred to \(J\). [Evidence guide](../evidence/III-pat/sources.md) · [Frozen rows](../evidence/III-pat/particles_summary.md)

The last column identifies how far the spin evidence goes for **that sign**.

- **Whole** identifies a spin-sensitive reading on the named whole. Its instrument, number or reported qualitative result, uncertainty status and reduction are given below the table. A magnetic measurement measures a response to the setting.
- **Event** identifies a daughter, production or coincidence measurement. The entry names what was measured. No event in this table supplies a complete mechanical angular-momentum balance from which an absolute parent projection can be recovered.
- **Listing** means the frozen files supply the label without a primary determination of that whole’s \(J\) in the extract. It leaves the historical measurement status open. **Assignment** identifies a classification or prediction explicitly traced as such. **Unmeasured** preserves the listing’s `?`. **Tagged whole** names a whole identified by its production or decay tag, with the listed observables and no primary spin-discrimination distribution in the extract.
- For the preparation count, every numbered particle row has **zero independently fixed absolute spin actions, free eigenfrequencies, raw amplitudes and reference phases**. Row 34 additionally fixes one discrete combination, the turn sign. The scalar and optical zero readings have the status given in M. Source-specific polarization constraints are given separately because they belong to beams and decay samples.

| Row | Particle | Entry | \(J\) | \(P\) | Reading and evidence locator |
|---:|---|---|---:|:---:|---|
| 1 | \(e^-\) | S003 | 1/2 | · | Whole. Fan single-electron trap, S003MM. Outgoing beta polarimetry also reads a direction. |
| 2 | \(e^+\) | S003 | 1/2 | · | Whole. Van Dyck positive-sign trap, S003MM note 4. Separate positron polarimetry. |
| 3 | \(\mu^-\) | S004 | 1/2 | · | Whole through decay counts versus ring time, negative-sign Bennett entries, S004220/MM. |
| 4 | \(\mu^+\) | S004 | 1/2 | · | Whole through positron counts versus precession time, S004220/MM. Daughter polarization also enters S010PL. |
| 5 | \(\tau^-\) | S035 | 1/2 | · | Event. Pair production and decay correlations, S035MM and S044248. |
| 6 | \(\tau^+\) | S035 | 1/2 | · | Event. Same pair samples, with the other signed daughter. |
| 7 | \(\nu_e\) | S001 | 1/2 | · | Event. Goldhaber recoil-selected photon polarimetry gives an inferred helicity sign. |
| 8 | \(\bar\nu_e\) | S001 | 1/2 | · | Listing. Reactor detection supplies a tag. No separate spin reading in this row. |
| 9 | \(\nu_\mu\) | S002 | 1/2 | · | Listing. Production and detection tags, no internal-axis measurement. |
| 10 | \(\bar\nu_\mu\) | S002 | 1/2 | · | Listing. No signed internal-axis measurement. |
| 11 | \(\nu_\tau\) | S036 | 1/2 | · | Listing. Tau-associated detection, no internal-axis measurement. |
| 12 | \(\bar\nu_\tau\) | S036 | 1/2 | · | Listing. No signed internal-axis measurement. |
| 13 | \(d\) | Q001 | 1/2 | + | Assignment inside a whole. No separately registered \(d\) spin. |
| 14 | \(\bar d\) | Q001 | 1/2 | − | Assignment inside a whole. |
| 15 | \(u\) | Q002 | 1/2 | + | Assignment inside a whole. The proton turn reads the proton. |
| 16 | \(\bar u\) | Q002 | 1/2 | − | Assignment inside a whole. |
| 17 | \(s\) | Q003 | 1/2 | + | Assignment. Strange-hadron daughter directions read the tagged process. |
| 18 | \(\bar s\) | Q003 | 1/2 | − | Assignment. No separately registered spin. |
| 19 | \(c\) | Q004 | 1/2 | + | Assignment. Charmed-whole tags do not resolve a separate spin wave. |
| 20 | \(\bar c\) | Q004 | 1/2 | − | Assignment. |
| 21 | \(b\) | Q005 | 1/2 | + | Assignment. Bottom-hadron tags do not resolve a separate spin wave. |
| 22 | \(\bar b\) | Q005 | 1/2 | − | Assignment. |
| 23 | \(t\) | Q007 | 1/2 | + | Assignment with event constraints. Daughter and jet angular correlations, Q007SC/TSC and Q007PL2/7/8. |
| 24 | \(\bar t\) | Q007 | 1/2 | − | Assignment with the opposite signed tag in the pair analysis. |
| 25 | Joint light-quark entry | Q123 | · | · | No particle row and no spin measurement. |
| 26 | \(\gamma\) | S000 | 1 | − | Whole optical polarization on the external transverse screen. No internal spin packet. |
| 27 | \(g\) | G021 | 1 | − | Event. Five jet analyses compare spin hypotheses, G021K. Isolated-gluon internal spin unresolved. |
| 28 | \(W^+\) | S043 | 1 | · | Event. Positive lepton, transverse recoil and direction in the W samples behind S043M. No direct parent projection. |
| 29 | \(W^-\) | S043 | 1 | · | Event. Negative lepton, transverse recoil and direction in the W samples behind S043M. No direct parent projection. |
| 30 | \(Z^0\) | S044 | 1 | · | Event. Pair angles, polarized incident beam and daughter correlations, including S044248. |
| 31 | \(H\) | S126 | 0 | · | Event. ATLAS and CMS decay angles and channel comparisons, S126CP. |
| 32 | \(p\) | S016 | 1/2 | + | Whole. Spin-sensitive and motional frequencies in a proton trap, S016MM. |
| 33 | \(\bar p\) | S016 | 1/2 | − | Whole. Signed antiproton trap frequencies, S016MM1. |
| 34 | \(n\) | S017 | 1/2 | + | Whole. Werner neutron fringes and neutron precession, OPL-0410 and S017MM. |
| 35 | \(\bar n\) | S017 | 1/2 | − | Listing. The neutron interferometer did not prepare this sign. |
| 36 | \(\Lambda^0\) | S018 | 1/2 | + | Whole response S018MM. Event directions \(p\pi^-\), S018A−. |
| 37 | \(\bar\Lambda^0\) | S018 | 1/2 | − | Event directions \(\bar p\pi^+\), S018A+. The joint BESIII angular sample is reserved. |
| 38 | \(\Sigma^+\) | S019 | 1/2 | + | Whole magnetic response, S019MM. Daughter directions, S019A0. |
| 39 | \(\bar\Sigma^-\) | S019 | 1/2 | − | Whole magnetic comparison, Morelos, S019MMD. The average in S019MM uses a CPT conversion for one input. |
| 40 | \(\Sigma^0\) | S021 | 1/2 | + | Event. Transition moment to \(\Lambda\), S021MM, and \(\Lambda\gamma\) angular response. |
| 41 | \(\bar\Sigma^0\) | S021 | 1/2 | − | Event. Conjugate daughter asymmetry, S021A01. |
| 42 | \(\Sigma^-\) | S020 | 1/2 | + | Whole magnetic response, S020MM, and daughter asymmetry S020A−. |
| 43 | \(\bar\Sigma^+\) | S020 | 1/2 | − | Listing. No separate mechanical projection in the extract. |
| 44 | \(\Xi^0\) | S023 | 1/2 | + | Whole magnetic response, S023MM. BN’s qualification for \(\Xi\) concerns spatial parity. |
| 45 | \(\bar\Xi^0\) | S023 | 1/2 | − | Listing. No separate mechanical projection. |
| 46 | \(\Xi^-\) | S022 | 1/2 | + | Whole magnetic response, S022MM. |
| 47 | \(\bar\Xi^+\) | S022 | 1/2 | − | Whole magnetic response measured separately by Ho, S022MM+. |
| 48 | \(\Omega^-\) | S024 | 3/2 | + | BN reports the spin as “fairly well established.” Spectrometer moment and daughter angles, S024MM and S024ALO. |
| 49 | \(\bar\Omega^+\) | S024 | 3/2 | − | Listing. The two S024MM measurements are of \(\Omega^-\). |
| 50 | \(\Delta(1232)^-\) | B033 | 3/2 | + | Resonance classification from hadronic channels. No sign-specific primary spin bins here. |
| 51 | \(\bar\Delta(1232)^+\) | B033 | 3/2 | − | Listing. No sign-specific primary spin bins. |
| 52 | \(\Delta(1232)^0\) | B033 | 3/2 | + | Resonance classification. B033 gives partial-wave analyses. |
| 53 | \(\bar\Delta(1232)^0\) | B033 | 3/2 | − | Listing. |
| 54 | \(\Delta(1232)^+\) | B033 | 3/2 | + | Event. Photon–nucleon channels and radiative response, B033A1/A2 and B033MM+. |
| 55 | \(\bar\Delta(1232)^-\) | B033 | 3/2 | − | Listing. |
| 56 | \(\Delta(1232)^{++}\) | B033 | 3/2 | + | Event. \(\pi^+p\) and radiative channel, B033MM. |
| 57 | \(\bar\Delta(1232)^{--}\) | B033 | 3/2 | − | Listing. |
| 58 | \(\Lambda_c^+\) | S033 | 1/2 | + | Tagged whole. S033 lists its decay observables. Primary spin-discrimination distribution absent. |
| 59 | \(\bar\Lambda_c^-\) | S033 | 1/2 | − | Tagged conjugate whole. No independent spin-discrimination distribution supplied. |
| 60 | \(\Sigma_c(2455)^0\) | B104 | 1/2 | + | Listing. The B104 extraction supplies no signed \(J\) reduction. |
| 61 | \(\bar\Sigma_c(2455)^0\) | B104 | 1/2 | − | Listing. |
| 62 | \(\Sigma_c(2455)^+\) | B104 | 1/2 | + | Listing. |
| 63 | \(\bar\Sigma_c(2455)^-\) | B104 | 1/2 | − | Listing. |
| 64 | \(\Sigma_c(2455)^{++}\) | B104 | 1/2 | + | Listing. This is the member named in H08. |
| 65 | \(\bar\Sigma_c(2455)^{--}\) | B104 | 1/2 | − | Listing. |
| 66 | \(\Xi_c^0\) | S048 | 1/2 | + | Quark-model assignment in the review traced by BN-E03. |
| 67 | \(\bar\Xi_c^0\) | S048 | 1/2 | − | Listing of the conjugate. No independent spin measurement supplied. |
| 68 | \(\Omega_c^0\) | S047 | 1/2 | + | Quark-model assignment in BN-E03. |
| 69 | \(\bar\Omega_c^0\) | S047 | 1/2 | − | Listing of the conjugate. |
| 70 | \(\Xi_{cc}^{++}\) | S068 | ? | ? | Unmeasured on this space. |
| 71 | \(\bar\Xi_{cc}^{--}\) | S068 | ? | ? | Unmeasured on this space. |
| 72 | \(\Lambda_b^0\) | S040 | 1/2 | + | Quark-model assignment in BN-E03. CMS and LHCb measured production and decay angular observables, S040A01. |
| 73 | \(\bar\Lambda_b^0\) | S040 | 1/2 | − | Listing. A conjugate reconstruction supplies no separate absolute projection. |
| 74 | \(\Sigma_b^-\) | S026 | 1/2 | + | Assignment requiring confirmation in BN-E03. |
| 75 | \(\bar\Sigma_b^+\) | S026 | 1/2 | − | Listing. |
| 76 | \(\Sigma_b^0\) | S026 | 1/2 | + | Listing. |
| 77 | \(\bar\Sigma_b^0\) | S026 | 1/2 | − | Listing. |
| 78 | \(\Sigma_b^+\) | S026 | 1/2 | + | Listing, with the family qualification above. |
| 79 | \(\bar\Sigma_b^-\) | S026 | 1/2 | − | Listing. |
| 80 | \(\pi^+\) | S008 | 0 | − | Listing for the parent. S008POL measures the **outgoing muon’s** polarization. |
| 81 | \(\pi^-\) | S008 | 0 | − | Listing for the parent. S008POL note 2 identifies the negative-sign daughter analysis. |
| 82 | \(\pi^0\) | S009 | 0 | − | Event. Decay channels in the S009 decay modes. No independent parent rotation scan in S009. |
| 83 | \(K^+\) | S010 | 0 | − | Listing for the parent. S010PL measures a daughter polarimeter product. |
| 84 | \(K^-\) | S010 | 0 | − | Listing. S010PL’s positive-parent result supplies no second spin determination. |
| 85 | \(K^0\) | S011 | 0 | − | Listing. |
| 86 | \(\bar K^0\) | S011 | 0 | − | Listing. |
| 87 | \(K_S^0\) | S012 | 0 | − | Listing. A lifetime or decay filter does not measure \(J\). |
| 88 | \(K_L^0\) | S013 | 0 | − | Listing. |
| 89 | \(\eta\) | S014 | 0 | − | Listing. No primary spin-discrimination bins supplied. |
| 90 | \(D^+\) | S031 | 0 | − | Tagged whole. S031 supplies daughter properties, without a primary parent-spin inverse. |
| 91 | \(D^-\) | S031 | 0 | − | Listing for the signed partner. |
| 92 | \(D^0\) | S032 | 0 | − | Tagged whole. The charm flavour tag and its recoil do not measure \(J\). |
| 93 | \(\bar D^0\) | S032 | 0 | − | Listing for the opposite flavour tag. |
| 94 | \(D_s^+\) | S034 | 0 | − | Listing. |
| 95 | \(D_s^-\) | S034 | 0 | − | Listing. |
| 96 | \(B^+\) | S041 | 0 | − | Quark-model assignment requiring confirmation in BN-E03. |
| 97 | \(B^-\) | S041 | 0 | − | Same qualification. |
| 98 | \(B^0\) | S042 | 0 | − | Same qualification. |
| 99 | \(\bar B^0\) | S042 | 0 | − | Same qualification. |
| 100 | \(B_s^0\) | S086 | 0 | − | Same qualification. |
| 101 | \(\bar B_s^0\) | S086 | 0 | − | Conjugate listing. |
| 102 | \(B_c^+\) | S091 | 0 | − | Quark-model assignment requiring confirmation in BN-E03. |
| 103 | \(B_c^-\) | S091 | 0 | − | Conjugate listing. |
| 104 | \(J/\psi(1S)\) | M070 | 1 | − | Event. Formation and decay channels, including M070W1 for \(e^+e^-\), in the M070 decay modes. The extract holds no production or daughter angular distribution. The BESIII \(\Lambda\bar\Lambda\) joint angles are a reserved test. |
| 105 | \(\Upsilon(1S)\) | M049 | 1 | − | Vector-quarkonium listing. No primary parent angular distribution in the M049 extract. |
| 106 | \(P_c(4312)^+\) | B185 | ? | ? | Unmeasured on this space. The \(J/\psi\,p\) peak supplies no spin magnitude. |
| 107 | \(Z_c(3900)^+\) | M210 | 1 | + | Event. BESIII \(\pi^+\pi^-J/\psi\), Ablikim 2017J. M210M/W give energy and width analyses. The angular likelihood is absent. |
| 108 | \(T_{cc}^+\) | M265 | ? | ? | Unmeasured on this space. The \(D^0D^0\pi^+\) tag supplies no spin magnitude. |
| 109 | \(\Xi_{cc}^+\) | S065 | ? | ? | Unmeasured on this space. Listed search partner outside the 41-member roster. |
| 110 | \(\bar\Xi_{cc}^-\) | S065 | ? | ? | Unmeasured on this space. |

The property locators above are entry codes in the corresponding frozen files. The 41-member roster counts a named member once. The charge-state extract also contains conjugates, other members of listed families, neutral-kaon filters and the two S065 rows. All 109 individual rows match the entry, name and \(J\) of a wider row. [Leptons](../evidence/III-pat/properties_leptons.md) · [Neutrinos](../evidence/III-pat/neutrinos.md) · [Quarks](../evidence/III-pat/properties_quarks.md) · [Bosons](../evidence/III-pat/properties_bosons.md) · [Baryons](../evidence/III-pat/properties_baryons.md) · [Mesons](../evidence/III-pat/properties_mesons.md) · [Exotics](../evidence/III-pat/properties_exotics.md) · [Named roster](III-hadrons.md#h-roster)

### What the instruments read

<a id="sp-instruments"></a>

| Preparation and instrument | Number, uncertainty and provenance | Use on the spin space |
|---|---|---|
| Gerlach–Stern collimated silver beam, magnet off/on, deposition plate | Two resolved branches with the gradient. **OBSERVED** at the primary source. The extract supplies neither a spatial uncertainty nor calibrated positions relative to the off trace. Silver is an atomic control outside the frozen particle rows. | Constrains analyser response. An absolute angular impulse requires a measured recipient. [Gerlach and Stern](https://doi.org/10.1007/BF01326983) |
| Werner et al., neutron interferometer, precession in one arm | Fringe return after \(4\pi\), with the relative sign change at \(2\pi\) in the registered turn comparison. **OBSERVED** for the count fringe. Angle and count uncertainties, visibility, background and exposure by setting are absent. | Tests an odd rotation character. A full turn distinguishes its sign from an even character. [Werner et al.](https://doi.org/10.1103/PhysRevLett.35.1053) · [Agreed reduction](I-sp.md#isp-anchors) |
| Electron and positron traps | Fan’s single-electron result in S003MM is \((1159.65218059\pm0.00000013)10^{-6}\) for the reduced anomaly. Van Dyck’s separate positron result is \((1159.6521879\pm0.0000043)10^{-6}\). Resonance settings and axial shifts are **OBSERVED in the cited experiments**. The free-particle reductions are **IMPORT**. S003MM note 4 excludes the positron from the electron average. | Constrains the magnetic rotation relative to orbital motion. The free spin eigenfrequency is a different input. [Fan et al.](https://doi.org/10.1103/PhysRevLett.130.071801) · [Van Dyck et al.](https://doi.org/10.1103/PhysRevLett.59.26) |
| Beta electron and positron polarimeters | Foil-analyser coincidences and reversal counts are **OBSERVED**. In units of \(v/c\), Geiger et al. report \(-0.94\pm0.06,-0.86\pm0.06,-0.90\pm0.22,-0.98\pm0.18,-0.69\pm0.10\) for P-32, Y-90, Pr-144, Au-198 and RaE. Greenberg et al. report \(-0.994\pm0.057\) for Co-60 at 194 keV. Page and Heinberg report positive Na-22 positron polarization of at least \(0.4\langle v/c\rangle\). These are **IMPORT** through analysing power, selection and energy calibration. | Constraints on specified preparations at specified energies. The spin belongs to the outgoing particle in these measurements. [Handedness, experimental inputs](../published/attributes/Handedness.md) |
| Muon ring calorimeters and proton NMR | Arrival times, energies and NMR settings are **OBSERVED**. S004220 gives \(R=\omega_a/\omega_p\) and \(a_\mu=R/(\lambda-R)\), with \(\lambda\) from muonium. S004MM combines signs. Bennett 2004 separately reports \((11659214\pm8\pm3)10^{-10}\) for the negative sign and \((11659203\pm6\pm5)10^{-10}\) for the positive sign. Reduced anomalies are **IMPORT**. | A driven rotation and its calibration. Bound-state QED enters the external muonium reduction at the precision of the quoted absolute comparison. [Bennett et al.](https://doi.org/10.1103/PhysRevLett.92.161802) · [Magnetism, experimental inputs](../published/attributes/Magnetism.md) |
| Daughter polarimetry after pion, kaon or muon decay | S008POL quotes Abela’s sign-converted \(-0.99\pm0.16\). S010PL note 1 quotes Aoki’s \(\xi P_\mu=-0.9996\pm0.0030\pm0.0048\). The listing’s \(P_\mu<-0.990\), 90%, **BEST LIMIT**, sets \(\xi=1\) and restricts the physical interval. S004PL gives \(1.00\pm0.04\), **OUR AVERAGE**, after a sign convention for the outgoing electron/positron. These are **evaluated or reduced, IMPORT**. | Constrains a daughter share times the response of its analyser. A parent spin or an elementary action cannot be read from these numbers. [Aoki et al.](https://doi.org/10.1103/PhysRevD.50.69) · [Meson properties](../evidence/III-pat/properties_mesons.md) |
| Goldhaber, Grodzins and Sunyar, electron capture in europium, resonant photon scattering and magnet reversal | The reversal-sensitive photon counts are **OBSERVED**. Negative neutrino helicity in this sample is **IMPORT** through recoil selection, photon analysis and nuclear angular assignments. The frozen material gives no calibrated signed angular impulse or uncertainty for it. | One tagged event constraint. The other five neutrino rows do not repeat this experiment. [Goldhaber et al.](https://doi.org/10.1103/PhysRev.109.1015) |
| Hadronic jets and tagged top daughters | G021K gives five vector-versus-scalar reports, with no summary value or error on \(J\). Q007SC gives, for example, D0’s \(0.89\pm0.22\) for a correlated-sample fraction, based on lepton-plus-jets and dilepton selections. Jet directions and daughter tracks are apparatus readings. The spin and correlation extractions are **IMPORT** through the production and response hypotheses. | Constraints on event distributions. Neither a jet direction nor that fraction reads an isolated internal spin. [DELPHI gluon comparison](https://doi.org/10.1016/0370-2693(92)92023-A) · [D0 correlation](https://doi.org/10.1016/j.physletb.2016.03.053) |
| \(W,Z,H\) and tau samples | UA1/UA2 measured signed charged leptons with transverse imbalance or energetic pairs. In S044CTT/CTN the tau-pair correlations are \(1.01\pm0.12\) and \(0.08\pm0.14\), **OUR AVERAGE**. S126CP has no summary value. Its note 31 reports that the specific alternatives tested by ATLAS against \(0^+\) were excluded above 97.8% confidence. **IMPORT** for those reductions. | S044CTT is a correlation of two daughters. S126CP tests particular angular and production hypotheses. A one-dimensional isotropic distribution alone cannot identify a scalar. [Agreed boson evidence](III-bosons.md#bos-higgs) · [ATLAS angular analysis](https://arxiv.org/abs/1307.1432) |
| Hyperon and resonance samples | S040A01 note 2 gives CMS transverse \(\Lambda_b\) production polarization \(0.00\pm0.06\pm0.06\). B033A2 gives \(-0.262\) to \(-0.255\) to \(-0.248\ {\rm GeV}^{-1/2}\), **OUR ESTIMATE**, for a helicity amplitude. M210 cites BESIII’s approximately 6,000-event charged-mode analysis. The first two numbers are **IMPORT** as reductions. | A polarization can vanish in a spin-carrying ensemble. A transition amplitude has different units from angular momentum. For M210 the spin comparison needs the angular data and detector response. [CMS](https://doi.org/10.1103/PhysRevD.97.072010) · [BESIII](https://doi.org/10.1103/PhysRevLett.119.072001) |

For a proposed parent-spin inference by balance, choose one origin \(O\) and include spin, orbital angular momentum, the interaction and every mechanical recipient. The branch test is
\[
 \Delta\!\left[\sum_a\{\mathbf S_a+(\mathbf x_a-O)\times\mathbf p_a\}
                         +\mathbf J_{\rm int}\right]=0 .
\]
It is **DERIVED** for the specified rotation-symmetric apparatus. Its use for every particle decay is an additional physical premise. OP-02 gives energy and linear-momentum balances at their stated domains. Neither balance supplies the missing daughter spins, orbital distribution or interaction torque. The source-to-parent inverse stops here for the rows marked **Event**. [OP-02](OP-02.md#op02-analyser) · [Hadron spin comparison](III-hadrons.md#h-spin)

### Wider population

Every charge state and repeated database row is counted in its printed place. A search entry can carry a comparison spin, as G033 does. These are counts of **listing entries**, with no claim of 1,170 detections. [Wider listing](../evidence/III-pat/all_particles_2026.md)

| Printed \(J\) | Frozen | Wider | Printed \(J\) | Frozen | Wider |
|---|---:|---:|---|---:|---:|
| 0 | 25 | 105 | 1/2 | 60 | 213 |
| 1 | 8 | 152 | 3/2 | 10 | 184 |
| 2 | 0 | 83 | 5/2 | 0 | 86 |
| 3 | 0 | 26 | 7/2 | 0 | 48 |
| 4 | 0 | 13 | 9/2 | 0 | 26 |
| 5 | 0 | 7 | 11/2 | 0 | 12 |
| 6 | 0 | 1 | 13/2 | 0 | 12 |
| `2++ or 4` | 0 | 1 | 15/2 | 0 | 8 |
| `>=5/2` | 0 | 4 | `?` | 6 | 172 |
| Blank | 1 | 17 | **Total** | **110** | **1,170** |

## P · The pattern

<a id="sp-pattern"></a>

1. **Frozen labels.** Let \(J_{\rm list}\) be the literal, definite numeric cell. On the 103 frozen rows on which it is defined,
   \[
   J_{\rm list}\in L_f=\{0,\tfrac12,1,\tfrac32\}.
   \]
   Every member occurs. Exceptions within that domain are **none**. Rows 70, 71, 106, 108, 109 and 110 have unknown spin. Row 25 has no particle. This predicate describes the extraction exactly. Its physical support is the instrument evidence in V, with the bounds stated there.

2. **Wholes and labels inside wholes.** In the 41 specifically named roster members the counts in the order \(0,\tfrac12,1,\tfrac32,?\) are \(15,15,3,5,3\). Over the 77 charge-state rows carrying those roster keys the counts are \(24,36,3,10,4\). On BN-E03’s **measured-spin hadron domain**, \((-1)^{2J}=(-1)^B\), with no reported exception. \(B\) is the classified signed baryon count, **IMPORT**. The measured-domain comparison survives at its agreed strength. Its numerical extension to the filled classification cells is arithmetic on labels. The six quark names and their six conjugates all list \(\tfrac12\). None of those twelve cells is an independent spin reading inside a whole. [BN spin comparison](OP-R%5BBN%5D.md#bn-spin) · [Hadron roster](III-hadrons.md#h-roster)

3. **Entries designated elementary by the classification.** On the 30 signed lepton, quark and boson rows, all 24 lepton and quark entries list \(\tfrac12\). The photon, gluon, \(W^+,W^-,Z\) list \(1\), and the Higgs lists \(0\). Exceptions are **none** in that defined population in either file. Removing the twelve quark assignments leaves 97 individual frozen rows across the other categories, with counts \(25,48,8,10,6\) in the order above. This last subtraction makes no assertion of an independently isolated gluon.

4. **Wider range.** Of 1,170 rows, 976 have exactly one numeric \(J\), in \(\{0,1,\ldots,6\}\cup\{\tfrac12,\tfrac32,\ldots,\tfrac{15}{2}\}\). Every displayed value occurs. Of these, 654 lie in \(L_f\) and 322 lie outside. A further five are definitely outside \(L_f\) without a unique numeric value. M082 prints `2++ or 4`. The four B068 charge-state rows print `>=5/2`. No fractional central value was manufactured for any of the five.

   For reproducibility, the complete set outside \(L_f\), using one-based **wider data-row** numbers, is

   `3, 52, 58–60, 69, 79–80, 89–90, 92–95, 97–99, 103–105, 114, 116, 118–119, 123, 125–133, 135–138, 140, 148, 151–159, 162, 193–196, 201–204, 217–228, 237–260, 283–286, 299–306, 311–314, 325–326, 333–334, 353–356, 371–372, 390, 394–395, 399, 420, 423, 427, 430, 451–453, 476–483, 496–499, 516–523, 528–531, 540–551, 556–567, 620–627, 644–651, 660–675, 684–747, 776–779, 788–795, 798–799, 844–849, 874–879, 892–903, 910–915, 982–985, 1024–1025, 1110–1111`.

5. **Instrument pattern.** In the neutron preparation, the one-arm rotation fringe distinguishes \(2\pi\) from \(4\pi\). In the silver preparation the gradient resolves two branches. The finite bounds are the calibrated rotations and resolution of those particular experiments. The frozen files carry the observations at their primary-source status and omit the bin uncertainties needed for a new quantitative comparison. These observations concern one neutron preparation and one atomic analyser. There is no observational predicate in the files equating every listed \(J\) to an independently registered internal projection.

## M · The match

<a id="sp-waves"></a>

### Geometry, frequency and rotation reading

**Conditional on [spin A1–A3, M1 where a laboratory turn is read].** At an external event \(x\), the internal point is \(z=(z_1,z_2)\in\mathbb C^2\), \(z^\dagger z=1\), or equivalently the first column of \(U\in SU(2)\). The complex value \(\Phi(U,\tau)\), its mode coefficients and \(x\) are distinct. Take the positive unit round metric and normalized Haar measure. The sphere is closed, with smooth waves and no spatial boundary term. [Geometry and action](I-sp.md#isp-wave) · [Turn identification](OP-R%5Bsp%5D.md#sp-return)

<details><summary>See the math</summary>

Write \(z_1=\cos\eta\,e^{i\alpha}\), \(z_2=\sin\eta\,e^{i\beta}\), with \(0\leq\eta\leq\pi/2\) and each angle periodic modulo \(2\pi\). An angle drops out where its complex coordinate vanishes. Then
\[
 ds^2=d\eta^2+\cos^2\eta\,d\alpha^2+\sin^2\eta\,d\beta^2,\qquad
 d\mu=\frac{\sin\eta\cos\eta}{2\pi^2}\,d\eta\,d\alpha\,d\beta .
\]
The integral of the measure is one. The right circle acts as \(z\mapsto e^{i\xi}z\). Its character on the wave is \(e^{-ik\xi}\). Return at \(2\pi\) gives integral \(k\) for a nonzero wave. OPL-0379 selects \(k=1\) for the occupied branch.

The proper-time action and its Euler equation are
\[
 \mathcal S_{\rm wave}=\frac I2\int
 (|\partial_\tau\Phi|^2-\Omega^2|\nabla_K\Phi|^2)\,d\mu\,d\tau,
 \qquad \partial_\tau^2\Phi=\Omega^2\Delta_K\Phi.
 \tag{1}
\]
A3 takes the isotropic short-range spatial energy in its exact continuum limit and supplies the quadratic time storage. Variation at fixed temporal ends gives (1) by integration by parts.

For a homogeneous harmonic \(r^\ell Y\) in four real dimensions, the radial part of the flat Laplacian gives \(\ell(\ell+2)r^{\ell-2}Y\). Cancellation with the angular part gives \(-\Delta_KY=\ell(\ell+2)Y\). At bidegree \((p,q)\) in \(z,\bar z\), the right phase is \(e^{i(p-q)\xi}\). Thus
\[
 q-p=k,\quad p+q=\ell,\quad
 \ell=|k|+2h,\ h\in\mathbb Z_{\ge0},\qquad
 d_{\ell,k}=(p+1)(q+1)-pq=\ell+1 .
 \tag{2}
\]
The subtracted polynomials are the multiples of \(r^2\) from bidegree \((p-1,q-1)\). Round harmonics exhaust the smooth spectral modes. A physical left turn is \(T_g\Phi(U)=\Phi(g^{-1}U)\) on M1. A highest-weight wave and its proper angular frequency are
\[
 Y_{\ell,k}
 =\sqrt{\frac{(\ell+1)!}{p!\,q!}}\ z_2^p\bar z_1^q,\qquad
 j=\ell/2,\qquad \omega_\ell=\Omega\sqrt{\ell(\ell+2)} .
 \tag{3}
\]
Each mixed derivative \(\partial_{z_i}\partial_{\bar z_i}\) annihilates the monomial. With \(t=|z_1|^2\), the normalized Haar integral reduces to \(\int_0^1t^q(1-t)^pdt=p!q!/(\ell+1)!\). Under a left turn about \(z\), the phase is \(e^{-i\ell\theta/2}\). Successive lowering in this rotation family gives \(2j+1=\ell+1\) weights \(m=-j,-j+1,\ldots,j\), exhausting the dimension in (2). A turn through \(2\pi\) acts by \((-1)^\ell=(-1)^k\).

For \(k=\ell=1\), the basis is \(\sqrt2\,\bar z_1,\sqrt2\,\bar z_2\). The proper-time wave is
\[
 \Phi=Ae^{-i\omega_1\tau}\sqrt2\,z^\dagger u,\quad u^\dagger u=1,\qquad
 \omega_1=\sqrt3\,\Omega .
\]
Here \(\omega_1\) denotes the frequency of **degree one**. I-sp calls this lowest frequency \(\omega_0\). The true degree-zero eigenvalue is zero. For the normalized positive-frequency wave,
\[
 Q=-I\,\mathrm{Im}\langle\Phi,\partial_\tau\Phi\rangle
    =I\omega_\ell|A|^2,\qquad
 E_{\rm sp}=\tfrac I2(\|\partial_\tau\Phi\|^2+
                    \Omega^2\|\nabla_K\Phi\|^2)=\omega_\ell Q .
 \tag{4}
\]
Its intensity is stationary. Its phase evolves. The conjugate-variable calculation of I-sp differentiates the kinetic action with respect to a registered axis rate, giving \(S_a=Q\,u^\dagger J_a u\), with \(J_a=\sigma_a/2\) in the doublet. Hence its two eigenchannels have \(S_{\bf n}=\pm Q/2\). A coherent doublet has \(|\mathbf S|^2=Q^2/4\), whereas \(Q^2\sum_a J_a^2=3Q^2\,1/4\). These are respectively the squared rotation-charge vector and the sum of three axial second moments.

In an equal-arm coherent comparison with a positive-axis state, the constructive-port fraction is
\[
 \left|\frac{1+e^{-i\theta/2}}2\right|^2=\cos^2(\theta/4).
 \tag{5}
\]
At \(0,2\pi,4\pi\) it is \(1,0,1\) for ideal contrast. An experimental fringe with finite visibility tests its period and relative phase. It need not attain zero counts.

</details>

### Granularity, completion and the scalar

<a id="sp-grain"></a>

The physical choices C-LIFT and C-DOMAIN do real work. The wave equation alone allows continuous rescaling. Their complete-packet test selects every positive integral multiple of \(s_*\) in an admitted positive-frequency family. It leaves coherent shares continuous. [GT foundation](OP-R%5BGT%5D.md#gt-lift) · [Agreed spin admission](II-granularity.md#ng-spin)

<details><summary>See the math</summary>

In a finite positive-frequency family let \(b_a=\sqrt{I\omega_a}\,a_a\). Orthogonality in (4) gives \(Q=b^\dagger b\) and \(E_{\rm sp}=\sum_a\omega_a|b_a|^2\). On fixed \(Q>0\) normalize \(b=\sqrt Q\,e^{-i\chi}u\). The canonical one-form is
\[
 -\mathrm{Im}(b^\dagger db)=Q(d\chi-a_c),\qquad a_c=-iu^\dagger du .
\]
On a projective line in coefficient space, take \(u_N=(\cos(\theta/2),e^{i\varphi}\sin(\theta/2))\), \(u_S=e^{-i\varphi}u_N\). The two local connection forms differ by \(d\varphi\). The fixed-action curvature is \(Q\,da_c\) and its integral is \(2\pi Q\). This integral exists for every \(Q>0\). C-LIFT compares phases with curvature \(Q\,da_c/s_*\). Its transition around the equator is \(e^{iQ\varphi/s_*}\), so
\[
 e^{2\pi i Q/s_*}=1
 \quad\Longleftrightarrow\quad Q=ns_*,\quad n=1,2,\ldots .
 \tag{6}
\]
Conversely the \(n\)-th power of the phase bundle realizes each integer. C-DOMAIN applies the comparison to every projective line of an admitted finite family. Testing only the highest-weight rotation orbit at \(j=3/2\) would give the weaker condition \(3Q/s_*\in\mathbb Z\). A line in the full four-mode family has period \(2\pi Q\), restoring (6).

For every nonzero, single-degree eigenchannel the witness is therefore
\[
 \Phi_{\ell k m n}=
 \sqrt{\frac{ns_*}{I\omega_\ell}}\,Y_{\ell k m}e^{-i\omega_\ell\tau},
 \qquad R_{\rm axis}=(j,mns_*),\qquad E_{\rm sp}=ns_*\omega_\ell .
 \tag{7}
\]
Equation (7) passes the complete-action comparison on that carrier. The sign and units of its second component are those of mechanical angular momentum, J s. \(n\) counts action steps in one complete packet. It neither counts particles nor changes \(j\).

For \(\ell=k=0\), invariance under all left turns implies \(\Phi(U)=\Phi(1)\) by taking \(g=U\). Equation (1) gives \(\ddot\Phi=0\). Boundedness for all time gives \(\dot\Phi=0\), hence \(Q=E_{\rm sp}=\mathbf S=0\). This scalar is a valid bounded spin-space configuration of a whole with energy elsewhere. No \(n\ge1\) in (7) realizes it. A doublet with \(u=(1,1)/\sqrt2\) also has \(S_z=0\), while \(|\mathbf S|=Q/2\). The zero axial channel in a triplet gives a third distinct case.

</details>

### Witness for every definite \(J\)

Use \(n=1\) as a witness in each positive-degree row. Equations (3) and (7) then specify its normalized mode, amplitude, energy and all its axial readings. The table gives the highest axial component. The same labels can occur at other action steps. The \(k=2\) rows use the different right return explicitly calculated in I-sp. Its occupation by a particular species remains a constraint. That right return, \(\Phi(Uh_\xi)=e^{-2i\xi}\Phi(U)\), is not the one OPL-0379 selects for the occupied branch. I-sp gives the \(k=2\) triplet as representation capacity on the round Geometry, and GT registers its complete-packet test with right character \(k=1\). The \(k=2\) rows and their complete-phase witnesses are therefore **conditionally constructed on [OPL-0373 and 0378, a \(k=2\) right return in place of OPL-0379, OPL-0178, M1, C-LIFT and C-DOMAIN applied to that family]**. The algebra of (6) is the same on every finite positive-frequency family. Which families are admitted is part of D2. [Overtones, new winding and scalar](I-sp.md#isp-sectors)

| Listed \(J\) | \(k,\ell\) | \(p,q\) in (3) | \(\omega_\ell^2/\Omega^2\) | \(E_{\rm sp}/(s_*\Omega)\) | Highest \(S_z/s_*\) |
|---:|---|---|---:|---|---:|
| 0 | 0, 0 | 0, 0 | 0 | 0, bounded scalar | 0 |
| 1/2 | 1, 1 | 0, 1 | 3 | \(\sqrt3\) | 1/2 |
| 1 | 2, 2 | 0, 2 | 8 | \(\sqrt8\) | 1 |
| 3/2 | 1, 3 | 1, 2 | 15 | \(\sqrt{15}\) | 3/2 |
| 2 | 2, 4 | 1, 3 | 24 | \(\sqrt{24}\) | 2 |
| 5/2 | 1, 5 | 2, 3 | 35 | \(\sqrt{35}\) | 5/2 |
| 3 | 2, 6 | 2, 4 | 48 | \(\sqrt{48}\) | 3 |
| 7/2 | 1, 7 | 3, 4 | 63 | \(\sqrt{63}\) | 7/2 |
| 4 | 2, 8 | 3, 5 | 80 | \(\sqrt{80}\) | 4 |
| 9/2 | 1, 9 | 4, 5 | 99 | \(\sqrt{99}\) | 9/2 |
| 5 | 2, 10 | 4, 6 | 120 | \(\sqrt{120}\) | 5 |
| 11/2 | 1, 11 | 5, 6 | 143 | \(\sqrt{143}\) | 11/2 |
| 6 | 2, 12 | 5, 7 | 168 | \(\sqrt{168}\) | 6 |
| 13/2 | 1, 13 | 6, 7 | 195 | \(\sqrt{195}\) | 13/2 |
| 15/2 | 1, 15 | 7, 8 | 255 | \(\sqrt{255}\) | 15/2 |

For example, the \(j=3/2\) wave is \(\sqrt{12}\,z_2\bar z_1^2\) before multiplication by the amplitude and time factor in (7). Its squared-frequency gap from the doublet is \(12\Omega^2\). At fixed complete action a pure transition to the lowest, highest-weight doublet would release \(Q\Omega(\sqrt{15}-\sqrt3)\) and \(Q\) of axial angular momentum. Those quantities need recipients. The solved doublet analyser has no matrix element for this transition. The wider `2++ or 4` entry has witnesses in both indicated rows. The `>=5/2` entries specify a bound and have no unique witness degree.

### Outcomes of the comparison

| Value being compared | Outcome | Exact content |
|---|---|---|
| Odd neutron full-turn sign | **Consequence**, conditional on the occupied odd character and M1 | \(T_{2\pi}=-1,\ T_{4\pi}=1\), independent of \(A,I,\Omega,s_*\). The observation selects odd parity among possible windings. Higher odd degrees also pass this sign test. |
| Two axial channels of the elementary lowest doublet | **Consequence**, conditional on A1–A3, M1 and the two-channel readout | \(d_{1,1}=2\), \(S_{\bf n}=\pm s_*/2\) at \(n=1\). The two resolved silver deposits constrain realization of that readout in silver. Branch positions require the silver beam speed, gradient, geometry and off trace. On I-sp's G-exchange, an overlap strength \(\varepsilon(\mathbf R)\) that varies with external separation gives eigenchannel forces \(10/9\) and \(8/9\) in units of \(\omega_0Q\nabla_{\mathbf R}\varepsilon\), both on one side of the undeflected trajectory for a gradient of fixed sign, while a pure signed dipole interaction puts them on opposite sides. I-sp names the registered midpoint relative to the off trace as the test of that common displacement. Two deposits alone do not distinguish the two interactions. |
| A tagged whole reported with \(J=\tfrac12\) | **Constraint** on occupation | If this is its single-degree internal reading, \(\ell=1,\ \lvert k\rvert=1\). The wave and both channel values are consequences on that branch. Tagging a particular particle adds a different identification. |
| A tagged whole reported with \(J=\tfrac32\) | **Constraint** on occupation | \(\ell=3\), with \(k=\pm1,\pm3\) permitted by (2). The \(k=1\) overtone above is explicit and complete on (6). No species or \(n\) is selected by the harmonic index. |
| A tagged timelike whole reported with \(J=1\) | **Constraint** on occupation | The selected \(k=1\) branch has no degree two. I-sp's alternative \(k=2,\ell=2\), representation capacity on the round Geometry, has a complete-phase witness at the status stated with the witness table, and projections \(+s_*,0,-s_*\) at \(n=1\). A signed \(W\), a \(Z\), or a vector hadron requires its own registered tag. |
| A tagged whole reported with \(J=0\) | **Constraint** on the whole’s spin preparation | The bounded scalar supplies exactly the empty spin reading. Its zero action and energy follow from (1). A positive-rest-energy scalar whole can carry its energy in the inertia wave, as the Higgs preparation demonstrates. |
| Measured-domain whole pattern \((-1)^{2J}=(-1)^B\) of P, item 2 | **Constraint** on the sector | On a single-degree wave (2) gives \((-1)^{2j}=(-1)^k\). On BN-E03's measured domain the pattern therefore selects \(k\equiv B\pmod 2\) in a one-sector representation, as BN states. The Form relates no right character to the classified \(B\), **IMPORT**. BN's stronger trial \(k=B\) passes all three nuclear parity tests and fails the evaluated helium-3 and helium-4 spin magnitudes, **IMPORT as an evaluation**. [BN spin comparison](OP-R%5BBN%5D.md#bn-spin) |
| A source-specific normalized mean projection \(P_{\bf n}\in[-1,1]\) | **Constraint** on that preparation and its analyser | On the doublet choose \(u=(\sqrt{(1+P_{\bf n})/2},e^{i\delta}\sqrt{(1-P_{\bf n})/2})\) in the analyser basis. Then \(2S_{\bf n}/Q=P_{\bf n}\), \(E_{\rm sp}=\sqrt3\,\Omega ns_*\). The entire phase \(\delta\) remains available. An ensemble can give the same mean. A single complete endpoint has one channel. |
| Higher definite wider labels | **Constraint** if independently read on a tagged whole | Each degree in the witness table passes the mathematical test at its stated return. The database comparison supplies no tag-to-wave map. |

A bare classification entry, an unmeasured entry and an external optical helicity are outside the domain of the three outcomes for an **observed internal value**. The available evidence establishes no internal-\(J\) **Alarm**. In particular, an observed positive-rest-energy scalar whole does not assert a positive-action scalar *spin store*. Demanding that store would create a conflict with (4) that the observation never makes.

**Light and the gluon.** For light, \(\Pi_\perp=1-\hat{\mathbf k}\hat{\mathbf k}^{T}\) has rank two. The external circular vectors \((\mathbf e_1+i\sigma\mathbf e_2)/\sqrt2\) acquire \(e^{-i\sigma\alpha}\) under rotation about the ray. An occupied internal mode with \(j>0\) has \(\omega_\ell>0\) and \(Q\omega_\ell>0\). On PH's matched travelling channel, with WM MS-P3's local moving-body comparison (**IMPORT**, §3), its rest invariant obeys \(E^2-c^2P^2\ge(Q\omega_\ell)^2>0\). Thus the spin space is excluded exactly for polarization of the directed null photon on that channel. Maxwell’s transverse restriction is **IMPORT** where used to specify optical propagation. For the gluon, III-61 gives a signed colour-loop reading and jet constraints. It has no independent tag of an isolated gluon’s spin. The photon’s exact exclusion supplies no gluon exclusion. For \(W^\pm,Z\) the triplet is internal capacity. For \(H\) the bounded scalar has zero spin-store energy. [Photon](../published/attributes/The-Photon.md#e1) · [Gluon](III-bosons.md#bos-gluon) · [Charged weak candidates](III-bosons.md#bos-w) · [Neutral weak candidate](III-bosons.md#bos-z) · [Scalar](III-bosons.md#bos-higgs)

### One complete observation in the constructed analyser

<a id="sp-event"></a>

**HINT.** 28 November 2026, `msg_714`, OPL-0006, no ruling ID supplied.

> A record isn't anything. It's just an observation that collapses the wave function"
> Yes, and remember that our premise that it collapses everywhere at once and separately in each internal dimension

The input is the agreed [I-03 of 28 November 2026](I-03.md#i03-time). **I03-TIME** is **conditionally constructed on [COL-P08–P16, C-LIFT, C-DOMAIN, CE preparation]** for the complete point laboratory. The necessity of one \(T_*\) for the entire correlated configuration is **stopped at [equation (T) admits balanced intermediate physical-store readings and assigns no time to changes invisible to those readings]**. **I03-SPACE** is **conditionally constructed on [GEO-E06, LT-P04–P09, FC57, COL-P17]** for the separate interfaces and their shared supported outcome. Necessity from conservation is **stopped at [equation (S) fixes a set of equal-total endpoints and does not supply the sector-initiated support or any component event map]**. [Separate-space result](I-03.md#i03-space)

<details><summary>See the math</summary>

For \(Q=s_*\), let \(P_\sigma=(1+\sigma\mathbf n\cdot\boldsymbol\sigma)/2\). In the prepared lossless analyser the prospective shares are \(p_\sigma=b^\dagger P_\sigma b/Q\). The two orthogonal projectors sum to the identity. C-END preserves \(Q\) and requires each occupied terminal component to be complete. Equation (6) then gives \(n_++n_-=1\) in nonnegative integers. The two possible allocations are \((1,0),(0,1)\).

At the common ready and capable time, the supported spin endpoint is
\[
 b'_\sigma=P_\sigma b/\sqrt{p_\sigma},\quad
 \mathbf S'_\sigma=\sigma Q\mathbf n/2,\quad
 \mathbf L'=\mathbf L-(\mathbf S'_\sigma-\mathbf S).
\]
The other participants use their own maps with the same \(\sigma\). In the worked preparation \(\mathbf n\cdot\mathbf S=Q/4\), so \(p_+=3/4,p_-=1/4\). The overlap drive is \(W=\Gamma(9Q/2+\mathbf n\cdot\mathbf S)=19\Gamma Q/4\). From zero accumulated action the trigger time on the local clock is \(s_*/W=4/(19\Gamma)\). With zero drive there is no crossing. The prepared oscillator phase selects a single supported outcome. A conditionally uniform phase gives the displayed ensemble shares.

In units \(\Gamma Q\), the initial buffer is 1 and the pointer releases \(1/4\). The change of top plus spin-interaction energy is \(D_\sigma=1/4-\sigma/2\). The two final buffers are \(1+1/4-D_+=3/2\) and \(1+1/4-D_-=1/2\). Both are positive. Each branch gives \(\Delta H=0,\ \Delta\mathbf P=0,\ \Delta(\mathbf S+\mathbf L)=0\). This is a constructed observation on the elementary doublet. It supplies no such analyser for a degree-three packet, a decaying hadron or an isolated gluon. MS bounds displacement on a specified space. It adds no propagation time or occurrence law for this update. [Point analyser](I-sp.md#isp-event) · [Worked branches](I-sp.md#isp-event-example)

</details>

### The energy difference that a spin frequency predicts

<a id="sp-energy"></a>

Take the proton and \(\Delta(1232)^+\), both classified with the same \(uud\) content. S016M gives \(938.27208943\pm0.00000029\) MeV, **OUR EVALUATION**. B033M, the listing's estimate for the mixed charge states of \(\Delta(1232)\), gives \(1230\) to \(1232\) to \(1234\) MeV, **OUR ESTIMATE**. Subtraction gives a central difference of \(293.72791057\) MeV and endpoints \(291.72791057,295.72791057\) MeV before propagating the much smaller proton uncertainty. The endpoints describe the listing’s range. They carry no stated Gaussian significance. Both inputs are **evaluated, IMPORT**. [Frozen energy entries](../evidence/III-pat/particles_summary.md)

For distinct carried stores \(a\), including the interaction once relative to the same reference, the rest-frame identity is
\[
 \Delta e_{\rm whole}=
 \Delta E_{\rm sp}+
 \Delta\!\left(\sum_{\text{other distinct }a}E_a+U_{\rm int}\right).
 \tag{8}
\]
To see the ownership, write each separate proper-time action on the same centre as \(L_t=fL_0(y,\dot y/f)\). At fixed \(y,\dot y\), differentiation gives \(\partial_f L_t=L_0-(\dot y/f)\partial_{\dot y/f}L_0=-E_{\rm own}\). Derivatives add for actual distinct terms in the action. A second reading of the same term does not add a second energy. This is conditional on spin G2 and inertia IP3 where that common centre coupling is used. [Inertia centre](I-in.md#in-centre) · [Ownership of stores](../published/attributes/What-Mass-Is-Made-Of.md#ownership)

If the two spin waves are respectively pure degrees one and three, (4)–(7) give
\[
 \Delta E_{\rm sp}=\Omega s_*(n_\Delta\sqrt{15}-n_p\sqrt3).
 \tag{9}
\]
At equal unit action it is \(\Omega s_*(\sqrt{15}-\sqrt3)\). Equation (9) is the spin-store prediction. The classification \(uud\) supplies neither the two \(n\)'s nor the second difference in (8). Equating the measured difference to (9) would silently set that second difference to zero. **The whole-energy inverse stops at (8).** The missing quantity is independently resolved work or energy for the other owned stores and their interaction in these two tagged preparations. The frozen list holds one further pair with the same classified content and different listed \(J\): \(n\) and \(\Delta(1232)^0\), both classified \(udd\). S017M gives \(939.5654219\pm0.0000005\) MeV, **OUR AVERAGE**. With the same B033M estimate the central difference is \(292.4345781\) MeV, with endpoints \(290.4345781,294.4345781\) MeV. Equations (8) and (9) apply to this pair unchanged, and its inverse stops at (8) in the same way. [Gap D3](#sp-gaps)

## A · Anchors and constraints

<a id="sp-anchors"></a>

**Anchors.** The eligible primary anchor set for \((I,\Omega,s_*)\) is empty. The agreed spin calibration is \(s_*=\hbar\), OPL-0381 **UNTRACED** as a physical identification, OPL-0405 **IMPORT** as received, OPL-0382 **IMPORT** for the SI definition. Its numerical consequence is given in N4. For the neutron preparation, the registered turn fixes one discrete combination \((-1)^k=-1\) on M1. A separately established single-degree magnitude \(J\) fixes \(\ell=2J\) for that preparation. This last inverse uses the physical identification with the tagged whole. Its use on a listing column alone returns a comparison degree.

**Constraints.**

| Observation | What it selects or bounds |
|---|---|
| Silver deposits and neutron fringe | Two resolved analyser branches in the silver preparation and odd turn character in the neutron preparation. The sign leaves every odd \(k\) possible. Even a fringe and a single free frequency do not establish roundness against the metric family in I-sp-V. |
| Spin-sensitive frequencies, moments and electric reversals | Properties of the apparatus-to-wave coupling. On the weak bilinear doublet response \(H_1=-\gamma_s\mathbf B\cdot\mathbf S\), the moment is \(\gamma_s\mathbf S\). A calibrated slope on an identified wave can fix a signed response coefficient. The isolated spin Form has no such measured coefficient in its three-constant register. |
| Polarization, angular correlations and recoil | Source-specific products of preparation shares, analyser response and daughter dynamics. For a calibrated two-port ensemble \(P_{\bf n}=(N_+-N_-)/[a(N_++N_-)]\) after acceptance and background corrections, with independently known analysing power \(a\). Without \(a\), the counts identify the product \(aP_{\bf n}\). |
| Tagged scalar, vector and higher-spin comparisons | The indicated degree, projection support and complete-wave condition for each **identified** carrier. A three-state internal triplet and a two-state external circular photon have separate readouts. |
| Pair counts, exclusion and reversals | The spin index derives the direction-free pair sign \((-1)^{2j}\) on the joint-wave premises. The counts constrain which pairs occur. A spatial parity or C-parity entry needs a physical reversal on the whole. |
| Whole rest energies and widths | Equation (8) constrains the total inventory. A resonance width or decay time needs a physical transition and its recipients. Neither supplies a free harmonic frequency. |

**The magnetic entries.** All central values in the next table are **evaluated, IMPORT**. AC means **OUR AVERAGE**, L means **BEST LIMIT**. The unit \(\mu_N\) is the conventional nuclear magneton. The entries retain their value as signed response constraints.

| Entry | Reduced value | Entry | Reduced value |
|---|---|---|---|
| S003MM, \(a_e\) | \(0.00115965218062\pm0.00000000000012\), AC | S004MM, \(a_\mu\) | \(0.00116592072\pm0.00000000015\), AC |
| S035MM, \(a_\tau\) | \([-0.0024,0.0047]\), 95%, L | S066MGM, incident neutrino sample | \(<6.4\times10^{-12}\mu_B\), 90%, L |
| S016MM, \(p\) | \(+2.7928473446\pm0.0000000008\,\mu_N\), AC | S016MM1, \(\bar p\) | \(-2.792847344\pm0.000000004\,\mu_N\), AC |
| S017MM, \(n\) | \(-1.9130428\pm0.0000005\,\mu_N\), AC | S018MM, \(\Lambda\) | \(-0.613\pm0.004\,\mu_N\), AC |
| S019MM, \(\Sigma^+\) | \(+2.458\pm0.010\,\mu_N\), AC | S020MM, \(\Sigma^-\) | \(-1.160\pm0.025\,\mu_N\), AC |
| S021MM, transition magnitude | \(1.61\pm0.08\,\mu_N\), AC | S023MM, \(\Xi^0\) | \(-1.250\pm0.014\,\mu_N\), AC |
| S022MM, \(\Xi^-\) | \(-0.6507\pm0.0025\,\mu_N\), AC | S022MM+, \(\bar\Xi^+\) | \(+0.657\pm0.034\,\mu_N\), AC |
| S024MM, \(\Omega^-\) | \(-2.02\pm0.05\,\mu_N\), AC | B033MM, B033MM+ | Individual radiative analyses, no summary value for either |

S016MM and S017MM use Mohr 2025, technique `RVUE`, in their summaries. The proton and antiproton trap frequencies and neutron/reference precession are the earlier instrument readings. A moment expressed in a magneton already uses an action unit. For the electron, trap, relativistic and cavity corrections enter the free-particle reduction. For the muon, S004220 identifies the muonium hyperfine input. For S035MM the cited ATLAS limit is a production analysis. S066MGM constrains source-dependent dipole combinations through scattering. S043WMG uses an anomalous-vertex comparison, and the Q007 dipole entries use specified production operators. None supplies a second, independently measured mechanical action at the precision quoted. The electron and neutron electric reversals constrain spin-linked electric slopes, with S003EDM \(<4.1\times10^{-30}\,e\,{\rm cm}\) and S017EDM \(<1.8\times10^{-26}\,e\,{\rm cm}\), both 90%, L. The electron conversion includes the molecular electric-setting calculation. [Magnetism](../published/attributes/Magnetism.md) · [Lepton properties](../evidence/III-pat/properties_leptons.md) · [Baryon properties](../evidence/III-pat/properties_baryons.md) · [Neutrino properties](../evidence/III-pat/neutrinos.md)

**Exact scope of the other index results.** Row 6 gives the moment direction on the bilinear doublet and leaves its coefficient to observation. Row 7 gives either sign of moment at net electric neutrality and leaves the nucleon wave and magnitude to observation. Row 8 gives \(d_{\rm spin}=-\tfrac12\partial_{\mathcal E}(H_+-H_-)=0\) on the separately built energies, because the electric energy has no spin argument and the free spin energy has no electric argument. That same uncoupled description gives no magnetic turning, while the precession experiments observe turning. The physical inputs to this discrepancy are the **UNTRACED** separated free energies, the absence of a source-dependent term on that branch, and the **OBSERVED** setting-dependent resonance or counts. The discrepancy locates a missing physical magnetic response. It leaves the free harmonic spectrum intact. Row 9 gives exact exclusion conditional on a direction-free joint wave, one exchange sign per kind and admission of such a pair. Row 24 gives exact mathematical involutions and leaves the implementation of spatial reflection and conjugation on tagged wholes open. Row 30 puts optical polarization in \(M^{3,1}\). [Agreed attribute index](I-index.md#idx-rows) · [Magnetic response foundation](OP-R%5BMG%5D.md#mgop-spin) · [Pair foundation](OP-R%5BEX%5D.md#exr-invariant)

## N · The test of numerical definition

<a id="sp-numeric"></a>

### N1 · Register

| Item | Unit and role | Status and fixing procedure |
|---|---|---|
| \(I>0\) | J s² for the declared dimensionless wave value. Multiplies the proper-time storage. | Unfixed at a registered amplitude unit. For an independently measured normalized raw amplitude, \(I=Q/(\omega_\ell\lvert A\rvert^2)\). |
| \(\Omega>0\) | \({\rm s}^{-1}\) on the packet clock. Sets all free angular frequencies. | Unfixed. \(\Omega=\omega_\ell/\sqrt{\ell(\ell+2)}\) at an identified positive degree. |
| \(s_*>0\) | J s. Common action step of complete spin packets. | Unfixed by eligible primary data. The inherited CAL value is retained separately. A tagged elementary eigenchannel gives \(s_*=2\lvert S_{\bf n}\rvert\) in the lowest doublet. |
| Unit radius, normalized Haar integral, axis convention, phase reference and epoch | Angular coordinates, measure, frame and wave-value convention | No additional scale. Roundness and the occupied return are physical selections. Rewriting \(\Omega=v/a_K\) introduces no second identifiable quantity. |
| \(k,\ell,m,n,A,u\), phase, mode shares | Per preparation | \(k,\ell,m,n\) are discrete where defined. The raw amplitude and coefficient direction belong to the prepared wave. Its overall phase needs a coherent reference to be read. |
| \(\varepsilon,\Gamma\), rotor inertia, port gain and shapes, buffer, pointer, readiness and phase preparation | Per apparatus or setting | I-sp gives their fixing equations. They vary between installations. They do not enter the count of universal spin constants. |

The register holds three entries, \(N=3\) counted with \(I\). Every reading the agreed Form constructs, \(Q\), \(E\), \(\mathbf S\), the port volumes, the CE drive and the SC carrier, uses the canonical variables \(b=\sqrt{I\omega}\,a\) only, so \(I\) is exchangeable with the unit of the wave's value. I-sp's verdict V-fix states that the normalization \((A,I)\mapsto(\lambda A,I/\lambda^2)\) “changes no action, energy or spin reading” and that declaring the wave-amplitude unit fixes it, “so it is a convention and not a physical stop.” Separating that convention, as N1 requires, leaves \(N=2\) physical scales, \(\Omega\) and \(s_*\). Both counts give \(r=0\) and the same verdict. The \(I\) row above applies only if a raw-amplitude standard independent of \(b\) is constructed; the agreed Form constructs none. [Full source register](I-sp.md#isp-anchors)

### N2 · Possible anchors and forward equations

| Available or required reading | Forward relation and domain | Eligibility |
|---|---|---|
| \(J\), multiplicity, turn sign, ideal normalized fringe | \(j=\ell/2,\ d=\ell+1,\ t=(-1)^k,\ F(\theta)=\cos^2(\theta/4)\) in the doublet comparison | Discrete or dimensionless shape constraints. Their sensitivity to all three constants is zero. The physical uncertainty of the neutron scan requires its bins. |
| Signed polarization and two-port counts | \(p_\pm=(1\pm P_{\bf n})/2\), after calibration. For a pure doublet \(P_{\bf n}=u^\dagger(\mathbf n\cdot\boldsymbol\sigma)u\). | Can determine one normalized preparation component for a calibrated tagged sample. The reductions in V include analysing power, selection, a decay coefficient or a production template. They supply no eligible complete single-particle state or scale row. |
| Magnetic splitting or precession | On the I-sp overlap \(\Delta\omega=\Gamma=2\varepsilon\sqrt3\Omega/9\). In a magnetic-moment comparison \(\mu_{\bf n}=\gamma_s S_{\bf n}\). | Without an independently identified overlap and \(\varepsilon\), a driven frequency does not isolate \(\Omega\). A magnetic slope with unknown \(\gamma_s\) leaves the action free. The ring and trap reductions in V measure different combinations. |
| Electric reversals, exchange coincidences, parity and C-parity | Zero electric slope on the separated energies. Exchange sign on the direction-free joint wave. Reversal eigenvalue only for a physical registered involution. | Constraints on couplings and pair or whole preparations. No forward absolute spin-scale equation from those counts. |
| Resonance energies, widths, daughter angles, lifetime and production ratios | Whole energy obeys (8). Angular-bin means require \(\mu_b=B_b+\int D_b(y)\,d\nu(y)\) for the tagged source, daughter map and detector response. | The spin-store allocation or source measure is absent. A width is not \(\omega_\ell\). The hadronic-production ratio, gravity tests and search limits carry no additional spin-frequency reading. |
| Elementary signed mechanical receipt | \(2\lvert S_{\bf n}\rvert=s_*\) for a separately tagged elementary lowest eigenchannel. A complete flip transfers \(\lvert\Delta L_{\bf n}\rvert=s_*\) to the accounted recipients. | Eligible in principle. No such absolute receipt, with calibrated torque and preparation, is supplied. |
| Proper free oscillation | \(\omega_1=\sqrt3\Omega\). A reference-clock reading would be \(f\sqrt3\Omega\) with an independently registered clock ratio \(f\). | Eligible in principle. No identified free internal eigenfrequency or calibrated free beat of two spin degrees is supplied. |
| Isolated spin-store energy and frequency | \(E_{\rm sp}=n s_*\omega_\ell\). At tagged \(n=1\), \(s_*=E_{\rm sp}/\omega_\ell\). At a fixed axis coupling a separately measured energy splitting and rate can also give \(Q=\Delta E_{\rm sp}/\Delta\omega\). | Eligible with independent stored-energy and clock readings. Converting the measured rate into energy with \(h\) and dividing back by the rate has no identifying power. |
| Raw wave amplitude | \(\lvert A\rvert^2=ns_*/[I\Omega\sqrt{\ell(\ell+2)}]\) in a normalized harmonic. | Eligible only with an independently registered raw-amplitude standard, degree and action. None supplied. |
| Received elementary calibration | \(s_*=h_{\rm SI}/(2\pi)\) on CAL | **IMPORT** as received. Its physical identification remains **UNTRACED** at its foundation. An exact unit conversion supplies no primary calibration of this particular packet. |

### N3 · Rank and indistinguishable families

On nonzero smooth observables define \(M_{aj}=\partial\ln F_a/\partial\ln c_j\), \(c=(I,\Omega,s_*)\), holding an independently registered preparation fixed. Signs, zero values and discrete labels are tested by direct equality. They require no logarithm at zero. The scale-sensitive, eligible measured matrix has **zero rows and three columns**. Including a positive dimensionless shape reading adds \((0,0,0)\). Hence
\[
 r=0,\qquad
 (I,\Omega,s_*)\longmapsto(\lambda I,\mu\Omega,\nu s_*),
 \qquad \lambda,\mu,\nu>0.
 \tag{10}
\]
These three independent directions leave all registered \(J\) labels, multiplicities, character signs and normalized turn predictions unchanged. A complete witness of the same \(n,\ell,u\) has \(A'=\sqrt{\nu/(\lambda\mu)}A\). Its unmeasured absolute energy and angular momentum may change. For the prospective splitting equation alone, replacing \(\varepsilon\) by \(\varepsilon/\mu\) leaves the splitting unchanged wherever the apparatus remains in its stated domain. Equation (10) claims invariance of the actual usable forward readings. It assigns no invented compensating energy to a hadron.

With only the received CAL equation the extra row is \((0,0,1)\), of rank one. For comparison, three **prospective independently measured** rows, elementary impulse, free frequency and raw amplitude squared, would give
\[
 \begin{pmatrix}0&0&1\\0&1&0\\-1&-1&1\end{pmatrix}
\]
of rank three. Its nonzero determinant also gives a global positive inverse through N1. This distinguishes absent evidence from a structural inability to fix the scales.

### N4 · Values

No combination has a numerical value obtained from an eligible scale anchor in this folder. On the received physical identification alone,
\[
 s_*=\frac{6.62607015\times10^{-34}}{2\pi}
       =1.054571817646\ldots\times10^{-34}\ {\rm J\,s},\qquad
 |S_{\bf n}|=5.27285908823\ldots\times10^{-35}\ {\rm J\,s}
\]
for an elementary lowest eigenchannel. The SI defining number has zero definitional uncertainty. The physical identification has no primary uncertainty determination in the supplied material. These are distinct statements.

### N5 · Separate test

There are zero newly fixed combinations and zero completed independent absolute-scale tests. The direct cross-check for CAL would compare \(2|S_{\bf n}|\) from mechanical receipt with \(E_{\rm sp}/\omega_1\) from independent energy and timing measurements. A degree-one frequency used to fix \(\Omega\) would predict \(\omega_3/\omega_1=\sqrt5\). An amplitude used to fix \(I\) would predict the amplitude of a separately prepared degree or action step. None of those second readings is supplied. The reserved BESIII joint angular distribution tests a tagged production-and-decay calculation, and remains unused in fixing any constant. [BESIII holdout](III-hadrons.md#h-roster)

### N6 · Verdict, resolutions and preparation counts

**Not numerically defined. \(N=2\) physical scales after the amplitude convention, \(N=3\) registered entries, \(r=0\).** The round geometry and the wave dynamics are mathematically specified on their stated premises. The wave witnesses and analyser example are reproducible. Three registered directions remain unfixed by eligible measurements; two of them, \(\Omega\) and \(s_*\), are physical scales, and the third is the amplitude convention of \(I\).

| Direction | Instrument and reading that would fix it | Required resolution |
|---|---|---|
| \(s_*\) | A calibrated angular-impulse recipient on a tagged elementary axial flip, accounting for the apparatus torque, or separate calorimetry and free timing of the same elementary spin store. | For a requested fractional uncertainty \(\eta\), require \(u(\Delta L_{\bf n})\le\eta s_*\) on a full flip. Distinguishing adjacent complete-action steps also requires a resolving interval smaller than their separation. |
| \(\Omega\) | Coherent timing against the packet clock of an independently indexed free mode, or an independently indexed free degree-three/degree-one beat. For the latter \(\Omega=\Delta\omega/(\sqrt{15}-\sqrt3)\). | \(u(\omega_1)\le\eta\sqrt3\,\Omega\), or \(u(\Delta\omega)\le\eta(\sqrt{15}-\sqrt3)\Omega\), including clock and line-identification uncertainties. |
| \(I\) at fixed wave unit | A calibrated quadrature or amplitude readout of that same harmonic, together with independently known \(Q,\omega_\ell\). | For \(I=Q/(\omega_\ell \lvert A\rvert^2)\), the fractional variance is \(v^T\Sigma_{\log}v\) with \(v=(1,-1,-2)\) for \(Q,\omega_\ell,\lvert A\rvert\). Require \(v^T\Sigma_{\log}v\le\eta^2\). Without such a unit, \(A\mapsto tA,\ I\mapsto I/t^2\) is an exact convention freedom. |

For example, \(\eta=0.01\) specifies a 1% measurement design, not a physical admission threshold. For the independent action inverse \(E_{\rm sp}/\omega_1\), the corresponding log-covariance vector is \((1,-1)\). A common clock error must be retained.

**Preparation count by row.** The V-table convention assigns the four zero counts to each of the 109 particle rows separately. No sign inherits its partner’s preparation. In row 34 the neutron fringe fixes one additional binary combination. In rows with an independently verified internal \(J\), a single-degree reading fixes one degree, \(\ell=2J\). The number of possible right characters at that degree is \(\ell+1\) before the occupied-branch selection. The listing alone supplies no independently certified row-by-row count of those inversions. At a positive fixed degree of dimension \(d=\ell+1\), a normalized pure orientation has \(2d-2\) real coordinates after removal of common phase. A phase measured relative to a second path adds one comparison. A single axial mean can constrain one real combination. None of the frozen signed rows supplies all these coordinates, \(n\) and an independently measured \(A\). For row 26 the internal occupied-mode count is exactly zero under the optical result. For the **constructed** scalar witness of row 31 the spin-store action is exactly zero. A zero-action store has no normalized orientation. Row 25 has no preparation.

### Runnable calculation and output

<a id="sp-code"></a>

Run this PowerShell block from the directory containing `evidence`. It reads the two frozen tables, tests every individual frozen row against the wider file, retains ambiguous tokens intact, and computes rank by exact integer row elimination. The three prospective equations enter only the measurement-design rank.

<details><summary>See the math</summary>

```powershell
function Read-Rows($path, $idCol, $jCol) {
    foreach ($line in Get-Content -Encoding UTF8 -LiteralPath $path) {
        if ($line -notmatch '^\| ') { continue }
        $c = $line -split '\|'
        $id = $c[$idCol].Trim()
        if ($id -notmatch '^[A-Z][0-9]{3}$') { continue }
        @{ Id=$id; Name=$c[($idCol+1)].Trim(); J=$c[$jCol].Trim() }
    }
}
function Rank3($rows) {
    $basis = @{}
    foreach ($row in $rows) {
        $v = @($row[0], $row[1], $row[2])
        for ($j=0; $j -lt 3; $j++) {
            if ($v[$j] -eq 0) { continue }
            if (!$basis.ContainsKey($j)) { $basis[$j]=$v; break }
            $b=$basis[$j]
            $x=$v[$j]
            for ($k=$j; $k -lt 3; $k++) {
                $v[$k]=$b[$j]*$v[$k]-$x*$b[$k]
            }
        }
    }
    $basis.Count
}
$f = @(Read-Rows 'evidence/III-pat/particles_summary.md' 2 8)
$w = @(Read-Rows 'evidence/III-pat/all_particles_2026.md' 1 7)
$keys = '0','1/2','1','3/2','2','5/2','3','7/2','4','9/2',
        '5','11/2','6','13/2','15/2','>=5/2','2++ or 4','?',''
foreach ($s in ($f+$w)) {
    if ($keys -cnotcontains $s.J) { throw "New J token" }
}
"rows $($f.Count) $($w.Count)"
foreach ($j in $keys) {
    $a=@($f | Where-Object { $_.J -ceq $j }).Count
    $b=@($w | Where-Object { $_.J -ceq $j }).Count
    $tag=if ($j) { $j } else { 'blank' }
    "$tag $a $b"
}
$outside = @(for ($i=0; $i -lt $w.Count; $i++) {
    if (@('0','1/2','1','3/2','?','') -cnotcontains $w[$i].J) { $i+1 }
})
"wide outside four $($outside.Count)"
foreach ($r in $f) {
    if ($r.Id -eq 'Q123') { continue }
    if (!@($w | Where-Object {
        $_.Id -ceq $r.Id -and $_.Name -ceq $r.Name -and $_.J -ceq $r.J
    }).Count) { throw "No wider match for $($r.Name)" }
}
# Columns are I, Omega, s*. Eligibility comes from N2.
$data = @(
    @{id='turn and multiplicity'; use='shape'; v=@(0,0,0)}
    @{id='CAL'; use='received'; v=@(0,0,1)}
    @{id='absolute channel impulse'; use='missing'; v=@(0,0,1)}
    @{id='free frequency'; use='missing'; v=@(0,1,0)}
    @{id='independent raw amplitude squared'; use='missing'; v=@(-1,-1,1)}
)
$empirical=@()
$conditional=@()
$design=@()
foreach ($d in $data) {
    if ($d.use -in 'shape','anchor') { $empirical+=,$d.v }
    if ($d.use -in 'shape','anchor','received') { $conditional+=,$d.v }
    if ($d.use -eq 'missing') { $design+=,$d.v }
}
$r=Rank3 $empirical
"N=3 eligible_rank=$r undetermined=$(3-$r) CAL_rank=$(Rank3 $conditional) design_rank=$(Rank3 $design)"
"CAL in J s: {0:E12}" -f (6.62607015e-34/(2*[Math]::PI))
$eig = @(foreach ($l in 1,2,3,5) { $l*($l+2) })
"eigenvalues=$($eig -join ',') gap=$($eig[2]-$eig[0])"
"comparison gap in MeV: {0:F8}" -f (1232-938.27208943)
$members = 32,34,36,38,40,42,44,46,48,56,54,52,50,58,64,66,68,70,72,74,33,
           80,82,81,83,85,84,86,89,90,92,94,96,98,100,102,104,105,106,107,108
$named=@(foreach ($i in $members) { $f[($i-1)] })
"BN named $($named.Count): " + (@(foreach ($j in '0','1/2','1','3/2','?') {
    @($named | Where-Object { $_.J -ceq $j }).Count
}) -join ',')
$missing=@(for ($i=0; $i -lt $f.Count; $i++) {
    if ($f[$i].J -ceq '?') { $i+1 }
})
"frozen question marks: $($missing -join ',')"
```

```text
rows 110 1170
0 25 105
1/2 60 213
1 8 152
3/2 10 184
2 0 83
5/2 0 86
3 0 26
7/2 0 48
4 0 13
9/2 0 26
5 0 7
11/2 0 12
6 0 1
13/2 0 12
15/2 0 8
>=5/2 0 4
2++ or 4 0 1
? 6 172
blank 1 17
wide outside four 327
N=3 eligible_rank=0 undetermined=3 CAL_rank=1 design_rank=3
CAL in J s: 1.054571817646E-034
eigenvalues=3,8,15,35 gap=12
comparison gap in MeV: 293.72791057
BN named 41: 15,15,3,5,3
frozen question marks: 70,71,106,108,109,110
```

</details>

### N7 · Status of each constant and unknown, proved in Lean

<a id="sp-lean-status"></a>

The Lean 4 package checks, constant by constant, what the observations on file fix. Every status below is a theorem. Every theorem rests only on Lean's three standard foundations, with no added axiom.

- **Not yet fixed, for every observed value:** every point that agrees with all observed data has a partner that also agrees with them all and differs in that constant (`Pilot.Unfixed.Constants.<x>`). For every observed value some point agrees with all observed data (`Pilot.P.Constants.nonempty`), so none of these theorems is empty.
- **Fixed once the named observation is made:** two points that read the same values of the named observations are equal in that constant (`Pilot.Fixes.Constants.<x>_by_candidates`).
- **Cannot be dropped:** a partner agrees on every other listed observable and differs on that observation (`Pilot.Needed.Constants.<c>`).

The observations on file are those of the seven space documents and the three historical rows that the closing document, III-patterns, places on file in its N2. None of the historical rows bears on a spin constant. The Lean register holds the two physical scales \(\Omega\) and \(s_*\). The storage coefficient \(I\) is the amplitude convention of N1 (V-fix) and is not a constant of that register. The received CAL value \(s_*=\hbar\) is an **IMPORT** identification, not an observation, and no theorem below uses it.

| Constant here (closing document; Lean) | Status on file, proved in Lean | Observation that would fix it, in this document's words | Lean theorems |
|---|---|---|---|
| \(\Omega\) (\(\Omega_S\); `ΩS`) | **Not yet fixed**, for every observed value | “Coherent timing against the packet clock of an independently indexed free mode, or an independently indexed free degree-three/degree-one beat. For the latter \(\Omega=\Delta\omega/(\sqrt{15}-\sqrt3)\).” (N6) | `Pilot.Unfixed.Constants.ΩS`. Fixed once this observation (`cS_beat`) is made: `Pilot.Fixes.Constants.ΩS_by_candidates`. It cannot be dropped: `Pilot.Needed.Constants.cS_beat` |
| \(s_*\) (\(s_S\); `sS`) | **Not yet fixed**, for every observed value | “A calibrated angular-impulse recipient on a tagged elementary axial flip, accounting for the apparatus torque, or separate calorimetry and free timing of the same elementary spin store.” (N6) | `Pilot.Unfixed.Constants.sS`. Fixed once this observation (`cS_flip`) is made: `Pilot.Fixes.Constants.sS_by_candidates`. It cannot be dropped: `Pilot.Needed.Constants.cS_flip` |

Across the seven spaces the register holds 27 constants. The three historical rows fix three of them, \(\kappa_Q\), \(s_Q\) and the external \(G\). Together with those rows, the 24 observations that the documents name fix all 27 (`Pilot.Split.P5.constants`), and none of the 24 can be dropped. No direction is left that no listed observation fixes.

**Other unknowns of this space, and relationships not yet derived.** Each is a free scalar or a free function.

- **The spin store and the other stores of the two pairs.** For the proton and \(\Delta(1232)^+\), and for the neutron and \(\Delta(1232)^0\), \(\Delta E_{\rm sp}\) and \(\Delta(\sum E_a+U_{\rm int})\) of equation (8) are not yet fixed; each evaluated whole difference fixes only their sum (`Pilot.Unfixed.SpinStores.dEsp`, `Pilot.Unfixed.SpinStores.dOther`, `Pilot.Unfixed.SpinStores.dEsp2`, `Pilot.Unfixed.SpinStores.dOther2`). What would fix them, in this document's words: “independently resolved work or energy for the other owned stores and their interaction in these two tagged preparations” (M). Once made, it fixes both stores of each pair (`Pilot.Fixes.SpinStores.dEsp_by_candidates`, `Pilot.Fixes.SpinStores.dOther_by_candidates`, `Pilot.Fixes.SpinStores.dEsp2_by_candidates`, `Pilot.Fixes.SpinStores.dOther2_by_candidates`; split `Pilot.Split.P8.spin_stores`), and neither determination can be dropped (`Pilot.Needed.SpinStores.cOther`, `Pilot.Needed.SpinStores.cOther2`). The whole differences enter as evaluated values (**IMPORT**, `Pilot.Leaf.P8.H_wholeDiff`). With \(n_\Delta\) and \(n_p\) resolved, equation (9) would then fix the product \(\Omega s_*\). In Lean, (9) joins these unknowns to the constants in the blocks declaration only, not as a theorem: its factor is irrational, and \(n_\Delta,n_p\) are discrete unknowns.
- **The shape of the spin Geometry.** The round member is a selection (OPL-0373/0378, **UNTRACED**). In the diagnostic metric family of I-sp, against which a fringe and a single free frequency do not establish roundness (A), the two shape quantities \(D=\Omega_\lambda^2\) and \(\lambda^{-2}\) are not yet fixed, because no spin frequency is on file (`Pilot.Unfixed.SpinShape.D`, `Pilot.Unfixed.SpinShape.lamInvSq`). One frequency, \(\omega_1\) or \(\omega_3\), leaves \(\lambda^{-2}\) free (`Pilot.Unfixed.SpinShape.lamInvSq_after_omega1`, `Pilot.Unfixed.SpinShape.lamInvSq_after_omega3`), so neither can be dropped. The two frequencies of one tagged preparation fix both, \(D=(\omega_3^2-\omega_1^2)/12\) and \(\lambda^{-2}=\omega_1^2/D-2\) (`Pilot.Fixes.SpinShape.both`, `Pilot.ForAll.spin_shape_fixed_by_frequencies`). The separate test \(\omega_5^2-\omega_3^2=20D\) holds on every member of the family, given its dispersion relation, a mathematical leaf still open in Lean (`Pilot.ForAll.spin_shape_every_member`, `Pilot.Leaf.smf_dispersion`). The round member is \(\lambda^{-2}=1\), where the two frequencies give the \(\omega_3/\omega_1=\sqrt5\) of N5. Neither frequency is on file (missing observation `Pilot.Leaf.obs_spin_frequencies`).
- **The physical lift.** That a physical phase comparison with curvature \(Q/s\) exists on every projective line of an admitted family exactly when \(Q=ns\) for a positive integer \(n\) is proved for every physical comparison that meets C-LIFT/C-DOMAIN (**UNTRACED**), given two mathematical leaves still open in Lean, `Pilot.Leaf.ppl_integrality` and `Pilot.Leaf.ppl_tensor_power` (`Pilot.ForAll.projective_phase_lift_physical`). Proved that the mathematics alone does not fix it: without C-LIFT/C-DOMAIN, two comparisons on the same geometric lift give different outcomes at curvature \(3/2\) (`Pilot.ForAll.projective_phase_lift_needs_C_LIFT`). What would test C-LIFT: a registered turn on a tagged preparation (A), or the elementary signed mechanical receipt of a full flip (N2).
- **The closing comparisons of the other windings.** The stated lift carries the closing on its own winding. On every other winding, which locally allowed spin waves are complete packets is a free function (`Pilot.Leaf.P1.R_closing`). Proved for every such comparison: every local result this document derives for allowed waves holds on every complete packet (`Pilot.ForAll.P1.local_on_complete`). Proved that its value matters: for every admissible comparison and every allowed wave, another admissible comparison gives the opposite verdict on that wave (`Pilot.Unfixed.ClosingP1.verdict`). What would fix it: derive the comparison on complete packets with its return or action comparison, then test a tagged packet at a predicted boundary (III-patterns, T702; missing observation `Pilot.Leaf.P1.O_boundary_test`). Outside this document's scope: the particle reconstruction or the early universe. No specific relationship is named.
- **The event map of this space.** Within one common history, with one common time and a separate map on each internal space (the author's setup), the map \(C_{S,\ell}\), the history set and its permitted labels are free (`Pilot.Leaf.P3.R_common_history`). Proved for every history: the whole's seven readings lie in the product of the local images (`Pilot.ForAll.P3.whole_in_product`). Certified that the choice matters: a fixed-total history admits 4 of the 8 sign triples that independent choices give (`Patterns.Finite.Joint.three_space_fixture`). What would fix it: the construction of III-patterns T703, tested on a repeatable tagged parent and its separated daughters (`Pilot.Leaf.P3.O_parent_daughters`). Necessity from conservation (`Pilot.Leaf.P3.R_necessity`) needs the intermediate histories of (T) excluded, or the equal-total alternatives of (S) distinguished. Outside this document's scope: the particle reconstruction. The premise of general relativity this touches is that a change moves at the speed of light: no finite-speed spread enters any of these theorems.

**What is proved, and what is not shown either way.**

- **Proved:** for every observed value, the observations on file leave \(\Omega\) and \(s_*\) not yet fixed, and with them the store differences, the shape quantities, the closing comparisons of the other windings and the event map above. They leave the physical lift resting on C-LIFT/C-DOMAIN, an **UNTRACED** premise; without it the mathematics does not fix the lift.
- **Not shown either way:** that no derivation within this document's scope could fix them. In the author's words (29 November 2026, `msg_811`, **HINT**; no ruling ID was supplied): “it's possible that the geometry cannot be completely numerically defined based on the constraints in the scope of this document.”
- **Outside this document's scope:** the same hint names the particle reconstruction and the early universe as the places where relationships that fix the constants may be found. No such relationship is on file for any constant.

**Premises of these statements.** The forward equations of the fixing observations are this space's Form, an **UNTRACED** selection (`Pilot.Leaf.P5.H_forms`). The local results carried to complete packets are **DERIVED** on that selection (`Pilot.Leaf.P1.H_local`). Each fixing observation is this document's inverse, with the preparation data read as known. No law beyond mathematics is used inside any proof.

## L · What the pattern leaves

<a id="sp-left"></a>

For a single-degree positive-frequency family the complete eigenchannel image, conditional on its right character, M1, C-LIFT and C-DOMAIN, is
\[
 V_k^{\rm axis}=
 \{(\ell/2,mns_*):\ \ell=|k|+2h>0,\
 h\in\mathbb Z_{\ge0},\ m=-\ell/2,\ldots,\ell/2,\ n\in\mathbb Z_{\ge1}\}.
 \tag{11}
\]
This is the image of **eigenchannel preparations**. Arbitrary coherent means at fixed \(j,n\) fill \([-jns_*,jns_*]\), as a superposition of the two extreme weights already shows. The realized single-event endpoints of the CE apparatus have only the two values in its elementary doublet. A superposition spanning several degrees need not have a single \(j\).

| Domain and comparison | Available readings with no matching definite entry | Wave and constants |
|---|---|---|
| Occupied \(k=1\), frozen table | \(j=\tfrac52,\tfrac72,\tfrac92,\ldots\) | Put \(\ell=2j,\ p=(\ell-1)/2,\ q=(\ell+1)/2\) in (3) and (7). \(I,\Omega,s_*\) set amplitude, rate and action. |
| Occupied \(k=1\), wider definite cells | \(j=\tfrac{17}{2},\tfrac{19}{2},\ldots\) | Same construction. For \(j=\tfrac{17}{2}\), \(\ell=17,\ p=8,\ q=9,\ \omega=\sqrt{323}\Omega\). |
| Alternative \(k=2\), frozen table | Integer \(j=2,3,4,\ldots\) | Put \(\ell=2j,\ p=j-1,\ q=j+1\) in (3) and (7). |
| Alternative \(k=2\), wider definite cells | Integer \(j=7,8,9,\ldots\) | At \(j=7\), \(\ell=14,\ p=6,\ q=8,\ \omega=\sqrt{224}\Omega\). |
| General character on the round domain | For a definite \(j\), every \(k=-2j,-2j+2,\ldots,2j\) has the same degree reading. No frozen row measures that signed right winding. All degrees of odd \(\lvert k\rvert\ge17\) and even \(\lvert k\rvert\ge14\) lack a matching definite wider magnitude. | Equation (3) supplies a harmonic for every indicated pair. Positive-action completion applies on the specified admitted carrier. The bounded scalar at zero is handled separately. |
| Action steps and projections at a listed magnitude | The catalogues have no column of independently resolved \(n\) or mechanical \(mns_*\). | Equation (7) supplies the family at each \(n\). Several packets with different \(j,m,n\) can share one numerical axial projection. |

The exact differences above concern **definite catalogue labels**. The four B068 lower bounds leave higher readings possible, and 189 wider rows do not decide a magnitude. Thus the files establish “no definite entry at this reading.” They do not establish absence from nature. For an observationally identified internal set \(P_{\rm tag}\), the physical difference is \(V_k^{\rm axis}\setminus P_{\rm tag}\) in the same units and on the same branch. The missing tag and projection data prevent replacing \(P_{\rm tag}\) by a list of PDG names.

**Search applicability.** The following qualifications apply to every family in (11). No supplied search has a production or detection law depending on \(j\) alone.

| Frozen search sections | Assumptions needed for an application |
|---|---|
| S025, S077 | Heavy charged-lepton production and its assumed decay to a stable neutral partner or decay through mixing. Neutral-lepton searches require the specified mixing, production, decay channel and lifetime acceptance. |
| Q008, Q009 | Production of the designated heavy quark candidate and the stated daughter and branching hypotheses. Q009 includes separate analyses assuming unit branching share to \(Wq\) or \(Wb\). |
| S027, S028 | S027 requires a freely propagating fractional-charge signature in the actual detector or material. S028 requires magnetic charge and the specified production, stopping or induction response. Spin alone implies neither signature. |
| S015 | Each subsection needs its actual selected object. The stable-particle-in-matter search, for example, requires material retention, charge and survival to sampling. |
| G033, S056 | G033 tests specified gravitational signal or propagation hypotheses. S056 includes vector-boson production with specified quark/lepton couplings and decay channels. Neither tests an arbitrary rotation harmonic. |
| S055, S064, S029 | The supplied summaries concern model-specific neutral or charged scalar and very-light-boson production, decay or conversion. The appropriate couplings, lifetime and detector acceptance are needed for each. |

For any one of these searches the expected detectable yield would be
\[
 s_{\rm det}=\sum_a\mathcal X_a\int A_a(y)\epsilon_a(y)\,
                d\sigma_a(y\mid\text{prepared whole and decay}) .
 \tag{12}
\]
Exposure times cross section gives a count. Background, migration and the stated confidence procedure enter its comparison with data. Equation (11) supplies no \(d\sigma_a\), hence no numerical yield or exclusion for these readings. A missing yield has not been set to zero. [Frozen search sections](../evidence/III-pat/searches.md)

The agreed daughter search recovered \(\Delta^{++},\Delta^-,T_{cc}^+\) uniquely within its 41-member test and retained multiple answers for \(J/\psi p\) and \(\pi^+J/\psi\). Its two prospective partners were \(\Xi_{cc}^+\) and a neutral partner of \(P_c(4312)^+\). The S065 rows explicitly leave the first partner’s spin unmeasured. The second has no frozen spin placement. A realized whole requires membership in \(R(\mathcal H_{\rm whole})\), the joint image of actual preparations. A marginal spin witness supplies one coordinate of that calculation. [Daughter recovery](III-search.md#sr-blind) · [Prospective partners](III-search.md#sr-pred) · [Seven-space joint image](I-orth.md#orth-all)

## Appendix C. Differences from established physics

| Result | Comparison premise, **IMPORT** | Distinguishing calculation or observation |
|---|---|---|
| Doublet, overtones and species placement | Quantum mechanics describes spin with rotation representations. The Standard Model assigns elementary species their spins. Hadronic spin determinations can additionally use partial-wave and daughter models. | Equations (1)–(3) obtain the rotation family from a specified scalar wave, metric, right return and physical turn. A one-arm sign tests winding parity. A tagged higher-degree frequency or a complete projection measurement distinguishes preparations with the same sign. |
| Mechanical projection and action | The conventional absolute projection uses \(m\hbar\) for an elementary spin. | Equation (7) gives \(mns_*\). Physical identification of an elementary \(s_*\) with \(\hbar\) needs independent angular receipt or owned energy and frequency. A representation label supplies neither. |
| Exchange | The relativistic spin–statistics theorem uses the axioms of relativistic quantum field theory, including its locality and positivity conditions. | In the direction-free doublet pair the invariant bilinear is \(u_1v_2-u_2v_1\). Exchange changes its sign, and identical inputs give zero. Extension to all pairs of a kind has the joint-wave and admission premises of index row 9. Pair coincidences test those preparations. [Exchange derivation](OP-R%5BEX%5D.md#exr-invariant) |
| Optics, gluons and weak bosons | The classification assigns spin one to all four entries \(\gamma,g,W,Z\). | Light has an external two-dimensional transverse reading. The internal spin-one carrier has three projections and positive rest energy. The gluon jet comparison and weak-boson daughter comparisons require their own production and response maps. |
| Spatial parity and charge conjugation | Listed \(P,C\) are assignments or inferences from specified reactions. | A proper \(2\pi\) turn gives \((-1)^k\). The two actions \(1\) and \(\det O\) agree on every proper rotation and differ on reflection. A mirror-sensitive sample is needed to distinguish them. |
| Energy, inertia and gravity | A common spacetime metric and a frame-independent event horizon are GR comparison premises. Neither supplies an internal frequency or decides the ownership of a rest-energy change. | Equation (8) uses one local rest frame. No clock is compared across a gravitational source, no signal transit is computed, and no horizon is located. The spin data therefore place no test on the common-horizon premise. Where local moving-body kinematics is used in the optical comparison, WM’s local special-relativistic premise is explicit. GR takes the equality of a body's inertial and gravitational responses as a founding premise. For one spin packet I-sp's V-centre derives it: the low-speed inertial coefficient \(E_0/c^2\) and the held forces \(-E_0\operatorname{grad}_hf\) and \(-E_0\operatorname{grad}_h\ln f\) carry the same internal energy \(E_0\), conditional on spin G1, G2 and RP premises 2, 3 and 5. Measured clock ratios and impulse at fixed velocity on the same tagged preparation test that identification. [Centre response](I-sp.md#isp-centre) |

Where the comparison column says that a theory assigns a value, a spin to a species, spin one to \(\gamma,g,W,Z\), or a parity, the assignment is that theory's premise. The burden is on that premise. Agreement with it closes no construction here.

## Appendix D. Open Gaps and What Is Required to Close Each

<a id="sp-gaps"></a>

| Exact gap and location | Why it matters | Current status | Exact relationship or measurement that closes it |
|---|---|---|---|
| **D1 · Physical placement**, V and M. A tagged particle’s data do not in general determine \(j\) and \(S_{\bf n}\) on an internal carrier. | Decides O1 and the empirical domain of O2. | The witnesses, the neutron sign, BN’s measured-domain result and all classification qualifications stand. | For each supported tag \(i\), supply its measured acceptance set \(D_i\) for the relevant components and show \(R(C_i)\in D_i\) for a registered preparation \(C_i\), or \(\mathcal S_i\cap R^{-1}(D_i)=\varnothing\). For Werner et al. the required product is one-arm counts versus calibrated turn with visibility and covariance. For Gerlach–Stern it is the on/off plate, spatial scale, beam speed and gradient. For other filled cells it is the PDG 2026 entry and sign in V with its primary discriminating distribution and response. Specific missing products include the S126CP ATLAS angular likelihood, G021K DELPHI/OPAL jet-angle distributions, M210 BESIII angular likelihood and the reserved BESIII \(\Lambda\bar\Lambda\) joint bins. |
| **D2 · Admission and occurrence on an identified carrier**, M and L. The complete-action test does not identify a species’ carrier. GT registers that test with right character \(k=1\); its application to the \(k=2\) family of the \(J=1\) witnesses is part of this gap. CE constructs a particular elementary analyser. | Decides which allowed readings occur as complete experimental outcomes. | Equation (6) is necessary and sufficient for the phase closing on the stated family. The bounded scalar has an empty spin store. | On the tagged constructed domain show \(P_{\rm tag}\subseteq R(\mathcal A_{\rm tag})\) and give \(R(\mathcal A_{\rm tag})\setminus P_{\rm tag}\). For an event on a new carrier the needed object is its supported endpoint map \(C^{({\rm sp})}_{T,\sigma}\), with actual recipients and common supported \(\sigma\). A sign- and projection-resolved experiment distinguishes the alternatives. |
| **D3 · Rest-energy ownership**, (8)–(9). The difference of other carried stores and their interaction is undetermined in the proton–\(\Delta^+\) comparison. | Decides whether any observed rest-energy difference can fix \(\Omega s_*\). | Equation (9) fixes the pure spin-store difference at specified actions. The listing supplies a whole-energy comparison. | Determine \(\Delta e_{\rm whole}-\Delta(\sum_{\rm other}E_a+U_{\rm int})=\Omega s_*(n_\Delta\sqrt{15}-n_p\sqrt3)\) on two identified states, with an independent energy or work measurement for the subtracted terms. |
| **D4 · Absolute scales**, N. The three registered constants have eligible rank zero. | Sets absolute wave rate, action, energy and raw amplitude. | The positive family (10), the conditional CAL value and the quotient by wave normalization are explicit. | Obtain \(s_*=\lvert\Delta L_{\bf n}\rvert\), \(\Omega=\omega_1/\sqrt3\), and \(I=Q/(\omega_\ell\lvert A\rvert^2)\) on the documented preparations, with the N6 resolutions. Test action with \(E_{\rm sp}/\omega_1\), frequency with \(\omega_3\), and \(I\) with a second amplitude. The round metric that the frequencies (3) assume is tested by the same readings: in I-sp's metric family two identified frequencies give \(D=(\omega_3^2-\omega_1^2)/12=\Omega_\lambda^2\) and \(\lambda^{-2}=\omega_1^2/D-2\), and \(\omega_5^2-\omega_3^2=20D\) tests the result. |
| **D5 · Magnetic and daughter readouts**, V and A. A setting, polarimeter or decay channel has no universal spin inverse. | Decides whether an observed rate or angle fixes a preparation component. | The bilinear direction, signed response constraints, CE example and uncoupled zero electric slope retain their domains. | For the actual analyser determine its calibrated means \(\mu_b=B_b+\int D_b\,d\nu_{\rm prep}\) from the registered source, wave and recipients. A changed orientation or setting with the same preparation tests the response. For the magnetic turning that the separated free energies lack (A, index row 8), the missing object is the source-dependent interaction: on the bilinear doublet \(H_1=-\gamma_s\mathbf B\cdot\mathbf S\), with the signed coefficient \(\gamma_s\) from a calibrated slope on an identified wave, or from a constructed source-to-spin coupling, which A5 does not supply. |
| **D6 · Physical absence or exclusion**, P and L. The wider file has unknown or nonunique spins, and no spin-only detectable yield is available. | Decides which unfilled mathematical readings can be called excluded for an actual whole. | Exact definite-entry differences and the conditional search assumptions are given in L. | For a particular claimed exclusion, give a realized whole with that spin and evaluate (12) with its exposure, acceptance, efficiency, backgrounds and confidence procedure. For a missing catalogue magnitude alone, a tagged spin-discrimination measurement suffices. |

## 1. Scope

<a id="sp-scope"></a>

The domain is a smooth spin wave at one event, its own clock, registered rest axes, the specified complete-packet comparison and the named laboratory preparations. The empirical domain is the two fixed PDG extracts and the identified primary observations. On that domain the document claims three things: for every observed internal reading on a registered tag, one of the three outcomes on the turn and projection readout of OPL-0177; the complete image (11) of the admitted families on each right character, with its difference from the definite labels of the extracts; and the test of numerical definition N1–N6 with its verdict. The following four obligations were tested against their sources before using them.

| Exact obligation | Proof that it is an obligation | One closing relationship | State |
|---|---|---|---|
| **sp-O1.** For every measured internal reading on a registered frozen tag, exhibit an allowed wave in its experimental acceptance set or demonstrate an empty inverse image. | OPL-0177, **UNTRACED**, says “Laboratory turn acts by \(T_g\Phi(U)=\Phi(g^{-1}U)\) on the registered rest axes.” The Scope claims placement on that readout. First identify the tag and apparatus, then apply the turn or projection map, then test membership. The proposed witness-only formula omitted the alarm alternative in its own statement. The claim that every listed \(J\) already names this readout fails at the first step for light and at the missing tag for the gluon. | Determine \(\mathcal S_i\cap R^{-1}(D_i)\), with a witness if nonempty or a proof of emptiness. For one scalar measurement \(D_i=[a_i-\delta a_i,a_i+\delta a_i]\). | **Closed** for the stated turn and conditional capacity tests. **Open** for primary species placement where V identifies a missing reduction, D1. |
| **sp-O2.** On each constructed admission domain compare every identified internal value with its complete image and give the difference. | OPL-0032, **UNTRACED**, says “Apply C-LIFT to every admitted complete finite family and its projective lines.” On such a family the phase test gives (6), and the Scope claims its image. Applying the same \(R\) to its members gives (11). An existing, independently identified complete preparation tests inclusion. The passage supplies no entailment that all species occupy that family. | \(P_{\rm tag}\subseteq R(\mathcal A_{\rm tag})\), with \(R(\mathcal A_{\rm tag})\setminus P_{\rm tag}\) exhibited. | **Closed** for the conditional family image and definite-label comparisons. **Open** for the physical tagged set, D2. |
| **sp-O3.** For every named space constant give its fixing and independent test, or its indistinguishable family and a reading that resolves it. | The governing master defines a physically fixed space using “independent constants fixed.” This Scope claims a numerical-definition test. A physical value must therefore be distinguishable through its forward equations. Equations (4), (6) and the anchor register give those equations. Their log derivatives and exact positive rescalings give the count. The obligation follows from the claim and definitions. The physical equations keep their own premise labels. | \(\dim\ker M=N-r\), with a measured inverse for each fixed combination and a resolving observation for every remaining family. | **Closed as a diagnostic** in N1–N6. Physical fixing is open at D4. |
| **sp-O4.** No observation used to fix a constant is counted as its independent test. | The evidence contract says “A read-back of the same value supplies no independent identification.” Substitution of the inverse into its own forward equation returns the input identically. A test must be capable of a distinct result. This is a mathematical implication. | \(\mathcal O_{\rm anchor}\cap\mathcal O_{\rm test}=\varnothing\) for each calculation. | **Closed.** The eligible scale-anchor set is empty. The mechanical receipt, independent store energy/frequency and overtone measurement have the distinct roles in N5. The BESIII distribution is reserved. |

**Obligations that we are not required to follow.** Each demand below has no entailment from the three objects as agreed, from the energy and momentum balances at OP-02's status, or from this Scope. None is applied, and no claim here is narrowed, qualified or withheld because of one. This particular Geometry explicitly selects \(SU(2)\) as a premise, OPL-0373 and 0378; that selection places no group demand.

| Demand | Where it comes from | The entailment that is missing |
|---|---|---|
| The space carries a representation of a symmetry group, or its pattern is derived from one | Quantum mechanics and the gauge construction of the Standard Model | No claim of the framework states a group requirement. The rotation family here follows from the selected domain, the right return and M1, equations (1)–(3) |
| A discrete pattern comes from a quantization law of another theory | Quantum mechanics as a theory | The admission here is C-LIFT on C-DOMAIN, equation (6), at its own label |
| A count that the particles show is derived before the pattern is stated | A customary aim of the field | A count that observations carry is a constraint or an anchor. It is a consequence only where the constructed Granularity yields it |
| The exchange sign follows from a universal spin–statistics axiom | The spin–statistics theorem of relativistic quantum field theory | Index row 9 gives the exchange sign of a direction-free pair once its joint wave exists. The measured exclusion is an observation |
| A fixed number of families | The Standard Model | No equation of this space counts families |
| Separate quark packets with their own spin readings | The quark model | In the author's setup a whole is one pattern, and smaller patterns are read inside it afterwards. The quark \(J\) cells are assignments |
| Membership of an allowed reading in a Standard Model multiplet, or common couplings for search candidates | The Standard Model and its extensions | The available patterns are the admitted waves of (11). A search limit applies only as far as its production and detection hypotheses apply, (12) |
| Internal spin-one occupancy for the photon | The classification of every particle by a spin | Index row 30 places the transverse plane in external \(M^{3,1}\) and excludes the spin space exactly |
| Re-derivation here of every upstream physical premise | A habit of review | The demand belongs to each premise's own entry, linked in §3. The steps here are conditional on those IDs |

No conclusion uses paper 1.

## 2. Method

Start with each detector quantity and its signed preparation. Read the listing’s literal \(J\) and uncertainty status, then seek the instrument that measures the corresponding rotation, projection or daughter observable. Compare on the same axis and clock. Solve (1) backward from \(j\) to \(\ell,p,q\), then forward to frequency, action, projection and energy. Apply the complete-packet comparison before calling a positive wave complete. Count the rank of eligible readings and compare the exact finite population with the analytic infinite family. A daughter-angle inverse stops at its missing response. This leaves the other rows calculable. [Values](#sp-values) · [Wave calculation](#sp-waves) · [Rank](#sp-numeric)

## 3. Premises

<a id="sp-premises"></a>

| ID | Exact material input | Rule-7 label | Units, domain, use and foundation |
|---|---|---|---|
| OPL-0373, 0378 | \(K_{{\rm sp},x}=SU(2)\simeq S^3\) with positive unit round metric and \(\int d\mu=1\). | **UNTRACED** | Angular internal domain at event \(x\). Spectrum and normalization. [Spin Geometry](I-sp.md#isp-wave) |
| OPL-0379 | \(\Phi(Uh_\xi)=e^{-i\xi}\Phi(U)\) on the selected occupied branch. | **UNTRACED** | Dimensionless right character. Degree parity and lowest doublet. [Return](OP-R%5Bsp%5D.md#sp-return) |
| OPL-0178 | Exact continuum spatial energy and quadratic proper-time action (1), \(I,\Omega>0\). | **UNTRACED** | J, s on the packet clock. Frequencies, action and energy. [Wave action](OP-R%5Bsp%5D.md#sp-wave) |
| OPL-0177 | \(T_g\Phi(U)=\Phi(g^{-1}U)\) is the action of a registered laboratory turn. | **UNTRACED** | Angles on rest axes. Physical rotation charge and sign. [Laboratory turn](I-sp.md#isp-turn) |
| OPL-0179 | Free positive-frequency preparation, with the elementary fixture at positive \(Q=s_0\). | **UNTRACED** | \(Q\) in J s. GT starts from arbitrary positive action. [Spin preparation](I-sp.md#isp-grain) |
| OPL-0029, 0035–0036 | \(b_a=\sqrt{I\omega_a}a_a\), fixed-leaf tensor \(Q\,da_c\), rotation charge on M1. | **DERIVED** | Finite positive-frequency family. Equations (4), (6), (7). [Canonical foundation](OP-R%5BGT%5D.md#gt-canonical) |
| OPL-0031 | Complete-packet phase comparison has curvature \(Q\,da_c/s_*\), \(s_*>0\). | **UNTRACED** | J s for \(s_*\). Admission. [C-LIFT](OP-R%5BGT%5D.md#gt-lift) |
| OPL-0032 | The comparison applies on the projective lines of each admitted complete finite family. | **UNTRACED** | Complete coefficient families. Common integer step. [C-DOMAIN](OP-R%5BGT%5D.md#gt-lift) |
| OPL-0381 | The elementary physical packet has \(s_*=\hbar\). | **UNTRACED** | J s. Absolute calibration branch. [Spin sectors](I-sp.md#isp-sectors) |
| OPL-0405, 0382 | Received CAL and the SI definition \(h_{\rm SI}=6.62607015\,10^{-34}\ {\rm J\,s}\). | **IMPORT** | Physical calibration and exact unit conversion have distinct roles in N4. [Fixing register](I-sp.md#isp-anchors) |
| OPL-0180–0182 | Filtered energy overlap, calibrated disjoint ports, and equal sampling of equal response volumes where statistical sampling is used. | **UNTRACED** | Local driven doublet and apparatus. Splitting, port shares and odds. [Overlap](I-sp.md#isp-rotor) · [Ports](I-sp.md#isp-ports) |
| OPL-0040–0050 | Specified top, buffer and pointer, complete terminal components, phase intervals and phase preparation, first ready capable crossing, finite reset and worked initial state. | **UNTRACED** | Local time, energy, action, mechanical angular momentum. The CE example only. [Apparatus and maps](I-sp.md#isp-event) |
| OPL-0006 | The author’s common-time and separate-space wording quoted before the event calculation. | **HINT** | Setup for that calculation. [I-03](I-03.md#i03-space) |
| OPL-0005, 0007 | One common event time and typed space-specific outputs for a shared supported outcome. | **UNTRACED** | Universal physical prescriptions. I03-TIME and I03-SPACE retain their stated domains. [Time](I-03.md#i03-time) · [Spaces](I-03.md#i03-space) |
| OPL-0003, 0004 | Complete closed energy and external momentum in one observer’s units. | **IMPORT** | J and momentum. OP-02 supplies the exact named wave and branch consequences. [Closed account](OP-02.md#op02-count) |
| OPL-0183, 0195 | Spin G2 and inertia IP3 where each distinct carried store acts on the common centre clock. | **UNTRACED** | Equation (8) and its ownership interpretation. [Spin interfaces](I-sp.md#isp-interfaces) · [Inertia](I-in.md#in-centre) |
| OPL-0410, 0449 | Neutron count fringes and primary silver deposits in the named apparatuses. | **OBSERVED** | Counts, positions and calibrated turns at their primary sources. Quantitative uncertainties absent from the extraction. [Primary evidence](I-sp.md#isp-anchors) |
| PDG 2026.0 and BN-P03 | Literal signed rows, classifications, evaluated properties and BN’s qualifications on measured and predicted spin. | **IMPORT** | Dimensionless \(J,P\), property-specific units in V and A. Population and tagged comparisons. [PDG evidence guide](../evidence/III-pat/sources.md) · [BN spin](OP-R%5BBN%5D.md#bn-spin) |
| MG, HD, EX, HG and PH physical inputs | Bilinear spin response, analyser calibration, existence of a direction-free joint wave, bounded scalar preparation, and the stated optical travelling-channel identification on their respective domains. | **UNTRACED** | Only the specifically named comparisons in A, M and Appendix C. [Spin interfaces and provenance](I-sp.md#isp-interfaces) |
| WM MS-P3 and PH-P07 | Local special-relativistic moving-body comparison and Maxwell transverse restriction where used for light. | **IMPORT** | Optical propagation and complete carried-store comparison. [Photon construction](III-bosons.md#bos-photon) |

**Law list.** Criterion 1 below means the mathematical consequence follows on the named physical premises. An untraced physical selection still goes to the author at its own entry.

| Law encountered | Dependents | Outcome |
|---|---|---|
| Round metric, smooth return, chosen character, continuum action and physical left turn | (1)–(5), (7), (9), (11) | Physical selections **UNTRACED, to the author**. Harmonic spectrum, multiplicity, frequency and rotation charge **DERIVED**, criterion 1 by M. |
| Conservation of free action and energy | (4) and integral sectors | **DERIVED**, criterion 1. Differentiate \(Q,E\), insert (1), and integrate the Laplacian by parts on the closed sphere. The real norm terms have zero imaginary part in \(\dot Q\), and the wave-equation residual vanishes in \(\dot E\). |
| C-LIFT, C-DOMAIN and elementary action identification | (6)–(7), N and L | C-LIFT, C-DOMAIN and the physical match **UNTRACED, to the author**. Received CAL **IMPORT**. The phase closing, converse and SI arithmetic are **DERIVED** on their respective inputs. |
| Filter, terminal admission, threshold, sampling, full recoil, phase retention and separate common-time update | Worked analyser | Physical laws **UNTRACED, to the author**. Trigger, terminal allocations and branch balances **DERIVED**, criterion 1 on the CE preparation. General OP-02 balances are **IMPORT**. |
| Centre coupling and additive ownership of distinct energies | (8)–(9) and optical comparison | G2/IP3 **UNTRACED, to the author**. Common-clock differentiation **DERIVED**, criterion 1. Local moving-body comparison **IMPORT** where used. |
| Magnetic coupling, pair admission, exchange and physical reversal | Index rows 6–9, 24 | Physical response and joint-wave assumptions **UNTRACED, to the author**. Bilinear direction, zero separated electric slope, conditional pair sign and mathematical involutions **DERIVED** on their named domains. |
| Optical transverse restriction, search production, daughter templates, QED corrections and conventional spin assignments | External optical reading and labelled evidence comparisons | **IMPORT**. Where a reduction uses one, the reduction retains that dependency. Criterion 2 for the internal harmonic and rank results, which use none of them as a spin law. |
| A common horizon, universal relativistic spin–statistics requirement or universal event propagation speed | Comparison only | **IMPORT**, criterion 2. No internal spin calculation uses these premises. |

## 4. Dependencies

I-sp of 28 November supplies the round positive-frequency solutions, complete-phase test, bounded scalar, alternative triplet and one ready analyser. Proper angular frequencies are in radians per packet second. A laboratory magnetic precession frequency uses its apparatus clock and coupling. A dimensionless \(J\) label cannot be converted to a mechanical component by multiplying by \(s_*\) without specifying the axial weight and action step. [Spectrum](I-sp.md#isp-wave) · [Calibration and conversions](I-sp.md#isp-anchors)

The six quark reconstructions distinguish a share inside a tagged whole, an explicit prepared candidate, and a physical identification. The top document in particular supplies a doublet in its illustrative preparation. This preserves that witness without treating the Q007 event sample as its measured internal state. The lepton and antiparticle constructions retain their signed preparation conditions. The hadron document supplies the exact named roster and the reserved angular test. [Up](III-up.md#up-prep) · [Down](III-down.md#dn-23-preps) · [Strange](III-strange.md#str-prep) · [Charm](III-charm.md#ch-waves) · [Bottom](III-bottom.md#bottom-evidence) · [Top](III-top.md#tt-prep-t) · [Leptons](III-leptons.md#charge-states) · [Antiparticles](III-antimatter.md#am-roster) · [Hadrons](III-hadrons.md#h-spin)

The other six spaces enter only through agreed interfaces. I-orth distinguishes the Cartesian list of separate wave inputs from the image of physically assembled wholes. No gravity-paper premise is needed for the local census, harmonic spectrum, phase integral or rank. [Seven-space interface](I-orth.md#orth-all)

## 5. Appendices

The individual foundations for the physical premises are the entries linked in §3. This document’s additional foundation is the finite evidence operation. A row is indexed by release, entry code, printed name and sign. Projecting the literal \(J\) column gives the counts in V. Keeping `?`, blank, alternatives and lower bounds distinct makes that projection reproducible and prevents a search hypothesis from acquiring a measurement uncertainty. The program implements the complete projection. No new physical premise is introduced for the premise register. [Evidence operation](#sp-code)

## 6. Mathematical traceability

| Result | Decisive calculation and obligation | Unreviewed laws and imports used |
|---|---|---|
| Frozen and wider patterns | [V](#sp-values), [P](#sp-pattern), direct enumeration, O1/O2 domain | PDG classification and BN’s qualified measured domain **IMPORT**. Additional physical law for the count **none**. |
| Spin-wave and axial witnesses | [Equations (1)–(5)](#sp-waves), [equations (6)–(7)](#sp-grain), O1/O2 | A1–A3, M1, positive-frequency preparation, C-LIFT and C-DOMAIN **UNTRACED**. CAL enters only for SI specialization. |
| Source observations and the complete event | [Instrument readings](#sp-instruments), [analyser](#sp-event), O1/O4 | Physical analyser and CE premises **UNTRACED**. Unrestricted OP-02 balances **IMPORT**. No species-wide event extension. |
| Owned-energy difference | [Equations (8)–(9)](#sp-energy), O3 | G2/IP3 **UNTRACED** where the common centre is used. S016M and B033M **IMPORT** as evaluations. No assumption of unchanged other stores. |
| Numerical-definition verdict | [N1–N6](#sp-numeric), [program](#sp-code), O3/O4 | Agreed spin Form for the forward equations. Additional law or imported numerical anchor for \(r=0\) **none**. OPL-0405 and SI enter only the separately displayed CAL result. |
| Unfilled degrees | [Equation (11)](#sp-left), census, O2 | Same spin premises as the witnesses. PDG **IMPORT** for definite-entry coverage. Search models enter only their own conditional comparisons. |

## 7. Definition of completeness and completion tests

| Test | Result |
|---|---|
| All frozen lines accounted for and individual entries matched to the wider file | **Constructed.** 110 lines, 109 matched particle rows, one joint entry, six explicit unknown spins. The 41 named roster members are separately counted. |
| Wider tally exhausts the source | **Constructed.** \(976+5+172+17=1170\). Exactly \(322+5=327\) rows definitely exceed the four frozen alternatives. |
| Free waves and turn readings | **Conditionally constructed on [A1–A3, M1, positive-frequency preparation].** Normalized witnesses, all required degrees and the \(12\Omega^2\) squared-frequency gap are explicit. |
| Complete positive-action packets and elementary analyser | **Conditionally constructed on [C-LIFT, C-DOMAIN and the named CE premises where an event is used].** The bounded scalar separately has zero spin-store energy and action. |
| Independent physical scale fixing | **Stopped at [no eligible absolute mechanical action, identified free eigenfrequency or independently standardized amplitude in the frozen evidence].** Rank zero of three. |
| Species-by-species physical placement and search exclusion | **Stopped at [the missing tagged rotation or daughter-response inverse, owned-store differences and whole-production measure specified in Appendix D].** The definite-label comparison is complete. |

## 8. A summary of the seven sections above for a child, physics teacher, and theoretical physicist

**For a child.** In the neutron experiment, scientists turned one part of a wave and compared it with another part they had left alone. After one full turn the two parts met differently. After two full turns the original pattern came back. The simplest wave in this spin space does exactly that. The particle list contains larger spins too, and the Geometry gives waves for them. The list does not tell us how fast one of those waves goes through its own cycle. [See the math](#sp-waves)

**For a physics teacher.** The frozen list has four definite \(J\) values and six unknowns. On the agreed round Geometry, odd winding gives half-integer spin and the selected lowest branch has two projections. An even winding gives a triplet, while a bounded scalar stores zero spin energy. The neutron fringe tests the turn sign. Magnetic frequencies and daughter angles test particular couplings and preparations. None of the eligible measurements independently fixes \(I,\Omega\), or \(s_*\). The published \(s_*=\hbar\) calibration retains its conditional SI value. [See the math](#sp-numeric)

**For a theoretical physicist.** At fixed right character, \(q-p=k,\ p+q=\ell\) give \(j=\ell/2,\ d_{\ell,k}=\ell+1,\ \omega_\ell^2=\Omega^2\ell(\ell+2)\). On a complete positive-frequency family the projective-line period and scaled global phase comparison give \(Q=ns_*\), hence \(S_{\bf n}=mns_*\) on an eigenchannel. The finite catalogue constrains occupation without exhausting this image. Its eligible scale Jacobian has rank zero. Recovering an absolute scale from a hadron energy difference stops at the unmeasured difference of the other owned stores. [See the math](#sp-grain) · [Energy difference](#sp-energy) · [Complete image](#sp-left)