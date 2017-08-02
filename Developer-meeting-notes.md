### Date
#### vCDAT Weekly Meeting
**Present**
**Demos**
**Reports**
**ToDo**

---

### 8/2/17
#### vCDAT Weekly Meeting
**Present**
* Matthew H, Matthew M, Dan, Dean, James, Aashish

**Demos**
* Dan - no vtk-web / with vtk-web
* Matthew M - color options

**Reports**
* Dan - vtk-web integrated, PR submitted, vtk will not open second window in next release
* Matthew M - 
* Matthew H - 

**ToDo**
* Matthew H - Merge Dan and Matthew M's PRs, create CSS issue for Matthew M
* Matthew M - Clean up CSS to use Theme

---
###
 7/26/17
#### vCDAT Weekly Meeting

**Present**
* Matthew H, Dean, Aashish, Dan, Matthew M, Charles

**Demos**
* Matthew H - Plots wo/ mesalib
* Matthew M - New File Explorer

**Reports**
* Matthew H - removed mesa lib started Variable selector
* Matthew M - Finished file selector
* Dan - rolled back vcs.js to use vtk-js

**ToDo**
* Matthew H - switch to bootswatch.com / spacelab (short term fix)
            - set up meeting for code review
            - assign Matthew M Variable selector
* Matthew M - File Explorer part two
* Dan - vtk-web vcs.js PR for before next meeting

---

### 7/19/17
#### vCDAT Weekly Meeting

**Present**
* Matthew H, Dean, James, Charles, Dan, Matthew M, Aashish

**Demos**
* Dean - UV-CDAT
* Matthew H - vCDAT
* Aashish - GeoNoteBook
* Matthew M - Girder
* Dan - vcs.js roll back, mesalib vs openGL

**Reports**
* Matthew H - Changed build to use nightly builds. Working on Data Selecter
* Aashish - Thinks Girder would be helpful
* Matthew M - vCDAT is installed now
* Dan - Ran some tests, vtk-web will have benefits but not speed up. OpenGL instead of Mesa testing.

**ToDo**
* Matthew H - openGL2
* Dan - vtk-web / vcs.js
* Matthew M - Start reviewing and take over file select / open for variables 
* James - Review deploy instructions, deploy and report
* Aashish - Can we use and is Girder useful.

---

### 7/12/17
#### vCDAT Weekly Meeting

**Present**
* Matthew H, Charles, Dean, Dan, Matthew M, Aashish

**Reports**
* Matthew H.
  * vCDAT building / Releasing (behind)
* Matthew M.
  * Working on developer deployment
* Dan
  * VCS.js and VTK-Web roll back and review
  
**ToDo**
* Development needs build with uvcdat nightly
* mesalib: much better now (get newest version)
* Matthew H will write Ubuntu developer setup instructions
* Matthew H and Dean will demo vCDAT and UV-CDAT
* Everyone needs to join Webex next week

---

### 7/5/17
#### Kitware Roadmap Meeting

* Dean, Matthew H, Aashish, Dan, Matthew M

* Kitware will put VTKWeb back in as app backend
* Kitware will look to remove mesalib for local builds
* once vcs moves to openGL2 free upgrade
* Dan and Aashish will continue backend development
* Matthew H and Matthew M will continue frontend development
* Will continue with React
* Matthew H updated all the Repo Projects, Issues, Road Map, and wiki
* Matthew H will send out calendar invites for every Wednesday Meeting
* Matthew H sent all the important links to the group also seen [here](https://github.com/UV-CDAT/vcdat/wiki/Important-Links)

---

### 7/5/17
#### DOE Demo Planning Meeting

* Dean, Matthew, Jason, Jerry

Order of Demo

* Dean - uv-cdat gui
* Matthew -vcdat
* Jason - CWT

---


### 5/23/17
#### ToDo / Create Issues

* splash screen loads in title (with conda and versions info)

### Templates

* interactive template editor (react) - default to start
* image locked, data scroll
* Headers for the table (sortable)
* tool tips (hovers) for input boxes
* image load should not be on delete...
* grey out non changeable ones
* on save give a new name
* load in custome templates

### Editors
##### Box fill
* levels (range) should be a range (1 - 50)
* load in custome box files.

### Back end
* capture all python calls with data and save to file.
* add button to images to bring up said script

### State
* Save state front end

### Data box
* Make select data better
* sub select variable range
* re order axis
* def -> do math
* show header file with .nc meta data

### Priorities
* Show Matthew how to bulid and ship vcat to conda
* data editor
* box fill editor
  * isoline
  * isofill
  * meshfill
  * vector

---

### 6/29/16
* Present: 
  * Matthew H, Sam F, Dean W, Val, Charles D, Sterling B, Anna P, Edward B, Joh B, Aashish
* Recap
  * Jon: showed vcs.js
  * Anna, Ed: talked about testing frameworks
  * Sam: talked about vCDAT
* ToDO
  * Jons vcs.js demo and move to UV-CDAT
  * Matthew Clean up CDATWeb and merge CDATWeb_2.0 to master
  * LLNL Team vCDAT development 