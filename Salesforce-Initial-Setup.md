* [Create an Integration User](#create-an-integration-user)
* [Install Salesforce Package](#install-salesforce-package)
* [Create Mobile App User Contact](#create-mobile-app-user-contact)
* [Setup Survey Object](#setup-survey-object)

## Create an Integration User
[Create an integration user](https://help.salesforce.com/articleView?siteLang=en_us&id=000331470&type=1&mode=1) in your org. Username, password, and security token (if needed) are used in Heroku setup later.

## Install Salesforce Package
Install the following package. This package contains metadata like custom fields and custom objects used in the mobile app. 

* Trailhead Playground
  * Use package Id `04t5G000004J2lxQAC`
* [Developer Edition](https://login.salesforce.com/packagingSetupUI/ipLanding.app?apvId=04t5G000004J2lxQAC)
* [Sandbox](https://test.salesforce.com/packagingSetupUI/ipLanding.app?apvId=04t5G000004J2lxQAC)

<img width="600" alt="Install Package" src="https://user-images.githubusercontent.com/1404346/104867262-d4c1f180-5983-11eb-9ef8-b30dc9c393ea.png">

On the package installation page, select 'Install for All Users' and then click 'Install' button.

## Create Mobile App User Contact
The package has `Login Email (GRSM_LoginEmail__c)` field and `Survey User (GRSM_User)` record type on standard Contact object. To login the mobile app, at least one contact record with this field and record type is needed.

* Add `Login Email` field to Contact page layout (or a new page layout) and assign the page layout to `Survey User` record type.
* Create a contact with `Login Email` field value.

## Setup Survey Object
At least one record type is needed on `Field Survey (GRSM_Survey__c)` object to create surveys on the mobile app. Go to Object Manager and create a record type on `Field Survey` object. Create your survey fields and layouts. The mobile app fetches those settings to generate survey screens.

For further instructions, see [Configurations](./Configurations) page.