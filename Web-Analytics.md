We have an exciting campaign, with flashing graphics and astounding interactivity, and of course it is personalized.    

We now need to know how it works. For example, how many people reached the important pages and what did they do on these pages; does user behavior differ according to age group, do certain users want to receive a specific type of offering, while others a different one. 

We can perform such analysis using the XMPie's Marketing Console application, and the ability of XMPL-based sites to gather information.

Performing analytics with XMPie marketing console is great because you can use all the information from the users database. This means both presenting it in reports, as well as making queries based on it. All because we have the recipients data available *in addition* to the web site behavior data.

In this entry we will discuss how to gather the web site behavior data, so that you can make interesting reports.
The options for tracking are as follows:

1. Track page entry and leaving.
2. Track success and failure to submit updates, registration and referral forms.
3. Track interaction with various elements of the page.

An example page that utilized most of the tracking options is [**"update.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/update.html).

# The basics

To setup tracking on an XMPL page you must start with defining an `xmp-tracking-page-name` on the top level XMPL element. This would be the one on which you defined the `ng-controller` attribute with either `XMPPersonalizedPage` or `XMPAnonymousPage`.     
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
<input type="text" 
       xmp-write-ador="xmp.r['First Name']"  
       size="30" 
       xmp-tracking-action="first name edited">
````

when the user finishes to type in this field and moves to another field, or to another area on the page, an HTML `change` event is triggered. This will trigger an event tracking by XMPL, where the name of the action is per the value of the `xmp-tracking-action` attribute, in this case - `first name edited`.

On any input element which is not of the types - `image`, `submit`, `button` or `reset` - the event triggering tracking would be the HTML change event. Same goes if you place `xmp-tracking-action` on a `select` or `option` element. on an anchor (`a`) element it would be the `mouseup` event. For all other cases - the `click` event.

When used like in the example, the value (e.g. `first name edited`) denotes the action name for the tracking event.

You can also use this parameter to determine the event type that will be registered for tracking, and some extra parameters. You do this by setting the value of the `xmp-tracking-action` attribute to one, two or three strings separated by a comma (,). For example:

````html
<input type="text" 
       xmp-write-ador="xmp.r['First Name']"  
       size="30" 
       xmp-tracking-action="first name edited,value edited,hello world">
````

The value for the `xmp-tracking-action` has 3 parameters now separated by a comma:

1. The first parameter has the action name for tracking.  It is a logical name for the action. If omitted (attribute has an empty value), XMPL uses a logical name for the element, such as `Checkbox` if the element is a checkbox, or `Textbox` if the element is a text box.
2. The second parameter defines the event type name. This is a generic logical name for the type of event that occurred. If omitted than the default event name is `Performed Action`, unless the element on which the attribute is placed is an anchor (`a` element) in which case the name would be `Navigated`.
3. The third parameter is another optional parameter that provides a miscellaneous parameter. Something to help you further separate different activities in the page. If omitted, null is passed for this parameter tracking action.