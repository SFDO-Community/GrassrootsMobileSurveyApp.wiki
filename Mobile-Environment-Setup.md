* [Installation](#installation)
* [Initial Setup in the Mobile App](#initial-setup-in-the-mobile-app)

## Installation

### For Android users
Go to [Release page](https://github.com/SFDO-Community-Sprints/GrassRootsMobileSurveyApp/releases) with your mobile phone. Expand **Assets** section of the latest version and download the `.apk` file. Then install it in your Android device.

![Release page](https://user-images.githubusercontent.com/1404346/126900920-2a761ddf-b8f9-4048-8835-364b7a5dddb2.png)

### For iOS users
Currently there's some technical steps to use the mobile app in iOS devices. See [Development Environment Setup](./Development-Environment-Setup).

## Initial Setup in the Mobile App
As described in [Architecture Overview](./Architecture-Overview) page, the mobile app will connect to the [Heroku app you created](https://github.com/SFDO-Community-Sprints/GrassRootsMobileSurveyApp/wiki/Heroku-Initial-Setup). So you need to make the mobile app recognize the URL of the Heroku app. 

Tap the gear icon on the right top of the login screen. Then enter the name of your Heroku app. For example, if the URL of your Heroku app is `https://fast-shore-12345.herokuapp.com`, enter `fast-shore-12345`.

![Login Setting](https://user-images.githubusercontent.com/1404346/121470968-e7ec6100-c9f9-11eb-8694-0c69b74575f7.png)

Save and back to the login screen. Now the mobile app is ready to use!