### Work process
* We will use the Agile software development methodology called SCRUM
* For interaction with the customer regarding our solution to the task we will be using the mock-ups that can be found on [here](https://projects.invisionapp.com/share/DW88TFP98#/screens/180448294).
* We will have 2-weeks sprints. At the end of each sprint we will do a demo with our client to show our progress in the past sprint and get his feedback on it before planning the next sprint. This way we can be able to take the client's input and make adjustments when necessary.

### Development methodology: 
* **Test Driven Development** - Strict adherence to TDD in creating this platform. We believe this is the best technique to eliminate bugs (that might occur in production) early during the development phase.
* **Code Review** - The idea will be that before any branch is merged in a pull request is created and the pull request has to be reviewed by everyone before it can be merged into development. If there are comments about the pull request then those comments will have to be addressed and marked as solved before the said branch can be merged.
* **Code Coverage** - We will be using the **codecov** service for our platform. This will enable us know the extent to which our unit tests cover or code base.
* **Validation** - DevOps team will be in charge of validating all functions when pushed to live i.e. they will serve as QA team also.
* **Continuous Integration** - We will be using **TravisCI** and **CircleCI** as our major CI platforms. The badges displaying build status can be found in the Readme section of our repository root folder.   
* **Branch Merging and Pull request** - The SCRUM master will restrict access to the master branch. Master branch will only be updated from the development branch by the scrum master. The master branch will be deployed live (production) and development branch will be our staging (test) environment. 