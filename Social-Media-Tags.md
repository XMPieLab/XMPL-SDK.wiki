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
7. `xmp-thumbnail` - Image to place in the message. Optional. If none exist will use scraping to find images to post.

All fields can use personalization values, with literal ADOR references to create a personalized message.

You can also use an element version of this tag, where xmp-facebook-share appears as an element. See example [here](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/index.html#L88).



