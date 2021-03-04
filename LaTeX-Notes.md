# LaTeX tips and resources

Download TextWrangler at:  [Barebones Software](http://www.barebones.com/products/TextWrangler) for syntax highlighting of _TeX_ files.

### Why LaTeX

Unlike a word document or regular text editor, _LaTeX_ is a typesetting system which allows user control over pretty much everything one could want (given enough time, patience, and knowledge of _LaTeX_).  The language is extremely well suited for the production of scientific or mathematical articles.  _LaTeX_ also allows you to produce well organized and relatively easy to use books, which can be useful for thesis or dissertation work.  If anything, the few headaches you might have associated with typesetting in _LaTeX_ will at least feel mildly justified unlike Microsoft Word.  The main advantages of _LaTeX_ include:

- Professional-looking templates and layouts are available online that can make the end product look as if it were _printed_
- Producing mathematical formulae is much easier than inserting an object into a Word document (it also looks much better)
- Unless one is interested in producing an extremely well designed and very specifically formatted document, very little needs to be learned in regards to the _LaTeX_ language
- Things like footnotes, references, tables of contents, and bibliographies with dynamic citations are easily implemented
- Numerous open-source packages that are not directly related to the basic installation are available
- The output of any _LaTeX_ document is automatically well structured because that is the very purpose of _LaTeX_ in the first place
- Most importantly, _LaTeX_ is free and highly portable!

### Syntax Differences and Technicalities

There are a couple of things that one should be careful of in _LaTeX_.  First, any blank space or whitespace is treated as **ONE** space.  Thus if you typed a sentence and accidentally created two spaces instead of one between two words, _LaTeX_ wouldn't care (consequently, neither does Dokuwiki apparently).  This can be a benefit or an issue.  Note that spaces can be created manually, but we'll get to that later.  It is important to remember the following syntax rules because it can be a hassle if you don't.  New paragraphs can be started by typing ''Enter'' or ''Return'' twice, leaving an empty line.  An easier and more reliable way to do this (also more organized and/or easy to read) is by using: <code latex>\\</code>  The _double back slash_ command is used to officially end any line that it immediately follows.  Also, to produce the following symbols:

* #
* $
* %
* ^
* &
* _
* { }
* ~
* \

one must type the following in _LaTeX_:

* `\#`
* `\$`
* `\%`
* `\^`
* `\&`
* `\_`
* `\{ \}`
* `\~`
* `\textbackslash`

## Useful Links

* An excellent overview of _LaTeX_ can be found at: 
  * [Wikibooks LaTeX](http://en.wikibooks.org/wiki/LaTeX)
* A useful link with helpful tips on _LaTeX_ can be found at: 
  * [http://www.andy-roberts.net/misc/latex/](http://www.andy-roberts.net/misc/latex/)
* Another useful link can be found at:  
  * [http://tex.loria.fr/english/index.html](http://tex.loria.fr/english/index.html)
* The _TeX_ guide, **The Not So Short Introduction to _LaTeX_ 2 _E_** can be found at: 
  * [LaTeX_guide.pdf](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/LaTeX_guide.pdf)
* A list of mathematical symbols and useful equation examples can be found at: 
  * [Symbols](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/symbols.pdf)
* A guide for using the _Natbib_ bibliography citation style can be found at: 
  * [Natbib Guide](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/natbib.pdf)
* A list of _Bibtex_ entries can be found at: 
  * [Bibentries Guide](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/bibentries.pdf)

## Top Matter or Preamble

The first part of any _LaTeX_ document to be concerned with is the preamble.  This is the portion of the document where you insert formatting style comments etc. in order to determine the overall format of the paper you're trying to create.  

### Article Class and Packages

The structure of any _LaTeX_ document must begin and end with the following commands, in order:

    \documentclass[]{...}
    \usepackage{...}
    \begin{document}
    \end{document}

The ** \documentclass ** command in _LaTeX_ is specified with a set of _options_ and a defined _class_ in the following manner:  

    \documentclass[options]{class}

and this type of format is semi-universal in any built-in _LaTeX_ command.  The square brackets enclose a list of options, separated by commas while the curly braces enclose the document class.  The same can be done with the ** \usepackage ** command in the following manner:

    \usepackage[options]{package}

The list of document classes for a standard _TeX_ installation can be found below, along with a list of class options and possible _TeX_ packages (for packages list, see:  

* [LaTeX_guide.pdf](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/LaTeX_guide.pdf)

The list of document classes for a standard _TeX_ installation include:

### Document Classes

<html>
<table style="width:100%">
  <tr>
    <th>Class</th>
    <th>Definitions</th>
  </tr>
  <tr>
    <td>                                           article                                            </td>
    <td>for articles in scientific journals, presentations, short reports, program documentation, etc.</td>
  </tr>
  <tr>
    <td>                                             proc                                             </td>
    <td> a class for proceedings based on article class                                               </td>
  </tr>
  <tr>
    <td>                                           minimal                                            </td>
    <td> a class mainly used for debugging purposes because it has the least formatting structure     </td>
  </tr>
  <tr>
    <td>                                            report                                            </td>
    <td> a class for longer papers containing multiple chapters, i.e., small books                    </td>
  </tr>
  <tr>
    <td>                                             book                                             </td>
    <td> a class for real books with chapters etc.                                                    </td>
  </tr>
  <tr>
    <td>                                            slides                                            </td>
    <td> a class for slides in a slide-show presentation                                              </td>
  </tr>
</table>
</html>

### Document Class Options

<html>
<table style="width:100%">
  <tr>
    <th>Option     </th>
    <th>Definitions</th>
  </tr>
  <tr>
    <td>10pt, 11pt, 12pt          </td>
    <td>Font size [Default = 10pt]</td>
  </tr>
  <tr>
    <td>a4paper, letterpaper, etc.</td>
    <td>Defines output paper size [Default = letterpaper]</td>
  </tr>
  <tr>
    <td>fleqn</td>
    <td>Forces typeset formulae to left-aligned instead of centered</td>
  </tr>
  <tr>
    <td>leqno</td>
    <td>Forces formulae numbering to left-hand side instead of right</td>
  </tr>
  <tr>
    <td>titlepage, notitlepage</td>
    <td>Specifies whether a new page should be created after title</td>
  </tr>
  <tr>
    <td>onecolumn, twocolumn</td>
    <td>Defines number of columns in output [Default = onecolumn]</td>
  </tr>
  <tr>
    <td>twoside, oneside</td>
    <td>Specifies double or single sided output [Default = single]</td>
  </tr>
  <tr>
    <td>landscape</td>
    <td>Forces layout to be landscape form</td>
  </tr>
  <tr>
    <td>openright, openany</td>
    <td>Forces chapters to start only on right-hand pages</td>
  </tr>
</table>
</html>

## Using LaTeX

For an illustrative example, let us create the following _TeX_ file and call it **test_bib.tex** 
* original source found at:
  * [Test TeX file](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/test_bib.tex)

which contains the following code:

    \documentclass[letterpaper,11pt]{article}
    \usepackage{times}
    \usepackage{mathptmx}
    \usepackage[dvips]{graphicx}
    \usepackage{amsmath}
    \usepackage{indentfirst}
    \usepackage[square]{natbib}
    \usepackage{enumerate}
    \usepackage[top=1.0in, bottom=1.0in, left=0.7in, right=0.7in]{geometry}
    \linespread{1.0}
    
    \begin{document}
    \bibliographystyle{abbrvnat}
    
    \title{Bibtex Example}
    \author{Lynn B. Wilson, \\
    Department of Physics and Astronomy, \\
    University of Minnesota, \\
    116 Church St SE, \\
    Minneapolis, \\
    MN 55455, USA. \\
    \textit{(wilson@physics.umn.edu)}
    }
    \maketitle
    %%----------------------------------------------------------------------------------------
    %% General study motivation
    %%----------------------------------------------------------------------------------------
    \section{Introduction}  \label{sec:introduction}
    \citet{akimoto85a}  \\
    \citet{akimoto85b}  \\
    \citep{akimoto87a}  \\
    \citep{akimoto89a}  \\
    \citet{akimoto91a}  \\
    \citet{akimoto93a}  \\
    
    \bibliography{my_bib_maker}
    \end{document}

Notice that the ** \bibliography ** command calls the file **my_bib_maker.bib** (without the extension, of course).  This is coupled with the ** \bibliographystyle ** command to determine how to create your bibliography.  I will go into more detail in the next section as to how to deal with these files, but for now, assume you've already created your bibliography.  To run and/or compile a _LaTeX_ document, put all the required files (i.e., *.tex files, image files, etc.) in one folder.  From the command prompt, type the following twice:

    latex test_bib

Note that it doesn't matter whether you add the _.tex_ extension so long as there are no other files in that directory with the same base file name.  Running this will produce multiple files that are really of no concern to most people (aside from those who understand _LaTeX_ much better than myself).  The file which is of interest is the _.dvi_ file.  To turn this file into something readable (after dealing with the bibliography which is dealt with in the next section), type:

    dvipdf test_bib.dvi

which will produce a PDF file with the name _test_bib.pdf_.

* [Test Bib PDF File](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/test_bib.pdf)

One can also produce PS files in a very similar manner by typing:

    dvips test_bib.dvi

## Using BibTeX

Let us return to our **test_bib.tex** example above and look at the production of a bibliography with dynamic citations.  The first thing to do is make sure you have a bibliography style defined immediately after the command: 

    \begin{document}

at the end of the preamble.  To define a bibliography style, use the command:

    \bibliographystyle{style type}

Possible style types (for regular installations of _TeX_) include:

- plain
- alpha
- unsrt
- abbrv

If you are producing a bibliography with _BibTeX_, then you'll have to run _LaTeX_ twice, then enter the following command:

    m472c:~ wilson$ bibtex test_bib

which will produce two files with the same name as your original _TeX_ file, but with the extensions _.bbl_ and _.blg_.  If you re-run _LaTeX_ again, you'll notice  you no longer receive a bunch of error messages that look like:
'' Package natbib Warning: Citation `shimada03a' on page 8 undefined on input line 799.''

However, it may not insert the bibliography into your paper after turning the _.dvi_ file into a PDF.  A more detailed explanation of bibliography styles, setup, structure, and formatting can be found at:  

* [BibTeX Guide](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/bibtex_guide.pdf)
* [Bibentries Guide](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/bibentries.pdf)
* [.bst file Guide](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/bibtex_fileformats_bst-files.pdf)

Each of these files contains detailed explanations and examples of how to set up a useful bibliography. 

### Making a .bib file

An example _.bib_ file can be found at:  

* [my_bib_maker.bib](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/ba95ec84261f866d11bb9ed7be3bfeb53558282e/my_bib_maker.bib)

and examples of how to use and/or make them can be found at:

* The Bibtex guide:
  * [BibTeX Guide](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/bibtex_guide.pdf)
* Bibtex entries:
  * [Bibentries Guide](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/bibentries.pdf)
* Bibtex file formats and _Bst_ files:
  * [.bst file Guide](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/bibtex_fileformats_bst-files.pdf)

To use this file (_my_bib_maker.bib_) _appropriately_, recall the example (I only cite some of the _A_'s to avoid boring people to tears) which I saved as **test_bib.tex**:  

* [Test TeX file](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/test_bib.tex)

which will produce the following bibliography as a _.bbl_ file:  

* [Test .bbl File](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/test_bib.bbl)

after the following commands:

    latex test_bib
    latex test_bib
    bibtex test_bib

the output will be a _.bbl_ file that contains the following:

    \begin{thebibliography}{6}
    \providecommand{\natexlab}[1]{#1}
    \providecommand{\url}[1]{\texttt{#1}}
    \expandafter\ifx\csname urlstyle\endcsname\relax
      \providecommand{\doi}[1]{doi: #1}\else
      \providecommand{\doi}{doi: \begingroup \urlstyle{rm}\Url}\fi
    
    \bibitem[{Akimoto} and {Winske}(1985)]{akimoto85b}
    K.~{Akimoto} and D.~{Winske}.
    \newblock {Ion-acoustic-like waves excited by the reflected ions at the earth's
      bow shock}.
    \newblock \emph{J. Geophys. Res.}, 90:\penalty0 12095--+, Dec. 1985.
    \newblock \doi{10.1029/JA090iA12p12095}.
    
    \bibitem[{Akimoto} and {Winske}(1989)]{akimoto89a}
    K.~{Akimoto} and D.~{Winske}.
    \newblock {Nonlinear generation of whistler waves by an ion beam}.
    \newblock \emph{J. Geophys. Res.}, 94:\penalty0 17259--17265, Dec. 1989.
    \newblock \doi{10.1029/JA094iA12p17259}.
    
    \bibitem[{Akimoto} et~al.(1985){Akimoto}, {Papadopoulos}, and
      {Winske}]{akimoto85a}
    K.~{Akimoto}, K.~{Papadopoulos}, and D.~{Winske}.
    \newblock {Ion-acoustic instabilities driven by an ion velocity ring}.
    \newblock \emph{J. Plasma Phys.}, 34:\penalty0 467--479, Dec. 1985.
    
    \bibitem[{Akimoto} et~al.(1987){Akimoto}, {Gary}, and {Omidi}]{akimoto87a}
    K.~{Akimoto}, S.~P. {Gary}, and N.~{Omidi}.
    \newblock {Electron/ion whistler instabilities and magnetic noise bursts}.
    \newblock \emph{J. Geophys. Res.}, 92:\penalty0 11209--11214, Oct. 1987.
    \newblock \doi{10.1029/JA092iA10p11209}.
    
    \bibitem[{Akimoto} et~al.(1991){Akimoto}, {Winske}, {Onsager}, {Thomsen}, and
      {Gary}]{akimoto91a}
    K.~{Akimoto}, D.~{Winske}, T.~G. {Onsager}, M.~F. {Thomsen}, and S.~P. {Gary}.
    \newblock {Steepening of parallel propagating hydromagnetic waves into magnetic
      pulsations - A simulation study}.
    \newblock \emph{J. Geophys. Res.}, 96:\penalty0 17599--+, Oct. 1991.
    \newblock \doi{10.1029/91JA01603}.
    
    \bibitem[{Akimoto} et~al.(1993){Akimoto}, {Winske}, {Gary}, and
      {Thomsen}]{akimoto93a}
    K.~{Akimoto}, D.~{Winske}, S.~P. {Gary}, and M.~F. {Thomsen}.
    \newblock {Nonlinear evolution of electromagnetic ion beam instabilities}.
    \newblock \emph{J. Geophys. Res.}, 98:\penalty0 1419--1433, Feb. 1993.
    \newblock \doi{10.1029/92JA02345}.
    
    \end{thebibliography}

After this _.bbl_ file is created, you can do one of two things:  (1) run latex again or (2) copy the contents of the _.bbl_ file back into the original document before **\bibliography{my_bib_maker}** and then comment out **\bibliography{my_bib_maker}** and **\bibliographystyle{[style]}** commands((Note:  [style] can be an assortment of different _.sty_ files.  For a list, visit the websites listed above.)).  If the **\pdfoutput=1** is not set((If this is set, then the call to **dvipdf** is not necessary)) in your preamble then type:

    latex test_bib
    latex test_bib
    dvipdf test_bib

from the command prompt and the result should look like:  

* [Test Bib PDF File](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/test_bib.pdf)

## General Math Typesetting Tricks/Tips

A general set of mathematical formulae and typesetting tricks/tips can be found at:

* [Short Math Syntax Guide](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/short-math-guide.pdf)
* [Symbols](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/symbols.pdf)

and their practical use is shown in the following two files:

* [My Math Tricks TeX File](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/4d278335ce6887e2d446a7c52989a05be740d5f7/general_math_tricks.tex)
* [My Math Tricks PDF File](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/4d278335ce6887e2d446a7c52989a05be740d5f7/general_math_tricks.pdf)

## Referencing Footnote Tricks/Tips

An example of how to reference a footnote can be found at:

* [My Footnote Reference TeX File](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/reference_footnotes.tex)
* [My Footnote Reference PDF File](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/reference_footnotes.pdf)

## Useful Preamble Examples/Tricks/Tips

A _LaTeX_ file with examples of various preamble commands/packages can be found at:

* [My Useful Examples: TeX File](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/useful_examples.tex)
* [My Useful Examples: PDF File](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/useful_examples.pdf)
* [My Useful Examples: EPS Figure File](https://github.com/lynnbwilsoniii/wiki_files_movies/blob/61d118342e7d180906f2d64d0dcd7bd455a3e9dc/NonlinearWaveSteepening.eps)
