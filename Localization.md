## Localization

The default language of the application is English. To make the application available in other languages, the administrator will need to do the following two steps:
1. Add the languages to be used in the Custom Metadata
2. Translate Field Survey object in Translation Workbench

### 1. Add the languages to be used in the Custom Metadata

1. Go to Setup and navigate to `Custom Code` > `Custom Metadata Types`. 
2. Click the `Manage Records` link for the `Available Language` entry with the `GRMS` namespace prefix. 
3. Click the `New` button.
4. Enter the language name in `Label` field and language code in `Available Language Name`. See [Supported Languages](https://help.salesforce.com/s/articleView?id=sf.faq_getstart_what_languages_does.htm&type=5) page to find the language codes. For example, if you want to add French in the app, configure your entry like the screenshot below.

<img width="800" alt="Example of available language" src="https://github.com/japandreamin/web/assets/1404346/c5b3cf40-013f-4f4c-a391-11c3c0461f8b">

Notice that the mobile app recognize only 'Fully Supported Languages' in Salesforce.

### 2. Translate Field Survey object in Translation Workbench

See [the official help document](https://help.salesforce.com/s/articleView?id=sf.workbench.htm&type=5) in details. You can translate `Custom Field`, `Layout Section` and `Record Type` for the `Field Survey` object.

Below is an example of how the French translation workbench is set up and displayed in a mobile application.

<img width="700" alt="Example of translation workbench" src="https://github.com/SFDO-Community/GrassrootsMobileSurveyApp/assets/1404346/ad99c742-e3e4-44fb-a5e1-54956d6ac4b0">


<img width="200" src="https://github.com/SFDO-Community/GrassrootsMobileSurveyApp/assets/1404346/1b374b03-aaa9-4bb7-abac-f5975b07c3f5">

<img width="200" src="https://github.com/SFDO-Community/GrassrootsMobileSurveyApp/assets/1404346/32be20b5-0776-4796-8d84-f3793d3d806f">




### Appendix
#### Translate into unsupported language in Salesforce.

`GRMS_Localization__mdt` custom metadata records are used to display localized labels for record types, section labels and field labels.

<img src="https://user-images.githubusercontent.com/1404346/94517581-3a6a6080-0263-11eb-8416-a7efa9822451.png" width="80%" >


#### App-Embedded Localization

See the [src/config/locale/](https://github.com/SFDO-Community-Sprints/GrassRootsMobileSurveyApp/tree/master/src/config/locale) folder.