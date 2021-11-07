**Sprint Team:**
* Jung Mun
* Dar Veverka
* Rich Nevin
* John Castelloe
* Trish Perkins
* Hima Bindu Moka
* Melissa Hill Dees

**Links for GRMS:**

[Survey Fields](https://docs.google.com/spreadsheets/d/1U1qbfa-fL87TVlT2ssjURv9tM53fzEMJW1MG-WWSFBY/edit#gid=0)     
[Home Care User Stories](https://docs.google.com/spreadsheets/d/1vAe-aENiSn-NEQrVfbG0CedRNMwPqvXNQlAzcD75pSY/edit#gid=864292368)     
[AppExchange Security Review - Critical Steps](https://docs.google.com/document/d/10UX0Y8zSeTTVJzwdSOzuQn0xUcvne-4d-Ms7VgqLZWE/edit?usp=sharing)     
[Metecho Project](https://metecho.herokuapp.com/projects/grassroots-mobile-survey-app)     
[GRMS Github](https://github.com/SFDO-Community-Sprints/GrassrootsMobileSurveyApp/wiki)     
[Cori's Sprint Artifact Doc](https://quip.com/5LEEA3KMfvbk)

This is an open source and community data collection application solution originally created for a group of health workers in the Himalayan hills around Darjeeling India which is focused on providing affordable field survey capacity to nonprofits worldwide. This team is dedicated to bringing the current iteration of the app to the larger global nonprofit community and is in the process of joining our Open Source Commons program.

**Hub Group Link**

[https://powerofus.force.com/s/group/0F91E000000LnyySAC/sprint-project-grassroots-mobile-survey](https://powerofus.force.com/s/group/0F91E000000LnyySAC/sprint-project-grassroots-mobile-survey)

Dar will send new meeting invites. Nov 9th - 10am ET/ 8 am MT/ 7am PT/ 4pm CET/ 12am JST
* Add Duncan McGovern - duncan@pedallucid.com

**Day 1 - Weds 10/20/21**

* Group 1 - Walk back through the installation instructions for final time for polish and to eliminate any lingering confusion. (no sub breakout rooms so pretty much all doing Group 2)
* Group 2 Jung- working on getting the new survey fields into the dev org as Metecho was balking at us.
   * Since the group is small, why not try out our new Survey Fields load in our dev orgs and see how it goes. 
* John - demo walking folks through VS Code and any other installs needed for this. (SF Extension Pack) and a tutorial on using VS Code
* Jung- getting folks set up to test the new survey fields package
   * Temp package link for this sprint (testing out the new survey fields): https://login.salesforce.com/packagingSetupUI/ipLanding.app?apvId=04t5G000003zeaGQAQ
   * SF CLI install [link](https://developer.salesforce.com/docs/atlas.en-us.234.0.sfdx_setup.meta/sfdx_setup/sfdx_setup_install_cli.htm)
* John guided for walking through the rest of the install up to mobile install to test the install instructions for any more refinement
* Trish - Color coded the existing User Stories for Home Care for overall usage here
   * Orange = Do we need this?
   * Blue = Can we do this? (ie- nice to have enhancement)
* Trish- will take the task for making a user persona story so we can put this on the wiki

***

**Day 1 Report Back:**
What project are you working on?
* Grassroots Mobile Survey App

What have you accomplished today?
* Did a walkthrough of the updated instructions and setup flow. We pulled a branch with the new sample surveys for Home Care & Disaster Workers so we can test the new config tomorrow. We also worked on refining user stories for some of the personas.

What are your next steps?
* Testing the new sample survey config tomorrow and see how they look.

Any other details to share?
* Great group & lots of collaborative work today!

***

**Day 2 - Thurs 10/22/21**

* For documentation- noted that View All is needed for Contacts, not Read. That would need to be corrected on the instructions.
* Jung - Leading install of a new version of the force-app package to get the new Survey Fields version into folks’ org
   * John, Hima, Dar for this room
   * John & Hima- working from where they left off yesterday
      * Hitting issues with Android emulator
      * Some permission set/permission adjustments might be needed for folks:
         * System Permissions: Enabled API
         * Custom Metadata Types : add Survey Mobile App Localization
         * Custom Object: Contact ViewAll
* Trish - would like a second set of eyes on the DR User Stories sheet
   * Rich will assist
   * Melissa as well
   * This group continued to work through the User Stories to dedupe, validate, and sort by use case.
* Notes on what changes we need are here:
   * [https://docs.google.com/spreadsheets/d/1gfIuvprGDsHToDbuZdHw6JyA90uixWSbwV0wfrINPY0/edit#gid=0](https://docs.google.com/spreadsheets/d/1gfIuvprGDsHToDbuZdHw6JyA90uixWSbwV0wfrINPY0/edit#gid=0)
* Discussion on Record Types for the package
   * Differing views on this - need to check with Shun on the logic behind it.
   * Would like this on next meeting agenda
* Discussion of to include the sample surveys or not in the package
   * Go very basic to get it through security vs. include the surveys so it’s not such a basic app that requires a ton to get it even to a demo stage.
   * Can link the sample surveys in an unmanaged package 

**Day 2 Report Back**

What project are you working on?
* Grassroots Mobile Survey App

What have you accomplished today?
* Worked through User Stories to validate, dedupe and adjust them for the Disaster Relief persona use case. Finished some test installs with the new surveys, worked through runs with updated instructions, tweaked some items on the sample surveys branch. Had a discussion around record type inclusion. * * Discussed what our next steps are for heading to security review with a base package- To Sample Survey or Not To Sample Survey!

What are your next steps?
* For November's meeting, we'll decide on inclusion of the sample surveys vs. not. We also need to document Heroku MFA steps and start looking at final field names.

Any other details to share?
* Great group and making progress toward security review!
