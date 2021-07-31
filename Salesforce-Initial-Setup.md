* [Install Salesforce Package](#install-salesforce-package)
* [Create Mobile App User Contact](#create-mobile-app-user-contact)
* [Setup Survey Object](#setup-survey-object)
* [Create an Integration User](#create-an-integration-user)

## Install Grassroots Survey Salesforce Package
`Grassroots Survey` package contains metadata like custom fields and custom objects used in the mobile app. 

Follow the link below to install `Grassroots Survey` package either in a Sandbox or Developer Edition/Production.

* Latest version (v0.10.0)
  * [Sandbox](https://test.salesforce.com/packagingSetupUI/ipLanding.app?apvId=04t5G000003zeaGQAQ)
  * [Developer Edition / Production](https://login.salesforce.com/packagingSetupUI/ipLanding.app?apvId=04t5G000003zeaGQAQ)

If you want to install the package in your Trailhead Playground, use package Id `04t5G000003zeaGQAQ`. See [Install Apps and Packages in Your Trailhead Playground](https://trailhead.salesforce.com/en/content/learn/modules/trailhead_playground_management/install-apps-and-packages-in-your-trailhead-playground) as needed.

<img width="600" alt="Install Package" src="https://user-images.githubusercontent.com/1404346/126893342-7a10997d-ea2c-445a-972e-7a621601c90a.png">

On the package installation page, select [Install for All Users] and then click [Install] button. Now you can see `Grassroots Survey` application in application launcher.

## Create Mobile App User Using Contact Object
As pre-work before installing the mobile survey app, you will need a mobile app user record in your Salesforce org who can use the mobile app.  

The Grassroots Survey package comes with two Contact record types.
* `Survey User (GRMS_User)`: identifies mobile users (your staff who collect survey data)
* `Survey Client (GRMS_Client)`: identifies clients (a contact who engages with the mobile user). 

Follow the steps below to create a mobile app user:

1. Assign contact record types, `Survey User (GRMS_User)` and `Survey Client (GRMS_Client)` to your profile. Or assign `Grassroots Survey Admin` to the Salesforce user. 
2. The package contains two page layouts for the contact record types. In Contact page layout setting, assign `Survey User Layout` to `Survey User` record type, and `Survey Client Layout` to `Survey Client` record type.

  ![Contact Layout Assignment](https://user-images.githubusercontent.com/1404346/127728030-8d587f20-2bb7-4cbe-a605-7b0cb056f5fe.png)

3. Create a contact record assigned with `Survey User` record type and fill in `Login Email (GRMS_LoginEmail__c)` field with the mobile user's email address. The value of `Login Email` field will be used later in Heroku/Auth0 setting and will be a login username for the mobile app.

  ![Login Email field](https://user-images.githubusercontent.com/1404346/127728081-20fdc583-617d-44b3-9eba-ce5c27af5fc0.png)

`Survey Client` record type will cover in [Configuration](./Configuration) page.

## Setup Survey Object
The mobile app fetches survey object settings to generate survey screens dynamically. **At least one record type, custom field, and page layout section (edit view) are needed** on `Field Survey (GRMS_Survey__c)` object to create surveys on the mobile app. Go to Object Manager and create a record type on `Field Survey` object. Create your survey fields and put them on page layouts. 

Be mindful of the following limitations:
 * Read-only fields are not supported and invisible on the mobile app.  
 * Lookup to non-Contact fields are not supported and invisible on the mobile app.
 * Lookup to Contact fields with Contact record type `Survey Client` fields are only supported currently.
 * `Survey Date (GRMS_SurveyDate__c)` field doesn't show too, but this field value is automatically set by the date when you create the survey locally. 

For further instructions, see [Configuration](./Configuration) page.

## Create an Integration User
[Create an integration user](https://help.salesforce.com/articleView?siteLang=en_us&id=000331470&type=1&mode=1) in your org. Make sure the integration user profile has read access to Contact object and record types and create access to GRMS objects.

Username, password, and security token (needed if the profile doesn't have Login IP restriction) are used in Heroku setup later.

## Next Step
Now your Salesforce org is ready to use the mobile app! Go to [Heroku Initial Setup](./Heroku-Initial-Setup) to setup your mobile app users.