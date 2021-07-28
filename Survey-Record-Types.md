## Prerequisite (How Salesforce Works)
* `RecordTypeId` system field is not accessible when there's no active record types.
  * Master record type is always active.
* `RecordTypeId` can be null even if there're active record types. (e.g., Create records before creating the record type)
* Whether or not the record type is active doesn't control the record visibility directly.
* Whether or not the record type is available for the profile doesn't control the record visibility directly.
* If the record type is not available for the profile, the user cannot create the new record. (`INVALID_CROSS_REFERENCE_KEY` throws)

## Design
* `RecordTypeId` field must not be contained in SOQL and PUT request body when there's no active record types.
* If `RecordTypeId` of the queried records is null, the mobile app should set the Master record type Id, to resolve the page layout Id and show the record detail screen.