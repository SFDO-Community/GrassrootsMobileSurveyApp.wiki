# Auto-Create or Update Survey Contact

This Flow will allow Salesforce to automatically find or create a Survey Client if one did not already exist. For our purposes we will be matching by last name and birthdate. Feel free to customize to what is either required or almost always filled out for your organization. You will need to figure out what you are filtering by on yours. It should be information that is captured on both the contact and field survey records.

## Definitions

* Elements: Elements are the actions you drag onto the canvas, customize to do actions, and connect to create automation.

* Variables: Variables are holding places for information within the Flow. Most will be auto created by Salesforce.

* Enter a valid value: This is Salesforce’s generic warning that you tried to select part of a variable or other resource, but it was not fully selected or has a typo (in Salesforce’s definition). When you have selected it correctly it will turn blue.  Note: Not all selections in Resource/Field/Value fields will turn blue.

## Set Up Your Flow
Under Setup, type “Flow” in the Quick Find box, then go to Flows. Click the “New Flow” button. For this Flow we will be using “Record-Triggered Flow”. That means it is going to run automatically after data is entered into Salesforce, rather than being run by users interacting with it, like with a Screen Flow.

![Record-Triggered Flow](https://user-images.githubusercontent.com/44512446/188518238-6abe81bc-b7a6-487e-aeae-83808e961ae6.png)

The starting object will be “Field Survey”. Then select “A record is created” for when the Flow should be triggered.

We are also going to set entry conditions. Select “All Conditions Are Met (AND)”, then select the “Survey Contact” field (which is a contact lookup field) as your first condition. The operator should be “Is Null”. Select “$GlobalConstant.True” for the value, and it will turn blue instead of black. This condition means that the Survey Contact field is empty.

![Set Conditions](https://user-images.githubusercontent.com/44512446/188518443-fd51df9e-9a28-4be9-822b-95cb83e94f17.png)

Since we are going to be creating other records related to the Field Survey object, you should select “Actions and Related Records” (also known as an After-Save Flow). As this Flow has some splitting and rejoining, I recommend using the Freeform layout rather than the Auto-Layout. (Note that directions from here on out assume you are using the Freeform builder.) Change from Auto-Layout to Freeform by using the drop down selector at the top of your Flow Builder screen.

![Freeform layout](https://user-images.githubusercontent.com/44512446/188518591-e7bd58b2-2d75-4711-8adf-2fcbb10e5e02.png)

## Build Your Flow

From the left sidebar, drag a Decision element onto the screen. We are going to make an outcome to make sure the fields we are using to find the contact have been filled out. Since we are filtering by the starting record to find that record, just search “record” in the Resource box. Click on “$Record” or hit Enter to get into the record and into the specific fields list. The first field we are filtering by is “Respondent Last Name”. Select the “Respondent Last Name” field, and it will turn blue instead of black. Then select “Is Null” as the operator and “$GlobalConstant.False” as the value. This means that the Respondent Last Name field has been filled out.

![Select Resource 1](https://user-images.githubusercontent.com/44512446/188518964-fc41c6eb-97ed-4014-951a-d1dfcf0934cb.png)

We are going to follow the same process to add HH Member Birthdate as another condition. If something meets both of these conditions (because we have All Conditions Are Met (AND) selected) then it would go down this path. If something does not meet both of these conditions, then it will go down the Default Outcome path. Your Decision element should now look like this:

![Decision 1](https://user-images.githubusercontent.com/44512446/188518975-1ab0bb5a-db45-4fc7-a501-f20e4f25172a.png)

Take the circle at the bottom of the start element and drag it to the decision element to connect the two. Once it is connected then there will be a line from the start element to the decision element with a bubble that says “Run Immediately”.

Now we are going to drag a Get Record onto the canvas. This is where we are going to search for the matching contact. The object should be Contact. Then under Filter Contact record the left side (Field) is the field on the contact record and the right side (Value) is where that information is saved on the Field Survey. You will use the same searching record then searching fields and selecting as you did when setting up the conditions in the outcome in the decision element. You should be using the same fields that were in your decision. 



