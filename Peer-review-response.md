A peer review was conducted on Chafity by a different development team. The review points are marked as blockquote and the response is normal text:

>#### Code review
>* The code overally looks very Ruby-like so we could not find some real code
>* which does something more than authenticates the user or renders a view.
>* Sidenote: commit messages could be better.

The code doesn't look ruby-like, it is actually ruby which is why it was documented as a needed environment. The application is built using a ruby framework called ruby on rails which basically lets you write logic and display them in views. Code is written in both the controllers and models.

The commit messages are indeed very minimal and the team decided from now on to write more thorough commit messages that explain more.

>#### Installation test
>* There was no instructions to install Postgre and make a superuser.   We had
>* multiple problems with installing the required depencencies (rmagick), thus
>* only one of us managed to get the application locally working. We recommend
>* using Docker containers to avoid such environmental differences.

Indeed the instructions of making a superuser was missing but we have changed the readme file so the instruction are in place.

The usage of Docker containers is actually a pretty good idea and the team has started to work on implementing Docker as well.

>####  Acceptance test
>* Release notes offer very little information on what was done that iteration.
>* Use cases could be divided into smaller parts. At the moment, most
>* functionalities are covered with UC1.

The release notes aren't meant to be very thourough, the idea was that they only say what has been added to the platform and the notes reference the issues that were fixed for the iteration.
But noted, the next release will have more thourough notes i.e added features,eliminated issues and bugs and issues that have not yet been fixed aka may cause problems.

The note on UC1 is true and the use case has now been split into smaller use cases.

>We went through the functional requirements and reviewed functionality of the
>application.

Many of the requirements that the review team reviewed were either implemented like they were supposed to, or they were not implemented yet but now are featured, to see functional requirement work on the platform then check the 4th iteration document.
  

>In conclusion we would recommend spliting 'Call influencers' use case, because
>it holds a lot of activities. (Just so it would be easier to connect use cases
>with functionalities. Not that your way is wrong.) Maybe you could connect
>functional requirements more with the release notes - to show what was done
>that iteration.  You have a lot of issues, but only 3 of them were (noticably)
>connected with functional requirements.  But beside those suggestions, your
>wiki holds a lot of information about your project which is very positive.

The Chafity team would like to thank the review team for their notes, most suggestions were very helpful and made way for ideas that the dev-team would not have thinked about. Splitting use cases and linking them with requirements and release notes is indeed a necessity and we will definetly do that.