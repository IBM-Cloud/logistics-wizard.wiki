## Development

Just as our demo system is modular, so is our development process. Each application's source code is maintained in its own separate repository and updated on an independent, yet coordinated, basis.

![github_repo](https://raw.githubusercontent.com/IBM-Bluemix/logistics-wizard/master/.github/img/github_repo.png)

When a developer picks up an issue, they assign it to themselves and move it to the 'In Progress' column. Depending on the scope and nature of the task, they either check out a local copy of the `dev` branch or [create a new feature branch](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging).

Developers use any text editor they are comfortable with to make their changes locally. We use [PyCharm](https://www.jetbrains.com/pycharm/) for controller updates and [SublimeText](https://www.sublimetext.com/) or [Visual Studio Code](https://code.visualstudio.com/b) for JavaScript/Node.js apps. We also make use of [Postman](https://www.getpostman.com/) and its collections for testing REST APIs.

![postman](https://raw.githubusercontent.com/IBM-Bluemix/logistics-wizard/master/.github/img/postman.png)

When the changes are complete, each developer must make sure that the code still passes all [unit tests](http://martinfowler.com/bliki/UnitTest.html) locally. If new unit tests are appropriate, the developer must create them and make sure they pass, as well. It is essential that each developer ensure that their changes are non-breaking.

If all tests pass, the issue can finally be moved to 'Pending Review'. Another developer then gives the code changes a look over and gives a thumbs up before they are pushed or mergeed into the `dev` branch. Once `dev` is updated, [Travis CI](https://travis-ci.org/IBM-Bluemix/logistics-wizard/branches) runs a build and ensures all tests pass on their servers. If the Travis build exits successfully, the issue can be closed.

![travis_log](https://raw.githubusercontent.com/IBM-Bluemix/logistics-wizard/master/.github/img/travis_log.png)

**Note**: As the controller service depends on the other modules, we must use local instances of the other apps to run isolated unit tests. To do this we leverage [submodules in git](https://git-scm.com/book/en/v2/Git-Tools-Submodules) so we can maintain a reference to a consistent version of the dependent ap during development and testing.

[Next Step: Deploy](./Deploy)

### Tools

- [GitHub](https://github.com/join)
- [Travis CI](https://travis-ci.com/)
- [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop)
- Text Editors
  - [PyCharm](https://www.jetbrains.com/pycharm/download/)
  - [SublimetText](https://www.sublimetext.com/3)
  - [Visual Studio Code](https://code.visualstudio.com/download)