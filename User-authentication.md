# CAS #
Instructions and integration-policies regarding are found on private documents shared among members of the related chapter. 

## About CAS #
Further information about CAS can be found at https://www.apereo.org/projects/cas.

Information about possible clients can be found on https://www.apereo.org/content/cas-client-integration.

# Open ID #
Some other alternatives if CAS would not work out is to use open ID. With open ID we can use google, facebook and more to authorize user on our system.
## Google Open ID #
Here is a step by step guide to implement google open ID for a webserver.

To add google sign-in button to your website u can add the following code.
https://developers.google.com/identity/sign-in/web/
This code shows some usefull data that you can get from the google account.

Here is the step by step:
https://developers.google.com/identity/sign-in/web/devconsole-project

Example:

1. For example you can add the code in a **.html** file in your **public_html** folder (cs students at umeå university).
2. Go to this link https://console.developers.google.com/projectselector/apis/library and login to your google account.
3. Create a new project by clicking **create project**.
4. Select the newly created project and go to **credentials** “tab” to the left.
5. Click the OAuth **consent screen** tab.
6. Add a product name in the **Product name shown to users** line and save.
7. Click **Create credentials** under the Credentials tab and choose OAuth client ID.
8. Choose **Web application** under Application type and choose a name.
9. Under **Authorized JavaScript origins** write http://www8.cs.umu.se and click Create
10. Copy the **client ID** and paste it into the **.html** file in your public html folder where the text **YOUR_CLIENT_ID.apps.googleusercontent.com** is.

Now you should be able to go to your website (_www8.cs.umu.se/~csName/.htmlfile_)
and press the loginbutton.

If u want to add logout and other stuff you need to keep following the guide above.