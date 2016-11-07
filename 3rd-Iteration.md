### Application. 
The functionality in the application covers all core [use cases](https://github.com/kenigbolo/Chafity/wiki/Use-Cases). The provided functionality is tested and works. [User can access the delivered functionality and test it's behaviour with minimal additional assistance.](http://chafity.herokuapp.com/) The provided functionality is either bug-free or known bugs (which must not block the testing of the functionality) are registered in the [issue tracker](https://github.com/kenigbolo/Chafity/issues). The functionality provided by the system reflects what is indicated in the [release notes](https://github.com/kenigbolo/Chafity/releases).

### Build process 
[There is a documented procedure in place to build](https://github.com/kenigbolo/Chafity/blob/master/README.md) , deploy and test the application starting from a snapshot of the source code in the version control system. The procedure is reproducible. The build procedure is easy to use with minimal additional steps. The build process takes into account that in the build machine there could be a previous version of the application present. The one who builds must take into account that building a platform in Ruby is not as easy as it would be in Java, where you only have to create a script.

### Automated tests 
There are automated tests present. The tests verify application's core functionality. The tests must cover at least two core use cases. The tests are created in a reproducible way, most likely in a form of a build script. The tests can be run with minimal additional effort.
_we have implemented Ruby's own automatic test systems. For UI tests we are using [Cucumber](https://cucumber.io/) that mainly work with [features and flows](https://github.com/kenigbolo/Chafity/tree/master/features).

For Unit tests we are using [Rspec](http://rspec.info/) that mainly deals with the [database](https://github.com/kenigbolo/Chafity/tree/master/spec).

### Continuous Integration. 
There is a CI environment present. There is a trace that the CI processes have been running throughout the iteration. Since the last iteration, we have removed [CircleCI](https://circleci.com/gh/kenigbolo/Chafity) so the only CI environment that we use is [TravisCI](https://travis-ci.org/kenigbolo/Chafity/).

### Requirements. 
All requirements are identified, those completed during the course are all in their final form. Detailed requirements are in individual wiki pages/documents. Detailed requirements are accessible from the overall requirements list. Requirements dealing with UI interactions are complemented with [UI prototype](https://projects.invisionapp.com/share/MP8ZY3XYR#/197959929_01-Home). Check out our [functional requirements](https://github.com/kenigbolo/Chafity/wiki/Functional-Requirements).

### Scope. 
There is a clear picture of what will be ready after the course finishes. The tasks for the last iteration are planned and assigned in the issue tracker. The issues that we will deal with for the 4th iteration:

1. [Add email confirmation link](https://github.com/kenigbolo/Chafity/issues/70)

2. [Welcome email automation](https://github.com/kenigbolo/Chafity/issues/71)

3. [Payment confirmation by email](https://github.com/kenigbolo/Chafity/issues/72)

4. [User can suggest charities](https://github.com/kenigbolo/Chafity/issues/73)

5. [Add Telia integration](https://github.com/kenigbolo/Chafity/issues/75)


### Release notes.
 Release notes for the iteration are present. Reading the requirements gives input for testing the application - from the requirements it is clear what has been added or modified to the application since the last release and what bugs are fixed. If delivered functionality contains known bugs, those issues are highlighted in release notes.

### Collaboration infrastructure is in use on a regular basis (not just activity a few days before the deadlines). There are traces in the collaboration and development infrastructure about the work done. Namely:

### The version control system being used regularly and by all several team members. Commits are linked to a task registered in the issue tracker. The released version is tagged.

Requirements in wiki or other documents are maintained and up-to-date on a regular basis. Minutes of meetings with customers are recorded. Changes in the requirements are being recorded, if such changes have occurred.
The issue tracking system is used regularly and kept up-to-date. The completed issues are marked as such (when they are completed and not "in batch" towards the end of the iteration). New issues being added when they arise and assigned to project team members. Issues are linked to a detailed requirement (whenever this link makes sense). The set of issues is complete relative to the current snapshot of the requirements. The issues/tasks are at an adequate level of granularity. All issues are assigned to a team member. All issues have a deadline.
