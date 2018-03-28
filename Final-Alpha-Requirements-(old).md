## From December Release Meeting
* ~Clear button to work~
  * _James & Dan_
  * Front and Back end now working as expected
* ~Python Crashing~
  * _Dan_
  * PRs accepted and working as expected, just make sure to build with nightlies 
* ~_Opening more than .nc file extensions_~
  * _Matthew_
  * PR merged & works as expected. ~Needs a visual queue when a file un-openable by CDMS (i.e. .docx)~
* Resize Bug (if cell size changes, plot does not redraw to fit new cell size)
  * _Dan_
  * kitware working on it
  * cell grid option changes will fire clear and redraw from the front end.
* plots that require two variables
  * _Matthew & James & Dan_
  * vcs function to return expected variables for GM
  * vcs-js takes on variable or a list
  * **Still Missing**
  * from vcs-js a function that takes a GM and returns a int (number of variables expected)
  * quick dirty, hardcode if needed
  * Current status:
    * Determination of what plots need two variables is hardcoded atm.
    * Plot inspector now provides a way to supply a second variable
    * Vector and Streamlines work right now. (3d temporarily broken due to an update)

## From January (Yesterday) Release Meeting
* Build not working as intended
* ~Empty cell should always show its configuration (currently only shows on hover)~
* ~Selected non empty cells should show there configuration in the Inspector~
* More info tab in the file explore needs data returned from vcs-js
* ~Testing Guide for manually browser test required before PR~
* ~Coverage testing requirements~
* Rebuild ESGF-DEV to VCDAT-DEV and build a Jenkins testing server
* ~Quick Start Documentation Guide~