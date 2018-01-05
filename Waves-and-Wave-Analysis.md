# Waves and Wave Analysis
<html>
<span style="color:red;font-size:150%;">Site still under development...</span>
</html>

![wave front damping example](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/c0aae11e2875f81082cf923c986cb2cb65cd0ad0/Water_Wave_Front_Motion_Ax-1.0_Ay-1.0_Thetax-25.0_Thetay-65.0_XYRange-10.0_Npts-40.0_dt-0.0250_FrameRate-15.0.gif)

## Wave Phase Velocity

**Note about references**  
In the following, I will imply references/citations to _French_ [1971], _Stix_ [1992], and _Whitham_ [1999], but will not explicitly place these citations within the text.  Many of the definitions and comments below come from various interpretations of at least one of these references.

The phase velocity, **V**<sub>ph</sub>, of a wave is defined as the velocity of a plane of constant phase, ø(**x**,t), also called a _phase front_.  This represents an advance of position **x** with increasing time.  The wave phase is defined as _the position on a wave cycle between a crest and a trough (i.e., the anti-node of local minimum)_.  We can define the general form of the wave phase as:

* ø(**x**,t) = **k**(w,**x**,t) · **x** - w(**k**,**x**,t) t + ø<sub>o</sub>

where **k**(w,**x**,t) is the wave number or _the number of wave crests (i.e., anti-node of local maximum) per unit length_ or _the "density" of wave cycles_, and w(**k**,**x**,t) is the wave frequency or _the number of wave crests crossing position **x** per unit time_ or _the "flux" of wave cycles_.  Note that in this definition, **x(t)** represents _the point of maximum constructive interference at time t for a wave packet centered, in Fourier space, on **k** and w_.  Therefore, we can see that:

* **k** = ∂<sub>**x**</sub> ø(**x**,t)
* w = -∂<sub>t</sub> ø(**x**,t)

where we have used the abbreviation ∂<sub>k</sub> ≡ ∂/∂k.

From these relations, we can see that we can construct a _continuity equation_ of the form:

* 0 = ∂<sub>t</sub> **k** + ∇ w

which shows us that **k** is orthogonal to contours of constant ø(**x**,t), which propagate at **V**<sub>ph</sub>, which can be defined as:

* **V**<sub>ph</sub> = (w/k<sup>2</sup>) **k**

If the mode is _dispersive_ - a propagating fluctuation where w is nonlinearly dependent upon **k** - then different **k**'s will propagate at different phase velocity but one group velocity, **V**<sub>gr</sub>, defined as:

* **V**<sub>gr</sub> = ∂<sub>**k**</sub> w |<sub>**x**</sub>

Thus, if **V**<sub>gr</sub> differs from **V**<sub>ph</sub> then an observer moving at **V**<sub>ph</sub> will see neighboring phase fronts (wave crests) moving relative to the observer.  In other words, the observer will see the local **k** and w change in time.  In contrast, if the observer moves at **V**<sub>gr</sub> then they observe constant local **k** and w, but phase fronts (wave crests) move past the observer in this frame.

## Example Phase Velocity Projections

Below are a series of movies showing how the phase velocity can vary dramatically when projected onto two different orthogonal directions.  In each animation, the blue lines represent phase fronts (orthogonal to **k**) and black dots show how those phase fronts move along the vertical direction (here, the red lines are illustrative of a background static magnetic field, **B**<sub>o</sub>).  In every example, the phase speeds are the same, **k** is just at different angles with respect to the red lines.

![phase fronts at 85 degrees](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/c0aae11e2875f81082cf923c986cb2cb65cd0ad0/Phase-Front-Motion_Freq-3.00_Lambda-3.00_Theta-85_XYRange-30_2.gif)

![phase fronts at 87 degrees](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/c0aae11e2875f81082cf923c986cb2cb65cd0ad0/Phase-Front-Motion_Freq-3.00_Lambda-3.00_Theta-87_XYRange-30_2.gif)

![phase fronts at 88 degrees](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/c0aae11e2875f81082cf923c986cb2cb65cd0ad0/Phase-Front-Motion_Freq-3.00_Lambda-3.00_Theta-88_XYRange-30_2-2.gif)

## Example Cyclotron Resonance

