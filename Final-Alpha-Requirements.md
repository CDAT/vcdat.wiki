## From December Release Meeting
* Clear button to work
  * James & Dan
  * Front and Back end now working as expected
* Opening more than .nc file extensions
  * Matthew
  * PR merged & works as expected. Needs a visual queue when a file un-openable by CDMS (i.e. .docx)
* Python Crashing
  * Dan - PRs excepted and working as expected, just make sure to build with nightlies 
* 3d plots that require two variables
  * Matthew & James & Dan
  * **Still Missing**
* Resize Bug (if cell size changes, plot does not redraw to fit new cell size)
  * Dan

## From January (Yesterday) Release Meeting
* empty cell should always show its configuration (currently only shows on hover)
* selected non empty cells should show there configuration in the Inspector
* more info tab in the file explore needs data returned from vcs-js
* Testing Guide for manually browser test required before PR
* coverage testing requirements
* Rebuild ESGF-DEV to VCDAT-DEV and build a Jenkins testing server
* Quick Start Documentation Guide