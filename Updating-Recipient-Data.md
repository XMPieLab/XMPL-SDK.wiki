In this entry we will look into the options for updating recipient data with XMPL tags.

Two methods are available:    

1. Using Forms to update data
2. Updating data on load

As an example you can look into [**"update.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/update.html). To set it up and run it use the same steps described in the [[Getting Started]] page.

# Setup

Setup for update web page is done in the same manner as any other personalization page. Use the steps described in [Web Page Personalization](https://github.com/XMPieLab/XMPL-SDK/wiki/Web-Page-Personalization#setup).

Something that is different, though, is in the plan project. You should make sure to create write ADORs that can be associated to the elements that you wish to update. As an example you can review the SDK Sample Campaign Plan.

# Updating data through forms

One option to update user data, is by providing the interactive means of a form. You can define an HTML form, let the user type in whatever data you want them to update, and use the XMPL tags to both associate write ADORs to these values, and make sure that they get submitted to the server. Consider the following example:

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
    <input class="btn-primary" type="submit" value="save with redirect">
</form>	
````

The form tag has two attributes:    

1. `xmp-update` - marks the form for updating ADORs. When the form is submitted on a submit button click, all ADORs that are associated to it (via xmp-write-ador attribute in elements inside it) are collected with their respective form values and sent to the server to update the recipient data.
2. `xmp-success-url` - provide the URL to navigate to after the form is successfully submitted. You may omit this attribute to remain in the same page after submit.

## hidden fields and initial values

## other attributes