Cyclotron resonance occurs when a wave field oscillates orthogonal to a charged particle's guiding center velocity at and/or near the charged particle's cyclotron frequency in the charged particle's rest frame.  This is shown mathematically [lab frame] as:

* 0 = (w - **k** · **V**) - |Ω|/Y

where Y = relativistic Lorentz factor, w = wave rest frame frequency, **k** is the wave number, **V** is the particle velocity, and Ω = particle's cyclotron frequency.  Here we have defined:

* Y = [1 - (V/c)<sup>2</sup>]<sup>-1/2</sup>
* Ω = q<sub>s</sub> B<sub>o</sub>/m<sub>s</sub>

where subscript _s_ defines the particle species (e.g., _e_ for electrons).  Then one can see that the charged particle's motion relative to the wave fields causes the wave fields to be Doppler-shifted.  If the Doppler-shift results in a satisfying the above equation, the particle is said to be in cyclotron resonance.

Below are two illustrations showing the effect of a charged particle in cyclotron resonance (**non-relativistic**) with a linearly and circularly polarized electric field (background magnetic field, **B**<sub>o</sub>, is directed out towards the observer).  In both figures, the top panel shows the evolution of the particle position (red line) and the bottom shows the particle velocity (blue line).  The projections of the electric field vectors and components (E<sub>x</sub> = blue and E<sub>y</sub> = magenta) are illustrated as well.  Note that the circularly polarized example below assumes there is no Lorentz force due to the wave magnetic field acting on the charged particle.  This is equivalent to saying that the charged particle's velocity orthogonal to the wave magnetic field is zero.

![cyclotron resonance with linearly polarized field](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/c0aae11e2875f81082cf923c986cb2cb65cd0ad0/Cyclotron-Resonance-Motion_Linearly-Pol-Fields_Freq-1.0_Efield-1.0_fps-20_Image-Res-100_Image-Size-610x610.gif)

![cyclotron resonance with circularly polarized field](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/c0aae11e2875f81082cf923c986cb2cb65cd0ad0/Cyclotron-Resonance-Motion_Circularly-Pol-Fields_Freq-1.0_Efield-1.0_fps-20_Image-Res-100_Image-Size-610x610.gif)

## Nonlinear Wave Steepening

Nonlinear wave steepening is the process by which a fluctuation's phase speed depends upon its amplitude.  For instance, in the simple case of a pressure-free gas, one can define the relevant equations as:

* ∂<sub>t</sub> n + **V** · ∇ n = 0
* ∂<sub>t</sub> **V** + **V** · ∇ **V** = 0

