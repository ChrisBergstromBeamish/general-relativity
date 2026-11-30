# The seven internal spaces and their particle patterns

*The manuscript that ties the seven spaces together · 29 November 2026*

## 1. The idea

Pick any two particles from the list of those we know, say an electron and a proton. Each has a charge. Each has a spin. Each has a rest energy, and each falls when it is dropped. Now run down the whole list. The values are not scattered at random. The charges of whole particles sit on whole steps of the proton's charge, from −2 to +2. Spins come in halves. A particle and its antiparticle carry opposite charges. Rest energies are all positive. Something is arranging them.

The idea behind this manuscript is that each attribute has a space of its own. Besides the three dimensions that say where something is and the one that says when, there are internal dimensions that say what it is. An internal space is a small, closed space with its own Geometry: an interval with two fixed ends, a circle, a circle on which the wave changes sign each time it goes round, the round three-sphere. A wave lives on that space and carries energy. Like a guitar string fixed at both ends, it can only stand in certain ways. The readings those standing waves can give (a charge, a spin label, a frequency, a force) make up the space's **pattern of available values**. The particle list then tells us which of those values have been observed.

Seven spaces are built this way: electric charge, colour, flavour, spin, inertia, gravitational coupling and charge coupling. Each has its own publication page, where the whole derivation is written out. This manuscript puts the seven side by side and asks what they say together about the particles.

The author set the task in these words (**HINT**, 29 November 2026, `msg_792` and `msg_793`; no ruling ID was supplied):

> What I was expecting a list of the internal spaces, and the pattern that shows the available patterns for each internal space. We can use the list of existing particles to establish these patterns.

> Yes. We should also add a test to make sure they're fully numerically defined. Also, let's make sure we use the iron man protocal.

Two more passages of his set the order of the work. On the proton (**HINT**, 16 November 2026, `msg_112`, located at OPL-0108; no ruling ID was supplied):

> This is an important point... Only afterwards do we look at it and ask whether it looks like three smaller patterns inside

So the whole particle is observed first, and the smaller patterns inside it come afterwards. On the Collapse (**HINT**, 28 November 2026, `msg_714`, located at OPL-0006; no ruling ID was supplied), he first quotes his own definition and then adds:

> A record isn't anything. It's just an observation that collapses the wave function"
> Yes, and remember that our premise that it collapses everywhere at once and separately in each internal dimension

Three objects carry the physics. Here is what each one does in this manuscript.

- **Geometry.** Each space has a definite Geometry written in mathematics: its points, its metric, its measure, and a wave action from which the wave equation follows by variation. The choice of a space's Geometry and action (together, its *Form*) is a stated premise. It carries the label **UNTRACED**: the step from the three objects to that particular choice has not yet been written out. Everything after the choice follows by the mathematics shown.
- **Granularity.** In the author's words (**HINT**, 7 November 2026, *The unit of electric charge*, §1; no ruling ID was supplied): "Granularity comes from geometry. We already discussed this. You can check this. It's the admissable standing waves." Not every wave that solves a space's wave equation need occur as a complete physical packet. Granularity constrains which waves are admissible as complete packets. On a space it acts through a comparison made on a complete wave, for example the phase a whole wave returns to after one full turn. On two spaces that comparison is stated, electric charge and spin, each as an **UNTRACED** premise. On the other five, what the comparison is remains not yet understood.
- **Collapse.** An observation updates the complete correlated configuration at one time, everywhere at once, and separately on each internal space. Correlations are relations between permitted outcomes; separate maps need not have independent draws.

On each space the same four questions are asked. What do the existing particles show (the **pattern**)? Which standing waves give those values (the **match**)? Do the observations fix the space's constants (the **numerical definition**)? Which available values does no listed particle show (what the pattern **leaves**)?

Every premise carries a label. **DERIVED** means derived with every step shown from the premises named beside it. **OBSERVED** is a raw observation in its experiment. **IMPORT** is taken from outside the three objects: an apparatus law, a listing's evaluation, a standard assignment. It is named wherever it enters, and nothing is counted as established because it is standard. **UNTRACED** is a premise whose derivation from the three objects has not been traced. **HINT** marks the author's words: they say where to look, and no result rests on them. An **evaluated** value is a listing's reduction of many measurements, IMPORT as an evaluation. Appendix A gathers every premise with its label.

What the seven spaces say together, in short:

1. **Every value the particles show has a wave.** On each space, each measured reading of that space on file has an explicit standing wave that gives it, with its energy. No measured internal value lies outside what its Geometry allows. The one alarm in the evidence is on a reduced neutron fall number whose own publication reports a systematic shift.
2. **On three spaces no particle has been read.** No row of the particle list carries a measured colour reading, a measured internal tide or a measured force on the charge-coupling receiver. There the whole range the Geometry allows stays open.
3. **Seven readings of one particle are one history.** The set of seven readings one whole can carry is smaller than the product of the seven separate ranges, and an explicit example shows a restriction that no pair of spaces reveals.
4. **Twenty-seven constants, three fixed.** The seven spaces have 27 constants. Three historical observations fix three of them. For each of the other 24 it is proved that the observations on file leave it free, for every observed value, and an observation is named that would fix it. The 24 named observations together fix all 27, and none can be dropped.
5. **Places left open.** Whole electric charges of magnitude three or more, spin degrees from 5/2 upward on the occupied winding, and continua on the inertia, tidal and receiver spaces are available and unplaced. The inputs show no new whole that is demonstrated both to be complete and to be absent from the list.
6. **Gravity.** Equal fall is derived here for every store coupled to its centre's clock, where general relativity assumes it as a premise. The gravitational-coupling space also has a tidal susceptibility that one universal coupling does not have, and the observation that would measure it is named.

## 2. The seven spaces, one at a time

Each section gives the space's Geometry, what the particles show, the waves that match it, what fixes its constants and what the pattern leaves. The complete derivation is on the space's publication page. Its Lean claims page lists every claim with its Lean name and its status.

### 2.1 Electric charge

