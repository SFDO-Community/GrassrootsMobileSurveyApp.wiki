* [App Images](#app-images)
* [Configuration](#configuration)
  * [Record Type](#record-type)
  * [Page Layout](#page-layout)
  * [Compact Layout](#compact-layout)
  * [Localization](#localization)

## App Images
* To change app icon, replace your own square icon with existing `assets/images/icon.png`
* To change app loading screen, replace your splash image with existing `assets/images/splash.png`

Don't rename the files or move files.

## Configuration
Survey record types are synced to [Survey Type Picker] screen and survey page layouts are synced to [Survey Editor] screen. These metadata are refreshed after login, or by `Reload Metadata` button on [Settings] screen.

<img src="https://user-images.githubusercontent.com/1404346/94515240-15bfba00-025e-11eb-8459-20b4e01ccf1e.png" width="250"/>

## Record Type
Active record types on `Field Survey (GRMS_Survey__c)` are displayed in [Survey Type Picker] screen. If no record types (Master only) or if you create one record type, Survey Type Picker screen is skipped and the record type id is automatically set.

<img src="https://user-images.githubusercontent.com/1404346/94515195-ff196300-025d-11eb-94a9-931424fd4172.png" width="80%" />

## Page Layout
Survey form is generated based on the page layout assigned to the record type selected on the type picker screen and to the profile of the integration user. 
* Read-only field and lookup to other than contact are ignored.
* Only sections visible in edit page are displayed on the screen. For below example, [Information] section is not displayed on the mobile app because it's not visible in edit page.

<img src="https://user-images.githubusercontent.com/1404346/94516868-c11e3e00-0261-11eb-808e-8bfff9c98e8a.png" width="85%" />

## Compact Layout
Title on survey list is based on compact layout setting. The first field, except for lookup, on the compact layout assigned to the record type is used as survey title. But if the field is read-only (like auto number, formula, and so on.), the title shows local number. You can see the read-only field just after the survey is synced.

## Localization
The mobile app access to Salesforce with single integration user so the each mobile app user cannot utilize Salesforce standard translation mechanism. `GRMS_Localization__mdt` custom metadata records are used to display localized labels for record types, section labels and field labels.

<img src="https://user-images.githubusercontent.com/1404346/94517581-3a6a6080-0263-11eb-8416-a7efa9822451.png" width="80%" >

For app embedded localization, see [src/config/locale/](https://github.com/SFDO-Community-Sprints/GrassRootsMobileSurveyApp/tree/master/src/config/locale) folder.