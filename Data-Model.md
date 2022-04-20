## Salesforce -- This data model is out of date. We no longer user Record Types, but a field on the Contact record: Contact Types. 

![Data Model in Salesforce](https://user-images.githubusercontent.com/1404346/120977076-e890b780-c7ad-11eb-89e8-bca5300bacd2.png)

*[See in Google Docs](https://docs.google.com/presentation/d/1gPmaNfutuy2vVtTeKtxpJSvUiXLCjYv0SyEEcmKIC_0/edit#slide=id.g812dffaabb_1_0)*

You can also see the full metadata in the [Salesforce package repository](https://github.com/SFDO-Community-Sprints/GrassRootsSurveySalesforcePackage/tree/main/force-app/main/default/objects).

## Local
The mobile app has the following local database tables to store contacts, surveys and settings. Setting tables are normalized for the query performance.

* Record Type
* Page Layout Section
* Page Layout Item
* Picklist Value
* Survey
* Contact
* Localization