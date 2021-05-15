* [Prerequisite](#prerequisite)
* [Setup](#setup)
* [Run the app](#run-the-app)

## Prerequisite
* Complete [Salesforce Initial Setup](./Salesforce-Initial-Setup) and [Heroku Initial Setup](./Heroku-Initial-Setup).
* Go to https://expo.io/ and sign up. Then download Expo client in your [iOS](https://apps.apple.com/jp/app/expo-client/id982107779)/[Android]( https://play.google.com/store/apps/details?id=host.exp.exponent) device.

## Setup
### 1. Install git (for Windows)
https://gitforwindows.org/

### 2. Install node.js
https://nodejs.org/en/

### 3. Install yarn
https://classic.yarnpkg.com/en/docs/install

### 4. Install expo-cli
```
yarn add global expo-cli
```

### 5. Clone the repository
```
git clone https://github.com/SFDO-Community-Sprints/GrassRootsSurveyMobileApp.git
```

### 6. Install plugins
On the mobile app directory, run the following command.

```
yarn install
```

### 7. Create environment variable
Create `.env` file as follows. Please do **NEVER** expose this file in public.

```.env
LOGIN_API_URL=https://YOUR_HEROKU_APP_NAME.herokuapp.com
LOGGING_LEVEL=DEBUG
```

## Run the app
On the mobile app directory, run the following command.

```
yarn start --clean
```

The new browser tab will open. Scan the QR code bottom left. The app will launch on your device. Make sure that your computer and mobile device are connected to the same network.

![Metro bundler](https://user-images.githubusercontent.com/1404346/93891832-cdb50a80-fd26-11ea-82c6-8852d08b5fbc.png)
