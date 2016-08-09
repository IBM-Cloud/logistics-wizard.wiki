## Deployment

When we decide to cut a release, we first make sure that the `dev` branch is in a stable state. From there, we merge the changes made in `dev` to the `master` branch. This process is the same as merging feature branches back into the `dev` branch just as in the [development phase](./Develop). However, be careful not to perform a [squash and merge](https://help.github.com/articles/about-pull-request-merge-squashing/), as this will result in different commit histories and will throw your branches completely out of sync.

**Note**: After you merge with `master`, the `dev` branch will be one commit behind. Since your main branches should _always_ be even after cutting a release, the best thing to do here is to [rebase `dev` onto the latest version of `master`](https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request) at some point before your next release.

When changes in `master` occur, they are automatically picked up by our [DevOps Toolchain](https://www.ibm.com/devops/method/toolchains/toolchains_getting_started). This particular toolchain is a copy of the [Logistics Wizard Toolchain template](https://github.com/ibm-bluemix/logistics-wizard-toolchain).

![toolchain_pipeline](https://raw.githubusercontent.com/IBM-Bluemix/logistics-wizard/master/.github/img/toolchain_pipeline.png)

The triggered pipeline runs a series of tests before the app is deployed into production. First, the unit tests are rerun on the same infrastructure it will run on in prod. If they successfully complete, we send coverage reports to [Coveralls.io](https://coveralls.io/github/IBM-Bluemix/logistics-wizard?branch=master) to make sure we are consistently creating tests that keep up with our expanding code base. 

![coveralls](https://raw.githubusercontent.com/IBM-Bluemix/logistics-wizard/master/.github/img/coveralls.png)

If all these tests check out, we initiate a [blue-green deployment](https://docs.cloudfoundry.org/devguide/deploy-apps/blue-green.html) to production. This allows us to swap out our old running application for the new version with zero downtime, a crucial feature for production applications.

![app_details](https://raw.githubusercontent.com/IBM-Bluemix/logistics-wizard/master/.github/img/app_details.png)

And just like that, we have our solutions running in production!

### Tools

- [Bluemix](http://ibm.biz/logistics-wizard-signup)
- [GitHub](https://github.com/join)
- [Travis CI](https://travis-ci.com/)
- [Coveralls](https://coveralls.io/)
- [DevOps Toolchain](https://new-console.ng.bluemix.net/devops/)