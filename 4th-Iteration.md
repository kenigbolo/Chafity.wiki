### ###Application. 

Again, the most important deliverable awarded with the most points. The functionality in the application covers all requirements defined by [functional](https://github.com/kenigbolo/Chafity/wiki/Functional-Requirements) and [non-functional](https://github.com/kenigbolo/Chafity/wiki/Non-Functional-Requirements) requirements. The provided functionality is tested and works. User can access the delivered functionality and test it's behaviour with minimal additional assistance. The functionality provided by the system reflects what is indicated in the release notes. Note that even though I am not grading requirements directly, I will still verify the correctness of the application via comparing the requirements and application, so I can only recommend to keep the requirements up to date.

###Build process 

[There is a documented procedure in place to build](https://github.com/kenigbolo/Chafity/blob/master/README.md) , deploy and test the application starting from a snapshot of the source code in the version control system. The procedure is reproducible. The build procedure is easy to use with minimal additional steps. The build process takes into account that in the build machine there could be a previous version of the application present.

###Automated tests

There are automated tests present. The tests verify application's core functionality. The tests must cover most of the core [use cases](https://github.com/kenigbolo/Chafity/wiki/Use-Cases). The tests are created in a reproducible way, most likely in a form of a build script. The tests can be run with minimal additional effort.

[**Manual Tests**](https://github.com/kenigbolo/Chafity/wiki/Manual-Tests)


###Verifying non-functional requirements'.

You demonstrate how you performed verification on at least two different non-functional requirements. On most applications I recommend to select the requirements from the performance and usability categories. If you decide to verify different aspects, I recommend to consult with me first.

* NFR7: Performance: Using JMeter I ran 1000 threads (aka users) with a ramp-up time of 1 second, these were the results:
![](http://i.imgur.com/puFjSVl.png)


In comparison I tested with the same parameters on www.google.com and these were the results.
![](http://i.imgur.com/OX29BJ2.png)

* NFR8: Compability:  The platform has been tested on the next website browsers and screen-shots were take that verify compability. [Google Chrome 31.0 and above](http://i.imgur.com/9BoxRgl.png), 
[Mozilla Firefox 30 and above](http://i.imgur.com/Qhl3kt5.png), 
[Internet Explorer 10 and above](http://i.imgur.com/gwdLr1T.png), 
[Opera 2013 and above](http://i.imgur.com/3j7lkUX.png),
[Microsoft Edge 21 and above](http://i.imgur.com/jt0FrJO.png), Safari 9.13 and abov



###Continuous Integration. 

There is a [CI environment](https://travis-ci.org/kenigbolo/Chafity/) present. There is a trace that the CI processes have been running for at least a week. The environment at minimum monitors the VCS in use, checks out the new code, builds it together, runs the automated tests and deploys the application on a server (if applicable) or makes the executable file available somewhere where customer and course organiser can access it. In case of the errors it reports the errors to the team.

Release notes. Release notes for the iteration are present. Reading the requirements gives input for testing the application - from the requirements it is clear what has been added or modified to the application since the last release and what bugs are fixed. If delivered functionality contains known bugs, those issues are highlighted in release notes.

[Response to the review.](https://github.com/kenigbolo/Chafity/wiki/Peer-review-response) 

Collaboration infrastructure is in use regularly; the requirements are the same as in previous iteration.





_Note: The work was divided well. Stephen wrote the back end part of the platform i.e implemented many different features. Fortunat wrote the front end part aka polished and improved the design and UI. They also corrected a lot of database bugs and other issues. Kevin and Kristjan did the peer-review of the project "Aken ajalukku". Kristjan did the code review and Kevin did the other parts like installation, acceptence and so on. Kristjan also wrote some additional manual tests. Kevin wrote most of the documentation regarding this iteration, linking different sites,using JMeter testing out functionalities, putting out the last release etc. _

_Note 2: Use cases and functional requirements were updated. Also the herokuapp site is up-to-date and running._