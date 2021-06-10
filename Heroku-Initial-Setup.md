## Prerequisite
* Go to https://www.heroku.com/home and sign up.

## Deploy Login API App
Click the below button to deploy the Login API app.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/SFDO-Community-Sprints/GrassRootsSurveyHerokuAuth0LoginApi)

Enter app name (you can also leave as blank) and enter config vars, and then Click [Deploy app] button on the bottom of the page. After successfully  the app is deployed, Click [Manage App] to open the settings page.

![Deploy Button](https://user-images.githubusercontent.com/1404346/105129737-0d4f0000-5b29-11eb-8ccb-184e3d253687.png)

### Notice
You may need to [verify account](https://devcenter.heroku.com/articles/account-verification) by registering your credit card. But don't worry, you'll never be charged by setting up this app.

<img src="https://user-images.githubusercontent.com/1404346/118213194-6c55cd80-b4a8-11eb-8d19-e0a3323f80a4.png" width="50%">

## Auth0 Setup
### Application Settings
Open Auth0 app on Resources tab.

<img width="700" alt="Heroku Resources" src="https://user-images.githubusercontent.com/1404346/104868672-67b05b00-5987-11eb-892e-b99d2897bb25.png">

Select [Applications] on the left sidebar menu and then select [Default App]. 

<img width="700" alt="Auth0 App Setting" src="https://user-images.githubusercontent.com/1404346/118213607-3e24bd80-b4a9-11eb-8118-2439e431a506.png">

Expand 'Advanced Settings' section at bottom of the setting page.

<img width="700" alt="Auth0 advanced settings" src="https://user-images.githubusercontent.com/1404346/104868940-0a68d980-5988-11eb-9e89-b12f800be003.png">

Check **Password** on [Grant Types] tab and click [SAVE CHANGES] button.

### Add Mobile App Users
Select [Users & Roles] > [Users] on the left sidebar menu and then click [+ CREATE USER] button.

<img width="700" alt="Auth0 Users" src="https://user-images.githubusercontent.com/1404346/104869824-4ac95700-598a-11eb-934b-6e521db18c98.png">

Enter the email and the password of the user. Notice that the email must be the same as `Login Email` field value on your [Survey User Contact record](./Salesforce-Initial-Setup#create-mobile-app-user-contact).

<img width="400" alt="Add user" src="https://user-images.githubusercontent.com/1404346/104869948-9c71e180-598a-11eb-92ab-d6bb9f26fa74.png">

### Next Step
You can go to the final setup step to prepare and distribute the mobile app. Remember the URL of your Heroku app. It will be used in the mobile app. See [Mobile Environment Setup](./Mobile-Environment-Setup).