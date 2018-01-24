## From December Release Meeting
* Clear button to work
  * _James & Dan_
  * Front and Back end now working as expected
* Opening more than .nc file extensions
  * _Matthew_
  * PR merged & works as expected. Needs a visual queue when a file un-openable by CDMS (i.e. .docx)
* Python Crashing
  * _Dan_
  * PRs excepted and working as expected, just make sure to build with nightlies 
* 3d plots that require two variables
  * _Matthew & James & Dan_
  * **Still Missing**
* Resize Bug (if cell size changes, plot does not redraw to fit new cell size)
  * _Dan_
  * **Still Missing**

## From January (Yesterday) Release Meeting
* Build not working as intended
* Empty cell should always show its configuration (currently only shows on hover)
* Selected non empty cells should show there configuration in the Inspector
* More info tab in the file explore needs data returned from vcs-js
* Testing Guide for manually browser test required before PR
* Coverage testing requirements
* Rebuild ESGF-DEV to VCDAT-DEV and build a Jenkins testing server
* Quick Start Documentation Guide