We have an exciting campaign, with flashing graphics and astounding interactivity, and of course it is personalized.    

We now need to analyze it. For example, we want to learn how many people reached the important pages and what did they do on them; does user behavior differ according to age group; do certain users want to receive a specific type of offering, while others a different one. 

We can perform such analysis using the XMPie's Marketing Console application, and the ability of XMPL-based sites to gather information.

Performing analysis with XMPie's Marketing Console is very useful because you can use all the information from the user database. This means both presenting it in reports as well as making queries based on it. This is a result of having the recipients data available *in addition* to the website behavior data.

In this entry we will discuss how to gather the website behavior data in order to generate interesting reports.

The options for tracking are as follows:

1. Track page entry and exit.
2. Track success and failure to submit update, registration and referral forms.
3. Track interaction with various page elements.

An example page that utilized most of the tracking options is [**"update.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/update.html).

# The Basics

To set up tracking on an XMPL page you must start with defining an `xmp-tracking-page-name` on the top level XMPL element. This would be the one for which you defined the `ng-controller` attribute with either `XMPPersonalizedPage` or `XMPAnonymousPage`.     
The value of `xmp-tracking-page-name` should be a meaningful name for this page. You can use the webpage file name, or any logical name that would let you know its functionality in a report.

For example, in [**"update.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/update.html#L11) the name "recipient update" is used:

````html
<div ng-controller="XMPPersonalizedPage" 
     xmp-tracking-page-name="recipient update" 
     xmp-cloak>
````

When you define a tracking page name, this name will be used as the page name parameter for all tracking activity that occurs on the page.

In addition, defining a name automatically triggers tracking of page entry and page exit events, using "Page Load" and "Page Leave" as default action names respectively. Action names provide a method for deciphering one activity from another.

# Track Action Success and Failure

You can define an alternative action name for "Page Load" event by defining an `xmp-success-track-action` attribute, with the value of the alternative action name.

The same attribute if defined on one of the support form types - update, register, refer - will cause a success of the form being submitted to be tracked as an event with the action name that is the value of the form. For example:

````html
<form xmp-update xmp-success-track-action="update">
````
Success in updating with the update form will trigger tracking an `update` activity.

You can also track failure for the form submits, or the page load, using an `xmp-failure-track-action` with a relevant action name that represents that failure, such as `update failure`.

Like other features on forms, it is fine to define overriding attributes for these properties on multiple submit buttons, if such exists. This will cause different activity names to be tracked based on the which submit button is clicked.

# Tracking General Activity on the Page

You can track `click` or `change` HTML events on various elements on the page.
To do this add to the element that you want to track an `xmp-tracking-action` attribute. For example, consider the file name input field in [**"update.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/update.html#L29):

````html
<input type="text" 
       xmp-write-ador="xmp.r['First Name']"  
       size="30" 
       xmp-tracking-action="first name edited">
````

when the user finishes to type in this field and moves to another field, or to another area on the page, an HTML `change` event is triggered. This will trigger an XMPL track event, where the name of the action is per the value of the `xmp-tracking-action` attribute, in this case - `first name edited`.

On any input element which is not of type `image`, `submit`, `button` or `reset`, the event triggering tracking would be the HTML change event. The same would be if you place an `xmp-tracking-action` on a `select` or `option` element. On an anchor (`a`) element, it would be the `mouseup` event. For all other cases, the `click` event.

When used like in the example, the value (e.g. `first name edited`) denotes the action name for the tracking event.

You can also use this parameter to determine the event type that will be registered for tracking, and some additional parameters. You do this by setting the value of the `xmp-tracking-action` attribute to one, two or three strings separated by a comma (,). For example:

````html
<input type="text" 
       xmp-write-ador="xmp.r['First Name']"  
       size="30" 
       xmp-tracking-action="first name edited,value edited,hello world">
````

The value for the `xmp-tracking-action` has 3 parameters separated by a comma:

1. The first parameter has the action name for tracking. It is a logical name for the action. If omitted (attribute has an empty value), XMPL uses a logical name for the element, such as `Checkbox` if the element is a checkbox, or `Textbox` if the element is a text box.
2. The second parameter defines the event type name. This is a generic logical name for the type of event that occurred. If omitted than the default event name is `Performed Action`, unless the element on which the attribute is placed is an anchor (`a` element), in which case the name would be `Navigated`.
3. The third parameter is another optional parameter that provides a miscellaneous parameter. It can help you further separate different activities in the page. If omitted, null is passed for this parameter tracking action.