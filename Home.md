Welcome to the OU-SUPPS wiki!

In due course, we will start creating some documentation for this project.

## Available class files

Currently, this repository provides three class files:  
* `ouexam.cls` for exam papers and their solutions  
* `ouab.cls` for assignment booklets (TMAs and CMAs)  
* `outn.cls` for tutor notes and samples solutions (this is in beta: some features not yet available)
* `ouicma.cls` for paper-based icma files (e.g. for offender learners)

## Getting started: what to download

To get started with one of these, download the following into your working folder (i.e. where you plan to save your files):
* The appropriate class file (see above)
* The corresponding template tex file (e.g. `abtemplate.tex` for the `ouab.cls` class file)
* The two logo files: download both the .eps and .pdf versions. We switched to use the new OU logo in early April 2016, so if you have previously used these class files, then you should download the new ones.

The reason for downloading both logo files is that while you may be happy using `pdflatex` to compile your document (which will use the PDF version only), the DPU/LTS need to use the EPS version for the final production process (for good reasons related to embedding fonts suitable for the printers).

Additionally, you might want to download the compiled pdf versions of the template files, which can be found in the `template PDFs` subfolder.

## Getting started: compile it first

Once you've saves your files where you want, open the template tex file in your usual latex editor, and compile it using `pdflatex`. The template file should compile at this stage without errors or warnings, but you may need to compile it twice to ensure everything looks correct (various packages require this).

If that all works, then you are ready to start editing. Regrettably, there is currently no documentation for the files, but the template tex files contain some comments to help to get going: the system is designed to be self-explanatory.

## Problems? Missing features?

Please report issues to Robert Brignall.

If you have a requirement specific to your module (or to a small collection of modules), then you may need to find your own solution (but Robert is happy to help) -- remember that these class files use standard latex, so normal packages will work. [TeX.StackExchange](http://tex.stackexchange.com/) contains a wealth of expertise to help you.
