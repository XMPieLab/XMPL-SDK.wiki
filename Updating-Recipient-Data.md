In this entry we will look into the options for updating recipient data with XMPL tags.

Two methods are available:    

1. Using forms to update data with user input
2. Automatically updating data on page load

As an example of a form using XMPL you can look into [**"update.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/update.html). To set it up and run it use the same steps described in the [[Getting Started]] page.

# Setup

Setup for a webpage that carries out updates is done in the same manner as any other personalization page. Use the steps described in [Web Page Personalization](https://github.com/XMPieLab/XMPL-SDK/wiki/Web-Page-Personalization#setup) to set up the required javascript and css includes, and the write the basic attributes.

Something that is different, though, is in the plan project. You should make sure to create write ADORs that can be associated with the elements that you wish to update. As an example you can review the SDK Sample Campaign plan.

# Updating Data through Forms

One option to update user data is by providing the interactive means of a form. You can define an HTML form, let the user type in whatever data you want them to update, and use the XMPL tags to both associate write ADORs to these values, and make sure that they get submitted to the server. Consider the following example:

````html
<form xmp-update xmp-success-url="index.html">
    <ul>
        <li>
            First Name : <input type="text" xmp-write-ador="xmp.r['First Name']">
        </li>
        <li>
            Last Name : <input type="text" xmp-write-ador="xmp.r['Last Name']">
        </li>
    </ul>
    <input class="btn-primary" type="submit" value="save">
</form>	
````

The form tag has two attributes:    

1. `xmp-update` - marks the form for updating ADORs. When the form is submitted on a submit button click, all ADORs that are associated with it (via xmp-write-ador attribute in elements inside it) are collected with their respective form values and sent to the server to update the recipient data.
2. `xmp-success-url` - provides the URL to navigate to after the form is successfully submitted. You may omit this attribute to remain in the same page after submit.

Input tags may be used to implement user input. To create a tie between an input field and the matching ADOR add the `xmp-write-ador` attribute to the input element, and as its value provide an ADOR reference. For example,the following is a field setting the `First Name` ADOR:

````html
<input type="text" xmp-write-ador="xmp.r['First Name']">
````

Note that when you place and ADOR reference using `xmp-write-ador` then the connection is two-way. This means that when the page loads, if the ADOR has also a "read" expression, the field is populated with its value.
If you want the field to be initially empty use an ADOR that has only a write expression.

Finally, to submit the form use a plain submit button. There is no need to provide any special attribute no the submit button for it to submit the form when clicked. 

Note for AngularJS programmers. Behind the scenes `xmp-write-ador` gets translated to a simple `ng-model`. Apart from what is written later in **"Hidden fields and initial values"**, the behavior of `xmp-write-ador` and `ng-model` is the same. Do make sure to use `xmp-write-ador` though, so that it gets collected by the form to be saved to the server (`ng-model`s are being ignored).

## Hidden fields and initial values

Sometimes you will want to automatically set values if a form is submitted. This behavior is common with regular forms, and for this purpose hidden input fields are normally used.

XMPL follows up on this practice and allows you to use hidden input fields.
Normally for those kinds of practices, you will want to provide a set value, instead of relying on an existing ADOR value in the database. To do this set the `value` attribute to the desired value. Consider the following example:

````html
<input type="hidden" xmp-write-ador="xmp.r['Update Form Submitted']" 
       value="true">
````

In this example we have an input field that if placed inside a form will cause the ador `Update Form Submitted` to have the value of `true`, if the form gets submitted.

The usage of this goes beyond just hidden fields. You can use the `value` attribute to preset and `xmp-write-ador`, though other than just this limited case of automatic fields, it is better to avoid this practice and initialize the DB with the correct initial value (for example, it is recommended to prefer setting up the DB with the right values if you want a simple initial value for a null field - just have the initial value the actual value when a record is created, instead of having a null).

## Other attributes

It is possible to place other attributes on an update form, all optional, the following lists them:

1. `xmp-failure-url` - redirect to the URL provided as value in case of form submit failure
2. `xmp-success-track-action` and `xmp-failure-track-action` - attributes providing the action name to track in case of success to submit the form, or failure, respectively.
3. `xmp-success-js` and `xmp-failure-js` - javascript code (normally function calls) to run in case of success or failure to submit the form.
4. `xmp-success-ng` and `xmp-failure-ng` - For AngularJS programmers. javascript code, evaluated under the Angular scope to run in case of success or failure to submit the form.

## Submit button overrides

When submitting a form you may want to carry out different activities based on user choice. One method to do this is to have multiple submit button, where each does something a little different. For example, consider a form in an online shop where there are two buttons - one for submitting and continuing to browse products, and one for immediate checkout. You can implement this by having two submit buttons, and using XMPL ability to provide overrides to form Activities, like this:

````html
<input type="submit" value="Add to cart" 
                     xmp-success-url="browseProducts.html">
<input type="submit" value="Add to cart and checkout" 
                     xmp-success-url="checkout.html">
````

Note that we achieve this by adding an `xmp-success-url`, with different values to each of the submit buttons.     Based on the button that the user pressed when submitting the form, the attribute will override the respective form attribute (or if there's no default, use it as the value) and act upon it.

This can be done with any of the `xmp-update` form attribute. You can provide defaults by defining the attribute on the form.

# Automatically updating values

Another method of updating recipient values is to automatically set some values on page load. This is normally used to track visits in a page, or make sure that they went through a certain step in a wizard.

To do this place an `xmp-update-on-page-load` tag. For example:

````html
<xmp-update-on-page-load xmp-ador="xmp.r['Visited']" 
                         xmp-value="1"/>
````

The above code will make sure that the ADOR `Visited` is set to `1` when the page comes up.

`xmp-ador` attribute is used for providing the attribute reference, and `xmp-value` provides the value.

Note that for a personalizaed page `xmp-update-on-page-load` is considered AFTER the data is loaded. This allows you to use expressions. For example, to convert the indication, to a counter, do this:

````html
<xmp-update-on-page-load xmp-ador="xmp.r['Visited']" 
                         xmp-value="{{1 + parseInt(xmp.r[`Visited`],10)}}"/>
````

This should increment `Visited` on every load (make sure to preset it to 0 in the db).

# Recipient ID on Pages redirect

Normally you would want to get to updating a recipient input not as a first page. You will also want to redirect to another page after submitting a form.

Note that when providing redirect instructions you DO NOT have to place the `rid` parameter in the URL as you did in the initial landing page. XMPL passes the recipient ID through cookies, so at least for the same session redirects will have the recipient ID available for them. Therefore, no need for `update.html?rid=XXXX` if coming from `index.html?rid=XXXX`.

**important!** for this to work you must setup the page and run it through an http server. Use the instructions in [Getting Started](https://github.com/XMPieLab/XMPL-SDK/wiki/Getting-Started#5-install-the-http-server-for-navigation-between-pages) to achieve this.


# Next
Now after learning how to update the data on existing recipients you may want to learn how to create registration forms to add new recipients. Go to [[Adding New Recipients Through Registration]] to learn more.