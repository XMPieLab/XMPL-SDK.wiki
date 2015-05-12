You can add buttons to your web page to share information on the recipient facebook feed, or on their twitter account. The user will press the button, then normally will be asked to login to the respective account (facebook or twitter). Then a message will be posted in their name.   
You can do this either directly with the facebook or twitter JavaScript infrastructures, or rely on XMPL tags build for this purpose. 

The following entry provides details about these tags.
The basic [**"index.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/index.html#L67) contains example for using the share tags.

# Sharing through twitter

Sharing through twitter is very simple. You can to set the message and can ask to refer to a url. Normally that URL would lead someone to the company site or campaign. You can *defo* personalize the message based on the recipient data.

Consider the following example from [**"index.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/index.html#L99):

````html
<a xmp-twitter-share
   xmp-url="http://www.pdfhummus.com/"
   xmp-shared-text="[attribute] I am {{ xmp.r['First Name']}} {{ xmp.r['Last Name']}}, and i approve this URL">
   Tweet</a>
````

The anchor element has three attributes forming the twitter sharing functionality.

1. `xmp-twitter-share` - the basic attribute making this element a twitter sharing element
2. `xmp-url` - the url to put in the message for reference. It will appear as link in the tweet.
3. `xmp-shared-text` - the shared tweet message. Note how personalized data is used, with the regular ADOR literal references.

You can also use `xmp-twitter-share` as an element, instead of an attribute, like this:

````html
<xmp-twitter-share 
      xmp-url="http://www.pdfhummus.com/" 
      xmp-shared-text="[element] I am {{ xmp.r['First Name']}} {{ xmp.r['Last Name']}}, and i approve this URL"
/>
````

The result is exactly the same.


# Posting on facebook feed

XMPL provide a tag for the recipient to post a preset message on their facebook feed. It is *almost* as simple as creating a twitter share, other than facebook requiring the posting 3rd party (namely - our website) to identify itself. This requires registration at facebook *and* launching the share from a particular registered domain. We'll discuss this later. First let's look at the HTML to add.

Form [**"index.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/index.html#L76):

````html
<button type="button" class="btn xmp-facebook-share-btn" 
    xmp-facebook-share
    xmp-appID = "THE_APP_ID"
    xmp-caption = "registration page"
    xmp-name = "uCreate Digital Rocks"
    xmp-description = "uCreate Digital is XMPie web tech"
    xmp-target-link = "http://localhost:8080/register.html"
    xmp-thumbnail = "http://localhost:8080/images/{{xmp.r['Image2']}}"
></button>
````

When the user presses this button a dialog will come up and ask to share. The behind the scenes XMPL tag uses the facebook feed dialog method. There's a good page in facebook explainin about this [here](https://developers.facebook.com/docs/sharing/reference/feed-dialog/v2.3).

Let's look into the button attributes:

1. `xmp-facebook-share` - the basic attribute making this a facebook feed post button
2. `xmp-appID` - the posting application ID. This will be an ID issued by facebook for the posting entity application. We will go through creating one later.
3. `xmp-caption` - title to appear below the link (defined with `xmp-target-link`). should describe the link. This tag is optional an will be filled with the URL link if not provided
4. `xmp-name` - name of link attachment. top title of the message
5. `xmp-description` - detailed description of the link posted. Optional. If not provided will use scraping from the linked web page.
6. `xmp-target-link` - URL to share. This is the web page that is shared. This should be an absolute URL, which the users from facebook can get to.
7. `xmp-thumbnail` - Image to place in the message (absolute URL). Optional. If none exist will use scraping to find images to post.

All fields can use personalization values, with literal ADOR references to create a personalized message.

You can also use an element version of this tag, where xmp-facebook-share appears as an element. See example [here](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/index.html#L88).

Note that as oppose to twitter share, then due to the part that identifies the posting party (the facebook app id), the button will function correctly only if the page is launched from the domain registered to the app id.

Registering an app ID on facebook is a common facebook API practice. Here is the {official guide](https://developers.facebook.com/docs/apps/register). In the next entry we will provide a minimum guide to what you have to do for the XMPL button to work.

# Registering a Facebook APP ID for XMPL

We will assume that you or the company for which you develop the site have a facebook account. When this is so, continue with the following steps:

1. Go to the developer applications area - [https://developers.facebook.com/apps/](https://developers.facebook.com/apps/) - you may need to perform some registration if this is the first time that you develop anything based on facebook, go through it. When done, go back to [https://developers.facebook.com/apps/](https://developers.facebook.com/apps/)
2. Press the "Add a New App" button.
3. A dialog will be opened asking you to choose the type of application. We're looking at a website here, so select "Website"
4. New dialog comes up. Write a name for your new application that will describe it properly. For example: *XMPie Xbliffer*. Then press "Create New Facebook App ID".
6. New dialog. Choose a category per what is best fitting your website. Keep the "Is this a testing app of another app?" button on "no". Then press "Create App ID". Facebooks does some work and the application is ready. You can tell facebook a bit about your application in the opened web page, and follow the quick start, or just press "Skip Quick Start" at the page top to get to the application details page.

One more thing to do - register a domain to associate with the app ID. This should be the same domain from which you will launch the web.

To do this you will start from the application web page, which you either got to when finished creating the new application, or by going to [https://developers.facebook.com/apps/](https://developers.facebook.com/apps/) and selecting your application. The go to "Settings" tab by pressing the "Settings" tab on the left side tab list.

The browser window should look like this:
![](https://raw.githubusercontent.com/XMPieLab/XMPL-SDK/master/Images/facebookRegistration.png)

To register the domain:

1. Go to the "App Domains" field
2. Type in it the domain from which you'll launch the web site that has the sharing button. Note that you need to write only the DOMAN part of the url, and not all of it. 
3. If you want to add more domains for your applications, do that here as well. You may uses multiple website and domains with the same application ID.
4. When done, press "Save Changes".

Done.

# Next

Time to gather information about what the users are doing in the website. What pages gets viewed, for how long, What buttons get clicked, and what links followed. More on that in [[Web Analytics]].
