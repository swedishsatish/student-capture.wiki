The settings resource is used for storing and retrieving settings. When a user goes into settings the resource receives a GET request and communicates with the 'SettingsDAO' to retrieve the settings for the specific user. Also when the user changes the settings and clicks on _SAVE_ the resource receives a PUT request that updates the settings in the database.

# Changing the user's settings
## User guide
After logging in, hover over your username on the top right corner and click on _SETTINGS_ from the drop down menu. The settings are now shown on the screen. Change the settings that you want and click on _SAVE_ to save them. To close the popup window, press _CLOSE_.

## Developer guide
When _Settings_ in the drop down menu is clicked, a pop up menu shows up with all the settings that the user can change. These are:  
  -  Email Address.  
  -  Whether or not the user wants to receive email updates.  
  -  The text size.  
  -  The language.  
  
The user can then change the settings and click on _SAVE_ to save the settings to the database, or click on _CLOSE_ and discard any changes that are made.

### GET  
  
A GET request is sent from `Settings.js` to receive a data array with the following information:  
  -  language
  -  email  
  -  textSize  
  -  mailUpdate  

`UserSettingsResource` receives this request in the method `getUserSettings`, does some controls and calls `settingsDAO.getUserConfig` which returns a `Settings` object with information about the user from the database. The resource then returns the object to `Settings.js` which in turn displays the information on the popup window.
  
### PUT  
  
Communication between frond-end and back-end is achieved with a RESTful HTTP protocol that carries JSON, that is sent from `Settings.js`. Example of the object:
```
{  
  "language": "Greek",  
  "email": "whatever@whateverson.wvr",  
  "mailUpdate": true,  
  "textSize": "14"
};
```  
  
The JSON file is received as a `Settings` object by the resource in the `setUserSettings` method. A `User` object is received from the database using the `userDAO.getUser` method. The user's email is then updated and, using the `settingsDAO.setUserConfig` method, the settings object is sent to `SettingsDAO` to update the database.
  
### POST  
  
The `POST` method is called the first time a new user is created. Its functionality is that it stores the default settings for a user. It works much like the `PUT` method, with the difference that the settings stored are the default settings and the user's email is not updated in the database, it is only received from the database.