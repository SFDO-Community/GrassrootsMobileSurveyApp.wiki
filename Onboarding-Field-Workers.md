After completing the [Getting Started](https://github.com/SFDO-Community/GrassrootsMobileSurveyApp/wiki/#getting-started) steps you can enable a field worker to use the mobile app as follows. You may have already completed some of these steps in the setup but this is a chance to make sure you have everything setup correctly.
1. Create a Salesforce Contact for your field worker
   * Follow the same instructions in [Create a Field Worker Contact Record](./Salesforce-Initial-Setup#create-a-field-worker-contact-record) as you did when you created a field worker Contact for yourself.
![Login Email field](https://user-images.githubusercontent.com/1404346/127728081-20fdc583-617d-44b3-9eba-ce5c27af5fc0.png)

2. Notify your field worker about the automated email that they will be receiving soon and that is safe for them to click the [VERIFY YOUR ACCOUNT] button (and they should do so).

3. Add your field worker as a "user" in Heroku/Auth0
   * Log in to the Heroku account that you created in [Heroku Initial Setup](./Heroku-Initial-Setup) and click on the app that you created.
![Heroku Resources](https://user-images.githubusercontent.com/1404346/128602802-64bcc7ee-42b5-4d96-bdae-194fd2bbb0ad.png)

   * Follow first two steps in [Application Settings](./Heroku-Initial-Setup#application-settings) to get to the main Auth0 page for the app.
   * Follow all the steps in [Create a Mobile App Login for a Field Worker](./Heroku-Initial-Setup#create-a-mobile-app-login-for-a-field-worker) except enter your field worker's email address instead of your own.

4. Send your field worker instructions on how to install and use the mobile app, including the new password that you have just created for them.