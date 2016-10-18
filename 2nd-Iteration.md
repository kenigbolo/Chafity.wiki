### Corrections from the 1st iteration
___We have added more Functional Requirements and linked them with different Use Cases (that also have been updated) , so all activities that can be done in the website are firmly established and explained.___


### Application.
The functionality in the application covers at least one of the core use cases (peripheral use cases such as login/logout do not count towards being core use cases). The provided functionality is tested and works. User can access the delivered functionality and test it's behaviour with minimal additional assistance. The provided functionality is either bug-free or known bugs (which must not block the testing of the functionality) are registered in the issue tracker. The functionality provided by the system reflects what is indicated in the release notes.
___All use cases are working in the half-complete build right now, but they are working with different bugs, please check the issue tracker.___

### Build process and deployment 
The procedure for building the application is simple. Ideally it should be just a matter of running a script. If additional steps are needed to build the application, they should be clearly explained and easy to follow. If the application requires deployment, it should also be very simple to deploy the application.

_The product can be activated on any machine, by cloning or downloading the [GitHub repository](https://github.com/kenigbolo/Chafity.git). There is a 'README.md' file that is a tutorial of how to launch the platform using the command line._

## Continuous Integration. 
There is a CI environment present. There is a trace that the CI processes have been running for at least a week. The environment at minimum monitors the VCS in use, checks out the new code, builds it and deploys the application on a server (if applicable) or makes the executable file available somewhere where customer and course organiser can access it. In case of the errors it reports the errors to the team.

_Different CI environments have been used. [TravisCI](https://travis-ci.org/kenigbolo/Chafity/) and [CircleCI](https://circleci.com/gh/kenigbolo/Chafity)_

### Detailed requirements. 
At least 75% of the requirements identified and marked as in the scope of the work delivered at the end of the course are detailed in selected form (for example in use cases). Detailed requirements are in individual wiki pages/documents. Detailed requirements are accessible from the overall requirements list.

### UI wireframes/mockups.
Application UI is prototyped using wireframes or mockups and the detailed requirements contain are linked to the corresponding UI screens.

### Scope. 
The tasks are estimated and the estimates are synchronised with customer. The project plan indicates what tasks are delivered in the subsequent iterations. There is a clear picture of what will be ready after the course.

___Issues that need to be fixed and the tasks that need to finished before the 3rd iteration:___

1. [Syncronization with Telia](https://github.com/kenigbolo/Chafity/issues/38)

2. [Polishing the design](https://github.com/kenigbolo/Chafity/issues/39)

3. [Payment workflow improvement](https://github.com/kenigbolo/Chafity/issues/40)

4. [Improve database file](https://github.com/kenigbolo/Chafity/issues/52)

### Release notes. Release notes for the iteration are present.
Reading the release notes gives an overview what features of the system are supported by the released version of the system and is thus input for the acceptance testing by the customer&course organizer. If delivered functionality contains known bugs, those issues are highlighted in release notes.
[Release version with notes](https://github.com/kenigbolo/Chafity/releases/tag/v0.2)

### Collaboration infrastructure is in use. 
There are traces in the collaboration and development infrastructure about the work done. Namely:
The version control system being used regularly and by several or preferably all team members. Commits are linked to a task registered in the issue tracker. The released version is tagged.
    Requirements in wiki or other documents are updated regularly. Minutes of meetings with customers are recorded. Changes in the requirements are recorded, if such changes have occurred.
    The issue tracking system is used regularly and kept up-to-date. The completed issues are marked as such. New     issues being added when required and assigned to project team members. Issues are linked to a detailed requirement (whenever this link makes sense). The set of issues is complete relative to the current snapshot of the requirements. The issues/tasks are at an adequate level of granularity. All issues are assigned to a team members. All issues have a deadline.

### Know bugs 
+ User dashboard buttons disappear after being clicked once
+ A user should be able to reply to sent messages also
+ After paying if the user tries to reload the page he/she will have to pay again which is wrong
+ Search function required first name or last name in full for it to work, the other Hack is to do chafity/users to see all the users at once.