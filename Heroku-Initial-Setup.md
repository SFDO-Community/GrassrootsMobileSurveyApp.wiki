## Prerequisite
* Go to https://www.heroku.com/home and sign up.

## Deploy Login API App
Click the below button to deploy the Login API app.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/SFDO-Community-Sprints/GrassRootsSurveyHerokuAuth0LoginApi)

## Auth0 Setup
### Application Settings
After deploy the heroku app, open Auth0 app on Resources tab.

<img width="700" alt="Heroku Resources" src="https://user-images.githubusercontent.com/1404346/104868672-67b05b00-5987-11eb-892e-b99d2897bb25.png">

Select [Applications] on the left sidebar menu and then select [Default App]. Click 'Show Advanced Settings' at bottom of the setting page.

<img width="700" alt="Auth0 advanced settings" src="https://user-images.githubusercontent.com/1404346/104868940-0a68d980-5988-11eb-9e89-b12f800be003.png">

Enable **Password** on [Grant Types] tab and click [SAVE CHANGES] button.

### Add Mobile App Users
Select [Users & Roles] > [Users] on the left sidebar menu and then click [+ CREATE USER] button.

<img width="700" alt="Auth0 Users" src="https://user-images.githubusercontent.com/1404346/104869824-4ac95700-598a-11eb-934b-6e521db18c98.png">

Enter the email and the password of the user. Notice that the email must be the same as `Login Email` field value on your [Survey User Contact record](./Salesforce-Initial-Setup#create-mobile-app-user-contact).

<img width="400" alt="Add user" src="https://user-images.githubusercontent.com/1404346/104869948-9c71e180-598a-11eb-92ab-d6bb9f26fa74.png">

## Setup Salesforce Integration User
Back to the Heroku setup and Open [Settings] tab. Click [Reveal Config Vars] and enter the credential of your Salesforce integration user.

<img width="450" alt="Heroku Config Vars" src="https://user-images.githubusercontent.com/1404346/104870193-43567d80-598b-11eb-9962-e396482f4012.png">
