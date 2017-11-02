This are the requeriments who will cover the App GeoTracker and his web version.

## Use of GPS:
- Your mobile must be connected to the GPS (located) so that the application can run.
- App will check if the GPS is enabled, otherwise, it will ask to the user to activate it.

## Connectivity to internet:
- App will distinguish the type of internet connection (Wi-Fi / data).
- It will offer options to choose between wifi / data.

## View records on the map (markers google maps):
- The basic user must be able to see their records on the map.
- The user manager must be able to see their records and those from the users below them.

## Edit records:
- The user must be able to edit their own records from the marker of each one or from the historic of records.

## Creation of records:
- The user will be able to create new records located in his current position.
- If there is connectivity the created registry synchronizes to the server (identified with the user who created it).
- If there is no connectivity, the created registry will be checked locally.

## Synchronization of data:
- If there is local data not synchronized, when there is connectivity they will synchronize them with the server (identified with the user who created it).

## View of the historical record:
- User will be able to get a relation of records around his current position.
- It will be possible filter or sort records by fields or the record.
  Available filtering option for fields: date, category / project, user.

## Obtaining the category / project from the server
- Manager user will be able to create categories / projects at web application.
- When there are connectivity, app will synchronize the data and it will get the list of categories / projects defined by the manager.

## Change the category / project in which you are working:
- In the map window there will be a detachable in which the user can select the categories / projects in which they are working.
- If will be possible to define the categories / projects that each user can access.

## Distinction between basic user / manager:
- The manager will be able to see the synchronized data of its users.

## Possibility of adding extra fields:
- The basic template of the record will include the fields: latitude, length, date, title, description and category / project to which you are working.
- There will be a button to add new extra fields that will pop up a dialog to choose the type and name of the new field and attach it to the record.
  Possible types: Text, Image, Audio, Telephone sensor (Temp, Humidity, Magnetic, Pressure, etc.).

## Concurrence of users:
- The manager can edit records sent by users. Modifications must be synchronized with data in user’s device.

## Conservation of data when rotating the screen:
- By rotating the mobile you will save and restore the data and fields added to the registry being created.

## Use of json for optimal use of data:
- The system will keep the records in place in JSON format.

