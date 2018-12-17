User Authentication protects unauthorized users from accessing private recipient information which is stored in ADORs.

User Authentication is used to increase online security. Protecting your Personalized URLs (PURLs) in this way is an important step towards GDPR compliance, and is typically used in conjunction with HTTPS and SecureID.

When using User Authentication, the system prompts the recipient, when trying to access a personalized URL, to sign in via a login page. The recipient must enter a password (or a user name and password, depending on the setup). If the password is correct, the recipient is granted access to the PURL. Access to read/write ADOR values will always be protected until the recipient signs in. Event tracking will not work until the user is signed in.

Once User Authentication is enabled in Circle, all XMPL Rest API calls will require a security token for the project, and the site will not work without user login.

# Initial Setup
To add User Authentication to your webpage, you must first [**Enable User Authentication for your Circle project**](https://help.xmpie.com/Circle/Help/en/Build/Security/Circle_Security.htm), and install the latest XMPL version.
 
# Sign-In
Sign-in allows the user to gain access to secured pages by providing a username and password.
One option to sign in the user is by providing an interactive form. You can define an HTML form, let the user type in the authentication data, and use the XMPL tags to both associate username and password with these values. Consider the following example: 
````html
<body ng-controller="XMPPersonalizedPage">
    
    <form xmp-signin xmp-success-url="index.html" xmp-failure-js="onError()">
        <ul>
            <li>
                Username : <input type="text" xmp-username>
            </li>
            <li>
                Password : <input type="password" xmp-password>
            </li>
        </ul>
        <input type="submit" value="Sign-In">
    </form> 

    <script>
        function onError(){
            var resposeData = window.XMPLLastHttpError.data;
            var errorCode = resposeData.ErrorCode;
            var displayMessage = resposeData.DisplayMessage;
            alert(displayMessage);
        }
    </script>
</body>
````
The form tag has two attributes:
1.	````xmp-signin```` - Marks the form for sign-in. When the form is submitted upon a submit button click, the username and password are sent to the server.
If the username and password match the recipient, the server returns a security token ````securityToken```` that is saved in a cookie session for 60 minutes.
2.	````xmp-success-url```` - Provides the URL to navigate to after the form is successfully submitted. You may omit this attribute to remain in the same page after the form is submitted.
3.	 ````xmp-failure-js```` – Provides the Javascript function to run upon failure. You can get the error and error code from xmpl javascript object ````XMPLLastHttpError```` For more details about Error codes, refer to XMPL Rest API help. You can access the XMPL Rest API help from the Circle > Library > Web area.
All attributes from the Update form apply here as well: the method of defining a redirect URL for success and running Javascript functions upon success and failure. If you are not familiar with these, refer to Updating Recipient Data.
Additional points:
* ````xmp-signin```` can be used only in a personal page (that requires a recipient ID), therefore it must be under ````ng-controller="XMPPersonalizedPage"````
* Username is optional – you can select whether to use it in Circle.
* The user’s authentication session is valid for 60 minutes.
* Sign-In form calls Sign-In API: POST v1/projects/auth/signIn
* The API returns a ````securityToken````
* For control of error display in your page you can use use xmp-failure-js on the form, with XMPLLastHttpError in the javascript function, and xmp-prevent-default-error-handle on the body.

# Sign-Out
Sign-out allows the user to sign out from his/her authentication session.
Consider the following example:
````html
<input type="submit" value="Sign-Out"  xmp-signout>
````

You can use ````xmp-signout```` to mark an input or link as the sign-out controller that will sign out the user from the authentication session.
Additional points:
* The ````securityToken```` is deleted from the cookie.
* The Sign-out form calls Sign-out API: POST v1/projects/auth/signOut
* The API deletes the security token on the server side.
 
# Password Field in Registration Form
In order to mark an input as a password field in the Registration form, use the ````XMPie.Web.NewPassword```` fixed ADOR name. For example:
````html
<form xmp-register>
    <input type="password" xmp-write-ador="xmp.r['XMPie.Web.NewPassword']"> 
</form>
````

Additional points:
* When Authentication is enabled, a new user must create a password for himself.
* A new user must also enter a username only if the Username ADOR is selected in Circle. Use the username ADOR name selected in Circle.
* XMPL protects the password ADOR and never passes/exposes it. You cannot use the Password ADOR name.
* Password (and optionally Username) is also mandatory in the Refer-a-Friend form (xmp-refer). 
* For control of error display in your page, you can use ````xmp-failure-js```` on the form, with XMPLLastHttpError in the javascript function, and xmp-prevent-default-error-handle on the body.
