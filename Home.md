vCDAT is a part of [CDAT](https://github.com/UV-CDAT). You can install the full CDAT package by following the [CDAT installation guide](https://github.com/UV-CDAT/uvcdat/wiki/Install-using-Anaconda).

If you would like to install vCDAT by itself, choose one of the guides below.
* [Install Instructions Users](https://github.com/UV-CDAT/vcdat/wiki/User-Installation)
* [Install Instructions Developers](https://github.com/UV-CDAT/vcdat/wiki/developer-deployment)

---

Process
  1. Create a fork of vCDAT and clone it.
  2. Add a remote named _upstream_ that points to the main repo at `https://github.com/UV-CDAT/vcdat`
  3. Checkout the master branch and run `git fetch upstream` followed by `git rebase upstream/master` if fetch found any updates
  4. You master branch is now synced. Make a new branch for your feature. `git checkout -b my_feature_branch`
  5. Pull Request (with tests)
     * __Before making a pull request, run through the [Manual Tests](https://github.com/UV-CDAT/vcdat/wiki/Manual-Testing-Procedure) and confirm that no bugs were introduced__
  6. Testing: [Travis](https://travis-ci.com)
  7. If the Travis tests pass, someone other than yourself needs to review your code to assure that the [coding guidlines](https://github.com/UV-CDAT/vcdat/wiki/Coding-Guidelines) were followed.
  8. After testing and review, the Pull Request is accepted and merged into master. Start again from step 3.

---

Stack:
* [React](https://facebook.github.io/react/)
* [Redux](https://redux.js.org/)
* [Flask](http://flask.pocoo.org)
* [SQLAlchemy](http://www.sqlalchemy.org)
* [Gunicorn](http://gunicorn.org)

---

Testing:

Instructions on how to install and set up KARMA + MOCHA + TRAVIS
* [Karma - Mocha - Travis](https://github.com/pawpepe/testingTools-/wiki)
* [Mocha](https://github.com/pawpepe/testingTools-/wiki/Mocha)

Detailed information about how to write tests for the frontend can be found [here](https://github.com/UV-CDAT/vcdat/blob/master/frontend/test/mocha/README.md).

---

Plotting Libraries:
* [d3](https://d3js.org)
* [Canvas](http://canvasjs.com)
* [VTK](https://kitware.github.io/vtk-js/)
* [VCS](http://uvcdat.llnl.gov/documentation/vcs/vcs.html)
* [matplotlib](http://matplotlib.org)

---

Reading:
* [JavaScript: The Good Parts](http://shop.oreilly.com/product/9780596517748.do)

LGTM https://github.com/integrations/lgtm