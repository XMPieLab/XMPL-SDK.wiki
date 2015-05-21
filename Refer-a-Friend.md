XMPL provides the ability to extend your recipients base by creating pages that allow an existing recipient to recommend the company/site/product to a friend of theirs.     
You do this by creating a "refer" form in a web page. The refer form functionality is quite similar to the update and registration forms, however instead of recipient fields the referred recipient are edited, and once the form is submitted a referred recipient is added. Once submit occurred and the referred recipient is added to the database the page may redirect to another page, possibly thanking the recipient for recommending the site to the referred person, or stay in the same page, for transitioning to a thank you text and/or recommending the site to another person.      
XMPL isolates the recipient data from the referred recipient data, so you can use both in the same page. Using the fields of the referred recipient, for both the initial addition stage, and the later thank-you-for-reference stage is *very* similar to using the regular recipient fields, including the ability to use all types of ADORs.

The following entry discusses the creation of "refer" forms and what you can do with them.    
To see an example of a refer form refer to the SDK [**"refer.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/refer.html).

# Setup a refer form

To add a refer form to your page use a plain HTML form and add to it the `xmp-refer` attribute. In it include input fields with xmp-write-ador reference.
For example, the following is a simple refer form:    

````html
<form xmp-refer
      xmp-success-url="referThankYou.html">
    <ul>
        <li>
	    First Name : <input type="text" 
                                xmp-write-ador="xmp.referredRecipient['First Name']"  
                                size="30">
        </li>
        <li>
	    Last Name : <input type="text" 
                                xmp-write-ador="xmp.referredRecipient['Last Name']"  
                                size="30">
        </li>
        <li>
	    Email : <input type="text" 
                                xmp-write-ador="xmp.referredRecipient['Email']"  
                                size="30">
        </li>
    </ul>	        		
    <input type="submit" value="save">
</form>				
````

The form tag contains the following attributes:    
1. `xmp-refer` - marks this form as a refer form. When submitted the values in the forms together with their respective ADOR references are collected and a new referred recipient is created.
2. `xmp-success-url` - similarly to other forms, `xmp-success-url` attribute can be used to define a redirection URL once the form is submitted. The attribute is optional.

All other attributes that are common for XMPL forms are available. You can find explanations about them in the [Update Recipient Data entry](https://github.com/XMPieLab/XMPL-SDK/wiki/Updating-Recipient-Data#other-attributes)

Like in other forms the association between ADORs and form fields is carried out by using `xmp-write-ador`, however there is a critical difference here. Note that the reference to a referred recipient is using `xmp.referredRecipient[XXXXX]` instead of `xmp.r[XXXXX]`. This is because we wish to affect the *referred recipient* data, and not the *viewing recipient* data. This isolation allows us to use both entities in the same page, as we will see later in defining reference thank-you pages.    
Other than this respect ADOR usage is the same - the name of the ADOR should be provided, and it should refer to a write ADOR in the plan.

# Post submit behavior

Once submitted, using a plain submit button, the XMPL infrastructure sends a person addition request to the XMPL server. It is very similar to how registration works, however what data is retrieved from the registration addition request, about the referred recipient, is saved in `xmp.referredRecipient`. In addition the referred recipient ID is saved in `xmp.referredRecipientID` (as oppose to the recipient ID which is stored in `xmp.recipientID`.

At this point you can either choose to stay in the same page, transitioning to a "thank you" phase and or allowing to refer to another recipient, or just navigating to another personalized-or-not page.

# Redirecting to a thank you page

Note that when navigating to another page at submit time, the referred recipient ID is saved in a cookie and transferred to the next page. This means that if the next page contains any references to the referred recipient ADORs they will be loaded with data once the page loads, in a similar manner to how the recipient data is loaded in a personalized page.

This allows you to create a thank you page. You can see an example for one in [referThankYou.html](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/referThankYou.html).

The follow is an extract from this page. Important! this page is redirected from the [refer.html](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/refer.html) page and itself does not contain any form whatsoever:

````html
<div class="section-title">
  Thanks {{xmp.r['First Name']}}. 
  We will be with {{xmp.referredRecipient['First Name']}} {{xmp.referredRecipient['Last Name']}} soon.
  <br>
  <a href="index.html">back home</a>
</div>
````

Note how both entities are used in the same page - the `xmp.r` entity is used for its `First Name` ADOR, and the `xmp.referredRecipient` entity is used for its `First Name` and `Last Name` ADORs.
This works because when the XMPL (specifically - the `XMPPersonalizedPage` controller) scans the page for ADOR references of either of the entities, and based on the cookies-provided data of recipient and referred recipient IDs retrieves it from the server.

# Transitioning to "thank you" in the same page

You can choose to stay in the same page by NOT providing the `xmp-success-url`. If you want to transition the page to a stage that is aware of the referred recipient data post-submit use a similar method to the one used in registration post submit decsribed [here](https://github.com/XMPieLab/XMPL-SDK/wiki/Adding-New-Recipients-Through-Registration#transitioning-an-anonymous-page-to-personalized-page).

Do do this condition the different areas using `ng-show` attribute, which parameter should be `xmp.referredRecipientID`. The referred recipient ID becomes available only after submit, and so can control the different areas visibility.

# Reusing the referred recipient form

The `xmp.referredRecipient` entity in a referred recipient form is **isolated** from the same entity outside of the form. The former is used in the form itself to control the user interaction. The external entity is based on what data is retrieved post submit.

This particular feature of the refer form allows you to *reuse* the refer form. If you want to allow the user to add another recipient after submit simply avoid redirecting. The user can now type in the form another referred recipient data. Outside of the form any references to the referred recipient are controlled by what data was retrieved for the last referred recipient, so there's no problem to both thank the recipient for the latest submit and having them type data for another reference.

# Using in an Anonymous page

Although most of the time you would use a reference form in a personalized page (using an `ng-controller` attribute with `XMPPersonalizedPage` value), you can definitely use it also in an anonymous page (using `XMPAnonymousPage` value). The usage method is identical.


# Next

Another method of adding more people into your campaign is by the means of social media, read [[Social Media Tags]] to learn how to add social media sharing to your web page with XMPL.