where we have used the abbreviation ∂<sub>k</sub> ≡ ∂/∂k.  If V = V(n), where n ≡ number density, then any pulse will steepen until it reaches a _gradient catastrophe_.  If there is some form of energy dissipation (irreversible) or wave dispersion (reversible), it is possible for the steepening wave to reach a stationary state.  A simple example of a dissipative model is given by the [Burgers' equation](http://en.wikipedia.org/wiki/Burgers%27_equation) (one-dimensional for simplicity):

* ∂<sub>t</sub> V + V ∂<sub>x</sub> V = υ ∂<sub>x</sub><sup>2</sup> V

where υ = [kinematic viscosity](http://en.wikipedia.org/wiki/Viscosity).

The simplest analytically tractable fully dispersive equation is the [Korteweg-de Vries equation](http://en.wikipedia.org/wiki/Korteweg–de_Vries_equation), which can be written in one-dimension as:

* ∂<sub>t</sub> V + (C<sub>s</sub> + V) ∂<sub>x</sub> V + β ∂<sub>x</sub><sup>3</sup> V = 0

where β is a dispersive parameter and C<sub>s</sub> is the sound speed or characteristic speed of compressional modes in the medium of interest.

In the Burgers equation, a stable and stationary discontinuity can form if:

* |V ∂<sub>x</sub> V|/|υ ∂<sub>x</sub><sup>2</sup> V| ~ of order unity.

Similarly, the Korteweg-de Vries equation can reversibly limit steepening, resulting in a [soliton](http://en.wikipedia.org/wiki/Soliton) solution (a more detailed discussion of solitons can be found [here](http://www.scholarpedia.org/article/Soliton)).  Solitons are a mode whose amplitude, scale length, and phase speed are all intrinsically tied together.  In most cases, one can simply think of large amplitude solitons being narrow and fast.

The soliton solution occurs if the following is true:

* |V ∂<sub>x</sub> V|/|β ∂<sub>x</sub><sup>3</sup> V| ~ of order unity.

Below we discuss a specific example of nonlinear wave steepening for [magnetosonic waves](http://en.wikipedia.org/wiki/Magnetosonic_wave).

### Nonlinear Magnetosonic Waves Example

Most of this section is taken from the following study _Shukla et al._ [2004].  So rather than continually cite it, I will only reference it only when necessary to distinguish it from another work.  Let us define the following parameters:

* B<sub>o</sub> ≡ equilibrium magnetic field magnitude
* ρ<sub>o</sub> = m<sub>i</sub>n<sub>o</sub> ≡ equilibrium ion mass density
* ρ = m<sub>i</sub>n<sub>i</sub> ≡ instantaneous ion mass density
* V<sub>A</sub><sup>2</sup> = B<sub>o</sub><sup>2</sup>/(μ<sub>o</sub>m<sub>i</sub>n<sub>o</sub>) ≡ equilibrium Alfvén speed
* C<sub>s</sub><sup>2</sup> = k<sub>B</sub>(T<sub>e</sub> + T<sub>i</sub>)/m<sub>i</sub> ≡ isothermal ion sound speed
* β = C<sub>s</sub><sup>2</sup>/V<sub>A</sub><sup>2</sup> ≡ plasma beta
* Ω<sub>ci</sub> = (e B<sub>o</sub>)/m<sub>i</sub> ≡ equilibrium ion cyclotron frequency
* P<sub>s</sub> = n<sub>s</sub>k<sub>B</sub>T<sub>s</sub> ≡ thermal pressure of species _s_
* P = P<sub>e</sub> + P<sub>i</sub> ≡ total pressure
* ∂<sub>k</sub> ≡ ∂/∂k

Then we start with the _inertialess electron momentum equation_, the _ion continuity equation_, the _ion momentum equation_, and _Ampere's_ and _Faraday's_ laws.  If we assume quasi-neutrality (n<sub>e</sub> = n<sub>i</sub> = n) and start with a two dimensional system defined by:

* **B** = B(x,t) **z**
* **v**<sub>i</sub> = u **x**
* ∇ = **x** ∂<sub>x</sub>

then our system of equations simplifies greatly.  If we further modify the equations by defining the following dimensionless quantities:

* τ = Ω<sub>ci</sub>t
  * ∂<sub>t</sub> → Ω<sub>ci</sub> ∂<sub>τ</sub>
* χ = (ω<sub>pi</sub>/c) x = (Ω<sub>ci</sub>/V<sub>A</sub>) x
  * ∂<sub>x</sub> → (Ω<sub>ci</sub>/V<sub>A</sub>) ∂<sub>χ</sub>
* w(χ,τ) = u/V<sub>A</sub>
* Σ = ρ/ρ<sub>o</sub>
* h(χ,τ) = B(x,t)/B<sub>o</sub>

which simplifies all our equations down to the following:

- 0 = (∂<sub>τ</sub> + ω ∂<sub>χ</sub>) w + ∂<sub>χ</sub> (h + β ln h)
  - = ∂<sub>τ</sub> w + w ∂<sub>χ</sub> w + (1 + β/h) ∂<sub>χ</sub> h
- 0 = ∂<sub>τ</sub> h + h ∂<sub>χ</sub> w + w ∂<sub>χ</sub> h

Before moving on, let use define the following parameters:

* Θ(h,β) = [h + β]<sup>1/2</sup> - β<sup>1/2</sup>
* Γ(h,β) = [h + β]<sup>1/2</sup> + β<sup>1/2</sup>
* Λ(h,β) = ln|Θ(h,β)/Γ(h,β)|

Then we can diagonalize the two partial differential equations (PDEs) above by defining the following change of variables:

* ψ<sub>±</sub>(h,β) = ±w + 2[h + β]<sup>1/2</sup> + β<sup>1/2</sup> Λ(h,β) + c<sub>±</sub>

which changes our two PDEs to:

- 0 = ∂<sub>τ</sub>ψ<sub>±</sub> + (w ± [h + β]<sup>1/2</sup>) ∂<sub>χ</sub>ψ<sub>±</sub>

We can find "simple wave" solutions by setting either ψ<sub>+</sub> or ψ<sub>-</sub> = 0.  So our equations for ψ<sub>±</sub>(h,β) now go to:

- ψ<sub>+</sub>/2 = w = 2[h + β]<sup>1/2</sup> + β<sup>1/2</sup> Λ(h,β) + c

where we have defined c = (c<sub>+</sub> + c<sub>-</sub>)/2.  For physically significant situations, we can define the following boundary conditions:

* Lim<sub>χ → ∞</sub> w(χ,τ) = 0
* Lim<sub>χ → ∞</sub> h(χ,τ) = 1

which lets us determine a value for c, given by:

* c = -2[1 + β]<sup>1/2</sup> - β<sup>1/2</sup> Λ(1,β)

Now we can define w as a function of h, given by:

- w = 2([h + β]<sup>1/2</sup> - [1 + β]<sup>1/2</sup>) + β<sup>1/2</sup> (Λ(h,β) - Λ(1,β))

Using this combined with the initial condition given by:

* h(χ,0) = 1 + sech(χ/20)/2

we can numerically analyze the two original PDEs to arrive at the animated result shown below.

![example magnetic soliton nonlinearly steepening](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/575c6b2ca1577929353676b46f01a539f57e1d7d/Nonlinear_Wave_Steepening_beta-2.0_Xfac-20.0_dt-0.1500_FrameRate-60.0.gif)

## Wavelet Transforms

To analyze the waveforms dynamically in time and frequency, we computed the [Morlet wavelet transform](https://en.wikipedia.org/wiki/Morlet_wavelet) [_Torrence and Compo_, 1998] for the four waveforms examined in this study.  The wavelet transform has a number of distinct advantages over windowed [fast Fourier transforms (FFTs)](https://en.wikipedia.org/wiki/Fast_Fourier_transform) (Note that FFT has become nearly synonymous with a [discrete Fourier transform (DFT)](https://en.wikipedia.org/wiki/Discrete_Fourier_transform)), but the two most important advantages concerning the analysis of these waves are:  resolved dynamic power spectra at low frequencies (~200 to 1000 Hz for Wind TDS) and analysis of non-stationary power intensifications at many different frequencies simultaneously [_Torrence and Compo_, 1998].

Windowed FFTs impose periodicity and have a single time scale/duration, ∆t, for each computed spectrum.  Often the value of ∆t is chosen based upon a balance between the time series data sample rate and the effective frequency resolution one wants in their dynamic spectra.  However, ∆t rarely depends upon the actual modes being analyzed in something like _quick look_ plots, which can result in an effective "smearing" of the time-frequency properties of a given mode.

On the other hand, wavelets do not impose a periodic signal nor are they limited to a single scale.  However, to ensure one can trust their results, two calculations are performed to expose noise or artificial power signals.  The cone of influence is a calculation done to determine the time-frequency region of the wavelet transform which is subject to edge effects.  Thus, values above (with respect to frequency and time) this line can be trusted to not have artificial effects due to the finite time range of the data.  The second calculation determined the 95% confidence level (also called ''significant at the 5% level'').  The 95% confidence level outlines regions of the wavelet transform which can be trusted not to indicate noise.  Using the 95% confidence level and the cone of influence, one can distinguish between real and artificial signals thus increasing the quantitative capacity of the analysis technique.  

![example wavelet vs. Fourier analysis](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/c0aae11e2875f81082cf923c986cb2cb65cd0ad0/sawtoothexampleWindowedFFT16thMorlet2.jpg)

All figures below have been edited in Adobe Illustrator CS4(tm) but examples of how to use my software (and software by _[Torrence and Compo, 1998]_) to produce them can be found in:  
*  **~/wind_3dp_pros/wind_3dp_cribs/wavelet_transform_examples.txt**

### Wavelet Transform Function Differences

As a personal preference, I prefer the Morlet wavelet because it balances resolution in frequency and time space better than the Paul transform and DOG (''Derivative of a Gaussian'').  The DOG wavelet is an entirely real function, thus it produces intensity peaks for both positive and negative fluctuations (as seen in the sawtooth wave example below).  Whereas the Morlet and Paul are complex functions resulting in a single peak for both positive and negative fluctuations.  Due to limitations set by the uncertainty principle, one cannot gain time resolution without reducing frequency resolution.  So one can see that the DOG wavelet has a higher time resolution than the Morlet or Paul, but a lower frequency resolution.  This could be a determining factor when choosing a mother wavelet function, though _Torrence and Compo_, [1998] claim it is no more arbitrary than the choice of using _...more traditional transforms such as the Fourier, Bessel, Legendre, etc._.  

![example sawtooth wave for multiple wavelet bases](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/c0aae11e2875f81082cf923c986cb2cb65cd0ad0/SawtoothExampleDOGPaulMorletWaveletsCOI95ConfLevel2.jpg)

Each panel in the figure below represents a Morlet wavelet transform of an artificial wave created by the functions labeled in the image.  The manner in which these waves were created can be found in ***~/wind_3dp_pros/wind_3dp_cribs/*** under the file **wavelet_transform_examples.txt**.  The figure below is a composite of four different possible outputs with added features for ease of viewing.  

![example waveforms for Morlet wavelet basis](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/FrequencyAndAmplitudeModulatedAbruptTimeAndFreqChangeWaveMorletWaveletCOI95Conf.jpg)

## References
* French, A.P. (1971), __Vibrations and Waves__, New York, NY:  W.W. Norton & Company, Inc.; ISBN:0-393-09936-9.  [French, (1971)](http://cdsads.u-strasbg.fr/abs/1972AmJPh..40..214F)
* Hudgins, L., C.A. Friehe, and M.E. Mayer (1993), Wavelet Transforms and Atmospheric Turbulence, _Phys. Rev. Lett._, **71**, 3279-3282.  [Hudgins et al., (1993)](http://adsabs.harvard.edu/abs/1993PhRvL..71.3279H)
* Lau, K.-M. and Weng, H. (1995), Climate Signal Detection Using Wavelet Transform:  How to Make a Time Series Sing, _Bull. Amer. Meteor. Soc._, **76**, 2391-2402.  [Lau&Weng, (1995)](http://adsabs.harvard.edu/abs/1995BAMS...76.2391L)
* Morlet, J., G. Arens, E. Fourgeau, and D. Giard (1982a), Wave propagation and sampling theory-Part I:  Complex signal and scattering in multilayered media, _Geophys._, **47**, 203-221.  [Morlet et al., (1982a)](http://library.seg.org/doi/abs/10.1190/1.1441328)
* Morlet, J., G. Arens, E. Fourgeau, and D. Giard (1982b), Wave propagation and sampling theory-Part II:  Sampling theory and complex waves, _Geophys._, **47**, 222-236.  [Morlet et al., (1982b)](http://library.seg.org/doi/abs/10.1190/1.1441329)
* Shukla, P.K., B. Eliasson, M. Marklund, R. Bingham (2004), Nonlinear model for magnetosonic shocklets in plasmas, _Phys. Plasmas_ **11**(5), pp. 2311-2313.  [Shukla et al., (2004)](http://adsabs.harvard.edu/abs/2004PhPl...11.2311S)
* Stix, T.H. (1962), The Theory of Plasma Waves, New York: McGraw-Hill.  [Stix, (1962)](http://adsabs.harvard.edu/abs/1962tpw..book.....S)
* Stix, T.H. (1992), Waves in plasmas, New York: Springer.  [Stix, (1992)](http://adsabs.harvard.edu/abs/1992wapl.book.....S)
* Torrence, C. and G.P. Compo (1998), A Practical Guide to Wavelet Analysis, _Bull. Amer. Meteor. Soc._, **79**, 61-78, doi:10.1175/15200477(1998)079.  [Torrence&Compo, (1998)](http://adsabs.harvard.edu/abs/1998BAMS...79...61T)
* Whitham, G.B. (1999), __Linear and Nonlinear Waves__, New York, NY:  John Wiley & Sons, Inc.; ISBN:0-471-35942-4.  [Whitham, (1999)](http://www.scholarpedia.org/article/Nonlinear_wave)
