# CNAO Silicon Crystal Study --- Summary

## Study configuration

-   **Facility/beamline:** CNAO, Medium Energy Beam Transport (MEBT)
-   **Proposed location:** Downstream of the IH-DTL and stripping foil,
    upstream of synchrotron injection
-   **Beam energy:** 7 MeV/u
-   **Particles:** Protons (H⁺) and carbon ions (assumed C⁶⁺ after
    stripping; confirm the actual charge-state distribution)
-   **Objective:** Characterise silicon-crystal interactions, rather
    than initially implement beam extraction or routine beam deflection.

The central goal is to compare planar channeling and related processes
for protons and carbon ions at approximately equal velocity.

## 1. Beam and injector context

At 7 MeV/u:

  Parameter                           Protons   Carbon ions
  --------------------------------- --------- -------------
  Kinetic energy per nucleon          7 MeV/u       7 MeV/u
  Total kinetic energy                  7 MeV        84 MeV
  Assumed charge state at crystal          H⁺           C⁶⁺

The carbon charge state and the actual operating parameters must be
verified with CNAO. Historical commissioning publications provide useful
reference information, but their values should not be assumed to
describe current operating conditions.

The proton and carbon beams may have different transverse phase-space
distributions, even at the same energy per nucleon. Therefore, their
emittances and Twiss parameters at the crystal position are essential
inputs.

## 2. Initial channeling estimates

For planar channeling, the Lindhard critical angle is

$$\theta_c = \sqrt{\frac{2U_0}{pv}},$$

where $U_0$ is the planar potential depth.

Using an illustrative Si(110) potential depth of 20 eV gives approximate
straight-crystal estimates:

  Particle     Approximate critical angle
  ---------- ----------------------------
  H⁺                            1.69 mrad
  C⁶⁺                           1.20 mrad

At equal energy per nucleon, the first-order scaling is approximately

$$\frac{\theta_{c,C}}{\theta_{c,p}} \simeq \sqrt{\frac{Z_C}{A_C}} = \frac{1}{\sqrt{2}}.$$

These are theoretical starting estimates, not measured acceptances. A
more complete calculation must account for the actual continuum
potential, charge-state evolution, surface transmission and low-energy
interactions.

## 3. Bent-crystal considerations

The critical bending radius can be estimated from

$$R_c = \frac{pv}{q e E_{\max}},$$

and stable channeling requires $R>R_c$. The crystal bending angle is

$$\theta_B = \frac{L}{R},$$

where $L$ is the crystal length and $R$ its bending radius.

Using a reference Si(110) maximum field of approximately 6 GV/cm gives
preliminary critical-radius estimates of:

-   H⁺: approximately 23 μm
-   C⁶⁺: approximately 47 μm

These values are approximate and should be recalculated using a suitable
low-energy continuum-potential model.

**Illustrative geometry for simulation:** Si(110), 10 μm active length,
10 mm bending radius, corresponding to a nominal 1 mrad bend. This is
not a validated design or fabrication specification.

## 4. Main physics challenges

1.  **Dechanneling:** Multiple scattering and close nuclear encounters
    can drive particles out of the channel. The optimum crystal length
    may differ between protons and carbon ions.
2.  **Energy loss:** Electronic stopping and energy loss must be
    modelled along the crystal.
3.  **Charge exchange:** Carbon ions entering as C⁶⁺ may change charge
    state inside silicon. A fixed-charge approximation may be
    insufficient.
4.  **Crystal surface:** Surface damage, amorphous layers, miscut and
    defects can strongly affect initial channeling.
5.  **Beam divergence:** The real angular distribution must be compared
    with the crystal's angular acceptance. A large theoretical critical
    angle does not guarantee high capture efficiency.
6.  **Diagnostics:** Detector material and thickness must be considered
    because the diagnostics themselves can cause scattering and energy
    loss at 7 MeV/u.

A useful beam-optics relation is

