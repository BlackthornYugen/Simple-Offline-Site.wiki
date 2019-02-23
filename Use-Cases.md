# UC 1 - tap on / off record
A user taps on or off and the application logs their location, the time, and the type of tap.

# UC 2 - tap custom record
A user fills out a text area and taps "Custom". The applciation logs their location, time, and the custom text.

# UC 3 - undo
The user taps "undo" and if an entry was made in the last 5 minutes, it is removed and the undo button changes to "redo" for the next five minutes or until another record is created. If undo is hit twice (undo/redo) the deleted record is restored.

# UC 4 - manage / review taps
The user clicks an icon that brings them to a screen where they can view/delete previous taps.

# UC 5 - EXPORT
From the manage page, user has the option of encrypting data with a password. Then they can tap "export" via...

## UC 5a - export to email
... email, and they are taken to their default email client with their data prepopulated as an attachment or in the body of a new email.

## UC 5b - export to clipboard
... text, and the user is able to select and copy the data.

## UC 5c - export to ☁️
... cloud, and the user's data is posted to a backend server. As per requirements this option will not be selectable unless the user chose to encrypt their data. If the encrypt option was not selected a visual hint or tooltip will explain that we do not permit them to store unencrpyted data on our servers.

# UC 6 - IMPORT (a,b,c)
To be completed.

# UC 7 - DELETE (local/cloud)
To be completed