[Publication page](../Electric-Charge/Patterns.html) · [Lean claims](https://github.com/ChrisBergstromBeamish/particle-reconstruction-lean-proofs/tree/main/internal-spaces/Electric-Charge)

**The Geometry.** The electric space is an interval of length \(L_Q\) with two fixed, distinct ends. At each point the wave \(u\) takes two real values in an oriented plane, so it can turn one way or the other. Its action, with internal speed \(v_Q\) and storage coefficient \(\alpha_Q\), gives the wave equation \(\ddot u=v_Q^2u''\). The quantity that turns out to be charge is the circulation
\[
J_Q=\alpha_Q\int_0^{L_Q}\epsilon(u,\dot u)\,d\xi,\qquad \epsilon(x,y)=x_1y_2-x_2y_1 .
\]
Its time derivative is a boundary term, and the fixed ends make it vanish, so \(J_Q\) is conserved. The measured charge is identified as \(q=\kappa_QJ_Q\) (electric P5, **UNTRACED**).

For one mode \(n\), with \(\omega_n=n\pi v_Q/L_Q\) and \(\mu=\alpha_QL_Q/2\), an ellipse of axes \(A,B\) gives
\[
J_Q=\mu\,\omega_n AB,\qquad E_Q=\tfrac12\mu\,\omega_n^2(A^2+B^2),\qquad E_Q\ge\omega_n\lvert J_Q\rvert. \tag{1}
\]
The two senses of a circle give opposite charges at the same energy. A wave that oscillates along a line has positive energy and zero charge. That is the first part of the pattern, straight from the Geometry: opposite signs and an occupied neutral wave.

**What the particles show.** The 97 whole-particle rows of the frozen list have 3, 22, 44, 25 and 3 entries at charges \(-2,-1,0,+1,+2\) in proton units. In the wider listing of 1,158 whole rows the set is the same. Every identifiable particle–antiparticle pair has opposite listed charges: 48 pairs in the frozen list and 500 in the wider one, with no exception. The twelve quark and antiquark rows carry the assignments \(\pm\tfrac13,\pm\tfrac23\) (**IMPORT**, classification). No instrument in the evidence resolves a signed electric mode inside a tagged whole.

**The match.** Turn the whole wave and its momentum together through one full turn. The canonical one-form integrates to \(\oint\Theta=2\pi J_Q\), the same geometry for every amplitude. The whole-turn phase comparison then gives
\[
e^{\,i\oint\Theta/s_Q}=1\iff J_Q=m\,s_Q\iff q=m\Delta,\qquad \Delta=\kappa_Qs_Q,\ m\in\mathbb Z. \tag{2}
\]
The first equivalence is mathematics. Applying the comparison to every complete wave is CU-P11 (**UNTRACED**), and the last step uses P5. On those premises every complete electric wave has an integer charge: the whole integer lattice is a **consequence**, and the five occupied sectors each have an explicit circular witness. Which sector a particular whole occupies is a **constraint** set by its measurement. The neutron shows how sharp this is. Baumann's beam deflection bounds \(\lvert q_n\rvert\le1.5\times10^{-21}e\) at 68%, far below one step, so on the lattice the neutron's sector is exactly \(m_n=0\) at that coverage.

Inside a whole the story changes. If one mode carries \(j\) and the rest carry \(J_Q-j\), with \(I=\sum_nE_n/\omega_n\), the exact range of the share is
\[
\tfrac12(J_Q-I)\le j\le\tfrac12(J_Q+I). \tag{3}
\]
Three modes with circulations \((\tfrac23,\tfrac23,-\tfrac13)s_Q\) make one whole of charge \(+1\), and reflecting the plane gives the negative values: all four classified fractions occur in returning preparations. A lone third fails (2): its phase multiplier is \(e^{2\pi i/3}\ne1\). So the Geometry explains why whole charges and inner shares are different questions. On the further premises H-ADD (two share types one unit apart) and that the four \(\Delta\) states exhaust the family, their charges \(2,1,0,-1\) give \(N=3\), \(Q_u=\tfrac23\), \(Q_d=-\tfrac13\) (conditionally constructed), and the two nucleon charges test those values.

**Constants.** Five: \(L_Q,v_Q,\alpha_Q,\kappa_Q,s_Q\) (the publication page writes \(\kappa\) and \(s_*\)). Charge ratios have zero derivative in all five, so the particle evidence alone has rank zero, and an explicit five-way scaling family keeps every ratio and balance. Two historical observations fix \(\kappa_Q\) and \(s_Q\) (Section 3.5). The other three are proved not yet fixed. What would fix them, in the documents' words: "Resolve endpoint separation \(L_Q\)"; "count nodes and time an indexed harmonic, \(v_Q=L_Q\omega_n/(n\pi)\)"; and "On a calibrated circular reference with two equal axes \(A\), measure the energy delivered to that wave, \(\alpha_Q=2E_Q/(L_Q\omega_n^2A^2)\)".

**What the pattern leaves.** Every sector with \(\lvert m\rvert\ge3\) has a wave, a circle of radius \(r^2=\lvert m\rvert s_Q/(\mu\omega_n)\) and energy \(\lvert m\rvert s_Q\omega_n\), and no row of either list. Outside the lists, lithium nuclei with charge \(+3e\) are already observed. Every noninteger total fails (2). On CU-P11 the support of a separated fractional product is empty, so its true signal in any search is exactly zero. A higher integer has a wave but no production rate, so a search's reach needs its own production, survival and acceptance.

**Not yet understood.** What physically selects the whole-turn comparison: its derivation stops exactly at the statement that a full turn returns the wave to itself for every real \(J_Q\). Also, which internal preparation belongs to each tagged whole, and how to register its internal ruler, clock, energy and action.

### 2.2 Colour

[Publication page](../Color/Patterns.html) · [Lean claims](https://github.com/ChrisBergstromBeamish/particle-reconstruction-lean-proofs/tree/main/internal-spaces/Color)

**The Geometry.** A marked, oriented circle of radius \(a_C\), carrying a real wave that changes sign each time it goes round: \((\theta,y)\sim(\theta+2\pi,-y)\). With storage coefficient \(M_C\) and frequency scale \(\nu_C\), a harmonic \(e^{im\theta}\) returns correctly only when \(e^{2\pi im}=-1\), so
\[
m\in\mathbb Z+\tfrac12,\qquad \omega_m=\nu_C\lvert m\rvert .
\]
Each band has two directions and there is no zero mode. The wave carries an energy \(E\) and a signed directional reading \(J_C\), and both persist in isolation. The energy splits into the two directions as \(E_\pm=\tfrac12(E\pm\nu_CJ_C)\). Both parts are nonnegative, so
\[
\nu_C\lvert J_C\rvert\le E .
\]

**What the particles show.** Nothing, on this space's own reading. None of the 109 frozen rows and none of the 1,170 wider rows carries a measured signed colour value, not even a measured zero. No experiment gives three individually read colour labels inside a whole; the three-valued labels are the comparison theory's assignments (**IMPORT**). Production, jet and scattering measurements do resolve structure. The hadron-to-muon production ratio is a ratio of event rates at a collision energy. Reading it as a count of colours needs a production and detection equation, which the colour Form does not supply.

**The match.** Choosing the two directional amplitudes from \(E_\pm\) gives a wave for **every** \(J_C\) in \([-E/\nu_C,\,E/\nu_C]\). Equal counterpropagating amplitudes give a standing wave with \(J_C=0\) at positive energy: an occupied zero. Three resolved harmonics can occur in one wave, and their number can be changed while the whole reading stays the same. These are **consequences** of the Form (CC-P01, CC-P02, with the Form's selection **UNTRACED**). With no measured value there is nothing to classify as an alarm.

**Constants.** Three: \(a_C,\nu_C,M_C\). Each is proved not yet fixed, for every observed value. What would fix them: "Register the signed seam and measure circumference, \(a_C=\mathcal C/(2\pi)\)"; "Time a directionally resolved indexed harmonic, \(\nu_C=\omega_h/h\)"; "On the directed mode in the source's amplitude convention, \(M_C=E_{\rm ref}/(\omega_h^2A_0^2)\)". The opposite direction and an occupied counterpropagating zero test them.

**What the pattern leaves.** Since the measured set is empty, every reading the Form allows survives: every positive and negative \(J_C\), zero at positive energy, and the empty wave. "No listed whole shows this reading" means here that no listed whole has an instrument reading of it. The free loop at fixed support emits no whole, so its contribution to any detector yield is exactly zero.

**Not yet understood.** Which comparison closes a complete colour packet (the complete-packet action-phase comparison), which wave a tagged whole prepares, and how that wave produces the readings of the experiments.

### 2.3 Flavour

[Publication page](../Flavor/Patterns.html) · [Lean claims](https://github.com/ChrisBergstromBeamish/particle-reconstruction-lean-proofs/tree/main/internal-spaces/Flavor)

**The Geometry.** A real scalar wave on an interval of length \(L_F\) with fixed ends, internal speed \(v_F\) and storage coefficient \(\mathcal I_F\). The standing profiles and frequencies are
\[
\phi_n=\sqrt2\,\sin(n\pi\xi/L_F),\qquad \omega_n=n\,\Omega_F,\qquad \Omega_F=\pi v_F/L_F,\qquad n=1,2,\ldots
\]
with mode energy \(E_n=\tfrac12\mathcal I_F\omega_n^2A_n^2\) and cycle action \(E_n/\omega_n\). A pure mode keeps its index forever, and its reading is definite even at an instant when the displacement is zero, because both quadratures are kept. When two modes \(m,n\) are shared coherently, a receiver sees a beat \(\cos(d\,\Omega_F\tau+\delta)\) with \(d=\lvert m-n\rvert\). Persistence, beats and whole-number gap ratios are **DERIVED** on the flavour premises P1–P3, with MX-P03/P04 for counts and MX-P05/P06 for the clock dependence. Calling a pure reading a candidate physical type adds P4 (**UNTRACED**).

**What the particles show.** Three charged-lepton types \(e,\mu,\tau\) at each charge sign, which a charge sign alone does not tell apart. Three neutral partner tags, each read through an identified charged daughter. Tagged yields that change with flight time, or with distance over energy. And four neutral-meson systems with published rate windows, in rad ns\(^{-1}\):
\[
K:[5.284,5.302],\quad D:[8.81,11.13],\quad B_d:[504.9,508.7],\quad B_s:[17760,17772]
\]
(**evaluated, IMPORT**). They are pairwise disjoint. No row supplies a measured flavour index for any particle.

**The match.** Can one spacing \(\Omega_F\) serve all four mesons? A rate in \([l_i,u_i]\) at gap \(d_i\) needs \(\Omega_F\in[l_i/d_i,u_i/d_i]\). Intersecting the four unions over all positive integers gives the exact surviving set
\[
\Omega_F\in\Big[5.284,\ \tfrac{508.7}{96}\Big]\ \cup\ \bigcup_{k\ge2}\Big[\tfrac{5.284}{k},\ \tfrac{5.302}{k}\Big],\qquad
\frac{v_F}{L_F}\le\frac{5087}{960\pi}=1.68671\ldots\ {\rm ns^{-1}} .
\]
For example the gaps \((1,2,96,3358)\) share the interval \([5.2888624,5.2924360]\). So one spacing does serve all four. But multiplying every gap by \(k\) and dividing \(\Omega_F\) by \(k\) keeps every rate, and shifting both indices of a pair keeps every gap. The windows are therefore a **constraint** that fixes no combination of constants. The same holds for the leptons: equal-energy modes exist at different indices, and different energies at the same index, so the observed order \(d_e<d_\mu<d_\tau\) constrains the identified preparations, and an integer index alone identifies none of the three.

**Constants.** Three: \(L_F,v_F,\mathcal I_F\), none fixed on file, each proved not yet fixed. What would fix them: "Resolve both endpoints"; "an independently indexed mode on the flavour clock, \(v_F=L_F\omega_n/(n\pi)\)"; "Measure a separately owned turning-point energy, \(\mathcal I_F=2E_F/(\omega_n^2A^2)\)". Beside them, the spacing on the four beats, the four gaps and the eight mode numbers are proved not yet fixed (13 unknowns). Independently resolved indices fix the gaps, one kaon rate read on them fixes \(\Omega_F\), and each mode number is fixed by its own direct resolution. The results for the three constants hold on the exact surviving set, not only under its upper bound.

**What the pattern leaves.** Every index \(n\) is unplaced, every gap \(d\) has a two-line wave, and every finite coherent blend with its phases is allowed. Which complete flavour packets are physical waits on the admission comparison \(G_F\).

**Not yet understood.** Which preparation each tag makes, which comparison \(G_F\) admits a complete packet, which store carries the clock in a named whole, and which interaction changes the signed neutral-meson reading.

### 2.4 Spin

[Publication page](../Spin-from-Internal-Geometry/Patterns.html) · [Lean claims](https://github.com/ChrisBergstromBeamish/particle-reconstruction-lean-proofs/tree/main/internal-spaces/Spin-from-Internal-Geometry)

**The Geometry.** The round unit three-sphere: the points \(z=(z_1,z_2)\in\mathbb C^2\) with \(z^\dagger z=1\), with a complex wave \(\Phi\) of frequency scale \(\Omega_S\) and a specified right winding \(k\). On this sphere the harmonics of degree \(\ell\) satisfy \(-\Delta Y=\ell(\ell+2)Y\), and the winding ties the degree to \(k\):
\[
\ell=\lvert k\rvert+2h,\quad h=0,1,2,\ldots,\qquad j=\ell/2,\qquad \omega_\ell=\Omega_S\sqrt{\ell(\ell+2)} .
\]
A turn through \(2\pi\) acts by \((-1)^\ell=(-1)^k\). On the occupied branch \(k=1\) (OPL-0379), \(\ell=1,3,5,\ldots\): the lowest wave is a doublet, \(j=\tfrac12\), followed by all higher half-integers. It changes sign under one full turn and returns after two. In an equal-arm comparison the constructive-port share is \(\cos^2(\theta/4)\), which is 1, 0, 1 at \(0,2\pi,4\pi\).

**What the particles show.** Of the 109 frozen rows, 25 list \(j=0\), 60 list \(\tfrac12\), 8 list 1, 10 list \(\tfrac32\), and 6 print `?`. The wider list runs through integer 6 and half-integer \(\tfrac{15}2\). On a real neutron beam the one-arm fringe returns after \(4\pi\); a silver beam gives two resolved deposits. On the measured-spin hadron domain, \((-1)^{2j}=(-1)^B\), with \(B\) the classified baryon count (**IMPORT**).

**The match.** Every definite label has an explicit wave. \(k=1\) gives \(\tfrac12,\tfrac32,\ldots\). A separately calculated \(k=2\) return gives a triplet, \(j=1\) (conditional on that return in place of OPL-0379). The rotation-invariant scalar \(k=\ell=0\) has exactly zero spin action and energy: its frequency is zero and boundedness forces it constant, so a whole with energy elsewhere can carry an empty spin store. The neutron fringe **constrains** the physical turn character. Since \((-1)^{2j}=(-1)^k\), the hadron parity gives the necessary sector constraint \(k\equiv B\pmod 2\) on the measured domain. The stronger identification \(k=B\) would also pick a magnitude, and it fails the evaluated helium-3 and helium-4 magnitude tests, so nothing in the two Forms fixes \(k\) from \(B\).

Granularity does real work here. The wave equation alone allows continuous rescaling. The stated complete-packet test (C-LIFT and C-DOMAIN, **UNTRACED**) compares the phase around a closed loop of a fixed-action family:
\[
e^{2\pi iQ/s_S}=1\iff Q=n\,s_S,\quad n=1,2,\ldots
\]
so each complete eigenchannel carries the axial reading \((j,\ m\,n\,s_S)\) and energy \(n\,s_S\,\omega_\ell\). Without that premise, two comparisons on the same geometric lift give different outcomes (proved in Lean), so the mathematics alone does not fix it.

**Constants.** Two physical scales, \(\Omega_S\) and \(s_S\). (A storage coefficient \(I_S\) trades against the unit of the wave's value and is a convention.) None is fixed on file; both are proved not yet fixed. What would fix them: "Time indexed degrees three and one, \(\Omega_S=\Delta\omega/(\sqrt{15}-\sqrt3)\)"; "Measure the mechanical angular impulse of a complete axial flip on a one-action doublet, \(s_S=\lvert\Delta L_{\bf n}\rvert\)". The ratio \(\omega_3/\omega_1=\sqrt5\) tests them. The received calibration \(s_S=\hbar\) is an **IMPORT** identification, not an observation, and is not used. The round member is itself a selection: in a diagnostic family of spin metrics with constants \(D,\lambda^{-2}\), two frequencies of one tagged preparation fix both, \(D=(\omega_3^2-\omega_1^2)/12\) and \(\lambda^{-2}=\omega_1^2/D-2\), and \(\omega_5^2-\omega_3^2=20D\) tests them. No spin frequency is on file.

**What the pattern leaves.** On \(k=1\), \(j=\tfrac52,\tfrac72,\ldots\) have waves and no definite frozen label; from \(\tfrac{17}2\) upward they also exceed every definite wider label. On the alternative \(k=2\), integer \(j\ge2\) (frozen) and \(j\ge7\) (wider). This is "no definite entry at this reading", not absence from nature: four wider rows print lower bounds and 189 decide no magnitude.

**Not yet understood.** The map from a tagged whole to its spin wave, how its rest energy divides among distinct stores, and the independent physical fixing of the constants.

### 2.5 Inertia

[Publication page](../Inertia/Patterns.html) · [Lean claims](https://github.com/ChrisBergstromBeamish/particle-reconstruction-lean-proofs/tree/main/internal-spaces/Inertia)

**The Geometry.** A circle of radius \(a_I\) with a real, mean-zero wave, internal speed \(v_I\) and storage coefficient \(\kappa_I\) (IP1, IP2, IP4, **UNTRACED**). With \(\nu_I=v_I/a_I\), a mode of degree \(n\ge1\) and amplitude \(A\) has
\[
E=\tfrac12\kappa_IA^2n^2\nu_I^2,\qquad J=E/(n\nu_I).
\]
The degree is discrete; the energy at each degree varies continuously with amplitude. So there is a standing wave for **every** positive store energy.

**Where inertia comes from.** Let the wave run on its centre's own clock, with clock rate \(q=\sqrt{1-\lvert\mathbf V\rvert^2/C^2}\) (IP3, local special relativity, **IMPORT**) and the coupling uniform over the circle (**UNTRACED**). Differentiating the action at fixed wave data gives
\[
\mathbf P=\frac{E\,\mathbf V}{C^2q},\qquad H=\frac Eq,\qquad H^2-C^2\lvert\mathbf P\rvert^2=E^2,\qquad
\left.\frac{\partial P_i}{\partial V_j}\right\rvert_{\mathbf V=0}=\frac{E}{C^2}\,\delta_{ij}.
\]
The store's rest energy becomes the centre's inertia \(E/C^2\): it follows from the action and is not put in by hand (**DERIVED** on IP1–IP4, with IP3 **IMPORT**). An action on the laboratory clock with no centre dependence has the same resting wave and zero centre derivative, so the variation shows exactly which premise does the work.

**The complete count.** A measured whole energy is not one store. Write \(D_i=e_i+B_i\), where \(e_i\) is this wave's energy and \(B_i\) is everything else the whole carries: the other stores and every signed interaction or binding energy, potential energy included, each counted once. Coherent waves on one circle add with their cross term; a shared clock or a second attribute name adds no second store. A negative binding term means even \(0\le e_i\le D_i\) does not follow from the total. How the stores ride can be measured: for \(E_I=3\), \(E_F=2\) at \(V=0.9C\), one store on the centre clock and one off it give a rest invariant of 6.36631, while both on the clock give 5.

**What the particles show.** 78 frozen rows have positive point estimates of whole rest energy, at 39 distinct central values, from \(0.51099895069(16)\) MeV for the electron to \(125.13(11)\) GeV for the Higgs. All 622 wider point entries are positive. Of 1,000 wider central locations, 87 match the frozen set and 913 lie elsewhere. Differences within families are resolved, and eleven particle–antiparticle energy comparisons include zero within twice their printed errors (the neutron and \(W\) lie outside one).

**The match.** Every positive whole energy and every measured difference has an explicit witness, with the amplitude chosen from the reading: a **constraint**. There is no alarm: no measured store energy lies outside the Form. On the elementary scalar branch with its two explicit centre actions (the two-store branch, **UNTRACED**), the spin store is empty (2.4) and a positive scalar rest energy requires an occupied inertia wave, so \(e_H=D_H\) and the Higgs peak fixes one evaluated preparation combination,
\[
n_H\,\nu_I\sqrt{\kappa_I}\,\lvert A_H\rvert=\sqrt{2D_H}=15.8196(70)\ {\rm GeV}^{1/2}.
\]
For the photon, on the travelling-preparation premises, the co-moving inertia circle is empty.

**Constants.** Four: \(a_I,v_I,\kappa_I\) and the clock-comparison speed \(C\). None is fixed on file; all four are proved not yet fixed. What would fix them: "Measure an internal circumference or indexed wavelength, \(a_I=n\lambda_I/(2\pi)\)"; "Time the identified mode, \(v_I=a_I\omega_n/n\)"; "Measure its owned energy and amplitude, \(\kappa_I=2E_I/(A^2\omega_n^2)\)"; "An external baseline, speed and clock ratio give \(C=V/\sqrt{1-(d\tau/dt)^2}\)". That last forward equation is the IP3 clock (**IMPORT**). Deriving that clock from the objects is OP-G2, outside this document's scope. The Galileo satellite clock comparisons are not used to fix \(C\), because their reduction integrates general relativity's coordinate-to-proper-time relation.

**Admission stops at a precise place.** Take two occupied modes with actions \(s/2\) at degree 1 and \(s/4\) at degree 2. Turning the canonical coefficients together gives cycle action \(3s/4\). Letting the wave evolve one period gives \(s\). Same wave, two different cycle actions. So ordinary return supplies neither the comparison a complete packet must pass nor its unit, and no row selects one.

**What the pattern leaves.** Every positive energy not at a listed location: 200 GeV, above every listed non-quark central energy, has the witness \(A=\sqrt{400\ {\rm GeV}/\kappa_I}/\nu_I\), and every higher degree gives another at the same energy. Where ownership is unresolved, the honest comparison for a whole is with \(e+B_i\).

**Not yet understood.** Which complete inertia packets pass Granularity, which stores and binding contributions belong to each measured whole, and which preparation produces a particular mode.

### 2.6 Gravitational coupling

[Publication page](../Gravitational-Coupling/Patterns.html) · [Lean claims](https://github.com/ChrisBergstromBeamish/particle-reconstruction-lean-proofs/tree/main/internal-spaces/Gravitational-Coupling)

Two different readings meet on this space. One is the fall of a released whole. The other is how a held receiver's frequency changes when it is turned in a tide.

**Fall.** Let a whole carry the complete energy \(E>0\) on its centre's clock: every store it carries and every interaction energy among them, potential energy included, counted once. Let \(f(\mathbf X)>0\) be the clock rate of a frame at \(\mathbf X\). Spin G1, the comparison of a moving clock with that rate (**IMPORT**), and spin G2, the store's proper-time action varying with its centre (**UNTRACED**), give the centre action \(L=-E\,q\), where \(q\) is the centre's clock rate and equals \(f\) at release. The same \(E\) then sets both the inertia and the force. At release,
\[
\frac{E}{C^2f}\,\frac{d^2X}{dt^2}=-E\,f'
\quad\Longrightarrow\quad
\frac{d^2X}{dt^2}=-C^2ff',
\]
and per unit of local time, \(ds=f\,dt\), in local orthonormal axes,
\[
\boxed{\ \mathbf a_{\rm mono}=-C^2\,\nabla\ln f\ }.
\]
Every positive \(E\) cancels, whatever stores make it up. (The publication page writes \(c\) for this speed; the closing register identifies it with the inertia constant \(C\), since common carriage reuses \(C\) (3.5). The cancellation holds for either.) This is equal fall, **DERIVED** conditional on G1 and G2, with no adjustment made to produce it. No body or frame held at rest is needed at any comparison point. Which stores of an actual body ride on its clock is the ownership question of 2.5; the fall result does not depend on the answer.

**What the particles show.** Bulk alloys, glass, Earth and Moon, free neutrons, Cs, Rb, K and Sr atoms in several internal preparations, and antihydrogen have measured fall comparisons. Counted once each, 34 distinct quoted comparisons give 29 within one quoted width of the derived value and 33 within two. Five lie beyond one width, fewer than the 10.8 that the quoted standard uncertainties give for an exact value (on the publications' normal convention for a \(1\sigma\) width, **IMPORT**). Six further quoted values in the same evidence make 40 comparisons and leave the counts beyond one, two and three widths at 5, 1 and 1. The one comparison outside two widths, indeed outside three, is the reduced neutron Ramsey number, 3.944 widths from its local reference. Its publication states "a systematic shift of \(\delta g\approx3.9\sigma\)" of its inferred value. It is the one **alarm**, on that reduced number. Its premises are G1 (**IMPORT**), G2 and the carriage (**UNTRACED**), and the publication's reduction from transition frequencies to \(g\) (**IMPORT**). General relativity's equal-fall premise gives the same value there, so this number is no place where the two part. Repeating the transitions against an independent local gravity reference would decide it. No experiment reads an internal tidal slope on a tagged whole.

**The held receiver.** A circle whose metric is deformed by the projected tide \(h=\mathbf e^{\mathsf T}\mathcal T\mathbf e\) along a marked direction \(\mathbf e\), through \(F=1+\lambda_Gh>0\) (GP2, **UNTRACED**). Its standing modes and tidal reading are
\[
\omega_n=n\,\frac{v_G}{a_G}\sqrt{1+\lambda_Gh},\qquad
\mathcal Q^{ij}=\tfrac12\kappa_G\nu_G^2\lambda_G\,D\,e^ie^j,\quad \nu_G=\frac{v_G}{a_G},\quad D=\int u_\theta^2\,d\mu .
\]
After the body's ordinary external spatial energy moments are subtracted, the predictions for a matched mode are
\[
\frac{\omega_\parallel^2}{\omega_\perp^2}=1+\lambda_G\chi,\qquad \frac{\omega_{45^\circ}^2}{\omega_\perp^2}=1+\tfrac12\lambda_G\chi,
\]
with \(\chi\) the tide read independently by a gradiometer. In the worked setting the squared-frequency ratio between \(30^\circ\) and \(60^\circ\) is \(7/5\). After the same subtraction, one universal metric coupling gives 1.

**Constants.** Four intrinsic, \(a_G,v_G,\kappa_G,\lambda_G\), plus the far-source normalization \(G\). Every fall comparison has zero derivative in all of them, so equal fall, however well measured, fixes none. \(G\) is fixed by the Cavendish torsion arm (3.5). The other four are proved not yet fixed. What would fix them: "Resolve a registered internal circumference, \(a_G=\mathcal C_G/(2\pi)\)"; "At zero reference tide, \(v_G=a_G\omega_n/n\)"; "Known work and a measured normalized turning amplitude give \(\kappa_G=2E_G/(\omega_n^2A^2)\)"; and, after the external moment subtraction, \(\lambda_G=[(\omega_\parallel/\omega_\perp)^2-1]/\chi\), checked at an oblique orientation. \(G\) does not fix \(\lambda_G\): this is proved for every observed value.

**Where this parts from general relativity.** General relativity writes equal fall into its geometry as a premise for every kind of matter. Here it is derived for clock-coupled stores. The premise stands on no measurement in this evidence for, among others, the proton by itself, the muon, the tau, the positron directly, every hyperon, the pions, the antineutron, \(W\), \(Z\), Higgs and gluon, or a share inside a whole for each signed quark entry. For the unmeasured timelike wholes among them, equal fall is here a consequence awaiting its observation. A finite set of alloy, atom and neutron measurements cannot carry the premise's quantifier over the unmeasured kinds, so the burden is on that premise. The deciding observations are a tagged centre displacement in a calibrated gravity comparison for an unmeasured kind, and a matched differential release after an independently measured change of carried storage. For the tide, one universal coupling's zero internal susceptibility is its own premise, and the rotated held receiver decides. The known-false entries U-1 and U-2 bear on this comparison; Section 3.8 states them.

**What the pattern leaves.** Every degree \(n\), every positive tidal magnitude, and a continuum of returned actions are available, and none is placed; the one monopole value \(-C^2\nabla\ln f\) holds for every store. Whether a complete receiver must pass an action-phase comparison is not yet understood: ordinary return already holds at a third of any trial unit.

**Not yet understood.** Which returned actions occur in complete receivers, which stores ride on a given moving centre, and whether an identified particle shows the residual after its external spatial response is removed.

### 2.7 Charge coupling

[Publication page](../Charge-Coupling/Patterns.html) · [Lean claims](https://github.com/ChrisBergstromBeamish/particle-reconstruction-lean-proofs/tree/main/internal-spaces/Charge-Coupling)

**The Geometry.** A separate circle of radius \(R_E\) with a real, mean-zero receiver wave, internal speed \(c_E\) and storage coefficient \(\kappa_E\). Its modes have frequencies \(\omega_n=nc_E/R_E\) and continuously variable action. Its reading is \(z\), the projection of the wave on a registered profile. A source of signed charge \(q_s\), a controller envelope \(\lambda\) and the profile overlap \(C_o\) enter one interaction with the receiver's electric wave of charge \(q\) (EQP1–EQP5, **UNTRACED**):
\[
U=B\sin(\eta z),\qquad B=g\,q\,q_s\lambda C_o,\qquad F_z=-B\eta\cos(\eta z).
\]

**The match.** At fixed charge the force fills the whole interval \([-\lvert B\rvert\eta,\ \lvert B\rvert\eta]\), each value with an explicit wave and energy. The receiver at \(z=0\) feels the largest force; at \(z=\pi/(2\eta)\) it feels none, at the same nonzero charge, source, overlap and envelope. So carried charge alone does not set the receiver's response: two waves of equal charge can feel opposite forces, and a third none. At \(q=0\) the range is exactly \(\{0\}\), even with an occupied source. The energy is counted once, in the waves, their interaction and the controller:
\[
\frac{d}{dt}\big(H_Q+H_E+U\big)=g\,q\,q_s\,C_o\,\dot\lambda\,\sin(\eta z),
\]
and the right side is the controller's power. The electric wave meanwhile gains the phase rate \(\partial U/\partial J_Q\) and keeps its charge.

**What the particles show.** On this space's own reading, nothing: the set of measured \(F_z/q_s\) on identified preparations is empty. On external readings: electron and positron tracks curve oppositely in matched settings; neutrality tests bound particular sums of charges; a Penning trap gives \((\lvert q_{\bar p}\rvert/\mathcal I_{\bar p})/(q_p/\mathcal I_p)=1.000000000003(16)\), a comparison of charge over inertia; the reduced electric polarizabilities of \(p,n,\pi^-\) are positive, \(11.5(4),11.8(1.1),2.0(9)\times10^{-4}\ {\rm fm^3}\); and the neutron has a negative magnetic moment. Whether one common coefficient multiplies the charge of every whole has zero tested pairs.

**Constants.** Five: \(R_E,c_E,\kappa_E,g,\eta\). None is fixed on file; all five are proved not yet fixed. What would fix them: "Resolve circumference ... \(R_E=\mathcal C_E/(2\pi)\)", "and an indexed frequency, \(c_E=R_E\omega_n/n\)"; "Measure stored energy and calibrated amplitude, \(\kappa_E=2H_E/(A^2\omega_n^2)\)"; "Use a full display cycle for \(\eta=2\pi/\Delta z\)"; and "a signed conjugate-force probe at \(z=0\) for \(g=-F_z(0)/(qq_s\lambda C_o\eta)\)". The force probe's forward equation also uses classical stationary-action evolution (**IMPORT**).

**What the pattern leaves.** At every listed nonzero charge, every force in the interval, with suppressed, reversed or maximal response; at neutrality, zero force with different internal histories; and any number of unresolved receiver modes orthogonal to the profile, each adding its own energy. "No frozen particle has been measured at this internal reading" is justified for every one of them; "no existing particle has this reading" is unproved for every nontrivial interval. No search exclusion transfers to an internal force interval, because no search scans \(z\) at fixed carried charge.

**Not yet understood.** The admission test for a complete receiver, the comparison between a laboratory instrument and the internal wave, and how the interaction depends on physical separation and source motion. A force between separated centres would be \(\mathbf F_{\rm centre}=-J_Q\,\partial_d\Omega_0(d;q_s)\,\hat{\mathbf d}\), and the separation comparison \(\Omega_0\) is not yet derived (3.6). The standard reading, one electromagnetic coupling per charge with energy assigned to an external dynamical field, is **IMPORT**, comparison only; an amplitude scan and a centre response on the same preparation would distinguish it.

## 3. The seven together

### 3.1 One whole, seven readings

A particle is not seven separate waves that happen to sit together. It is one history of one whole on one external support, with a reading on each space. Let \(A_s\) be the waves allowed on space \(s\), \(R_s\) its reading, and \(\mathcal H\) the histories of one identified whole. Then
\[
Y_{\rm whole}=\{(R_s(h))_s:\ h\in\mathcal H\}\ \subseteq\ \prod_s R_s(A_s).
\]
Projecting one history gives seven witnesses, so the inclusion holds (proved in Lean for every history). The reverse would need a construction of one history from seven separate witnesses, and that is exactly what is missing. A worked example shows the inclusion is strict. Prepare electric signs \(x,y=\pm1\) with an interaction \(U_0xy\), and an inertia oscillator, at a fixed total \(\bar E_I\) with \(0<U_0<\bar E_I\). Then \(E_I=\bar E_I-U_0xy\), so the reading \(w=(\bar E_I-E_I)/U_0=xy\). Only 4 of the 8 sign triples remain. Add four other binary readings and 64 of 128 remain, while every one of the 21 pair projections still shows all four sign pairs. The restriction is invisible pair by pair and plain in the whole.

The Collapse acts on this one history. Its setup is the author's (**HINT**, `msg_714`): one update time, and a separate map on each internal space. Two constructions carry it, and their status is stated as built:

- **I03-TIME**, the common-time update. Conditionally constructed on COL-P08–P16, GT's C-LIFT and C-DOMAIN and the CE preparation, on CE's point apparatus. Its end state: necessity from conservation stops at equation (T), which also admits balanced intermediate histories.
- **I03-SPACE**, the separate maps with a common supported outcome. Conditionally constructed on GEO-E06, LT-P04–P09, FC57 and COL-P17, on the supported classes of the CE and DY domains. Its end state: necessity from conservation stops at equation (S), whose equal-total locus leaves the component maps undetermined.

Both stops rest on (T) and (S), from RP's laws (**IMPORT**), with CE's stores and branch update **UNTRACED**. They decide nothing against the author's setup. They show only that the totals do not by themselves give the maps. In the CE example two branches share total \(27/4\). If only \(++\) and \(--\) occur, with shares \(3/4\) and \(1/4\), separate independent draws would put \(3/8\) on the two outcomes that do not occur. That is what is lost when correlated outcomes are rebuilt as independent draws on a product of spaces. The displacement bound MS applies space by space; it supplies no speed for the update and no sufficient condition for an event.

### 3.2 Patterns across the spaces

The listings show associations between spaces. Each is arithmetic on the listing's columns (**DERIVED** counts on **IMPORT** assignments).

- **Charge and spin.** Every fractional charge entry has \(j=\tfrac12\), with no exception in twelve rows. Every determined \(j\) at \(\lvert Q\rvert=2\) is half-integer: four determinations in the frozen list, 48 in the wider. The Geometries allow reversing an electric ellipse at fixed spin and changing spin at fixed circulation, so these associations are **constraints** wherever the labels are independently read.
- **Conjugates.** For every identifiable pair, \(Q_{\bar i}=-Q_i\), equal listed \(j\) and equal printed rest energy: 48 frozen and 500 wider pairs, zero exceptions. Reflecting the electric value plane reverses \(J_Q\) at fixed energy, a **consequence** for that reflection. Identifying it with a given antiparticle's preparation is a **constraint**. Copied columns do not show reversal of the other six waves.
- **The hadron roster.** On 41 wholes, with \(t=2I_3\) and the signed classification entries \(B,S,C_h,B'\), every row satisfies \(2Q-t-B-S-C_h-B'=0\). The 205 assigned components give 33 distinct five-tuples. On the signed five-mode assignment AS-P11 an explicit electric wave realizes each tuple. Replacing \(r_2\) by \(r_2+2r_3\) and \(r_4\) by \(r_4-2r_3\) keeps every charge sum and changes 15 roster entries (14 distinct vectors). So the charge sums identify **zero** of the 205 components. Resolving phase and sign at each harmonic would tell them apart.
- **Spin and baryon number**, the sector constraint \(k\equiv B\pmod 2\) (2.4). **Leptons**, the ordering \(d_e<d_\mu<d_\tau\) at each sign (2.3). **Mesons**, the four disjoint windows and their exact surviving set (2.3). **Energies**, all positive (2.5).

### 3.3 The census

Put every frozen row on all seven spaces at once, and the census is plain about what is on file. Each of the 109 rows has zero independently measured electric harmonic indices, circulations, amplitudes and phases; zero signed colour readings; zero pure flavour indices; zero absolute spin actions or frequencies; zero indexed inertia-wave coordinates; zero tagged tidal actions; and zero charge-coupling receiver coefficients. What rows do carry is relative charge readings and daughter sums, external flavour tags, listed spin labels, whole rest energies, and fall comparisons for some kinds. The ten neutral-meson rows share four timing constraints, not ten.

Do the readings distinguish every pair of rows? No. Comparing printed signatures (listed charge, spin, the printed energy entry, and the missing-value marker on each unread space) gives 46 unordered pairs in 24 classes with identical signatures. For each class a further reading on the actual preparation is named: a daughter's charge and vertex, a sign-tagged decay chain, a charge-specific resonance line.

Two rows have stronger results than their measurement cells. For the isolated photon, on the travelling-preparation premises (the PH and WM branch selections, **UNTRACED**, and WM MS-P3, the local boost \(H=\gamma D\) of RP premise 2, local special relativity at one place, **IMPORT**), all seven carried stores are empty, while its two transverse circular readings persist. For the Higgs, the spin store is empty and the inertia combination of 2.5 is fixed.

### 3.4 Places the patterns leave

A demonstrated vacant whole would need a history whose seven readings separate it from every listed whole. A configuration allowed on each space may instead be another preparation of a known whole, so the list does not support a count of vacant seven-space particles. It does support these families, each with an explicit wave: electric sectors \(\lvert m\rvert\ge3\); spin degrees \(j\ge\tfrac52\) at \(k=1\); every unplaced colour reading and flavour index; the inertia continuum; tidal and receiver families; and their combinations under the joint image of 3.1. There is no additional seven-space whole with demonstrated complete admission and demonstrated absence from the frozen list in these inputs.

A finite electric search makes this concrete. On AS-P11, with \(r_i=J_i/J_*\) in the box \(\lvert r_i\rvert\le(3,1,3,2,1)_i\), \(\sum i\lvert r_i\rvert\le12\), \(\sum r_i\) even, there are 251 vectors. The 41 names use 33, leaving 218 outside the roster and 194 outside both its vectors and their reversals. Extending the classification dictionary to the listed conjugates and further charge states gives 62 assigned vectors and leaves 189 without an entry, conditional on the signed assignments. Neither 189 nor 218 is a count of vacant physical wholes. Daughter sums alone recover \(\Delta^{++}\), \(\Delta^-\) and \(T_{cc}^+\) uniquely within the 41 names. Two proposed partners get explicit electric waves and deciding channels: the \(\Xi_{cc}^+\), which already has positive-channel observations at \(3518.9(9)\) MeV, with minimum electric energy \(11E_*\) and production threshold \(W\ge8186.85\) MeV in \(pp\to\Xi_{cc}^+p\bar D^0\bar D^0\); and a neutral partner of \(P_c(4312)^+\), whose vector \(n\) and \(\Delta^0\) already occupy, bounded to \(4036.4654\le d_X\le5121.959\) MeV in \(\Lambda_b^0\to X^0\bar K^0\), \(X^0\to J/\psi\,n\).

Can a search exclude a family? The detected signal in bin \(i\) is
\[
s_i(X)=X\int d\zeta\ r_{\rm prod}\,\mathcal B\,P_{\rm survive}\,a\,\epsilon\,R_i ,
\]
with exposure \(X\), production rate, daughter share, survival, acceptance, efficiency and migration. For a zero-count, zero-background Poisson example only, \(X_{90}=\ln10/r_{\rm det}\). For every positive lower bound \(r_0\) on the detectable rate, the exposure \(\ln10/r_0\) gives every member a mean of at least \(\ln10\); without such a bound no finite exposure excludes the family (both proved in Lean). Empty mathematical support gives exactly zero true signal at every exposure; a finite null count is a different statement.

### 3.5 The constants

The seven spaces have 27 constants: 25 intrinsic, plus the clock-comparison speed \(C\) of inertia and the far-source normalization \(G\). The 21 connections between spaces add none: the interaction reuses \(g,\eta,\kappa_Q\), common carriage reuses \(C\), and \(G\) enters once. Overlaps, matched clocks, storage fractions and mode assignments are preparations, not constants, and the missing production, detector and admission maps are functions, not extra scalars.

**Three fixed by the observations on file.** Three historical series supply eligible absolute readings. Their instrument readings are **OBSERVED**; their reductions carry the labels given.

- **Oil drops, Millikan 1913.** The charge changes of a drop come in integer steps of \(\Delta=\kappa_Qs_Q\). The paper's selected value is \((4.774\pm0.009)\times10^{-10}\) statC. Stokes drag with the slip correction is **IMPORT** as an apparatus law; identifying the step as the primitive one is **UNTRACED**.
- **Stopping potentials, Millikan 1916.** The sodium slope \(S_{\rm Na}=4.128\times10^{-15}\) V s (0.5%) gives \(\kappa_Q=2\pi\cdot300/S_{\rm Na}=4.56627\times10^{17}\) statC/(erg s), and with the 1913 charge \(s_Q=1.045493\times10^{-27}\) erg s. The work relation and \(s_Q=h/(2\pi)\) are **IMPORT**.
- **Torsion arm, Cavendish 1798.** The 29 density results average 5.447931, and the direct arm inverse gives \(G=6.73858\times10^{-11}\ {\rm m^3\,kg^{-1}\,s^{-2}}\). The inverse-square torsion reduction (OPL-0286) is **IMPORT**. The author's hint that the inverse-square dependence comes from the overlaps and curvature is not used here; the reduction stays IMPORT until OP-G1.

In logarithmic derivatives with respect to \((\kappa_Q,s_Q,G)\), the three readings give
\[
M=\begin{pmatrix}1&1&0\\-1&0&0\\0&0&1\end{pmatrix},\qquad \det M=1,
\]
with 24 zero columns. So the rank is 3, and 24 directions remain: an arbitrary positive multiplier on each of \((L_Q,v_Q,\alpha_Q)\), \((a_C,\nu_C,M_C)\), \((L_F,v_F,\mathcal I_F)\), \((\Omega_S,s_S)\), \((a_I,v_I,\kappa_I,C)\), \((a_G,v_G,\kappa_G,\lambda_G)\) and \((R_E,c_E,\kappa_E,g,\eta)\), with the unmeasured amplitudes rescaled to keep every reading. On the intrinsic register alone the count is 25 with rank 2. Forward tests on reserved data: fixing on 57 drops predicts drop 58 at 84.83189, and it reads 84.83; lithium's mean slope lies 0.23% above sodium's, inside its 1% precision; arm experiments 1–16 predict experiment 17's motions at 6.05494 and 6.08367 divisions against 5.78 and 5.64 observed, a visible discrepancy kept as it stands, since the readings give no per-motion errors for a standardized comparison.

**Twenty-four proved not yet fixed, and the 24 observations that fix them.** For each of the 24, a Lean theorem proves that every point consistent with all observed data has a partner, also consistent, that differs in that constant. This holds for every observed value, and a separate theorem shows the observed data admit at least one consistent point, so none of these results is vacuous. All 24 also hold under the exact disconnected flavour set. Each row below names the documents' own observation. Each observation is proved indispensable, and together the 24 give rank 27: two points that reproduce the three anchors and read the same 24 values are equal in all 27 constants. No direction is left that a listed observation does not fix.

| Space | Constant | On file | The observation that would fix it (the documents' words) |
|---|---|---|---|
| Electric | \(\kappa_Q\) | fixed (stopping slope) | on file |
| Electric | \(s_Q\) | fixed (oil drops with slope) | on file |
| Gravitational coupling | \(G\) | fixed (torsion arm) | on file |
| Electric | \(L_Q\) | not yet fixed | "Resolve endpoint separation \(L_Q\)" |
| Electric | \(v_Q\) | not yet fixed | "count nodes and time an indexed harmonic, \(v_Q=L_Q\omega_n/(n\pi)\)" |
| Electric | \(\alpha_Q\) | not yet fixed | "measure the energy delivered to that wave, \(\alpha_Q=2E_Q/(L_Q\omega_n^2A^2)\)" |
| Colour | \(a_C\) | not yet fixed | "Register the signed seam and measure circumference, \(a_C=\mathcal C/(2\pi)\)" |
| Colour | \(\nu_C\) | not yet fixed | "Time a directionally resolved indexed harmonic, \(\nu_C=\omega_h/h\)" |
| Colour | \(M_C\) | not yet fixed | "On the directed mode ..., \(M_C=E_{\rm ref}/(\omega_h^2A_0^2)\)" |
| Flavour | \(L_F\) | not yet fixed | "Resolve both endpoints" |
| Flavour | \(v_F\) | not yet fixed | "an independently indexed mode on the flavour clock, \(v_F=L_F\omega_n/(n\pi)\)" |
| Flavour | \(\mathcal I_F\) | not yet fixed | "Measure a separately owned turning-point energy, \(\mathcal I_F=2E_F/(\omega_n^2A^2)\)" |
| Spin | \(\Omega_S\) | not yet fixed | "Time indexed degrees three and one, \(\Omega_S=\Delta\omega/(\sqrt{15}-\sqrt3)\)" |
| Spin | \(s_S\) | not yet fixed | "Measure the mechanical angular impulse of a complete axial flip on a one-action doublet, \(s_S=\lvert\Delta L_{\bf n}\rvert\)" |
| Inertia | \(a_I\) | not yet fixed | "Measure an internal circumference or indexed wavelength, \(a_I=n\lambda_I/(2\pi)\)" |
| Inertia | \(v_I\) | not yet fixed | "Time the identified mode, \(v_I=a_I\omega_n/n\)" |
| Inertia | \(\kappa_I\) | not yet fixed | "Measure its owned energy and amplitude, \(\kappa_I=2E_I/(A^2\omega_n^2)\)" |
| Inertia | \(C\) | not yet fixed | "An external baseline, speed and clock ratio give \(C=V/\sqrt{1-(d\tau/dt)^2}\)" (forward equation IMPORT) |
| Gravitational coupling | \(a_G\) | not yet fixed | "Resolve a registered internal circumference, \(a_G=\mathcal C_G/(2\pi)\)" |
| Gravitational coupling | \(v_G\) | not yet fixed | "At zero reference tide, \(v_G=a_G\omega_n/n\)" |
| Gravitational coupling | \(\kappa_G\) | not yet fixed | "Known work and a measured normalized turning amplitude give \(\kappa_G=2E_G/(\omega_n^2A^2)\)" |
| Gravitational coupling | \(\lambda_G\) | not yet fixed | "A gradiometer reads \(\chi=-\delta a_\parallel/\delta x_\parallel\). After the external moment subtraction, \(\lambda_G=[(\omega_\parallel/\omega_\perp)^2-1]/\chi\)" |
| Charge coupling | \(R_E\) | not yet fixed | "Resolve circumference ... \(R_E=\mathcal C_E/(2\pi)\)" |
| Charge coupling | \(c_E\) | not yet fixed | "and an indexed frequency, \(c_E=R_E\omega_n/n\)" |
| Charge coupling | \(\kappa_E\) | not yet fixed | "Measure stored energy and calibrated amplitude, \(\kappa_E=2H_E/(A^2\omega_n^2)\)" |
| Charge coupling | \(g\) | not yet fixed | "a signed conjugate-force probe at \(z=0\) for \(g=-F_z(0)/(qq_s\lambda C_o\eta)\)" |
| Charge coupling | \(\eta\) | not yet fixed | "Use a full display cycle for \(\eta=2\pi/\Delta z\)" |

Several observations fix their constant only together with another: \(v_Q\) needs \(L_Q\) as well, \(\alpha_Q\) all three electric observations, \(\nu_C\) an independently registered clock rate, \(M_C\) the colour mode observation, and so on down each space. The candidates' forward equations come from the Forms, whose selections are **UNTRACED**. The fixings of \(C\), \(\lambda_G\) and \(g\) rest in addition on the IP3 clock (**IMPORT**), the tidal premises GP2–GP4 with the moment subtraction (**UNTRACED**), and EQP4 with classical stationary-action evolution (**UNTRACED**, **IMPORT**).

### 3.6 Other unknowns, and the relationships not yet derived

Besides the 27 constants, 230 further unknowns are proved not yet fixed by the observations on file, each with a fixing observation named:

- **The Higgs preparation amplitude** \(n_H\lvert A_H\rvert\). The Higgs reading fixes only the mixed combination of 2.5. With **one** calibrated inertia-energy measurement it is fixed.
- **Seven factors of one cell of a detectable yield**: exposure, produced yield, branching share, survival, acceptance, efficiency and migration. Each is supplied for the named channel, and none can be dropped.
- **Four spin-store differences**: \(\Delta E_{\rm sp}\) and \(\Delta(\Sigma E_{\rm other}+U)\), for the proton–\(\Delta^+\) and neutron–\(\Delta^0\) pairs. The evaluated whole difference fixes only their sum, where \(U\) is the interaction energy, counted once. Independently determining \(\Delta(\Sigma E_{\rm other}+U)\) fixes each; with the degrees resolved, \(\Delta E_{\rm sp}=\Omega_Ss_S(n_\Delta\sqrt{15}-n_p\sqrt3)\) then fixes the product \(\Omega_Ss_S\).
- **Thirteen flavour unknowns**: the spacing on the four beats, the four gaps and the eight mode numbers (2.3).
- **The 205 signed electric components** of the 41 roster wholes. A total alone identifies none of them. Both quadratures at a common epoch, \(J_i=\det(X_i,P_i)\), would.

Three more are carried free, with their fixing observations named: the **bottom share** \(\rho\) of a family \(0<\rho<1\) with the same 41 charges (independently projected \(J_5\) on a neutral \(B\) gives \(\rho=\lvert J_5\rvert/s_e\)); the **spin metric constants** \(D,\lambda^{-2}\) (two frequencies of one tagged preparation, 2.4); and the **physical lift** on the spin space, which rests on C-LIFT and C-DOMAIN (**UNTRACED**) and would be tested by a registered turn or a mechanical action receipt on a tagged preparation. The flavour tag-to-mode placements, the 46 tied pairs, the tagged placements of the 770 row cells, the neutral reversal and the spin turn have their fixing observations named, without a not-yet-fixed theorem written for them.

The relationships not yet derived are carried as free functions or free scalars, the author's "k or f(k)". For each, what holds for every value is proved, and what would fix it is named.

| Relationship | Proved for every value | Why its value matters | What would fix it |
|---|---|---|---|
| The closing comparisons \(G_s\) on colour, flavour, inertia, gravitational coupling, charge coupling and other spin windings | every local result holds on every complete packet, whatever \(G_s\) is | for every admissible \(G_s\) and every allowed wave, another admissible \(G_s\) gives the opposite verdict | in scope: derive \(G_s(x_s)\) on complete packets with its return or action comparison, then test a tagged packet at a predicted boundary; outside scope, see below |
| The common-history maps \(C_{s,\ell}\), the history set and its labels | every whole lies in the product of the local images, for every history | a fixed-total history admits 4 of the 8 sign triples that independent choices give | in scope: construct one supported history with its labels; observe a repeatable tagged parent with its separated daughters |
| Necessity from conservation | none stated | none written | exclude the intermediate histories that (T) admits, or distinguish the equal-total alternatives that (S) leaves |
| The production map | none stated | the produced yield is free | a supported production map from an independently prepared whole |
| A positive lower bound \(r_0\) on the detectable rate | for every \(r_0\), exposure \(\ln10/r_0\) gives every member a mean of at least \(\ln10\) | without a bound, no finite exposure suffices | a fixed production-and-decay model with an identified rate, uncertainty and response |
| The separation comparison \(\Omega_0(d;q_s)\) and its force | none stated | another admissible \(\Omega_0\) gives a different force at every separation | derive \(\Omega_0(d;q_s)\) and its force derivative on the claimed source branch |
| The connection \(f\) of the external \(G\) to the overlap normalization | the torsion reading fixes \(G\) for every \(f\) | no condition on \(f\) is stated | outside this document's scope: OP-G1's result, with RP premise 1 at its OP-G1 status, OPL-0296 and a source normalization |

Outside this document's scope the author points to a place to look (**HINT**, `msg_811`): "when we work on particle reconstruction, and the early universe, we'll uncover relationships that will fix the constants". The documents name no such relationship for any of the 24 constants or for any function above. One found there would enter as a new row of the constants table, and the same calculation would show at once which constants it fixes.

### 3.7 What is proved, and what is not shown either way

Two statements must be kept apart.

**(a) Proved.** For every observed value, the observations on file leave 24 of the 27 constants free. They also leave free every other unknown and every relationship listed in 3.6. Each of the 24 has a named observation that would fix it, none of those observations can be dropped, and together they fix all 27.

**(b) Not shown either way.** Whether some derivation within the scope of these documents could fix them. In the author's sentence (**HINT**, `msg_811`): "it's possible that the geometry cannot be completely numerically defined based on the constraints in the scope of this document."

### 3.8 Where the seven spaces part from general relativity

No equation of general relativity is used in any derivation here. Where gravity is compared with it, the comparison is with its premises, and two statements known to be false are on file with their proofs.

**U-1.** "Einstein's field equations follow from the conservation laws alone." Known to be false, for every coupling constant and, with a cosmological term, for every \(\Lambda\): Lean proof PROOF-1, `Proofs.KnownFalse.conservation_and_bianchi_do_not_imply_einstein`, certified 29 November 2026, 36 theorems, resting on Lean's three standard foundations only. The zero source has zero divergence, while an expanding geometry has an Einstein tensor with zero divergence that does not vanish. So Einstein's equations rest on further premises, which are general relativity's.

**U-2.** "One mass for the source, a number fixed far away and the same for every frame, with one metric and one static clock for every observer, keeps the count of mass-energy." PROOF-2 is certified, with 64 theorems. In its own notation:

**Proved:**
- a reading frozen at one frame's value breaks the conservation of a falling body's count in every fall between two different clock rates (0.5585 against 0.70711);
- Schwarzschild's continuation keeps no count inside L;
- the one law with each frame's count keeps it on both sides of L;
- Schwarzschild's own holding acceleration outside L is \(G(M/f)/r^2\), with \(f\) the clock rate of the frame held at rest, which carries the function, and the static constant fails in that same solution at every \(r>L\), so the agreement there confirms nothing;
- the damage: across L, for two bodies (\(q_1q_2\)), and for changes at the speed of light.

**Proved next, by PROOF-3, on the update at every step** (premise 6 with the paper's statement 1: each frame's readings, the count its law of gravity holds included, are updated by f · dr as the frame changes):
- a count held at one frame's reading and not updated falls short in the next frame by exactly \(M(1-e^{-I})\), with \(I=\ln(f_1/f_2)\) the f · dr integral between the two frames (`not_updated_count_fails`). It is zero only when the two clock rates are equal, so the static constant fails at every change of frame with a nonzero f · dr, outside \(L\) as well as inside it, and its first order is \(M I\);
- with the update, the frame's law holds the count it reads, \(\mathcal M_{\rm enc}/f\): the power is \(n=1\) in \(GM/(f^nr^2)\) (`update_power_forces_one`; also from a frame writing its law in its own readings, premise 7, `own_readings_iff`);
- the headline theorem: the hidden static constant keeps no count, in Einstein's derivation and in Schwarzschild's solution (`hidden_static_constant_does_not_keep_count`).

**What the proof rests on, exactly:** the update premise. The conservation laws with the other premises alone do not force \(n=1\): every \(n\) meets them (`countCloses_not_forced`, `powClock_admissible`). That update is what the static constant leaves out. One observation would fix \(n\) on its own: one identified surface line of a compact body at rest, with \(2GM/(c^2R)\) measured without general relativity (`redshift_fixes_power`). At \(L/R=0.3445\) the surface redshift is 20.8 % for \(n=0\) and 23.5 % for \(n=1\). How \(R\) is read without the paths of light is not yet derived.

Against that background, here is where the seven spaces touch general relativity's premises. In each case the burden is on the premise; the deciding observations are in 2.6 and Appendix C.

1. **Equal fall for every kind of matter**, general relativity's premise, derived here for clock-coupled stores (2.6).
2. **No internal tidal response**: 1 for the rotated receiver's ratio, against \(1+\lambda_G\chi\) here (2.6).
3. **One universal \(G\) for every response**: here \(\lambda_G\) is proved free whatever \(G\) is, and \(G\) is fixed only through an IMPORT torsion reduction (2.6, 3.5).
4. **The moving clock.** The fixing observation for \(C\) uses the local special-relativity clock as received (**IMPORT**); OP-G2 would derive it from the objects.
5. **A change moving at the speed of light.** The Collapse here updates everywhere at once, separately on each space (3.1). No finite-speed spread of the update enters any result.
6. **One event horizon for every frame**, the step under attack. These spaces' observables do not test it: there is no horizon crossing and no comparison of distinct frames' horizon locations in the evidence.

Agreement with general relativity is not counted as a result anywhere above. The neutron Ramsey number, where both give the same value, decides nothing between them.

## 4. What Lean verifies

The mathematics of the seven space documents and of the closing draft is checked in Lean 4, in the repository [particle-reconstruction-lean-proofs](https://github.com/ChrisBergstromBeamish/particle-reconstruction-lean-proofs). Each space's claims page, linked in its section above, lists every claim with its Lean name and its status, and the claims pages carry the current status. What follows is accurate as of the reports of 29 November 2026.

**The independent audit.** An auditor who took no part in writing the Lean package rebuilt it from its pinned configuration. It has no placeholder, no added axiom and no unchecked computation. Every theorem rests only on Lean's three standard foundations, propositional extensionality, choice and quotient soundness. Each of the 918 claims received one status. **V**: a faithful formal statement with a checked proof under its stated premises. **B**: blocked, with the exact missing Lean definition, bridge or computation named. **M**: a formalization mismatch, where the Lean theorem offered proves a different statement. **N**: an empirical, historical or interpretive statement outside formal verification.

| Document | V | B | M | N | Claims |
|---|---:|---:|---:|---:|---:|
| Electric charge | 46 | 38 | 3 | 9 | 96 |
| Colour | 34 | 43 | 4 | 19 | 100 |
| Flavour | 41 | 35 | 7 | 16 | 99 |
| Spin | 30 | 47 | 6 | 16 | 99 |
| Inertia | 31 | 53 | 6 | 18 | 108 |
| Gravitational coupling | 28 | 33 | 2 | 18 | 81 |
| Charge coupling | 27 | 30 | 7 | 25 | 89 |
| The seven together (draft) | 133 | 56 | 8 | 49 | 246 |
| **Total** | **370** | **335** | **43** | **170** | **918** |

By the audit's completion criterion the package is not yet fully verified. None of the 43 mismatches shows a statement of a document to be false. In every case the derivation stands as written and the audit's recomputations agree with it; what changes is only what may be called verified in Lean until the formal statement is corrected. The exact checks also exposed 16 literal discrepancies, none of which changes a physical input. Three examples: the exact largest flavour spacing is \(508.7/96\), so the bound is \(5087/(960\pi)\) rather than a rounded decimal; the antiproton's value \(-1\) needs the measured proton total; and the reduced Ramsey number is the one comparison outside two widths, while five lie outside one. This manuscript uses the corrected forms.

**The decomposition pilot.** Three tracks built on the package.

- **Constants (track P).** All 412 theorems of the track rest on the three foundations, with no added premise. They prove what Section 3.5 reports: 3 constants fixed, 24 proved not yet fixed for every observed value, 24 fixing observations each proved indispensable, and full rank 27. They also prove 230 further unknowns not yet fixed, each with its fixing observation, and split the unknowns into 63 independent blocks that can be solved in any order.
- **Finite and analytic targets (tracks MF and MA).** Of 15 targets of the finite package, 9 are closed and 6 are split one level, each split proved. The open leaves are 14 pieces of mathematics still to prove and one cited premise at UNTRACED; two further leaves are missing observations, the bottom-share \(J_5\) and the spin frequencies. Of 12 analytic targets, 11 are closed and one is split, with one open leaf: a validated numerical trajectory.
- **Status.** By the pilot's own terms, its closures count only after an independent audit of the differences between the Lean statements and the source text has passed; as of the reports they are provisional. One finite target, as frozen, is false on the literal entries it names, and its closure uses the source's own expression; that audit decides whether the instance is the construction the source describes.

**Checking it yourself.** Readers can use AI agents to check the Lean derivations. Point an agent at the repository and at a claims page, and ask it to rebuild the project, confirm that each theorem rests on the three standard foundations only, and compare each Lean statement with the sentence it claims to formalize.

**What Lean does and does not check.** Lean checks the mathematics: that each theorem follows from its definitions and hypotheses. It does not check the translation of prose into mathematics; that is why the audit compares statements with text, and why mismatches are possible. Nor does it establish empirical truth. "Fixed" in Lean means determined as a function of the observed values, which enter as exact equalities, and their quoted uncertainties are propagated in the documents, not in Lean.

## 5. What comes next

The full appendices, with all the mathematics and physics written out, will be written once our AI usage resets. Until then, the full mathematics is in the Lean derivations at [particle-reconstruction-lean-proofs](https://github.com/ChrisBergstromBeamish/particle-reconstruction-lean-proofs), the complete derivation of each space is on its publication page, and every gap is listed in Appendix D with what would close it.

## Appendix A. Premises, labels and the law list

| Premise | Where it enters | Label |
|---|---|---|
| The author's collapse setup (OPL-0006, `msg_714`); the task setup (`msg_792`, `msg_793`); the proton setup (`msg_112`) | 1, 3.1 | HINT |
| The seven Forms: each space's Geometry and action (Q0, C0, F0, S0, I0, G0, E0) | every space | UNTRACED |
| Electric P5, \(q=\kappa_QJ_Q\); CU-P11, the whole-turn comparison on every complete wave | 2.1 | UNTRACED |
| H-ADD and exhaustion of the four-member \(\Delta\) family | 2.1 | UNTRACED |
| The round spin Geometry and the \(k=1\) winding (OPL-0373, 0378, 0379); C-LIFT and C-DOMAIN | 2.4 | UNTRACED |
| IP3, the centre clock \(q=\sqrt{1-V^2/C^2}\) (local special relativity) | 2.5, the fixing of \(C\) | IMPORT |
| Uniform coupling of the inertia wave to its centre; WM ownership and carriage of stores | 2.5, 2.6 | UNTRACED |
| Spin G1, the moving-clock comparison | 2.6 | IMPORT |
| Spin G2, the store's proper-time action varying with its centre | 2.6 | UNTRACED |
| GP2–GP6, the tidal deformation of the receiver; WM's distributed clock energy for the moment subtraction | 2.6 | UNTRACED |
| EQP1–EQP6, the receiver interaction | 2.7 | UNTRACED |
| Classical stationary-action evolution, for the force probe | 2.7, the fixing of \(g\) | IMPORT |
| MX-P05, the flavour beat read as a rate; the evaluated meson windows | 2.3 | IMPORT |
| MX-P06, the carried flavour clock | 2.3 | UNTRACED |
| Stokes drag with slip correction; the photoelectric work relation and \(s_Q=h/(2\pi)\); the inverse-square torsion reduction (OPL-0286) | 3.5 | IMPORT |
| The primitive identification \(\Delta=\kappa_Qs_Q\) (CU-P01, CU-P12) | 3.5 | UNTRACED |
| Evaluated listing values; classification labels (quark charges, colour labels, \(B,S,C_h,B'\)) | throughout | IMPORT |
| AS-P11, the signed five-mode assignment | 3.2, 3.4 | UNTRACED, IMPORT at source |
| The Higgs anchor; the two-store branch \(e_H=D_H\) | 2.5 | IMPORT; UNTRACED |
| The photon's travelling-preparation branch selections (PH, WM); WM MS-P3, the local boost \(H=\gamma D\) of RP premise 2, local special relativity at one place | 3.3 | UNTRACED; IMPORT |
| I03-TIME and I03-SPACE, on their named premises | 3.1 | conditionally constructed |
| RP's laws behind (T) and (S); CE's stores and branch update | 3.1 | IMPORT; UNTRACED |
| The normal odds for a quoted \(1\sigma\) width (0.317, 0.0455, 0.0027) | 2.6 | IMPORT |
| The equations of general relativity | none; comparison only | not used |

**Law list.** Laws used inside any proof: none beyond mathematics. Unreviewed laws and imports the results rest on: Stokes drag with slip correction; the photoelectric work relation; the inverse-square torsion reduction; the IP3 clock; the moving-clock comparison G1; classical stationary-action evolution for the force probe; MX-P05; the evaluated listing values and the classification labels; the normal odds for quoted widths; RP's laws behind (T) and (S). Every one is named where it enters, and no result is narrowed because of any of them.

## Appendix B. Where the key results live in Lean

Names as of the reports; the claims pages give the current names and status.

- The constants: `Pilot.Fixes.Constants.<x>` (fixed), `Pilot.Unfixed.Constants.<x>` (not yet fixed), `Pilot.Fixes.Constants.<x>_by_candidates` (fixed once made), `Pilot.Needed.Constants.<c>` (cannot be dropped); full rank `Pilot.Split.P5.constants`; non-vacuity `Pilot.P.Constants.nonempty`; the exact flavour set `Pilot.Proof.P5.exact_flavour_set`.
- The other unknowns: `Pilot.Unfixed.InertiaHiggs.nAH`, `Pilot.Unfixed.P4Yield.*`, `Pilot.Unfixed.SpinStores.*`, `Pilot.Unfixed.FlavourAlias.*`, with their `Fixes` partners; the 205 components, `Patterns.Finite.Roster.total_fixes_no_component`.
- The relationships: `Pilot.ForAll.P1.local_on_complete` and `Pilot.Unfixed.ClosingP1.verdict`; `Pilot.ForAll.P3.whole_in_product`; `Pilot.ForAll.P4.exposure_excludes` and `Pilot.Proof.P4.no_finite_exposure`; `Pilot.Unfixed.SeparationP8.force`; `Pilot.ForAll.P7.torsion_fixes_G`; `Pilot.Unfixed.Constants.lamG`.
- The bottom share and the lift: `Pilot.Unfixed.BottomShare.rho`, `Pilot.ForAll.projective_phase_lift_needs_C_LIFT`.
- Equal monopole fall, one ruler direction: `Patterns.Analysis.Receivers.monopole_release`. The two carriages: `Patterns.Finite.Algebra.inertia_two_carriage_value`. The tidal ratios: `Patterns.Finite.Algebra.gc_orientation_ratios`, `Patterns.Finite.Algebra.gc_ratio_30_60`.

## Appendix C. Differences from established physics

| Comparison premise | What the seven spaces give, and the deciding observation |
|---|---|
| General relativity: one metric for all matter, so every kind falls alike (IMPORT, comparison only; U-1, U-2 in 3.8) | Equal fall derived for clock-coupled stores on G1, G2; for unmeasured kinds a consequence awaiting its observation (2.6). Decided by a tagged centre displacement and a matched differential release after a measured change of carried storage. |
| Its matter coupling: no internal tidal susceptibility; one universal \(G\) (IMPORT) | Ratio \(1+\lambda_G\chi\) against 1; \(\lambda_G\) free for every \(G\). Decided by a held, tagged receiver after the external moment subtraction, with the oblique test. |
| Independent draws on a product of state spaces; propagation of the update at a finite speed (IMPORT) | The Collapse updates everywhere at once, separately on each space. The 64-of-128 fixture and the share \(3/8\) on unsupported outcomes show what independent reconstruction loses. |
| Standard Model representations, component charges and flavours (IMPORT) | The charge-preserving shear, the variable colour harmonic count and the flavour-index dilation give different internal preparations with the same summary observations. Decided by signed quadratures, an independently counted index, or a calibrated marked-loop response. |
| Electrodynamics and QED: one coupling per charge; energy assigned to an external dynamical field (IMPORT) | Equal charge can give opposite receiver forces or none; all accounted energy sits in the waves, their interaction and the controller. Decided by a registered amplitude scan and a centre response on the same preparation. |
| Quantum occupation: discrete action on every space (IMPORT) | Spatial return fixes integer indices; cycle action stays continuous except where an admission comparison is stated. Decided by measuring a complete packet's physical return phase. |
| Identifying the photoelectric action with the spin impulse, or \(G\) with a tidal susceptibility (IMPORT) | Each would add an equation the observations do not supply. Decided by a separate torque receipt and the rotated held receiver. |
| One event horizon for every frame | Not touched by these spaces' observables. |

## Appendix D. Open gaps and what is required to close each

| Gap and location | Why it matters | Current status | What is required to close it |
|---|---|---|---|
| **D1. Admission** on colour, flavour, inertia, gravitational coupling and charge coupling, and other spin windings (2.2–2.7, 3.6) | Decides which allowed waves are complete physical packets | Exact spectra, energy bounds and families; every local result holds for every \(G_s\) (proved) | Derive \(G_s(x_s)\) on complete packets with its return or action comparison; test a tagged packet at a predicted boundary |
| **D2. One whole, one event** (3.1) | Decides membership in \(Y_{\rm whole}\), production, binding and lifetime | Pair connections, the strict-inclusion fixture, one supported CE event; necessity stops at (T) and (S) | Exhibit a history with a common supported label, maps \(x'_s=C_{s,\ell}(h^-)\), nonnegative recipient capacities and energy and momentum balanced including the apparatus; observe a repeatable tagged parent and its separated daughters |
| **D3. Individual preparations** (3.2, 3.3) | Decides physical equality of rows and component assignments | 46 tied pairs with a named discriminator each; 205 components not yet fixed (proved) | For each placement a calibrated tagged preparation on the same support; both quadratures at a common epoch for each electric component |
| **D4. Production and detection** (3.4) | Decides whether an open place gives a distinguishable particle or a finite exclusion | Exact thresholds and yield formula; the exposure results proved | A supported production map, and a production-and-decay model with an identified positive detectable rate |
| **D5. The 24 constants** (3.5) | Sets how far the spaces predict numbers | Rank 3; 24 not yet fixed for every observed value; 24 indispensable fixing observations (proved) | Make the 24 observations of 3.5, each with a registered preparation, propagated uncertainty and a reserved further reading |
| **D6. Calibration precision** (3.5) | Limits end-to-end precision of the three fixed constants and the reading of the torsion residuals | Published reductions and the disjoint drop, metal and arm tests | The raw 58-drop transits, the 1916 calibration covariance, the per-motion torsion uncertainties, and an independent action receipt \(\lvert J_Q\rvert=E_{\rm circ}/\omega\) |
| **D7. Tide, \(G\) and the Ramsey number** (2.6) | Separates monopole fall, a reduction systematic and an internal tide | Equal fall derived on G1, G2; \(\lambda_G\) free (proved); the alarm on the reduced number | The neutron transitions against an independent local gravity reference; a rotated held receiver; OP-G1 for the connection \(f\) of \(G\) to the overlaps |
| **D8. Flavour timing and the spin stores** (2.3, 2.4, 3.6) | Distinguishes the surviving spacings and the stores inside a whole | Exact surviving set; 13 flavour unknowns and 4 spin-store unknowns not yet fixed (proved) | Resolve the indices and one rate on them; determine \(\Delta(\Sigma E_{\rm other}+U)\) for the two pairs independently |
| **D9. The separation comparison** (2.7, 3.6) | Gives the force between separated sources | Another admissible \(\Omega_0\) gives another force (proved) | Derive \(\Omega_0(d;q_s)\) and its force derivative on the claimed source branch |
| **D10. Mathematics not yet in Lean** (4) | Decides what may be called verified in Lean | 370 claims verified; 335 blocked with the missing step named; 43 statements to correct; the pilot's open leaves | The energy-space bridges, the closed-interval versions, the round three-sphere and its phase bundle, the row transcriptions, validated numerics, and the corrected statements |
