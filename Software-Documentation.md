# UMN Wind/3DP Software:  Documentation
This software was written/adapted and produced by Lynn B. Wilson III with help from M. Pulupa, S.D. Bale, P. Schroeder, M. Wilber, D. Larson, J. McFadden, K. Meziane, K. Kersten, A. Breneman, P. Cruce, A. Koval, and A. Vinas.

### Contact Information for Lynn B. Wilson III
* Current E-Mail Addresses (printed quasi-phonetically to avoid spam):
  * _lynn [dot] b [dot] wilsoniii [at] gmail [dot] com_
* Current Mailing Address:
  * NASA, Goddard Space Flight Center (GSFC), Code 672, Bldg. 21, Room 143A, Greenbelt, MD 20771
* Current Work Phone Number:
  * 301-286-6487

### Curriculum Vitae and List of Publications for Lynn B. Wilson III
* [List of Publications](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/2179293d31a17a19292895cd04b8400419ef5734/list_of_publications_cv.pdf)
* [Curriculum Vitae](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/beba2a804d256a6adbe1cf1b46e4451b9fd9805b/CV.pdf)
* [SAO/NASA ADS Publication List](http://adsabs.harvard.edu/cgi-bin/nph-abs_connect?library&libname=My+Papers&libid=4c920ddb00)
* [Google Scholar Publication List](http://scholar.google.com/citations?user=trL1hO8AAAAJ)

### Links for the Wind Spacecraft
* [List of Publications by Year](http://wind.nasa.gov/bibliographies.php)
* [Wind Wikipedia Webpage](http://en.wikipedia.org/wiki/WIND_(spacecraft))

## Are there Copyrights or Obligations to the Creator of this Software?

The short and simple answer is no.  I do not demand nor ask that anyone cite/reference me in any work produced with the aid of this software.  You are more than welcome to ask me questions regarding the software and other specifics.  I did not write this software to gain co-authorship of papers, so there is no obligation to scientists who use it.  As with any software, there is no warranty or guarantee of its validity so take care in working with any of these programs.  If you do produce data from the _Wind_ 3DP instrument, then you should of course reference the _Lin et. al._, [1995] paper accordingly.

However, if one produces any wavelet transform plots using my wrapping routine (or any of the wavelet software dependencies), **wavelet_to_tplot.pro**, the authors of the of the programs which calculate the wavelet transforms and significance levels ask that you reference the use of the software in any work produced with the aid of their software.  The references are:

* Torrence, C. and G. P. Compo, (1998), A Practical Guide to Wavelet Analysis, _Bull. Amer. Meteor. Soc._, **79**, 61-78, doi:10.1175/15200477(1998)079.
* Wavelet software was provided by C. Torrence and G. Compo, and is available at URL:   [http://paos.colorado.edu/research/wavelets/](http://paos.colorado.edu/research/wavelets/).

Also, if you use any of the parameters produced by **read_shocks_jck_database.pro**, please acknowledge Justin C. Kasper's interplanetary shock data base at:

* Kasper, J.C. (2007), Interplanetary Shock Database, Harvard-Smithsonian Center for Astrophysics, Online: [http://www.cfa.harvard.edu/shocks/](http://www.cfa.harvard.edu/shocks/).

## Why was this Software Written

As a beginning graduate student, I was given a large tar-ball of software written for the Wind/3DP instrument and told "... make it work..."  Many of the programs were largely uncommented or had little to no information in the _Man._ pages to help the user.  A great deal of the complicated calculations were opaque with undefined constants and no explanation as to why certain steps were taken.  For example, the number **0.010438871** appears seemingly out of no where in the routine **mom_sum.pro** with no explanation as to what its definition may be.  It turns out to be the mass of a proton in units of eV<sup>2</sup>/(km/s)<sup>2</sup>.  Given that a large majority of beginning graduate (and probably almost all undergraduate) students know very little about particle detectors, I thought it might be beneficial to clean up and comment the software.  Many of the original routines have been left untouched (some may have small error handling statements added to prevent segmentation faults).  Some of the more useful routines have been altered rather significantly.  I spent most of my time writing wrapping programs which would eliminate the need for users to know certain _semi-impossible_ tid-bits of knowledge.  I have annotated lists below to help guide the user through some of the new and the old (but altered) software.

Since my goal was to reduce the level of programming and hardware knowledge required to use the Wind/3DP software, I added a number of comments, _Man._ pages, and dozens of new routines to make the software more user friendly.  Granted, one must require something of the user in any given program.  To reduce the opaqueness of any routine _ad nauseam_ would consume not only my time it would quickly become computationally expensive.  However, I am of the mind set that one should produce software with the assumption that they will not be the only ones to use it.  Thus, I decided to try and reduce the opaqueness in much of the software and add routines that made life much easier for the scientist.  The _bottle-neck_ on science should not come from the software, so I tried to remove that issue.  Whether I succeeded or not is up for debate, but I made every effort to do so.

## Why Download this Software

- Though the updated THEMIS wrapping routines are highly useful, robust, and portable, this software has some added routines and benefits that the THEMIS software may not have (it may already have some of these additions/alterations).  
- Many of these routines are general enough to be used outside of TPLOT
- Many of the TPLOT-based routines are general enough to be used on data from other instruments and satellites
- Many of the particle data structures for various spacecraft (i.e., Wind, Cluster, STEREO, THEMIS, etc.) have very similar formats allowing one to use these routines on not just the Wind/3DP data structures
- Some of the Wind/3DP routines, which were previously uncommented, have now been commented, cleaned up, and altered to increase robustness and ease of use
- Some of the Wind/3DP routines now have _Man._ pages with more detailed explanations of input variables, keywords, use/purpose of program, etc.
- All of my added routines (in the _~/wind_3dp_pros/LYNN_PRO/_ directory) have detailed _Man._ pages and often very detailed comments throughout the programs

# A Few Words on Notation
In all my software and the software I've _cleaned up_ from the old SSL package, I have tried to maintain consistent patterns in notation for the user.  For instance, in IDL one can use both **()** and **[]** for indexing arrays.  However, newer versions of IDL prefer **[]** to avoid confusion with the calling of a compiled function (which requires the use of **()**).  In all of my programs, I have capitalized the following as consistently as possible:

- All IDL built-in functions and pros
- Keywords called by any compiled IDL routine, built-in or custom (Note:  I capitalize the Keyword, not the variable defining or defined by the keyword)
- Structure tag names when both using or defining structures
- System variables.
  
I have tried to maintain the same format for all of my manual pages (or just man pages), which is:

    ;+
    ;*****************************************************************************************
    ;
    ;  CRIBSHEET:   
    ;  COMMON   :   
    ;  BATCH    :   
    ;  FUNCTION :   
    ;  PROCEDURE:   
    ;  PURPOSE  :   
    ;
    ;  CALLED BY:   
    ;               
    ;
    ;  INCLUDES:
    ;               
    ;
    ;  CALLS:
    ;               
    ;
    ;  REQUIRES:    
    ;               
    ;
    ;  INPUT:
    ;               
    ;
    ;  EXAMPLES:    
    ;               
    ;
    ;  KEYWORDS:    
    ;               
    ;
    ;   CHANGED:  1)  NA
    ;                                                                   [MM/DD/YYYY   v1.0.0]
    ;
    ;   NOTES:      
    ;               
    ;
    ;  REFERENCES:  
    ;               
    ;
    ;   CREATED:  MM/DD/YYYY
    ;   CREATED BY:  Lynn B. Wilson III
    ;    LAST MODIFIED:  MM/DD/YYYY   v1.0.0
    ;    MODIFIED BY: Lynn B. Wilson III
    ;
    ;*****************************************************************************************
    ;-


I separate various parts of my programs with:  

    ;;----------------------------------------------------------------------------------------
    ;; => Check input
    ;;----------------------------------------------------------------------------------------

I highlight/outline jump points for **GOTO**((To change or not to change, that is the question...  
...whether 'tis nobler in the mind to suffer the slings and arrows of outrageous GOTO statements...  
Or to take arms against a sea of options...  
And by opposing end them;  to fit, to plot, no more...)) statements with:  

    ;;========================================================================================
    JUMP_BECAUSE_I_WAS_LAZY:
    ;;========================================================================================

Occasionally, I'll put in a little note which I try to consistently outline with:  

    ;;++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    ;;  Note:  I attempt to make a useful comment ... blah blah blah
    ;;++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

I also happen to use scientific notation a lot, in a way that apparently isn't seen very often.  For instance, the number **1.05** can be written in IDL as:

    105e-2

or 

    105d-2

if you want double precision.  IDL also allows one to contract multiple operations into one.  An example would be increasing an index in a **WHILE** loop, as the following example shows:

    true = 1
    j    = 0L
    cc   = 5d0
    nt   = 25L
    WHILE(true) DO BEGIN
      true = (j LT nt - 1L)
      j   += true
      cc  *= (SQRT(!DPI)/8d0)
    ENDWHILE

which shows how one can increase the index _j_ or multiply the variable _cc_ by some constant factor.  The advantage of contracting operations like this becomes useful when your variables are incredibly large (i.e., say that _cc_ was 1025x1025x100 array).  If one did the following:  

    cc = cc * SQRT(!DPI)/8d0

IDL would have to create a dummy copy of _cc_ before performing the operation, which would require twice the memory taken up by _cc_ alone.  Using the contracted operation can save time and memory, but is often done for purely superficial reasons.  

# Things to Do

If you find any bugs, I would greatly appreciate it if you would e-mail me at one of the two following addresses with notes listing the error messages and which program/file contained the error:

*  ***lynn [dot] b [dot] wilsoniii [at] gmail [dot] com***
- Download the software, example files, and presentations at [UMN _Wind_ 3DP Software](https://github.com/lynnbwilsoniii/wind_3dp_pros.git)
- Uncompress the zipped tar ball (wind_3dp_pros tar ball) and put the folder in the directory that you move to when working in IDL.
- Add appropriate data files to the _~/wind_3dp_pros/wind_data_dir_ subdirectories (see documentation/explanation in PDF files provided at [UMN _Wind_ 3DP Software](https://github.com/lynnbwilsoniii/wind_3dp_pros.git))
- **IDL Path Specifications**
  - If you work with a Unix or Linux based platform, it is useful to use a _.bash_profile_ or _.bashrc_.

If you use either bash types, then add the following accordingly:  

    ################################################################################
    ## Set up Wind/3DP
    ################################################################################
    function uidl {
       ## We have to unset the IDL_PATH to avoid TPLOT conflicts... kludgy.
       ## If you have personal IDL routines that you normally include (as long as
       ## they don't include any TPLOT routines!), you may add them to the IDL_PATH
       ## after we clobber it below.
       unset IDL_PATH
       ##  The next line assumes your IDL path is set in your .bash_profile
       source $HOME/.bash_profile
       ##  Change the next line accordingly
       source $HOME/full/path_to/wind_3dp_pros/umn3dp_start
       source $HOME/.bash_profile
    }

and also

    ################################################################################
    ## Set up Wind/3DP
    ################################################################################
    function uidl64 {
       # We have to unset the IDL_PATH to avoid TPLOT conflicts... kludgy.
       # If you have personal IDL routines that you normally include (as long as
       # they don't include any TPLOT routines!), you may add them to the IDL_PATH
       # after we clobber it below.
       unset IDL_PATH
       ##  The next line assumes your IDL path is set in your .bash_profile
       source $HOME/.bash_profile
       ##  Change the next line accordingly
       source $HOME/full/path_to/wind_3dp_pros/umn3dp_start_64
       source $HOME/.bash_profile
    }

If, instead, you have a _.cshrc_ file, then you can add the following accordingly:

    alias uidl '/Users/username/full/path_to/wind_3dp_pros/umn3dp_start'
    alias uidl64 '/Users/username/full/path_to/wind_3dp_pros/umn3dp_start_64'

- Then you do the following:
  - If you use a _Windows_ machine, you can skip ahead.
  - You will need to change the file paths for these previously mentioned bash scripts/functions according to your own system.  Make sure you point each to the appropriate file.
  - You will also need to change the paths in ***umn3dp_start*** and ***umn3dp_start_64*** so that they point to the correct location of **start_umn_3dp.pro**.  If you do not want to (or cannot) use a _.bash_profile_ or _.bashrc_ or _.cshrc_ file, there is another option below.
  - If you do not want to use the bash functions **uidl** or **uidl64** or aliases, you can source **setup_wind3dp_bash** prior to starting IDL.  The advantage here is that the file path specifications only depend upon your having put the _~/wind_3dp_pros_ directory in the same directory you navigate to to work in IDL.  Meaning, if you typed **ls -F** from a command/terminal prompt before typing **idl** to start IDL, in the output you should see _wind_3dp_pros/_ as one of the listed directories.
  - In older versions (i.e., v2.2.1 and earlier), I asked you to go into the following routines and change the file path specifications by hand to match your machine:  **setfileenv.pro**, **load_3dp_data.pro**, and **idl_3dp.init**.  Now I have removed those dependencies by moving the _data1/wind/3dp/lz_ directory to the _~/wind_3dp_pros/wind_data_dir_ directory.  This allowed me to remove ambiguity and increase portability.
  - If you think you have done everything correctly, try starting IDL and typing <code idl> .compile get_3dp_structs.pro</code>.  If the routine does not compile, then your paths are not set appropriately.  You can see your path setting by typeing<code idl> PRINT, !PATH</code>.  If you do not see a bunch of listings of _~/wind_3dp_pros/..._, then go back and make sure you followed each step above.
- **Running IDL Without Bash Functions etc.**
  - Let's suppose you do not want to create a _.bash_profile_ or _.bashrc_ or _.cshrc_ file and you do not want to (or cannot) source **setup_wind3dp_bash** prior to starting idl, you can do the following if you have placed the _~/wind_3dp_pros_ directory/folder is in the right place on your machine.  So start IDL in your normal fashion and then type <code idl> @./wind_3dp_pros/start_umn_3dp.pro </code>.  If you do not see a bunch of routines compile and result returned by <code idl> HELP, GETENV('IDL_PATH') </code> has not changed, then you have not placed the _~/wind_3dp_pros_ directory/folder is in the right place.
  - **Note:**  If you receive error messages related to the TMlib software (for STEREO S/WAVES data) or see a stop encountered statement when running **start_umn_3dp.pro**, do not worry these are benign issues and can be ignored.
- **Setup Master List File**((For some reason, which is most likely simple, the routines that find the _lz_ data files prefer reading the master list file _wi_lz_3dp_files_ rather than relying upon Unix/Linux environment variables.  So make sure you do the following to ensure that the routines can find the _lz_ data files.))
  - Make sure you run the routine **wind_mflist_print.pro**; and
  - then put the output file named _wi_lz_3dp_files_ in the following directory:   ~/wind_3dp_pros/wind_data_dir/data1/wind/3dp/lz/  
- If all is well so far, then you should be ready to start using the software and producing data from the Wind/3DP level zero data files (see tutorials below).  Again, if you run into issues, have questions or comments, or find bugs, please e-mail me at:
*  ***lynn [dot] b [dot] wilsoniii [at] gmail [dot] com***

## Useful Tutorials and/or Examples
One should note that the PDF tutorial is older than the text file tutorial.  The PDF file is also more specific to a Sun Machine based approach as opposed to a generalized operating system approach.  The PDF file also assumes you use an older version of the 3DP software which still calls **load_wi_h0_mfi.pro**.  Regardless, both tutorials attempt to show examples of how one might run any given program in the UMN 3DP software.  One should also note that plot examples in the PDF file may have spurious data points.  For instance, Figure 1 in the PDF file has about 4 data points which seem out of place at low energy.  This was due to a typo in an older version of **convert_vframe.pro** and those points should be ignored.  They also produced the anomalous beam-like feature in the parallel cut (red line) of the distribution function (which should also be ignored since it is not there when the typo is corrected).  

* Tutorials and other documents can be found at [UMN _Wind_ 3DP Software](https://github.com/lynnbwilsoniii/wind_3dp_pros.git)

### Changes/Differences with Berkeley SSL Software
An up to date list of the changed and added software can be found in the _~/wind_3dp_pros/LYNN_PRO/_ directory under the file name **list_of_3DP-TPLOT_pros-changed.txt**.  This file is more likely up-to-date than the list given below, but both should be similar.  The list of updated routines can be found at:
*  [[umn_updated_3dp_routines|Updated/Changed TPLOT Routine List]]

## Numerical Shock Analysis Software
Software for numerically solving the Rankine-Hugoniot conservation relations and numerically estimating the critical Mach number can be found at:
*  [UMN _Wind_ 3DP Software](https://github.com/lynnbwilsoniii/wind_3dp_pros.git)

## Wavelet Transforms
Wavelet transform discussions have moved here:
*  [[umn_waves_waveanalysis|Waves and Wave Analysis]]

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
