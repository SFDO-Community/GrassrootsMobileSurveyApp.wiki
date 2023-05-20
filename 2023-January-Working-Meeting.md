## **Attendees: **



* Dar Veverka
* Andy Utkan
* Shun Kosaka
* Jung Mun
* Jim Schweitzer
* Casey Hart
* Trish Perkins


## **Agenda**



1. **Current Status Update**
    * Sample Survey Pack Integration
        * Bug fix [Issue #114](https://github.com/SFDO-Community/GrassrootsMobileSurveyApp/issues/114) - Cannot install in production
        * Sample survey pack is ready for additional step in [metadeploy](https://install.salesforce.org/products/grms/latest/install) and waiting for the website update
    * Bug Fixes
        * + sign in email login issue is back -[ Issue #92](https://github.com/SFDO-Community/GrassrootsMobileSurveyApp/issues/92)
            * Unable to reproduce so far - will keep testing to try to reproduce
    * iOS
        * Cori will add another user to the account so Shun can move the iOS code. ([doc](https://developer.apple.com/jp/support/roles/))
            * Was this done?
                1. Not yet
        *  Next steps - Apple reviews it then will auto-publish. Timeline?
    * Android
        * Can launch with an APK
            * Will keep at APK for version control
            * Shun would like to create a new Expo account with our gmail account for GRMS (opensourcegrms@gmail.com)
    * Question for Shun - we need to be able to control the push of new iOS and Android version and not auto-download these on folks as they may need a new version of GRMS for the mobile app to function. What are our options for iOS with this on the Apple store?
        * Jim - Use an API version tag in the app
        * Shun - Checking app version in setting screen
        * Jung, Shun, Jim - research and see how this is best handled
2. **Outstanding To Dos **
    * Volunteer Roles that need more folks
        * Wiki Pages!
            * Jung has been busy!- [Link!](https://sfdo-community-sprints.github.io/GRMS-Documentation/)
            * Need to starting moving to just the Wiki Pages and not the old repository
                2. Have links pointing to the new wiki pages on the old ones
                3. Release page needs to be updated or removed
            * Heroku
            * Casey - proofing
        * Testing Team!
            * From Trish - Weng Asperin (met in Philippines)
            * Jung, Dar, Shun, Jim,Trish
        * Demo Org!
            * Jung - would like this to be a VS Code package for use in any dev org. 
        * Spanish Language Translation - Casey, Jim
            * Jim shares space with a translation company
            * Priya from Nov sprint 
    * Incoming items process
        * Need a documented flow/process doc for dealing with posts/bugs/requests - Assign to?
3. **Feature Roadmap**
    * Voting results - are these doable?
        * Upload/Attach Files to Survey on Mobile Device
            * Technical feasibility?
                4. Yes and not difficult
                5. File types
                    1. Pictures - both iOS and Android
                    2. PDF from mobile device
                6. File Size restriction - 5MB - too big? 2 MB?
            * What about offline mode? How is the file upload handled?
                7. Link between the local survey record and the local file would be stored in the local survey db
        * Support more field types - DateTime, MSP
            * What types should we look at?
            * Technical feasibility?
        * Translation Spanish
4. **March Virtual Sprint**
    * What should have folks doing with GRMS?
        * Demo presentation - getting feedback from folks
            * Can walk folks through
            * Have them hook up their mobiles to a demo org
        * 
5. **Misc**
    * NTEN - Pizzigati Prize
        * Does GRMS Qualify? Spoiler Alert - sadly, no