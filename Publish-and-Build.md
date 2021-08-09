There are two ways to distribute the app to your org's users.
* Publish
  * Publish your app in expo.io. The users will use the app with the Expo mobile app, scanning the QR code.
* Build
  * Generate an `.apk` file and distribute it directly to your users. This way is only available for Android. 

## Publish 
After you start the app on your computer, choose `Publish or republish project...` on the left sider bar on the browser. Then, enter your name of the app and the slug (like API name). Finally, press the `Publish project` button to surface your app.

<img src="https://user-images.githubusercontent.com/1404346/118361718-9d78ef80-b5c7-11eb-94f6-112973fda57b.png" width="75%">

## Build (Android)
Run the following command in the mobile app directory.

```
yarn build:android
```