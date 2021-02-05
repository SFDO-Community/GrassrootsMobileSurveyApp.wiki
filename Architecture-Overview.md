This mobile app utilizes Heroku and auth0 app as login API endpoint to sync the offline survey data to your org with limited Salesforce licenses. The mobile app will authenticate users in auth0 app, and then retrieve an access token to the org, to download the metadata upload the record. Configurable Salesforce package is provided to manage the survey and mobile app users in your org, 

<img width="911" alt="Architecture Overview" src="https://user-images.githubusercontent.com/1404346/106978014-bf7bfe00-679e-11eb-8019-160e5cdd37b3.png">

## 1. Mobile app
- Generate survey screens based on your Salesforce settings. 
- Survey records locally stored on your device are uploaded to your Salesforce org.
- Built on [expo platform](https://expo.io/). 

## 2. Heroku Login API app with Auth0 add-on
- [@SFDO-Community-Sprints/GrassRootsSurveyHerokuAuth0LoginApi](https://github.com/SFDO-Community-Sprints/GrassRootsSurveyHerokuAuth0LoginApi) 
- Manage ID's of mobile app users. 
- Provide login API and Salesforce access token to the mobile app. 

## 3. Salesforce
- [@SFDO-Community-Sprints/GrassRootsSurveySalesforcePackage](https://github.com/SFDO-Community-Sprints/GrassRootsSurveySalesforcePackage)
- Object settings used in the mobile app can be installed as Salesforce package.
- Survey fields and layouts, and localization settings are customizable.
