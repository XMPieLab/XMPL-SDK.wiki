We got an exciting campaign, with flashing graphics and mind blowing interactivity, and obviously it is personalized.    
Now we need to know how it works - how many people get to the important pages, What do they do there. Maybe there is a different behavior based on their age group, some want to get some type of offering - while others a different one. 
We can do all such much required analysis using the XMPie Marketing Console, and the ability of XMPL based sites to gather information.

Performing analytics with XMPie marketing console is great because you can use all the information from the users database. This means both presenting it in reports, as well as making queries based on it. All because we have the recipients data available *in addition* to the web site behavior data.

In this entry we will discuss how to gather the web site behavior data, so that you can make interesting reports.
The options for tracking are as follows:

1. Track page entry and leaving.
2. Track success and failure to submit updates, registration and referral forms.
3. Track interaction with various elements of the page.

An example page that utilized most of the tracking options is [**"update.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/update.html).

# The basics

To setup tracking on an XMPL page you must start with defining an `xmp-tracking-page-name` on the top level XMPL element. This would be the one on which you defined the `ng-controller` attribute with either `XMPPersonalizedPage` or `XMPAnonymusPage`.     
The value of `xmp-tracking-page-name` should be a meaningful name for this page. It is perfectly OK to use the web page name file name, if there is such one. A logical name that would let you know its functionality in later report would be better.

For example, in [**"update.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/update.html#L11) the name "recipient update" is used:

````html
<div ng-controller="XMPPersonalizedPage" 
     xmp-tracking-page-name="recipient update" 
     xmp-cloak>
````

When you define a tracking page name, then this name will be used as the page name parameter for all tracking activity that goes on the page.

Also, defining such a name automatically triggers tracking of page entry and page leave events, using "Page Load" and "Page Leave" as default action names respectively. Action names are provide a method to decipher one activity from another.

# Track action success and failure

You can define an alternative action name for "Page Load" event by defining an `xmp-success-track-action` attribute, with the value of the alternative action name.

The same attribute if defined on one of the support form types - update, register, refer - will cause a success of the form submit to be tracked as an event with the action name that is the value of the form. Like this:

````html
<form xmp-update xmp-success-track-action="update">
````
Success in updating with the update form will trigger tracking an `update` activity.

You can also track failure for the form submits, or the page load, using an `xmp-failure-track-action` with a relevant action name that represent that failure, like `update failure`.

Like other features on forms, it is OK to define overriding attributes for these properties on multiple submit buttons if such exists. This will cause different activity name to be tracked based on the submit button clicked.

# Tracking general activity on the page

You can track `click` or `change` HTML events on various elements on the page.
To do this add to the element that you want to track an `xmp-tracking-action` attribute. For example, consider the fire name input field in [**"update.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/update.html#L29):

````html
First Name : <input type="text" xmp-write-ador="xmp.r['First Name']"  size="30" xmp-tracking-action="first name edited">
````