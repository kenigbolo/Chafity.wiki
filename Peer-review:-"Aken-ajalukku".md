## Peer review of the ["Aken ajalukku"](https://github.com/rasmussaks/aken-ajalukku) projekt

Kevin and Kristjan conducted the review of the project of "Aken ajalukku". All of its information is available from the repositories wiki. Shortly put, the purpose of the project is:
> Aken Ajalukku is an Android application targeted at tourists and/or students.
>The application helps tourists experience historic events in 90’s Estonia by showing information and videos at pre->determined historic locations in Tallinn and Tartu. The videos are all shot in these locations and therefore the user can >relive the historic event.

Our review is divided using three points:
* Code review
* Installation test
* Acceptance test

### Code review

### Installation test
The team downloaded the project and made it run correctly on Android Studio with both the virtual emulator and with a normal mobile phone as well. The problems that we faced.

* The application did not finish building correctly straight away. The problem came from Android Studio itself, turns out that my IDE is not the latest version. Updating Android Studio from 2.1.8 to 2.2.2 fixed the issue.

Suggestion: _In the build instruction please specify that the Android Studio version must be atleast 2.2_

* Running the app from Android Studio with a normal mobile phone did not work right away because the default Google Maps API key can't work with a new device. Once again, after talking to the main developer of the product he added my devices API key to the product so after 5-10 minutes of tweaking the product ran smoothly on my device.
Other then that little issue there were not problems building the product.

### Acceptance test
After analysing the functional requirements/use cases/project vision and reading the latest release version notes, it was clear that the product is only half-finished so the review-team only analysed the release notes to see if they are true aka if everything that is supposed to work, does work.

**[Release notes](https://github.com/rasmussaks/aken-ajalukku/releases)**
* Map with fake locations and data _-True_

_Suggestion: Look into maybe making the GPS work without internet, right now it seems that the product cannot find the real-time location of the device without a internet connection._

* User can tap on the download button on top of the detailed view to download data about the PoI _-True_
* User can access the settings menu _-True_
* User can start a journey from the detailed journey view _-True_
* When the app is not in the foreground, the user will receive notifications about nearby PoIs _-True_
* User can disable notifications from the settings menu _-True, but with a small bug_

_When trying to change the "Notification" setting from on to off or the other way around then the app **crashes** and restarts. The Notification change is implemented, but the crash seems odd, the review-team suggests to look into "Android Studio Notifications"

The "While on journey" and "While not on journey" subcategories also talk about functions that are implemented and after testing the product, it turned out that all the functions that were talked about indeed work.

**Known bugs/missing features**
* The design hasn't been implemented

Indeed true and is the first thing that we noticed: the front-end part aka the map is very simple and is minimaly similar to the [mock-up](https://projects.invisionapp.com/share/N68MZ2RA9#/195273178_Main_Map). The dev-team told me that front-end is not a priority and later can be improved quite simply within Google Maps own API.
* The download button doesn't actually do anything

True, pressing the button only shows a hard-coded message of "Downloading 1%". The dev-team told me that the download function will come eventually.
* The following settings do not work: Wi-Fi only downloads,Language,Reset tutorial,Clear app data

True, I understood that the functions that are assosciated with these settings will come soon anyway, so that is good.
* Tests in CI fail, see more: Continuous Integration

Indeed, after looking through all earlier commits, the first thing I noticed is that basically no tests pass. By talking to the dev-team, I found out that the "Aken ajalukku" product is using Greenhouse CI for continous integration. Greenhouse is quite new and I have heard that other platforms using it's CI also have issues, mainly the same issue of not getting positive tests. 

The review-team conducted automated tests using Gradles own system and everything was running and passing 100%. The dev-team also showed me pictures that proved that they indeed have Greenhouse tests running, but they just all fail because of Greenhouses own buggy product.

### In conclusion

After thorough investigation of the code, features and design of the product the review-team concluded that the product in its current state is quite good and should be pretty succesfull once the small issues are dealt with and the missing features are also implimented. The review-team was impressed that the video player function already works a 100% and that the release .apk file makes the product run right away. Thumbs up for the dev-team for being always available for questions about the product.