$$\sigma_{x'} = \sqrt{\frac{\epsilon_x}{\beta_x}},$$

for an uncoupled beam at the reference location, using geometric RMS
emittance. Equivalent vertical quantities should also be evaluated.

## 5. Proposed experimental arrangement

A differential measurement before and after the crystal is proposed:

1.  Upstream beam diagnostics to measure position, profile, intensity
    and angular distribution.
2.  Collimation or slits to define the incident beam phase space.
3.  A silicon crystal mounted on a precision goniometer.
4.  Downstream position-sensitive diagnostics to measure the outgoing
    distribution and deflection.
5.  Energy-sensitive diagnostics, if feasible, to compare energy loss in
    channeling and amorphous orientations.
6.  A suitable beam dump and machine-protection arrangement.

The goniometer should provide fine angular control and reproducibility.
An initial target of 1--5 μrad positioning resolution and better than 10
μrad reproducibility was proposed for study, not confirmed as a CNAO
specification.

## 6. Measurements

The first measurement should be an **angular scan with a straight
Si(110) crystal**. At each crystal angle, record the downstream particle
distribution and, where possible, energy loss.

The scan should identify and quantify:

-   Planar channeling (CH)
-   Volume reflection (VR)
-   Volume capture (VC)
-   Dechanneling (DC)
-   Amorphous scattering (AM)

The channeling efficiency can be expressed as

$$\eta_{\mathrm{CH}}(\theta) = \frac{N_{\mathrm{CH}}(\theta)}{N_{\mathrm{incident}}}.$$

Key observables include angular acceptance, maximum channeling
efficiency, deflection-angle distribution, dechanneling fraction, energy
loss and transmitted beam fraction.

An energy-loss comparison may also be useful:

$$R_E = \frac{\Delta E_{\mathrm{CH}}}{\Delta E_{\mathrm{AM}}}.$$

## 7. Simulation programme

Use a staged modelling approach:

-   **Analytical continuum-potential calculations:** critical angle,
    potential well and critical bending radius.
-   **Particle-transport simulations:** channeling, dechanneling, volume
    reflection, energy loss and scattering.
-   **More detailed low-energy interaction modelling:** nuclear
    interactions, stopping and dynamic charge exchange, especially for
    carbon.

FLUKA was identified as a candidate because of existing CNAO-related
crystal studies. Its validity for the 7 MeV/u regime and its treatment
of low-energy crystal interactions and charge exchange must be checked.
The existing high-energy Xsuite/Everest workflow should not
automatically be assumed valid for this regime.

### Initial parameter scan

  Variable             Proposed scan
  -------------------- ------------------------------------------
  Particle             H⁺ and C⁶⁺
  Crystal planes       Si(110), Si(111), Si(100)
  Crystal length       0.5--50 μm
  Bending radius       1, 5, 10, 20, 50 mm
  Temperature          100, 200, 300 K
  Angular divergence   0.1--2 mrad
  Crystal tilt         −5 to +5 mrad
  Surface condition    Ideal, damaged, amorphous layer
  Charge state         Fixed charge and dynamic charge exchange

These are exploratory simulation ranges, not established optimum values.

For each case, extract channeling efficiency, dechanneling probability,
volume-reflection efficiency, amorphous-scattering fraction, energy
loss, exit angular distribution, nuclear interaction probability and
surviving beam fraction.

## 8. Suggested work plan

### Phase I --- Straight-crystal characterisation

-   Begin with an unbent Si(110) crystal.
-   Scan its angular orientation.
-   Measure the channeling signature.
-   Determine effective angular acceptance and surface-transmission
    efficiency.
-   Repeat for protons and carbon ions.

### Phase II --- Bent-crystal characterisation

-   Introduce controlled curvature.
-   Scan crystal length and bending radius.
-   Measure the deflected population.
-   Separate channeling from volume reflection.
-   Characterise dechanneling and energy loss.

### Phase III --- Species comparison

-   Compare H⁺ and C⁶⁺ under matched beam conditions where possible.
-   Compare angular acceptance and dechanneling.
-   Investigate charge exchange and surface effects.
-   Benchmark simulations against measured distributions.

## 9. Main research questions

1.  How does planar channeling acceptance depend on projectile species
    at equal energy per nucleon?
2.  How does dechanneling differ between protons and fully stripped
    carbon ions at 7 MeV/u?
3.  Which crystal length and bending radius maximise the transmitted
    channeled fraction?
4.  How does charge exchange inside silicon affect carbon-ion
    channeling?
5.  How strongly do surface imperfections affect initial channeling?
6.  Can simulations reproduce measured angular distributions, energy
    loss and deflection efficiency?

## 10. Critical information still required from CNAO

Before committing to the installation or final crystal design, obtain:

-   The MEBT lattice and magnet sequence.
-   Horizontal and vertical Twiss parameters at the proposed crystal
    location.
-   Measured transverse phase-space distributions for both species.
-   Energy spread after stripping.
-   Available drift length and vacuum conditions.
-   Actual carbon charge-state distribution.
-   Machine-protection and beam-loss constraints.
-   Available space for the crystal holder, goniometer and diagnostics.

The historical commissioning diagnostic benches do not establish that a
suitable permanent installation space is currently available.

An alternative is to investigate the CNAO experimental room (XPR), which
has been discussed in a published crystal-characterisation proposal and
may avoid modifying the operational injector.

## 11. Overall recommendation

Start with **straight Si(110) crystal characterisation at 7 MeV/u**,
first using protons and then carbon ions. This establishes the angular
response and surface-transmission baseline before adding crystal
curvature.

The most scientifically interesting comparison is proton versus
carbon-ion channeling at approximately equal velocity. The carbon study
should give particular attention to charge-state evolution, nuclear
scattering and dechanneling.

A 10 μm Si(110) crystal with a 10 mm bending radius is a useful initial
simulation point, but it must not be treated as a validated experimental
design until the beam phase space, low-energy interaction model and
installation constraints are established.
