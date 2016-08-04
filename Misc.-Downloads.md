# University of Minnesota Wind/3DP Software:  Downloads
This software was written/adapted and produced by Lynn B. Wilson III with help from M. Pulupa, S.D. Bale, P. Schroeder, M. Wilber, D. Larson, J. McFadden, K. Meziane, K. Kersten, A. Breneman, P. Cruce, A. Koval, and A. Vinas.

### Contact Information for Lynn B. Wilson III
* Current E-Mail Addresses (printed quasi-phonetically to avoid spam):
  * _lynn [dot] b [dot] wilsoniii [at] gmail [dot] com_
* Current Mailing Address:
  * NASA, Goddard Space Flight Center (GSFC), Code 672, Bldg. 21, Room 143A, Greenbelt, MD 20771
* Current Work Phone Number:
  * 301-286-6487

### Curriculum Vitae and List of Publications for Lynn B. Wilson III
* [List of Publications](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/11bddd829b7d78efd571dd57edcc2cdb3e618705/list_of_publications_cv.pdf)
* [Curriculum Vitae](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/11bddd829b7d78efd571dd57edcc2cdb3e618705/CV.pdf)
* [SAO/NASA ADS Publication List](http://adsabs.harvard.edu/cgi-bin/nph-abs_connect?library&libname=My+Papers&libid=4c920ddb00)
* [Google Scholar Publication List](http://scholar.google.com/citations?user=trL1hO8AAAAJ)

### Links for the Wind Spacecraft
* [List of Publications by Year](http://wind.nasa.gov/bibliographies.php)
* [Wind Wikipedia Webpage](http://en.wikipedia.org/wiki/WIND_(spacecraft))

## Warning:  This is still in the development stage [bugs may exist]
  * If you find any bugs, I would greatly appreciate it if you would e-mail me at one of the two following addresses with notes listing the error messages and which program/file contained the error:
    * ***lynn [dot] b [dot] wilsoniii [at] gmail [dot] com***

### Software and Example IDL Save File
An **up to date** download of the changed and added software can be found at:

* [UMN Wind 3DP Software](https://github.com/lynnbwilsoniii/wind_3dp_pros.git)

Example data files used for the example plots and **tplot_crib_tutorial.txt** can be found at:

* [[Example IDL Save File|https://github.com/lynnbwilsoniii/wiki_files_movies/blob/b705a95e4d64fe55c4aa903c912f10e3d030ad63/wind_3dp_data_tests.19960403.1.0.0.tar.zip]]

Example bash profile can be found at:

* [Example .bash_profile](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/b705a95e4d64fe55c4aa903c912f10e3d030ad63/example_bash_profile.pdf)

### Useful Tutorials and/or Examples
One should note that the PDF tutorial is older than the text file tutorial.  The PDF file is also more specific to a Sun Machine based approach as opposed to a generalized operating system approach.  The PDF file also assumes you use an older version of the 3DP software which still calls **load_wi_h0_mfi.pro**.  Regardless, both tutorials attempt to show examples of how one might run any given program in the UMN 3DP software.  One should also note that plot examples in the PDF file may have spurious data points.  For instance, Figure 1 in the PDF file has about 4 data points which seem out of place at low energy.  This was due to a typo in an older version of **convert_vframe.pro** and those points should be ignored.  They also produced the anomalous beam-like feature in the parallel cut (red line) of the distribution function (which should also be ignored since it is not there when the typo is corrected).  \\

* Extended overview of altered TPLOT routines (background on instrument etc., PDF file):
  * [Wind/3DP TPLOT Tutorial/Setup](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/b705a95e4d64fe55c4aa903c912f10e3d030ad63/wind3dp_tplot_tutorial_post_v221.pdf)
* Extended overview of altered TPLOT routines (crib sheet):
  * **tplot_crib_tutorial.txt**  (found in ~/wind_3dp_pros/wind_3dp_cribs/ directory)
* Wind 3DP Instrument Documentation:
  * [Wind/3DP Instrument Notes](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/b705a95e4d64fe55c4aa903c912f10e3d030ad63/wind_notes_3dp.pdf)

### Changes/Differences with Berkeley SSL Software
An up to date list of the changed and added software can be found at:

* [UMN _Wind_ 3DP Documentation](https://github.com/lynnbwilsoniii/wind_3dp_pros/wiki/Software-Documentation)

## "Adjusting" Ion Moments Talk [New]
The following is a short talk on ion moments:

* [Removing Secondary Ions Talk](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/b705a95e4d64fe55c4aa903c912f10e3d030ad63/particle_moment_correction_Nov2012.pdf)

Further explanation of how particle moments are calculated can be found in the **Useful Tutorials and/or Examples** section under the _Wind 3DP Instrument Documentation_ link.

## Shock Criticality and Whistler Precursor Talk
The following is a short talk on critical Mach numbers in collisionless shocks and whistler precursors:
  * [Whistler Precursor Talk](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/c0aae11e2875f81082cf923c986cb2cb65cd0ad0/shock_criticality_whistlers_Feb2013.pdf)

## Phase Space Contour Movies
The following movie was created using the routines:
  - **contour_df_pos_slide_wrapper.pro**
    - **contour_df_pos_slide_plot.pro**

The movie shows data from the THEMIS [_Angelopoulos_, 2008] probe B spacecraft.  The top three panels are contours of constant phase space density (in bulk flow frame) projected onto the plane created by the shock normal vector (an estimate found using Rankine-Hugoniot numerical solutions) and the +X-GSE direction.  The shock normal is the solid red line, the +X-GSE direction is the light blue line, and the bulk flow vector is the solid white line.  The images were created using data from the THEMIS IESA instrument [_McFadden et al._, 2008].  The bottom two panels are fluxgate magnetometer data (|B| on top and GSE components on bottom) [_Auster et al._, 2008].  **Note:  This movie is for illustrative purposes only.  The data is not calibrated and the distributions were not rotated into GSE coordinates, so the projections are wrong.**

* [Example VDF Movie](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/c0aae11e2875f81082cf923c986cb2cb65cd0ad0/FGM-fgh-GSE_IESA_Burst_TH-b_2009-07-13_0859x12.458_2009-07-13_0903x34.087_30Grids_02500km-s_V1xV2xV1_vs_V1_Contours-DF_05fps.mov)


## Rankine-Hugoniot Numerical Solver
The following software allows a user to solve the Rankine-Hugoniot conservation equations [e.g., _Vinas and Scudder_, 1986; _Szabo_, 1994; _Koval and Szabo_, 2008] for a magnetized fluid numerically in IDL using the Levenberg-Marquardt method (see any numerical recipes book).  Within the tarball, there is all the software and a crib sheet that helps with implementation of the routines.  The routines are part of the main distribution, found at:
*  [UMN Wind 3DP Software](https://github.com/lynnbwilsoniii/wind_3dp_pros.git)

The routines create a chi-squared distribution (merit function) dependent upon the spherical coordinate angles associated with a shock normal unit vector.  You can use any number of the equations shown in _Koval and Szabo_, [2008] using the **SOLN** keyword.  If you find that your shock normal vector is anti-parallel to the direction your intuition suggests it should be, then plot the chi-squared distribution using the methods in the supplied crib sheet.  For most cases, there are two well defined minima that are nearly anti-parallel to each other.  The routines center the azimuthal and poloidal angles to bias for an interplanetary shock (i.e., solutions near {theta,phi} = {0,0}).  Most of the routines are vectorized, but I think I can optimize them further if necessary.

If you have any questions, comments, or find any bugs, please let me know.

## Critical Mach Number Numerical Solver
Marc Pulupa has written some software to numerically solve for the critical Mach number of a fast mode shock wave following the methods outlined by _Edmiston and Kennel_, [1984].  The software can be found at:
*  [M. Pulupa's Software](https://github.com/pulupa/Critical-Mach)

## References
* Bell, T.F. and H.D. Ngo (1990), Electrostatic lower hybrid waves excited by electromagnetic whistler mode waves scattering from planar magnetic-field-aligned plasma density irregularities, _J. Geophys. Res._ **95**, 149-172, doi:10.1029/JA095iA01p00149.  [Bell&Ngo, (1990)](http://adsabs.harvard.edu/abs/1990JGR....95..149B)
* Stix, T.H. (1962), The Theory of Plasma Waves, New York: McGraw-Hill.  [Stix, (1962)](http://adsabs.harvard.edu/abs/1962tpw..book.....S)
* Stix, T.H. (1992), Waves in plasmas, New York: Springer.  [Stix, (1992)](http://adsabs.harvard.edu/abs/1992wapl.book.....S)
* Torrence, C. and G.P. Compo (1998), A Practical Guide to Wavelet Analysis, _Bull. Amer. Meteor. Soc._, **79**, 61-78, doi:10.1175/15200477(1998)079.  [Torrence&Compo, (1998)](http://adsabs.harvard.edu/abs/1998BAMS...79...61T)
* Lau, K.-M. and Weng, H. (1995), Climate Signal Detection Using Wavelet Transform:  How to Make a Time Series Sing, _Bull. Amer. Meteor. Soc._, **76**, 2391-2402.  [Lau&Weng, (1995)](http://adsabs.harvard.edu/abs/1995BAMS...76.2391L)
* Hudgins, L., C.A. Friehe, and M.E. Mayer (1993), Wavelet Transforms and Atmospheric Turbulence, _Phys. Rev. Lett._, **71**, 3279-3282.  [Hudgins et al., (1993)](http://adsabs.harvard.edu/abs/1993PhRvL..71.3279H)
* Morlet, J., G. Arens, E. Fourgeau, and D. Giard (1982a), Wave propagation and sampling theory-Part I:  Complex signal and scattering in multilayered media, _Geophys._, **47**, 203-221.  [Morlet et al., (1982a)](http://library.seg.org/doi/abs/10.1190/1.1441328)
* Morlet, J., G. Arens, E. Fourgeau, and D. Giard (1982b), Wave propagation and sampling theory-Part II:  Sampling theory and complex waves, _Geophys._, **47**, 222-236.  [Morlet et al., (1982b)](http://library.seg.org/doi/abs/10.1190/1.1441329)
* Angelopoulos, V. (2008), The THEMIS Mission, _Space Sci. Rev._, **141**, 5-34, doi:10.1007/s11214-008-9336-1.  [Angelopoulos, (2008)](http://adsabs.harvard.edu/abs/2008SSRv..141....5A)
* Auster, H.U. _et al._, (2008), The THEMIS Fluxgate Magnetometer, _Space Sci. Rev._, **141**, 235-264, doi:10.1007/s11214-008-9365-9.  [Auster et al., (2008)](http://adsabs.harvard.edu/abs/2008SSRv..141..235A)
* McFadden, J.P. _et al._, (2008), The THEMIS ESA Plasma Instrument and In-flight Calibration, _Space Sci. Rev._, **141**, 277-302, doi:10.1007/s11214-008-9440-2.  [McFadden et al., (2008)](http://adsabs.harvard.edu/abs/2008SSRv..141..277M)
