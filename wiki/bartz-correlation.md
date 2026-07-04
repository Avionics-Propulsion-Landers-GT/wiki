# Bartz Correlation

The Bartz correlation was developed by D. R. Bartz in the 1950s–1960s. It is a commonly used empirical relation for estimating the convective heat transfer coefficient on the hot-gas side of a rocket engine chamber and nozzle. In early engine design, it's a first pass way to estimate how much heat the combustion gases transfer into the wall using A/At before we couple that with the coolant channel wall calcs.

This is especially useful for regen cooling, film cooling, ablative liner sizing, and general wall temperature checks! It is not perfect, and known to overestimate heat flux especially at throat but one of the more accurate and relied upon relation out there without CFD and further analysis.

### General Bartz Equation

One common form of the Bartz correlation is:

$$
h_g =
C \mu^{0.2} c_p Pr^{-0.6}
\rho_0^{0.8}
(c^*)^{-0.8}
D_t^{-0.2}
\left(\frac{A}{A_t}\right)^{-0.9}
\sigma
$$

where:

* hg: hot-gas-side convective heat transfer coefficient
* C: empirical constant that depends on the unit system being used
* mu: gas dynamic viscosity
* cp: gas specific heat at constant pressure
* Pr: gas Prandtl number
* rho0: stagnation gas density
* c\*: characteristic velocity
* Dt: throat diameter
* A: local cross-sectional area at the point being evaluated
* At: throat area
* A/At: local area ratio
* sigma: correction factor for property variation through the boundary layer

This form is the more generalized boundary-layer form of Bartz whereas a more commonly rocket based form can be found as:&#x20;

$$
h_g =
\frac{0.026}{D_t^{0.2}}
\left(\frac{\mu^{0.2} c_p}{Pr^{0.6}}\right)
\left(\frac{p_c}{c^*}\right)^{0.8}
\left(\frac{D_t}{R_c}\right)^{0.1}
\left(\frac{A_t}{A}\right)^{0.9}
\sigma
$$



In dimensionless form, the correlation is typically expressed as:

$$
Nu = 0.026 Re^{0.8} Pr^{0.4}
$$

or equivalently as:

$$
St = 0.026 Re^{-0.2} Pr^{-0.6}
$$

where the Reynolds number&#x20;is based on the local nozzle diameter and the constant 0.026 was determined from experimental data.

The correction factor&#x20;σ, sigma,  accounts for the steep temperature gradients across the boundary layer and is given by:

$$
\sigma = \left(\frac{T_{aw}}{T_w}\right)^{0.68} \left(\frac{T_{aw}}{T_0}\right)^{0.12}
$$

In practice, hg is calculated at different axial locations along the chamber and nozzle. Since the area ratio changes along the contour, Bartz gives us a way to estimate how the heat transfer coefficient changes from chamber to throat to nozzle exit. Being able to estimate the convective heat flux is the first step in all of regen design.&#x20;

### Key Assumptions (To be completed)

1. Turbulent, fully developed flow
2. Flat-plate skin-friction law
3. Local diameter as characteristic length
4. One-dimensional inviscid core flow
5. Negligible radiation
6. Negligible chemical non-equilibrium effects



### Accuracy (To be completed)

* Bartz correlation can have uncertainties of ±35–60% when applied broadly across different propellant combinations and injector configurations. For O₂/H₂, the dispersion is about 35% while for O₂/kerosene it can reach 50%.
* It is known to over-predict at near throat regions by a huge margin.&#x20;
